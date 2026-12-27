[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 2 (PR2)](../../README.md#projecte-2-pr2) > [RA1 · Resposta a ciberatacs](README.md)

[← Ciberinvestigació](03-ciberinvestigacio.md) · [Índex de la RA1](README.md) · [La web no indexada →](05-web-no-indexada.md)

---

# Ciberintel·ligència

## De la dada a la decisió

- **Dada:** una IP al registre (203.0.113.50).
- **Informació:** aquesta IP ha provat 300 contrasenyes.
- **Intel·ligència:** és una campanya contra SSH; cal passar a claus.

La ciberintel·ligència (CTI) estudia **qui ataca, com i per què** per avançar-se: compara el que has vist amb atacs coneguts, diu què més buscar a la teva xarxa i ajuda a decidir què protegeixes primer.

> **Idea clau:** una llista de mil IP sense context **no és** intel·ligència.

## Indicadors de compromís (IoC)

Un **IoC** és un rastre que permet reconèixer el mateix atac en un altre lloc.

| Tipus | Exemple | Li costa canviar-lo? |
|---|---|---|
| Hash d'un fitxer | SHA-256 del programa maliciós | Gens |
| Adreça IP o MAC | La de la màquina atacant | Poc |
| Domini | web-falsa.example | Una mica |
| Eina | El programa que fa servir | Força |
| Manera de treballar | Primer ARP fals, després robar la sessió | Molt |

> **Idea clau:** el més útil és reconèixer la **manera de treballar**, no una IP que demà serà una altra (la «piràmide del dolor» de Bianco). Una bona taula d'IoC diu tipus, valor, context i font.

## Fonts obertes

| Font | Per a què |
|---|---|
| NVD · cve.org | Buscar una vulnerabilitat i la gravetat |
| Catàleg KEV de la CISA | Saber si s'aprofita en atacs reals |
| MITRE ATT&CK | Posar nom a la tècnica de l'atacant |
| VirusTotal | Consultar un hash, IP o domini |
| INCIBE-CERT · Agència de Ciberseguretat de Catalunya | Avisos i ajuda a prop |

> **Idea clau:** a VirusTotal, busca pel **hash**. Si hi puges el fitxer, altres el poden veure; fitxers interns o amb dades personals no es pugen mai. Cita sempre la font i la data.

## Relacionar l'atac amb tècniques conegudes

| Què hem vist | Tècnica MITRE ATT&CK | Codi |
|---|---|---|
| Molts ports provats des d'una IP | Network Service Discovery | T1046 |
| El gateway canvia de MAC | ARP Cache Poisoning | T1557.002 |
| Cometes i `UNION` a la URL | Exploit Public-Facing Application | T1190 |
| Contrasenyes provades en sèrie | Brute Force | T1110 |

> **Idea clau:** cada fitxa d'ATT&CK explica com es **detecta** i com es **mitiga**: ja tens mitja feina feta. Un ARP fals no té CVE (és un problema de disseny): no s'ha de forçar.

---

[← Ciberinvestigació](03-ciberinvestigacio.md) · [Índex de la RA1](README.md) · [La web no indexada →](05-web-no-indexada.md)
