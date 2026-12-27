[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 2 (PR2)](../../README.md#projecte-2-pr2) > [RA1 · Resposta a ciberatacs](README.md)

[← Ciberintel·ligència](04-ciberintelligencia.md) · [Índex de la RA1](README.md) · [Informe i contingència →](06-informe-contingencia.md)

---

# La web no indexada

## Superficial, profunda i fosca

| Web | Què és | Exemples |
|---|---|---|
| Superficial | El que troba un **cercador** | Diaris, botigues, Viquipèdia |
| Profunda (deep web) | El que un cercador **no pot indexar** | El teu correu, el Moodle, el banc |
| Fosca (dark web) | Part petita que necessita un **programa especial** | Adreces `.onion` de la xarxa Tor |

> **Idea clau:** la web profunda **no és dolenta**: la fas servir cada dia quan inicies sessió. Confondre profunda i fosca és l'error més habitual. La imatge de l'iceberg fa pensar que tot el que hi ha a sota és il·legal, i no és cert.

## Com funciona Tor

El trànsit passa per **tres nodes** i va xifrat per capes, com una ceba: node d'**entrada** (sap qui ets), node del **mig** (no sap res), node de **sortida** (sap on vas). **Cap node** no sap alhora qui ets i on vas. Un servei **.onion** no surt de la xarxa Tor: tampoc no se sap on és.

> **Idea clau:** Tor amaga **d'on véns**, no el que escrius: si dones el teu nom, ja no ets anònim. Fer servir Tor és **legal**; el que s'hi fa pot no ser-ho. Entre el node de sortida i una web HTTP el trànsit va en clar: també allà cal HTTPS.

## Usos, riscos i llei

| Usos legítims | Riscos | Conseqüències legals |
|---|---|---|
| Periodistes i les seves fonts | Estafes i programes maliciosos | Comerciar amb dades robades o drogues és **delicte** |
| Evitar la censura | Contingut il·legal inesperat | Tenir segons quin contingut **també** |
| Protegir la privacitat | Contrasenyes de l'empresa a la venda | L'anonimat **no és** immunitat |

> **Idea clau:** per a l'empresa, si hi surten les seves dades, cal **canviar contrasenyes** i obrir un incident.

---

[← Ciberintel·ligència](04-ciberintelligencia.md) · [Índex de la RA1](README.md) · [Informe i contingència →](06-informe-contingencia.md)
