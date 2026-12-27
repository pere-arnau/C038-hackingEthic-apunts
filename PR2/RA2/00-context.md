[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 2 (PR2)](../../README.md#projecte-2-pr2) > [RA2 · Anàlisi de la seguretat](README.md)

[Índex de la RA2](README.md) · [Injecció SQL →](01-injeccio-sql.md)

---

# Introducció i regla de l'abast

La RA2 diu: **analitza la seguretat aplicant les tècniques d'una possible amenaça**. Ataques la xarxa del teu grup com ho faria un atacant, demostres l'impacte, ho detectes i ho corregeixes.

## Atacar per aprendre a defensar

Cada atac del PR2 segueix **quatre passos**: **1) atacar** (demostrar que la fallada és real), **2) detectar** (trobar-ne el rastre), **3) defensar** (posar la mesura que l'atura) i **4) repetir** (la mateixa prova ara ha de fallar). Qui només sap atacar ha trobat un problema; qui el sap detectar i corregir ha fet feina de seguretat.

```mermaid
flowchart LR
    A[1. Atacar] --> B[2. Detectar]
    B --> C[3. Defensar]
    C --> D[4. Repetir]
```

> **Idea clau:** per a cada atac del curs, has de saber dir **a quina capa és, com es veu i com s'atura**. El pas 4 (repetir l'atac amb la defensa posada) s'anomena **retest**.

## La regla de l'abast

Un delinqüent fa servir les mateixes tècniques; el que canvia és el **permís**.

| Sí | No |
|---|---|
| Les màquines del **teu grup** | Màquines d'un **altre grup** |
| La xarxa del **teu laboratori** | La xarxa del **professorat** o del centre |
| Víctimes **sense Internet ni NAT** | Qualsevol adreça d'**Internet** |
| Amb el document d'abast **actualitzat** | «Era només una prova» |

> **Idea clau:** si una adreça no surt al document d'abast, **no es toca**. El document ve del PR1; al PR2 només hi afegiu les zones noves. Marc legal: Codi Penal, article 197 bis ([explicat al PR1](../../PR1/RA2/02-codi-penal.md)).

---

[Índex de la RA2](README.md) · [Injecció SQL →](01-injeccio-sql.md)
