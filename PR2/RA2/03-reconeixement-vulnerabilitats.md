[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 2 (PR2)](../../README.md#projecte-2-pr2) > [RA2 · Anàlisi de la seguretat](README.md)

[← El pentest i el mapa d'atacs per capa OSI](02-pentest-osi.md) · [Índex de la RA2](README.md) · [Explotació controlada →](04-explotacio.md)

---

# Reconeixement i vulnerabilitats

## Reconeixement passiu i actiu

| | Passiu | Actiu |
|---|---|---|
| Què fa | Mira informació **pública** | **Es connecta** a l'objectiu |
| Exemples | WHOIS, certificats, cercadors | Escaneig de ports i versions |
| Deixa rastre? | No a l'objectiu | Sí: registres i alertes |
| Precisió | Pot ser antiga | És l'estat d'ara |

> **Idea clau:** passiu és mirar una botiga des del carrer; actiu és provar si la porta està oberta. L'actiu **necessita permís**. Com més bé es coneix la xarxa, menys coses cal provar a cegues.

## Les preguntes de l'escaneig

1. **Qui hi ha?** equips engegats: `nmap -sn`
2. **Quines portes té obertes?** ports TCP i UDP: `nmap -sS` · `-sU`
3. **Què hi ha darrere?** servei i versió: `nmap -sV`
4. **Quin sistema és?** sistema operatiu: `nmap -O`
5. **Quadra amb l'esquema?** comparar i explicar les diferències

`-sS`, `-sU` i `-O` necessiten `sudo`; el resultat es desa amb `-oA nom`. No n'hi ha prou d'escanejar: **contrasta l'inventari amb l'esquema**. Una màquina o un port que no hi surt és la troballa més interessant.

## Vulnerabilitat, amenaça i risc

- **Vulnerabilitat:** la debilitat (la finestra no tanca).
- **Amenaça:** qui la pot aprofitar (un lladre al barri).
- **Risc:** probabilitat i impacte (què hi ha a dins?).

Orígens d'una vulnerabilitat: **programari** (versió amb error conegut), **configuració** (servei obert a tothom), **disseny** (protocol en clar), **persones** (contrasenya per defecte).

> **Idea clau:** sense res de valor al darrere, una vulnerabilitat greu pot ser un risc petit.

## CVE, CVSS i prioritats

- **CVE:** el nom únic d'una fallada (p. ex. `CVE-2024-6387`, regreSSHion).
- **CVSS:** la nota de gravetat, de 0 a 10. Versió actual **4.0**; moltes fitxes encara fan servir la 3.1: **digues sempre quina** (no es poden comparar directament).
- **CWE:** el tipus d'error que hi ha darrere.

| CVSS | Gravetat |
|---|---|
| 9.0–10.0 | Crítica |
| 7.0–8.9 | Alta |
| 4.0–6.9 | Mitjana |
| 0.1–3.9 | Baixa |

**Què s'arregla primer?** La nota sola no decideix: mira el catàleg **KEV** de la CISA (s'està aprofitant?), la puntuació **EPSS** (probabilitat d'explotació), si el servei és accessible des de fora (l'esquema) i si és un **fals positiu** (a Ubuntu/Debian, el *backporting* corregeix sense canviar el número de versió).

Les fitxes es consulten a la NVD (nvd.nist.gov) o a cve.org.

---

[← El pentest i el mapa d'atacs per capa OSI](02-pentest-osi.md) · [Índex de la RA2](README.md) · [Explotació controlada →](04-explotacio.md)
