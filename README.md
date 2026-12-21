# Tono e brand UniPi per i social delle strutture

> **Pilota sperimentale dell'Ufficio comunicazione dell'Università di Pisa. Non è ancora un documento ufficiale di Ateneo.**

Regole di tono, linguaggio, accessibilità e identità visiva per chi gestisce i canali social di dipartimenti, centri, biblioteche, musei e altre strutture dell'Università di Pisa, in due forme:

| Cosa | Per chi | Dove |
|---|---|---|
| **Mini-skill** | Chi usa qualsiasi AI (Claude, ChatGPT, Gemini…) e non vuole installare nulla | [`mini-skill/tono-brand-unipi-social.mini-skill.md`](mini-skill/tono-brand-unipi-social.mini-skill.md) |
| **Skill completa** | Chi usa Claude o ChatGPT Edu (la licenza di Ateneo) e vuole che le regole si applichino da sole | [`skill/tono-brand-unipi-social.zip`](skill/tono-brand-unipi-social.zip) |

## Usare la mini-skill con la tua AI

Apri una nuova conversazione e incolla il prompt che trovi nella sezione "Prompt riutilizzabili" della [mini-skill](mini-skill/tono-brand-unipi-social.mini-skill.md). Il prompt chiede all'AI di leggere le regole da questo repository. Non installa nulla e non invia la conversazione all'Università.

Se l'AI dice di non riuscire ad aprire il link, non sta applicando le regole: prova con un'altra AI o installa la skill completa.

### Devo incollare il prompt ogni volta?

Dipende da come lo usi. Le regole valgono solo nella conversazione in cui hai incollato il prompt.

**Modo consigliato: salvalo una volta sola.** ChatGPT e Claude hanno i *Progetti*, Gemini ha i *Gem*: spazi con istruzioni fisse che valgono per tutte le conversazioni aperte lì dentro.

1. Crea un Progetto (ChatGPT o Claude) o un Gem (Gemini) e chiamalo, per esempio, "Social [nome della struttura]".
2. Incolla il prompt nelle **istruzioni** del Progetto o del Gem.
3. Da quel momento apri le nuove conversazioni *dentro* il Progetto o il Gem: non serve incollare niente.

Così le regole restano collegate a questo repository: quando le aggiorniamo, la tua AI legge la versione nuova senza che tu debba fare nulla.

Se la tua AI non riesce ad aprire il link, carica invece il file [`tono-brand-unipi-social.mini-skill.md`](mini-skill/tono-brand-unipi-social.mini-skill.md) tra i file del Progetto o del Gem. Funziona anche senza link, ma quando le regole cambiano devi ricaricare il file.

**Senza Progetto o Gem:** incolla il prompt all'inizio di ogni nuova conversazione. Nella stessa conversazione non serve ripeterlo. Se la conversazione diventa molto lunga, o passi a un post diverso, conviene aprirne una nuova: le regole restano più presenti.

**Se usi Claude o ChatGPT con l'account Edu di Ateneo:** installa la skill completa (sotto). Si attiva da sola, senza prompt e senza Progetto.

I nomi e la posizione dei menu cambiano spesso: se non trovi "Progetti" o "Gem", cerca nella guida della tua AI "istruzioni personalizzate".

## Più contenuto dai, migliore è la risposta

Le regole servono a dare il tono giusto, ma non possono inventare quello che manca. Se chiedi solo "fai un post per il seminario di giovedì", ottieni un testo corretto ma piatto, pieno di [DA VERIFICARE]. Se aggiungi chi interviene, di cosa parla, perché dovrebbe interessare e come si partecipa, la caption diventa molto più efficace.

Esempio di richiesta povera:
> Scrivimi un post Instagram per il seminario sulla transizione energetica del nostro dipartimento, giovedì in aula magna.

Esempio di richiesta ricca:
> Scrivimi un post Instagram per il seminario sulla transizione energetica del Dipartimento di [nome], giovedì [data] alle [ora] in aula magna. Interviene [nome e ruolo], che parlerà di come le comunità energetiche possono abbassare le bollette. Ingresso libero, programma su [link]. Pubblico: studentesse e studenti.

## Installare la skill completa

La skill completa si applica da sola quando chiedi aiuto per un post, senza incollare il prompt. Funziona in Claude e in ChatGPT, che usano lo stesso formato aperto delle skill.

### In ChatGPT Edu (account di Ateneo)

Le skill in ChatGPT sono disponibili solo nei piani Business, Enterprise ed Edu: **con ChatGPT gratuito, Plus o Pro non si possono installare.** L'Università di Pisa ha la licenza ChatGPT Edu, quindi usa l'account di Ateneo.

1. Scarica [`tono-brand-unipi-social.zip`](skill/tono-brand-unipi-social.zip).
2. In ChatGPT apri **Plugin** nella barra laterale, poi la scheda **Skills**, **Aggiungi** e **Carica dal computer**.
3. Dopo il controllo automatico di ChatGPT, prova in una nuova conversazione.

Se l'opzione non compare, il caricamento delle skill potrebbe non essere abilitato per il tuo account: chiedi agli amministratori della licenza. Guida ufficiale: [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt). *Nota: in ChatGPT la skill non è ancora stata provata.*

### In Claude (claude.ai o app desktop)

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

## Licenza

I testi di questo repository sono rilasciati con licenza [Creative Commons Attribuzione 4.0 Internazionale (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.it): puoi riusarli e adattarli, anche per altre strutture o atenei, citando la fonte (Ufficio comunicazione, Università di Pisa) e indicando se hai fatto modifiche. Il testo completo è nel file [LICENSE](LICENSE). Logo e marchi dell'Università di Pisa non sono coperti da questa licenza.
