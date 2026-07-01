# Skill globali e agent custom Claude Code

Questa pagina descrive ad alto livello l'**ecosistema di sub-agent** che lavora sul repo `sito-pc-genzano`, e la **politica di invocazione obbligata** delle skill globali Claude Code. Per i dettagli operativi vedi i file linkati nel repo.

## In breve

Quando lavori con **Claude Code** su questo repo hai a disposizione due famiglie di "aiutanti":

1. **16 agent custom `pc-*`** in `.claude/agents/` — profili professionali virtuali con competenza editoriale del sito istituzionale di Protezione Civile di Genzano.
2. **~100 skill globali** in `~/.claude/skills/` — pattern tecnici trasversali (accessibilità, SEO, audit del repo, ricerca, plan multi-step, sicurezza, ecc.) installate dopo il cleanup conservativo del 18 maggio 2026 (da 269 a 102).

**Sono complementari, non alternativi**: spesso vanno invocati in sequenza. Esempio per la revisione di un articolo:

1. `pc-article-reviewer` (custom, gate AGID + frontmatter)
2. `pc-photo-caption-verifier` (custom, se ci sono foto: Read multimodale)
3. skill `accessibility` (WCAG 2.2 AA cross-cutting)
4. skill `seo-audit` (SEO finale)

## Politica di invocazione skill — obbligata, non opzionale

Codificata dopo la richiesta utente del 18 maggio 2026: *"fai in modo che queste skills vengano da te automaticamente richiamate ok? non le lasciare nel dimenticatoio... usale quando servono!!"*

**Regola in 3 righe** (per Claude Code in qualunque sessione: CLI, mobile, cloud):

1. Quando il task ha **complessità ≥3 step o ≥3 tool call**, scansiona la lista skill PRIMA di scrivere codice.
2. Se una skill già fa quel lavoro → invocala col tool `Skill` (non con Read+Edit+Bash a mano).
3. Se nessun match → procedi coi tool atomici.

**Vietato dire** *"so che esiste la skill X ma intanto procedo a mano"*: è il motivo per cui sono installate.

## Documentazione completa

Tutto vive nel repo (il wiki rimanda, non duplica):

- **[CLAUDE.md § "Skill globali — invocazione obbligata"](https://github.com/SviluppoItaliaDigitale/sito-pc-genzano/blob/main/CLAUDE.md)** — politica + routing table delle skill primarie per i task frequenti del repo. Sempre in contesto a ogni sessione Claude Code.
- **[manuale/parte-19-agenti-specializzati.md](https://github.com/SviluppoItaliaDigitale/sito-pc-genzano/blob/main/manuale/parte-19-agenti-specializzati.md)** — i 16 agent custom `pc-*` (system prompt, trigger naturali italiani, workflow combinati).
- **[manuale/parte-31-skill-globali-invocazione.md](https://github.com/SviluppoItaliaDigitale/sito-pc-genzano/blob/main/manuale/parte-31-skill-globali-invocazione.md)** — politica skill globali in versione lunga: differenza agent vs skill, routing per ~25 task pattern del repo con esempi, divieti, eccezioni (registro non-AGID).
- **[AGENTS.md § 7.1](https://github.com/SviluppoItaliaDigitale/sito-pc-genzano/blob/main/AGENTS.md)** — versione "OpenAI-native": per ChatGPT/Codex il tool `Skill` non esiste, ma lo spirito vale (search-first, code-second).

## I 16 agent custom (lista rapida)

| Agent | Cosa fa (sintesi) |
|---|---|
| `pc-article-reviewer` | Gate AGID obbligato pre-commit per articoli `content/comunicazioni/` |
| `pc-photo-caption-verifier` | Gate visivo Read multimodale foto + web check entità |
| `pc-accessibility-auditor` | Audit WCAG 2.2 AA contenuti markdown (complementare a Lighthouse) |
| `pc-content-freshness` | Sweep articoli con `scadenza:` superata o > 18 mesi |
| `pc-italian-l2-writer` | Produce versione facile CEFR A2 di articoli |
| `pc-internal-linker` | Linkografia interna (glossario, kit, articoli correlati) |
| `pc-seo-checker` | SEO check meta, OG, JSON-LD, sitemap, RSS |
| `pc-normative-verifier` | Verifica vigenza norme italiane (Normattiva, BURL Lazio) |
| `pc-image-fixer` | Fascia blu istituzionale + download foto da Wikipedia/NASA/USGS/NOAA |
| `pc-issue-triage` | Triage issue GitHub (obsolete vs reali) |
| `pc-deploy-validator` | Pre-push gate 26 check (Hugo, YAML, frontmatter, sicurezza) |
| `pc-social-publisher` | Review bozze social ISO 22329 + CWA, valida immagini IG |
| `pc-print-card-qa` | QA schede stampabili A4 (puzzle giocabili, struttura) |
| `pc-site-auditor` | Audit whole-site read-only on-demand |
| `pc-notebooklm-publisher` | Pipeline pubblicazione materiali Google NotebookLM |
| `pc-correttore-bozze` | Caccia refusi/errori ortografici su articoli **e schede statiche HTML** (`static/formazione/`, `static/giochi/`) via `check-refusi.py` |

## Skill globali — routing rapido (top 20 per il repo)

Versione completa con esempi in `manuale/parte-31-skill-globali-invocazione.md`.

| Pattern del task | Skill da invocare |
|---|---|
| Accessibilità WCAG | `accessibility` |
| SEO tecnico | `seo` · `seo-audit` · `schema` · `ai-seo` |
| Script Python nuovi | `python-patterns` + `python-testing` |
| TDD e test | `tdd-workflow` · `verification-loop` · `eval-harness` |
| Decisioni ambigue | `council` |
| Output ad alto rischio | `santa-method` |
| Git non banale | `git-workflow` |
| Issue/PR GitHub | `github-ops` |
| Lookup API | `documentation-lookup` |
| Ricerca web | `search-first` · `deep-research` · `exa-search` |
| Pre-push validation | `production-audit` + agent `pc-deploy-validator` |
| Sicurezza | `security-scan` · `security-review` |
| Refactor cleanup | `simplify` |
| Audit repo | `repo-scan` · `production-audit` |
| Plan multi-step | `blueprint` · `plan-orchestrate` |
| Settings.json / hook | `update-config` · `hookify-rules` |
| Bug UI click-path | `click-path-audit` |
| Gestione errori | `error-handling` |
| Browser testing | `browser-qa` · `e2e-testing` |
| Learning extraction | `continuous-learning-v2` |

## Cosa NON fare

- ❌ Re-implementare a mano in Bash/Read/Edit ciò che una skill copre già.
- ❌ Menzionare la skill all'utente senza invocarla.
- ❌ Invocare skill marketing (cold-email, page-cro, churn-prevention, ecc.) sui contenuti AGID del sito.
- ❌ Forzare invocazione skill per task banali (1-2 tool call, fix mirato).

## Storia

- **18 maggio 2026** — cleanup conservativo skill: 269 → 102. EXCLUDE list (135 ECC) + KEEP list (6 MKT) nei sync script. Audit chirurgico dei 15 agent (3 fix applicati). Codifica della politica di invocazione in CLAUDE.md + Parte 31.

---

_Pagina mantenuta da Claude Code, aggiornata al 18 maggio 2026._
