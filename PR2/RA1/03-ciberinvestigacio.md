[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 2 (PR2)](../../README.md#projecte-2-pr2) > [RA1 · Resposta a ciberatacs](README.md)

[← Anàlisi forense](02-analisi-forense.md) · [Índex de la RA1](README.md) · [Ciberintel·ligència →](04-ciberintelligencia.md)

---

# Ciberinvestigació

## D'on ve l'atac?

Cada pas necessita una **prova pròpia**: **IP** (registre, `.pcap`) → **MAC** (taula ARP, DHCP) → **màquina** (inventari, switch) → **persona** (qui hi era?).

- La IP es pot **falsificar**, compartir (NAT) o amagar (VPN, Tor).
- La MAC només es veu dins de la **mateixa xarxa** i també es pot canviar.
- El port del switch diu **on** estava connectada la màquina.

> **Idea clau:** una IP **no és una persona**: porta fins a una màquina o una connexió. A Internet, saber qui tenia una IP a una hora només ho pot demanar un jutge a l'operadora. Al laboratori del teu grup sí que s'arriba a la màquina (taula ARP, DHCP i `show mac address-table` al 2960).

## Investigar a les xarxes socials (OSINT)

| Es fa | No es fa |
|---|---|
| Mirar el que és **públic** | Entrar al compte d'una altra persona |
| Desar la publicació amb **URL, data i hora** | Fer un perfil fals per guanyar confiança |
| Comparar horaris, fotos i maneres d'escriure | Publicar qui creus que és el culpable |
| **Denunciar** el perfil a la plataforma | Contactar amb el sospitós |

> **Idea clau:** que una dada sigui pública **no vol dir** que en puguis fer el que vulguis: continua protegida pel RGPD. Entrar en un compte aliè pot ser delicte (CP, art. 197 i 197 bis). A classe només es treballa amb **casos ficticis**: mai persones reals ni companys.

## El ciberassetjament

Molestar una persona **de manera insistent i repetida** per mitjans digitals: missatges (insults, amenaces), perfil fals, difusió de fotos o dades privades, exclusió.

> **Idea clau:** pot ser **delicte** (CP, art. 172 ter: assetjament insistent i reiterat; l'apartat 5 castiga fer servir la imatge d'algú per a perfils falsos). Ajuda: **017** (INCIBE), Mossos d'Esquadra i el protocol del centre. Si et passa a tu o a algú que coneixes, parla'n: no cal resoldre-ho sol.

## Conservar les proves

1. **No esborris res**, encara que faci mal de veure.
2. **Captura** la conversa sencera, amb perfil, URL, data i hora.
3. **Desa** l'original (exporta el xat o el correu).
4. **Calcula el hash** i apunta-ho a la cadena de custòdia.
5. **Bloqueja i denuncia**, quan les proves ja estan desades.

> **Idea clau:** una captura sola es pot **falsificar**; l'original i el context tenen més força. Si hi ha perill, primer la seguretat de la persona i avisar el **112**.

---

[← Anàlisi forense](02-analisi-forense.md) · [Índex de la RA1](README.md) · [Ciberintel·ligència →](04-ciberintelligencia.md)
