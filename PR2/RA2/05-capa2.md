[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 2 (PR2)](../../README.md#projecte-2-pr2) > [RA2 · Anàlisi de la seguretat](README.md)

[← Explotació controlada](04-explotacio.md) · [Índex de la RA2](README.md) · [DNS i protocols →](06-dns-protocols.md)

---

# Atacs a la capa 2

## ARP: qui té aquesta IP?

Dins d'una xarxa local, els equips es parlen per **MAC**, no per IP. L'ARP tradueix una **IP** a una **MAC**: un equip pregunta a tothom «qui té la 10.0.0.1?» i el gateway respon «jo, la meva MAC és …:01». Cada equip apunta les respostes a la **taula ARP** (`ip neigh` · `arp -a`).

> **Idea clau:** l'ARP **no comprova** qui respon. Qualsevol pot dir «soc jo». El protocol és de 1982 i no té cap autenticació.

## L'home al mig (MITM)

L'atacant envia **respostes ARP falses** als dos costats: a la víctima li diu «el gateway soc jo» i al gateway «el client soc jo». El trànsit passa per ell; la víctima no nota res. Pot **llegir** el que va en clar i fins i tot **canviar-ho**. Només funciona dins de la **mateixa xarxa local** (capa 2). En anglès: MITRE ATT&CK **T1557.002** (ARP Cache Poisoning).

> **Idea clau:** l'atacant ha de **reenviar** els paquets; si no, la víctima es queda sense xarxa i ho nota. Per HTTPS veuria a quin servidor va, però no el contingut.

## Com es detecta

La taula ARP de la víctima ho delata: la **MAC del gateway ha canviat** i dues IP tenen la **mateixa MAC**. A Wireshark: moltes **respostes ARP que ningú no ha demanat** (`arp.opcode == 2`, `arp.duplicate-address-detected`).

> **Idea clau:** si apuntes la MAC bona del gateway quan tot va bé, un script pot avisar quan canviï. Una MAC també pot canviar per una causa legítima: l'avís s'ha d'investigar.

## Defenses contra l'home al mig

| Defensa | Què fa | On |
|---|---|---|
| DHCP snooping | Apunta quina IP s'ha donat a cada MAC i a quin port | Switch |
| Inspecció ARP (DAI) | Descarta les respostes ARP que no quadren | Switch |
| Entrada ARP fixa | La MAC del gateway no es pot canviar | Cada equip |
| Xifratge | L'atacant veu passar trànsit que no pot llegir | Els serveis |

La DAI **necessita** el DHCP snooping. Entre màquines virtuals, sense un switch gestionat, la defensa que es pot provar és l'**entrada ARP fixa** i el **xifratge**. Als Catalyst 2960, la DAI necessita la imatge LAN Base (amb LAN Lite no hi és): comprovar amb `show version`.

## Atacs a switches i routers

| Atac | Què passa | Protecció |
|---|---|---|
| Inundació de MAC | S'omple la taula del switch i envia el trànsit a tothom | **Port security** (màxim de MAC per port) |
| DHCP fals | Un equip reparteix un gateway o DNS dolents | **DHCP snooping** |
| Salt de VLAN | S'arriba a una VLAN que no toca | Ports en mode **access**, sense negociar |
| Administració feble | Telnet o contrasenya per defecte | **SSH**, contrasenya i llista d'accés |

> **Idea clau:** compte amb un error habitual: el **port security** atura el **MAC flooding**, **no** l'enverinament ARP. Contra l'ARP spoofing, l'entrada ARP fixa o la inspecció ARP dinàmica. Un switch acabat de treure de la caixa funciona, però no està protegit.

---

[← Explotació controlada](04-explotacio.md) · [Índex de la RA2](README.md) · [DNS i protocols →](06-dns-protocols.md)
