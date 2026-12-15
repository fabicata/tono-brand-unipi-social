# Tono e brand UniPi per i social delle strutture

> **Pilota sperimentale dell'Ufficio comunicazione dell'Università di Pisa. Non è ancora un documento ufficiale di Ateneo.**

Regole di tono, linguaggio, accessibilità e identità visiva per chi gestisce i canali social di dipartimenti, centri, biblioteche, musei e altre strutture dell'Università di Pisa, in due forme:

| Cosa | Per chi | Dove |
|---|---|---|
| **Mini-skill** | Chi usa qualsiasi AI (Claude, ChatGPT, Gemini…) e non vuole installare nulla | [`mini-skill/tono-brand-unipi-social.mini-skill.md`](mini-skill/tono-brand-unipi-social.mini-skill.md) |
| **Skill completa** | Chi usa Claude e vuole che le regole si applichino da sole | [`skill/tono-brand-unipi-social.zip`](skill/tono-brand-unipi-social.zip) |

## Usare la mini-skill con la tua AI

Apri una nuova conversazione e incolla il prompt che trovi nella sezione "Prompt riutilizzabili" della [mini-skill](mini-skill/tono-brand-unipi-social.mini-skill.md). Il prompt chiede all'AI di leggere le regole da questo repository. Non installa nulla e non invia la conversazione all'Università.

Se l'AI dice di non riuscire ad aprire il link, non sta applicando le regole: prova con un'altra AI o installa la skill completa.

## Installare la skill completa in Claude

1. Scarica [`tono-brand-unipi-social.zip`](skill/tono-brand-unipi-social.zip).
2. In Claude apri le impostazioni, cerca la sezione dedicata alle skill e carica lo ZIP.
3. Prova in una nuova conversazione, per esempio: "Scrivimi la caption Instagram per un seminario del mio dipartimento".

La skill contiene solo istruzioni testuali: niente script, niente connessioni esterne. Il testo leggibile è in [`skill/tono-brand-unipi-social/SKILL.md`](skill/tono-brand-unipi-social/SKILL.md).

## Pannello per le pagine web

[`mini-skill/pannello.html`](mini-skill/pannello.html) è un blocco HTML (`<details>`, senza JavaScript) da inserire in una pagina, per esempio le linee guida social su unipi.it. [`mini-skill/anteprima-pannello.html`](mini-skill/anteprima-pannello.html) mostra come appare.

## Cosa non c'è

Logo, font, modelli grafici e manuale di immagine coordinata non sono inclusi. Si trovano nella sezione [Identità visiva](https://www.unipi.it/identita-visiva-delluniversita-di-pisa/) di unipi.it.

## Contatti

Ufficio comunicazione: comunicazione@unipi.it oppure fabiano.catania@unipi.it

## Come è stata fatta

La mini-skill è generata dalla skill completa seguendo [Mini Skill Creator](https://github.com/Unipisa/mini-skill-creator) 1.2.0 (modalità `compact`). L'impronta SHA-256 dello ZIP è indicata nella mini-skill, nella sezione "Fonte e tracciabilità".
