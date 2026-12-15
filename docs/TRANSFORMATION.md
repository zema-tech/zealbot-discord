# ZealBot — Piano di trasformazione Rust + Go + Bun

Preparato il 2026-12-15 su annuncio di Zema. Nessuna modifica al repo: piano soltanto, in attesa delle sue decisioni.

## 1. Stato attuale verificato (2026-12-15, via GitHub MCP)

Repo `zema-tech/zealbot-discord`, HEAD `e94b940` ("feat: complete i18n support with /language command", 2026-10-13). Ultima attività su main: ottobre 2026.

**Correzione importante rispetto all'idea di partenza:** il bot non è TypeScript. È **JavaScript CommonJS su Node** (`src/index.js`, moduli `.js`, `require('discord.js')` in 152 file). L'unico pezzo TypeScript è `packages/commander/` (breaker.ts, guard.ts, guardian.ts, index.ts, types.ts) — Commander/Guardian vivono lì, il resto è JS.

Struttura verificata:
- `src/modules/` — 21 moduli: agents, ai, autoresponder, autorole, commander, customCommands, economy, fun, levels, moderation, music, pluginLoader, reactionRoles, registry, starboard, system, tempvoice, tickets, utility, youtube (+ defineModule).
- `src/commands/` — ai, economy, fun, levels, moderation, music, tickets, utility.
- `src/dashboard/` — Express (api.js, auth.js, guilds.js, audit, presence, discordRest) + frontend statico in `public/` (index/app/login/agents.html).
- `src/mcp/` — server MCP del bot (auth, protocol, server, tools, client) + `mcp/` con catalogo.
- `src/database/` — ~38 file: store con backend JSON (default) o SQLite via `node:sqlite` (Node 24, niente better-sqlite3), schema Postgres presente.
- `plugins/` — sistema plugin JS (esempio-saluto, pack-toys).
- Deploy già multipli: Dockerfile, docker-compose, fly.toml, railway.toml, render.yaml, ecosystem.config.js (PM2), zealbot.service (systemd).
- Tooling: pnpm workspace + turbo, vitest (test/unit), changeset, husky, eslint.
- **11 PR Dependabot aperte**, tutte chore(deps): express 4→5 (#4), dotenv 16→18 (#16), i18next 25→26 (#14), node 24→26-slim (#11), dev-deps group (#17) e Actions varie (#6–#10). Nessuna PR di feature.

Conseguenza: la trasformazione non è "riscrivere TS in tre linguaggi" ma **sostituire un monolite JS+discord.js** tenendo vivi Commander/Guardian come concetto (sono già isolati in un package: è il confine naturale da cui partire).

## 2. Ruoli dei tre linguaggi (confermati, con una correzione)

- **Rust — gateway + Commander + Guardian.** Connessione Discord, dispatch eventi/comandi, health-scoring, circuit breaker. Libreria: **twilight** (crates separati gateway/http/model, l'app possiede l'event loop — si sposa col Commander che media) oppure **serenity+poise** (batteries-included, più veloce da partire, ma il framework possiede il loop e la 0.12 è l'ultima pianificata prima di una major "next": rischio migrazione a breve). Raccomandazione: twilight per il controllo, serenity solo se si vuole partire in fretta accettando la major futura. Da decidere (vedi §7).
- **Go — servizi e moduli pesanti + MCP server.** Ticket, economia, livelli, moderazione, AI/agents, jobs; server MCP del bot (coerente con termux-mcp, già Go). Go NON deve aprire una seconda connessione gateway: riceve eventi da Rust e agisce via REST Discord o chiedendo a Rust. discordgo/arikawa servono solo se Go dovesse parlare col gateway — nel disegno proposto non serve: basta REST HTTP diretto, niente dipendenza da librerie gateway Go (discordgo è low-level e dichiara API instabile; arikawa è tipizzata ma più piccola).
- **Bun — dashboard e API web.** Sostituisce Express+Node: stesso frontend statico all'inizio, API riscritte in Bun (Hono o Bun.serve nativo). discord.js su Bun funziona (compatibilità dichiarata da Bun da v0.6.7) ma nel nuovo disegno Bun non tiene il gateway: parla solo con Go. Voice/musica: `@discordjs/voice` richiede Node 24+ ufficialmente; su Bun è usato in pratica ma non garantito — altro motivo per non mettere la voce in Bun.

**Correzione sul modulo musica/voce:** è il modulo più rischioso da migrare (voice gateway, Opus, DAVE/E2EE). In Rust esiste songbird (ecosistema serenity); con twilight la voce è più fai-da-te. Piano: la musica resta per ultima, eventualmente come servizio separato (Lavalink è un'opzione reale: nodo audio esterno, il bot gli passa solo voice state update). Decisione a Zema.

## 3. Confini e interfacce

Regola unica: **solo Rust parla col gateway Discord. Solo Go scrive sul database. Bun parla solo con Go.**

```
Discord ⇄ Rust (gateway, Commander, Guardian)
             │  eventi normalizzati / comandi
             ▼
           Go (moduli, MCP, DB, REST Discord in uscita)
             ▲
             │  HTTP/JSON (API dashboard)
           Bun (dashboard + API web) ⇄ browser
```

- **Rust → Go:** eventi e interazioni normalizzati in JSON su HTTP interno (o NATS/Redis solo se serve davvero: partire HTTP, ponytail). Ogni evento porta guild_id, user_id, tipo, payload minimo. Go risponde con azioni (reply, embed, ruoli) che Rust esegue, oppure Go chiama REST Discord direttamente per azioni non legate a un'interazione (messaggi programmati, ticket). Le risposte a interazioni (3 secondi di deadline Discord) restano responsabilità di Rust: ack immediato, poi Go completa.
- **Contratti:** schema JSON versionato in repo (`contracts/`), con esempi e test di conformità da entrambi i lati. Niente tipi condivisi generati all'inizio: JSON + test valgono più di protobuf per un solo sviluppatore; protobuf/gRPC solo se l'HTTP interno diventa collo di bottiglia misurato.
- **Guardian in Rust** osserva salute per guild/feature (come oggi `guardian.ts`: stati per `guild:feature`) e può disattivare un modulo Go senza fermare il gateway: è il valore vero dell'architettura, va preservato.
- **Auth interna:** token condiviso via env tra i tre processi, fail-closed; mai esporre le porte interne. Dashboard: OAuth Discord come oggi, sessione gestita da Bun, autorizzazione per guild verificata da Go.
- **Database:** Go proprietario unico. Migrazione dai JSON attuali a SQLite (già supportato dallo store attuale) o Postgres (schema già presente) — decisione a Zema; SQLite per partire gratis, Postgres se hosting lo offre.

## 4. Migrazione a moduli, bot attuale vivo

Principio: il bot JS attuale resta in produzione finché il nuovo non regge un server di prova vero. Niente big-bang, niente branch lungo.

Ordine proposto (dal meno rischioso al più rischioso):
1. **Scheletro + utility/system** — Rust gateway che risponde a /ping, Go che riceve l'evento, Bun che mostra stato. Prova i tre confini.
2. **Livelli + economia** — stato semplice, tanti eventi messaggio: prova il carico e il DB.
3. **Ticket** — flussi con pulsanti/modali, transcript: prova le interazioni complesse.
4. **Moderazione + autorole + reactionRoles + starboard + tempvoice** — azioni REST e voice state.
5. **AI/agents + MCP server** — Go, riuso concetti termux-mcp/omni-mcp.
6. **Dashboard completa** — Bun sostituisce Express pagina per pagina.
7. **Musica/voce per ultima** — songbird/Lavalink/altro, decisione separata.
8. **Plugin**: il sistema plugin JS attuale non sopravvive alla trasformazione; sostituirlo con moduli Go registrati o plugin via MCP. Da decidere con Zema, dichiararlo subito agli eventuali utenti.

Server di prova: un server Discord dedicato (o Zema community in una categoria di test) con bot secondario/token di test. Criteri di passaggio per modulo: comportamento uguale su casi elencati, Guardian che lo disattiva senza crash, log e metriche visibili in dashboard, rollback = riaccendere il modulo JS (flag per guild).

## 5. Rischi reali

- **Tre build, tre deploy.** Mitigazione: un solo repo, un solo docker-compose, CI con tre job; immagini piccole (Rust/Go statici, Bun single binary). Su hosting gratuito (plugged.host/Falix) tre processi in un container con supervisore, non tre servizi separati.
- **Librerie Discord Rust:** serenity 0.12.5 mantenuta ma major "next" in arrivo; twilight 0.17 modulare e stabile ma più lavoro manuale (cache, rate limit gestiti in parte). Entrambe reali e mantenute; la scelta è controllo vs velocità.
- **Voce/DAVE:** il protocollo voice Discord cambia (E2EE DAVE): è il punto dove le librerie piccole restano indietro. Musica per ultima, con piano B Lavalink.
- **Go senza gateway:** se un modulo Go ha bisogno di cache membri/canali, deve chiederla a Rust o via REST: progettare le query interne da subito, o Go finirà per volere il suo gateway (due connessioni = doppi eventi, rate limit divisi).
- **Dati:** i JSON attuali per guild vanno migrati con script idempotente e verifica conteggi; economia/livelli sono dati a cui gli utenti tengono.
- **PR Dependabot:** 11 aperte sul vecchio stack; con la trasformazione in vista, chiuderle/ignorarle in blocco è razionale (express 5 e node 26 non servono se Express e Node escono). Decisione a Zema, nessuna azione automatica.
- **Tempo:** è una riscrittura di 21 moduli; a moduli, ogni fase deve lasciare qualcosa di usabile, o il progetto muore a metà come tanti rewrite.

## 6. Fasi con criteri verificabili

- **Fase 0 — Decisioni e scheletro (prima fase, piccola):** repo resta questo; cartelle `rust/`, `go/`, `bun/`, `contracts/`; Rust si connette al gateway con token di test e risponde /ping; Go riceve l'evento via HTTP e logga; Bun serve una pagina di stato. Completata quando: /ping risponde nel server di prova passando per Rust→Go, e i tre processi partono con un comando.
- **Fase 1 — Commander/Guardian in Rust:** porting concettuale di breaker/guard/guardian da `packages/commander`, test unitari equivalenti. Completata quando Guardian disattiva una feature di prova senza riavvio.
- **Fase 2 — Livelli+economia in Go + migrazione dati di prova.** Completata quando XP/valuta coincidono col bot JS sullo stesso server di prova per una settimana.
- **Fase 3 — Ticket + moderazione.** Completata quando un ticket completo (apertura→claim→chiusura→transcript) gira sul nuovo stack.
- **Fase 4 — Dashboard Bun** che sostituisce Express sulle pagine esistenti, OAuth incluso.
- **Fase 5 — AI/MCP in Go**, moduli restanti, plugin sostituiti o dichiarati morti.
- **Fase 6 — Musica/voce** con la scelta dedicata; spegnimento del bot JS solo dopo un periodo di doppia corsa senza regressioni.

## 7. Decisioni che restano a Zema

1. Libreria Rust: twilight (controllo) o serenity+poise (velocità, major in arrivo)?
2. Database: SQLite (gratis, semplice) o Postgres (schema già presente)?
3. Musica: songbird, Lavalink, o modulo rimandato/tagliato?
4. Plugin JS: sostituiti da moduli Go/MCP o sistema nuovo?
5. Le 11 PR Dependabot: chiuse in blocco o tenute finché il JS è vivo?
6. Dove gira il nuovo stack in prova: plugged.host, Falix, o locale finché non è pronto?
7. Stesso repo con cartelle nuove o repo nuovo `zealbot` pulito?
