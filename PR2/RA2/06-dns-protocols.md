[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 2 (PR2)](../../README.md#projecte-2-pr2) > [RA2 · Anàlisi de la seguretat](README.md)

[← Atacs a la capa 2](05-capa2.md) · [Índex de la RA2](README.md) · [Detecció, retest i informe de pentest →](07-deteccio-retest-informe.md)

---

# DNS i protocols

## Com resol un client

El client pregunta al **DNS que li ha donat el DHCP**; aquest, si no ho sap, pregunta als altres DNS (arrel, `.cat`, empresa). La resposta es desa un temps a la **memòria cau** (TTL). La pregunta i la resposta van per **UDP 53, en clar** (TCP 53 per a respostes grans i transferències de zona).

> **Idea clau:** qui controla el DNS decideix **a quina màquina vas** quan escrius un nom. Ordres per provar-ho: `nslookup`, `dig`.

## La resposta falsa

L'atacant respon abans que el DNS bo («és a 10.0.0.66»). Pot fer-se des d'un home al mig (capa 2), amb un DHCP fals o enverinant la memòria cau. Efectes: la víctima entra en una **còpia** de la web i hi escriu la contrasenya, o el correu va a un **servidor fals**.

> **Idea clau:** el nom és correcte a la barra d'adreces; el que és fals és **la IP que hi ha al darrere**. Si la web és HTTPS, el certificat no quadra i el navegador avisa: per això és tan important no saltar-se l'avís.

## Defenses del DNS

| Defensa | Què protegeix | Què no fa |
|---|---|---|
| DNS intern fixat | Els clients només pregunten al servidor bo | No atura un MITM dins la xarxa |
| DNSSEC | La resposta va **signada**: es veu si és falsa | No xifra la pregunta |
| DoT · DoH | **Xifren** el tram client–DNS | No diuen si el DNS és honest |
| HTTPS | El **certificat** demostra qui és el servidor | No evita la resposta falsa |

> **Idea clau:** cap defensa ho fa tot. **DNSSEC signa** i **DoT xifra**: es complementen. DoT = 853/TCP; DoH = 443.

## Què és un protocol segur

Ha de garantir **tres coses alhora**: **confidencialitat** (ningú no ho pot llegir), **integritat** (si algú ho canvia, es nota) i **autenticació** (parles amb qui et penses). Xifrar sense comprovar el certificat és parlar en secret amb un desconegut. El TLS antic (SSLv3, 1.0, 1.1) ja no serveix: cal **TLS 1.2 o 1.3** (`nmap --script ssl-enum-ciphers`).

> **Idea clau:** si en falta una, el protocol no és segur, encara que surti un cadenat.

## En clar o xifrat

| Servei | En clar | Xifrat |
|---|---|---|
| Consola remota | Telnet · 23 | **SSH · 22** |
| Web | HTTP · 80 | **HTTPS · 443** |
| Fitxers | FTP · 21 | **SFTP · 22** |
| Llegir correu | IMAP · 143 | **IMAPS · 993** |
| Enviar correu | SMTP · 25 | **Submission TLS · 587/465** |
| DNS | DNS · 53 | **DoT · 853** |

> **Idea clau:** a Wireshark, «Segueix el flux TCP»: si pots llegir la contrasenya, el servei va en clar. La **captura** és el que ho demostra. El Base64 de `AUTH LOGIN` **no** és xifratge. Amb STARTTLS (143, 587, 25) es comença en clar i es passa a xifrat: només la captura ho confirma.

---

[← Atacs a la capa 2](05-capa2.md) · [Índex de la RA2](README.md) · [Detecció, retest i informe de pentest →](07-deteccio-retest-informe.md)
