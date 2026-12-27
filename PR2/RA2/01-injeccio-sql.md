[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 2 (PR2)](../../README.md#projecte-2-pr2) > [RA2 · Anàlisi de la seguretat](README.md)

[← Introducció i regla de l'abast](00-context.md) · [Índex de la RA2](README.md) · [El pentest i el mapa d'atacs per capa OSI →](02-pentest-osi.md)

---

# Injecció SQL

## Del formulari a la base de dades

El navegador envia un **text** (HTTP) al servidor web (Apache/PHP), que el posa dins d'una **consulta SQL** i la passa a la base de dades (MariaDB/MySQL), que l'executa **tal com li arriba**.

> **Idea clau:** la base de dades no sap quina part de la consulta ha escrit el programador i quina l'usuari. Per això el problema (i la solució) són al **codi del servidor**, no a la base de dades.

## Quan el text es converteix en codi

El programa enganxa el text de l'usuari dins de la consulta:

```
SELECT nom, preu FROM productes WHERE nom = '$cerca'
```

- Un usuari normal escriu `teclat` → `... WHERE nom = 'teclat'`.
- Un atacant escriu `x' OR '1'='1` → `... WHERE nom = 'x' OR '1'='1'`.

Com que **1 = 1** sempre és cert, surten **tots** els productes. La primera cometa tanca el text; la resta ja és codi; l'última cometa la posa el mateix programa.

> **Idea clau — injecció SQL:** l'entrada de l'usuari **canvia la consulta**. OWASP Top 10:2025 la situa a A05 (Injection).

## Què pot fer un atacant

| Tipus | Ordres | Efecte | Què es perd |
|---|---|---|---|
| Llegir | `SELECT` · `UNION` | Veure dades d'altres taules | Confidencialitat |
| Entrar | condició sempre certa | Passar el login sense contrasenya | Confidencialitat |
| Modificar (DML) | `INSERT`·`UPDATE`·`DELETE` | Canviar un preu, esborrar files | Integritat |
| Estructura (DDL) | `CREATE`·`ALTER`·`DROP` | Eliminar una taula sencera | Disponibilitat |

L'atacant pot fer tot el que pugui fer **l'usuari de la base de dades** que utilitza la web: per això n'ha de tenir els mínims. Encadenar una segona ordre amb `;` depèn de com el PHP parla amb la BBDD: amb `mysqli_query` no funciona, amb `mysqli_multi_query` sí.

## El rastre als registres

| Registre | Què hi veus | Límit |
|---|---|---|
| `access.log` (web) | IP, hora, URL; amb **GET**, també el text | Amb **POST** el text no hi surt |
| `error.log` (web) | Errors de PHP i SQL quan l'atacant prova cometes | Una injecció ben feta no dona error |
| `general_log` (BBDD) | La consulta completa que ha arribat | Desactivat per defecte (ocupa molt) |

> **Idea clau:** busca **cometes**, `OR`, `UNION` i `--` on hi hauria d'haver un text normal. A la URL la cometa surt com a `%27` i l'espai com a `+`. Les evidències es desen amb `ordre > fitxer.txt 2>&1`.

## La solució: consultes preparades

```
# Abans (vulnerable): el text s'enganxa a la consulta
$sql = "SELECT nom, preu FROM productes WHERE nom = '$cerca'";

# Després (segur): la consulta i la dada viatgen separades
$st = $pdo->prepare("SELECT nom, preu FROM productes WHERE nom = ?");
$st->execute([$cerca]);
```

El `?` reserva el lloc de la dada; el que escriu l'usuari **mai** no s'interpreta com a codi. Amb MySQL, cal desactivar l'emulació: `PDO::ATTR_EMULATE_PREPARES` a `false`.

> **Idea clau:** ara `x' OR '1'='1` només és un producte amb un nom molt estrany.

## Tres defenses que se sumen

| Defensa | Què fa | Si les altres fallen… |
|---|---|---|
| Consultes preparades | Separen el codi de les dades | És la que **elimina** la injecció |
| Validació al servidor | Només accepta el que toca (número, data, llista) | Atura entrades absurdes |
| Mínims privilegis | L'usuari web només té `SELECT` si només llegeix | Un atac no pot **esborrar** ni canviar res |

> **Idea clau:** validar amb **JavaScript** al navegador no protegeix: l'atacant se'l pot saltar. Exemple de mínims privilegis: `GRANT SELECT ON botiga.productes TO 'web'@'localhost'`.

---

[← Introducció i regla de l'abast](00-context.md) · [Índex de la RA2](README.md) · [El pentest i el mapa d'atacs per capa OSI →](02-pentest-osi.md)
