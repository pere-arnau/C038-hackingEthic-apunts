[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 2 (PR2)](../../README.md#projecte-2-pr2) > [RA1 · Resposta a ciberatacs](README.md)

[← Resposta i evidències](01-resposta-evidencies.md) · [Índex de la RA1](README.md) · [Ciberinvestigació →](03-ciberinvestigacio.md)

---

# Anàlisi forense

## Mai sobre l'original

Es recull l'**original**, se'n calcula el **hash**, es fa una **còpia** (mateix hash) i s'analitza **només la còpia**, en només lectura, en una altra màquina. Si t'equivoques, fas una altra còpia i tornes a començar.

> **Idea clau:** obrir un fitxer ja en pot canviar la data d'accés. Un altre analista, amb la mateixa còpia, ha d'arribar a **les mateixes troballes**. Muntar un disc en només lectura a Linux: `mount -o ro,noload`.

## On es busca

| On | Què es busca | Eina |
|---|---|---|
| Trànsit | IP/MAC d'origen, contrasenyes en clar, ARP repetits | Wireshark |
| Registres | Inicis de sessió, errors, peticions estranyes | `journalctl` · `grep` |
| Processos | Noms estranys, connexions a fora | `ps` · `ss` |
| Fitxers | Què s'ha creat o canviat a l'hora de l'atac | `find` · Sleuth Kit |
| Memòria | Processos amagats, ordres executades | Volatility 3 |

> **Idea clau:** una troballa és **concreta**: el número del paquet, la línia del registre o la ruta del fitxer, no «s'ha analitzat el trànsit».

## La línia temporal

Posar els fets **en ordre**, cadascun amb la seva font, totes les hores en **UTC** amb rellotges sincronitzats (NTP). Exemple: escaneig (10:31) → ARP fals (10:38) → contrasenya capturada (10:42) → inici de sessió de l'atacant (10:47) → es detecta (10:55).

> **Idea clau:** entre l'atac i la detecció han passat 17 minuts; aquesta dada va a l'informe. Error habitual: barrejar hora local i UTC entre registres.

## De la línia temporal a la causa

- **Fet:** ho diu una evidència (a les 10:42 la contrasenya surt en clar al paquet 1.204).
- **Deducció:** surt d'ajuntar fets (l'inici de sessió de les 10:47 el fa l'atacant).
- **Causa:** la **debilitat** que ho ha permès (la web feia servir HTTP i el switch no tenia inspecció ARP).

> **Idea clau:** pregunta «per què?» fins a trobar una cosa que es pugui **corregir**. La causa ha de ser una **debilitat concreta**; «ens han atacat» no és una causa. Marca què és fet i què és deducció.

## La persistència: com torna a entrar

Molts atacants deixen una porta oberta: **tasca programada** (`cron.d`, Programador de tasques), **servei nou** (`systemctl list-unit-files`, Serveis), **usuari o clau** (`authorized_keys`, `/etc/passwd`), **procés disfressat** (`/proc/PID/exe`).

> **Idea clau:** primer **es documenta** i després **s'esborra**. Al revés, s'ha perdut la prova. Després de netejar, es reinicia per comprovar que no torna.

---

[← Resposta i evidències](01-resposta-evidencies.md) · [Índex de la RA1](README.md) · [Ciberinvestigació →](03-ciberinvestigacio.md)
