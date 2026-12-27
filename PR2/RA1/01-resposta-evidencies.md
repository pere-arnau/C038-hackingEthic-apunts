[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 2 (PR2)](../../README.md#projecte-2-pr2) > [RA1 · Resposta a ciberatacs](README.md)

[← Introducció: l'atac ja ha passat](00-context.md) · [Índex de la RA1](README.md) · [Anàlisi forense →](02-analisi-forense.md)

---

# Resposta i evidències

## Esdeveniment, alerta i incident

- **Esdeveniment:** qualsevol cosa que passa i queda registrada (un usuari inicia sessió).
- **Alerta:** un avís que cal mirar (50 contrasenyes errònies en un minut).
- **Incident:** es perjudica la **confidencialitat**, la **integritat** o la **disponibilitat** (han entrat i han copiat dades).

> **Idea clau:** hi ha milers d'esdeveniments, algunes alertes i molt pocs incidents. L'ofici és filtrar; una alerta pot ser un fals positiu.

## Les fases de la resposta

1. **Preparar:** pla escrit, rols, còpies i registres activats.
2. **Detectar:** confirmar que és un incident.
3. **Respondre:** contenir, analitzar i eliminar la causa.
4. **Recuperar:** tornar al servei normal i vigilar.
5. **Aprendre:** què canviem perquè no torni a passar?

> **Idea clau:** si els registres no estaven activats **abans** de l'atac, no hi haurà res per investigar. Marc: NIST SP 800-61 Rev. 3 amb el CSF 2.0. Amb dades personals afectades, l'article 33 del RGPD obliga a notificar en **72 hores** si hi ha risc per a les persones.

## Aïllar o apagar?

| Decisió | A favor | En contra |
|---|---|---|
| **Apagar** de cop | L'atac s'atura | Es perd la memòria (processos, connexions) |
| **Aïllar** de la xarxa | L'atacant perd l'accés, la memòria es conserva | L'atacant se'n pot adonar |
| **No tocar res** | Es pot observar l'atacant | El dany continua |

> **Idea clau:** normalment **aïllar**, **recollir** les evidències i després **apagar**. Amb una VM, aïllar és desconnectar el cable virtual. Excepció: si s'estan xifrant o esborrant fitxers, pot sortir a compte apagar.

## Quines evidències i en quin ordre

Es recullen **registres**, **captura de trànsit** (`.pcap`), **estat del sistema** (processos, connexions, taula ARP) i **fitxers/disc**. Cada sortida es desa amb `ordre > fitxer.txt 2>&1`, **fora** de la víctima.

**Ordre de volatilitat** (de més a menys urgent, RFC 3227): 1) memòria (segons), 2) fitxers temporals (hores), 3) disc (dies), 4) registres remots (setmanes), 5) còpies i arxiu (anys).

> **Idea clau:** si reinicies «per si s'arregla», **esborres** les millors proves.

## El hash i la cadena de custòdia

El **hash** (SHA-256: `sha256sum` a Linux, `Get-FileHash` a Windows) dona sempre el mateix resultat per al mateix contingut; canvia una xifra i és completament diferent. Hash igual = fitxer igual: és la manera de demostrar que **ningú no ha tocat** la prova (MD5 i SHA-1 ja no es consideren segurs).

La **cadena de custòdia** és un registre sense buits: què és (EV-01), qui l'ha recollit, on i quan (en **UTC**), quin hash té, on es guarda (només lectura) i qui l'ha tingut després.

> **Idea clau:** si hi ha un buit, algú pot dir que la prova s'ha manipulat, i tindrà raó.

---

[← Introducció: l'atac ja ha passat](00-context.md) · [Índex de la RA1](README.md) · [Anàlisi forense →](02-analisi-forense.md)
