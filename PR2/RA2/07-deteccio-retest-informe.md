[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 2 (PR2)](../../README.md#projecte-2-pr2) > [RA2 · Anàlisi de la seguretat](README.md)

[← DNS i protocols](06-dns-protocols.md) · [Índex de la RA2](README.md)

---

# Detecció, retest i informe de pentest

## IDS i IPS: avisar o tallar

| | IDS | IPS |
|---|---|---|
| Què fa | **Avisa** | **Avisa i talla** |
| On es posa | Rep una còpia del trànsit | Al mig del camí |
| Si s'equivoca | Una alerta de més | Talla trànsit bo |

Detecció per **signatura** (compara amb atacs coneguts; no veu els nous) o per **anomalia** (avisa del que no és normal; més falses alarmes).

> **Idea clau:** un IDS al tallafoc **no veu** el que passa entre dos equips de la mateixa xarxa. Per això l'home al mig de capa 2 es detecta als equips, vigilant si canvia la MAC del gateway. Es comença en mode IDS i es passa a IPS quan les regles estan afinades.

## Defensa en profunditat

| Peça | Què fa | Quin atac limita |
|---|---|---|
| Tallafocs | Decideix què passa entre zones | Escaneig i accés entre zones |
| VLAN | Separa equips dins el switch | MITM: només arriba a la seva VLAN |
| ACL | Filtra per IP i port al router | Administració des d'on no toca |
| Port security · DAI | Vigila cada port del switch | Inundació de MAC, ARP fals |
| Xifratge | Protegeix les dades capturades | Lectura del trànsit |

> **Idea clau:** si una capa falla, la següent encara hi és. Pensa on és cada peça a la xarxa del teu grup.

## El retest

Repetir l'atac amb la defensa posada: **tot igual, menys la defensa**.

| Atac | Abans | Defensa | Després |
|---|---|---|---|
| Injecció SQL | Surten totes les files | Consulta preparada | No surt cap fila |
| Home al mig | Es llegeix la contrasenya | Entrada ARP fixa | La taula ARP no canvia |
| Resposta DNS falsa | Va al servidor fals | DNS fixat i DoT | Va al servidor bo |

> **Idea clau:** mateixa ordre, mateixa màquina, mateix lloc; una captura d'abans i una de després. Si canvies dues coses alhora, no saps quina ha aturat l'atac. Al final, comprova també que els **serveis de l'empresa continuen funcionant** amb les defenses posades.

## L'informe de pentest

Dos lectors: **resum executiu** (gerència: quin risc i què cal decidir, sense sigles) i **part tècnica** (equip de sistemes: fases, troballes i evidències, reproduïble). Cada troballa porta sempre: **què** és, **on** és i la **gravetat** (CVE/CVSS), l'**evidència**, l'**impacte** i la **recomanació**. Les millores s'ordenen **per risc**.

L'**enginyeria social** ataca les persones, no les màquines. Els dos tipus més habituals són el *phishing* (un correu que imita algú de confiança) i el *vishing* (una trucada amb una excusa creïble). A l'informe **només es descriuen**, amb la seva defensa: formació i comprovar qui ho demana per un altre canal. No es proven mai amb persones.

> **Idea clau:** l'informe conté dades sensibles: tapar contrasenyes a les captures i no publicar-lo.

---

[← DNS i protocols](06-dns-protocols.md) · [Índex de la RA2](README.md)
