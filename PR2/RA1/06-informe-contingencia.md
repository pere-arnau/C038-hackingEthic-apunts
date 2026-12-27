[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 2 (PR2)](../../README.md#projecte-2-pr2) > [RA1 · Resposta a ciberatacs](README.md)

[← La web no indexada](05-web-no-indexada.md) · [Índex de la RA1](README.md)

---

# Informe i contingència

## L'informe de l'incident

1. **Resum** per a la gerència: mitja pàgina, sense sigles.
2. **Abast:** màquines, dades i persones afectades.
3. **Evidències:** llista amb hash i custòdia.
4. **Anàlisi:** línia temporal i causa.
5. **Conclusions:** què sabem i què no.
6. **Millores:** què canvia, qui ho fa i quan.
7. **Annex tècnic:** registres, captures i ordres.

> **Idea clau:** cada afirmació porta **el número de l'evidència** que la demostra: «(EV-01)». Prova ràpida: si algú de fora de la informàtica llegeix el resum i sap què ha passat i què decidir, està bé. L'[informe de pentest](../RA2/07-deteccio-retest-informe.md) explica què **podria** passar; aquest, què **ha** passat.

## RTO i RPO

- **RPO** (Recovery Point Objective): quantes dades podem perdre com a màxim? Decideix **cada quan** es fa la còpia.
- **RTO** (Recovery Time Objective): quant temps podem estar aturats? Decideix **com** es restaura.

> **Idea clau:** són **objectius** que fixa l'empresa; el que ha passat de debò es compara amb ells. Amb un RPO de 4 h i una còpia diària, no es compleix.

## Còpies: la regla 3-2-1-1-0

**3** còpies de les dades · **2** suports diferents · **1** fora de l'edifici · **1** que no es pot esborrar (immutable) · **0** errors en la restauració.

> **Idea clau:** el ransomware busca les còpies per xifrar-les; cal una còpia **immutable** o desconnectada. Una còpia que no s'ha restaurat mai no és una còpia, és una esperança. Immutable: instantànies ZFS al TrueNAS, o `chattr +i` a Linux.

## L'alta disponibilitat no és una còpia

| Si… | Alta disponibilitat | Còpia de seguretat |
|---|---|---|
| Cau un servidor | **Sí**: un altre continua | Sí, però triga |
| Algú esborra una taula | No: s'esborra a tot arreu | **Sí**: es recupera |
| Entra un ransomware | No: es xifra a tot arreu | **Sí**, si és immutable |
| Es crema l'edifici | No, si tot és al mateix lloc | **Sí**, si n'hi ha una a fora |

> **Idea clau:** l'alta disponibilitat millora l'**RTO**; la còpia protegeix les **dades**. Calen totes dues. RAID és el mateix cas: protegeix d'un disc espatllat, no d'un esborrat.

## El pla de contingència

1. **Inventari:** quins serveis hi ha i quins són crítics.
2. **Objectius:** RTO i RPO de cada servei.
3. **Responsables:** qui decideix, qui restaura i qui avisa.
4. **Procediment:** passos escrits, amb ordres i telèfons.
5. **Prova:** restaurar, cronometrar i corregir el pla.

> **Idea clau:** **resiliència** = rebre el cop, continuar treballant i tornar a la normalitat. Un pla sense **prova de restauració** no està acabat. El pla també ha d'estar imprès o accessible si cau la xarxa (ISO 22301).

---

[← La web no indexada](05-web-no-indexada.md) · [Índex de la RA1](README.md)
