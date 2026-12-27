[C038 · Ciberseguretat i hacking ètic](../../README.md) > [Projecte 2 (PR2)](../../README.md#projecte-2-pr2) > [RA2 · Anàlisi de la seguretat](README.md)

[← Reconeixement i vulnerabilitats](03-reconeixement-vulnerabilitats.md) · [Índex de la RA2](README.md) · [Atacs a la capa 2 →](05-capa2.md)

---

# Explotació controlada

## Vulnerabilitat, exploit i payload

- **Vulnerabilitat:** el pany defectuós.
- **Exploit:** la clau que l'obre.
- **Payload:** el que fas un cop dins.

Tipus: **remota** (s'ataca per la xarxa), **local** (ja s'és a dins i es vol ser administrador: escalada de privilegis), **prova de concepte** (la demostració mínima, sense fer mal).

> **Idea clau:** quan ja has demostrat l'accés, **para i documenta**. La prova pot ser tan senzilla com la sortida de `whoami` i `hostname`. Documenta sempre el CVE, la prova d'accés i com es corregiria.

## Metasploit per peces

| Mòdul | Per a què serveix |
|---|---|
| `auxiliary` | Comprovar i escanejar, sense explotar |
| `exploit` | Aprofitar la vulnerabilitat |
| `payload` | El que s'executa després (p. ex. una consola) |
| `post` | Accions quan ja s'ha entrat |

Recorregut habitual a `msfconsole`: `search` → `use` → `show options` → `set RHOSTS` → `check` → `run`. El `check` comprova si la víctima sembla vulnerable **sense** explotar-la (no tots els mòduls el tenen).

> **Idea clau:** si no saps explicar **per què** funciona, encara no has acabat. És la diferència entre un professional i un *script kiddie*.

## Un laboratori segur

1. **Aïllar:** víctimes sense Internet i sense NAT.
2. **Fotografiar:** instantània abans de començar.
3. **Comprovar:** la víctima no arriba a fora (`ping` ha de fallar).
4. **Atacar:** només l'adreça apuntada a l'abast.
5. **Restaurar:** tornar a la instantània en acabar.

> **Idea clau:** una màquina vulnerable connectada a Internet no és un laboratori, és una víctima real. A VirtualBox: xarxa interna o Host-Only, **mai** NAT ni adaptador pont. Metasploitable i els Windows antics són vulnerables a posta.

---

[← Reconeixement i vulnerabilitats](03-reconeixement-vulnerabilitats.md) · [Índex de la RA2](README.md) · [Atacs a la capa 2 →](05-capa2.md)
