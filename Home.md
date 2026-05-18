# Wiki del sito — Protezione Civile Genzano di Roma

Benvenuti nello spazio di lavoro collaborativo del **Gruppo Comunale Volontari di Protezione Civile di Genzano di Roma**. Qui trovate le informazioni di alto livello per orientarvi nel progetto del sito istituzionale. I manuali operativi tecnici vivono nel repository.

## Il sito

- **Produzione (Aruba):** https://www.protezionecivilegenzano.it/
- **Preview GitHub Pages:** https://sviluppoitaliadigitale.github.io/sito-pc-genzano/
- **Repository:** https://github.com/SviluppoItaliaDigitale/sito-pc-genzano

Ogni push sul branch `main` pubblica automaticamente su entrambi gli ambienti in 2–4 minuti.

## Manuali di riferimento (nel repo)

Questi documenti sono la fonte di verità. Il Wiki rimanda sempre a loro, non li duplica.

- **[CLAUDE.md](https://github.com/SviluppoItaliaDigitale/sito-pc-genzano/blob/main/CLAUDE.md)** — istruzioni complete per l'AI e chi lavora sul codice. Include la tabella dei **15 agent custom `pc-*`** e la politica di invocazione delle **~100 skill globali** col tool `Skill`.
- **[AGENTS.md](https://github.com/SviluppoItaliaDigitale/sito-pc-genzano/blob/main/AGENTS.md)** — versione "OpenAI-native" delle stesse regole: per ChatGPT/Codex/Custom GPT.
- **[MANUALE-SITO.md](https://github.com/SviluppoItaliaDigitale/sito-pc-genzano/blob/main/MANUALE-SITO.md)** — manuale operativo redattori: procedura articoli, regole AGID, specifiche immagini, checklist pre-pubblicazione, automazioni. Split per Parti in `manuale/parte-NN-*.md`.
- **[MANUALE-MOBILE.md](https://github.com/SviluppoItaliaDigitale/sito-pc-genzano/blob/main/MANUALE-MOBILE.md)** — workflow mobile-first: pubblicare articoli, attivare emergenza, gestire allerta, pubblicare sui social usando solo app Claude Android + GitHub web mobile. Niente PC.
- **[PIANO-EDITORIALE.md](https://github.com/SviluppoItaliaDigitale/sito-pc-genzano/blob/main/PIANO-EDITORIALE.md)** — fonti ufficiali da monitorare e calendario redazionale.

## Pagine di questo Wiki

- **[Skill globali e agent](Skill-globali-e-agent)** — l'ecosistema di sub-agent (15 `pc-*` custom + ~100 skill globali) e la politica obbligata di invocazione codificata il 18 maggio 2026.

## Regole permanenti chiave

Il progetto ha alcune regole non negoziabili che è bene avere a portata di vista:

- **Banner articoli** = sempre **cover tipografica con titolo grande** (gradiente blu + badge categoria + titolo articolo + fascia istituzionale). Generata da `scripts/auto-cover-mancanti.py`. Mai vuota in produzione, mai una foto utente.
- **Foto fornite dall'utente** = sempre nel **corpo dell'articolo** come `{{< foto >}}` (mai nel campo `image:` del frontmatter). ≥4 foto → galleria nel corpo. Sui social diventano automaticamente carosello Instagram.
- **Marker `# TODO-foto-*` BANDITO** (CLAUDE.md punto 9): per inserire foto da fonti ufficiali nel corpo articolo si usa l'agent `pc-image-fixer` (WebFetch + curl + applica-fascia + shortcode `{{< foto >}}`). Mai marker.
- **NUE 112** è l'unico numero di emergenza nel Lazio: 115/118/1515 non vanno mai citati come numeri da chiamare al cittadino.
- **14° C.O.I.** della Provincia di Roma (non 15°) è il riferimento del Gruppo.
- **Formato data nel frontmatter**: sempre `AAAA-MM-GG`. Mai con timezone.

Specifiche complete in [CLAUDE.md](https://github.com/SviluppoItaliaDigitale/sito-pc-genzano/blob/main/CLAUDE.md) e nelle 8 regole `.claude/rules/`.

## Kit Calamità per categorie vulnerabili (maggio 2026)

Iniziativa autonoma del Gruppo: **12 kit operativi A4 stampabili** per assistere persone particolarmente vulnerabili durante una calamità.

**Hub centrale**: https://www.protezionecivilegenzano.it/formazione/kit-calamita/

| Kit | Standard adottati |
|---|---|
| 👧 Bambini 3-14 anni | NCTSN PFA Children + IFRC + WHO/UNHCR + Sphere 2018 |
| 👶 Neonati 0-3 anni | IFE Core Group v3.0 + WHO Code latte materno |
| 👴 Anziani in casa | HelpAge International + WHO mhGAP + SIGG/AIP |
| 🤝 Caregiver familiari | L. 205/2017 + Carta Eurocarers 2014 + WHO Self-care 2022 |
| 🏥 Strutture sanitarie / RSA | Min. Salute + AGENAS + WHO Hospital Safety Index |
| ♿ Disabilità adulti | CRPD ONU art. 11 + L. 18/2009 + WHO Disability 2013 |
| 🩺 Terapie salvavita | WHO Health Cluster + Sphere § Essential health + ARERA 295/2018 |
| 🤰 Gravidanza e neomamme | MISP IAWG 2018 + WHO Pregnancy + UNFPA |
| 🏚️ Senza fissa dimora | FEANTSA ETHOS + FIO.PSD + Min. Lavoro 2015 + Housing First |
| 🌐 Italiano L2 / stranieri | UNHCR CwC 2020 + IOM CCCM + Sphere § Communication |
| 🐕 Animali domestici | D.Lgs. 1/2018 art. 12 + L. 281/1991 + WSAVA |
| 🟢 Volontari PC (auto-cura) | IFRC Caring 2015 + NCTSN STS + WHO mhGAP + ProQOL-5 |

Materiali **rilasciati gratuitamente**, liberi e riutilizzabili da altri Comuni/Gruppi PC. Citazione del Gruppo molto gradita ma non obbligatoria.

Specifiche complete: [`manuale/parte-20-kit-calamita-categorie-vulnerabili.md`](https://github.com/SviluppoItaliaDigitale/sito-pc-genzano/blob/main/manuale/parte-20-kit-calamita-categorie-vulnerabili.md).

## Automazioni attive

Tutti i workflow di manutenzione girano **ogni lunedì** (primo giorno della settimana), scaglionati per non caricare il runner. Più alcune giornaliere/orarie/post-deploy.

| Orario | Workflow | Scopo |
|---|---|---|
| Ogni push | `deploy.yml` | Build Hugo + deploy Aruba (FTP) + GitHub Pages |
| Orario (min 12) | `check-allerta.yml` | Aggiorna `data/allerta.json` da bollettino DPC |
| Giornaliero 06:00 UTC | `pubblica-programmata.yml` | Pubblica articoli con data futura |
| Post-deploy | `lighthouse-audit.yml` | Audit performance/accessibilità/SEO |
| Post-deploy | `smoke-test-post-deploy.yml` | Smoke test live: 200 OK, marker, header sicurezza |
| Lun 06:00 UTC | `aggiorna-manuale.yml` | Hash fonti AGID/Designers Italia → issue se cambiano |
| Lun 06:00 UTC | `update-bootstrap-italia.yml` | Aggiornamenti Bootstrap Italia |
| Lun 09:00 UTC | `audit-sito.yml` | **Audit completo (40 sezioni)**: contenuti, codice/template, governance, link normativi, **audit grammaticale italiano** (apostrofi finti, accenti mancanti, refusi). Storia merge: fonde `coerenza-docs.yml` + `check-normativa-links.yml` (26 apr 2026), sezione 40 grammaticale aggiunta (29 apr 2026). |
| Lun 10:00 UTC | `check-links-sito.yml` | Crawl completo via lychee: tutti i link interni+esterni |
| Push articolo (`paths: content/comunicazioni/**.md` + `.claude/rules/**.md`) | `genera-social-bozze.yml` | Genera bozze X/Facebook/Instagram/Telegram via Gemini API gratuita + immagini Instagram (post 1080×1080, carosello, story 1080×1920) in `social-bozze/<slug>/` + `static/images-social/`. |
| Push con `paths: content/comunicazioni/**` o script foto | `scarica-foto-automatica.yml` | Scarica foto da Wikipedia/NASA/USGS/NOAA per articoli con marker `# TODO-foto-*`, applica fascia blu istituzionale, popola `image:` + credit. Plus: cover tipografica auto per articoli con `image:""` via `auto-cover-mancanti.py`. |

Quando un workflow trova qualcosa, apre automaticamente una **Issue** etichettata: controllate la [lista Issue aperte](https://github.com/SviluppoItaliaDigitale/sito-pc-genzano/issues) e chiudetela citando il commit di fix.

## Comandi tascabili

### Foto utente

```bash
# Applica fascia blu istituzionale a una foto fornita (output WebP 1200px ≤200KB)
bash scripts/applica-fascia-foto.sh /path/foto.jpg nome-output
```

### Scaricare foto dalle 7 fonti supportate

| Fonte | API key | Adatto a |
|---|---|---|
| **Wikipedia** | no | Eventi storici, personaggi, organizzazioni |
| **NASA** | no | Fenomeni globali da satellite (uragani, eruzioni) |
| **USGS** | no | ShakeMap di terremoti specifici (eventid) |
| **NOAA** | no | Uragani, NHC tracks, foto storiche meteo |
| **Pexels** | sì (gratis) | Foto stock atmosfera, persone, attività |
| **Pixabay** | sì (gratis) | Foto alta qualità, illustrazioni, oggetti |
| **Unsplash** | sì (gratis) | Foto stock di alta qualità artistica |

```bash
bash scripts/foto-da-wikipedia.sh "Titolo Pagina"     slug-articolo
bash scripts/foto-da-nasa.sh      "search query"      slug-articolo
bash scripts/foto-da-usgs.sh      shakemap eventid    slug-articolo
bash scripts/foto-da-noaa.sh      "URL noaa.gov"      "Descrizione" slug
bash scripts/foto-da-pexels.sh    "search query"      slug-articolo
bash scripts/foto-da-pixabay.sh   "search query"      slug-articolo
bash scripts/foto-da-unsplash.sh  "search query"      slug-articolo
```

**API keys** (configurate in `~/.bashrc` localmente + GitHub Secrets per CI):
- `PEXELS_API_KEY` (https://www.pexels.com/api/)
- `PIXABAY_API_KEY` (https://pixabay.com/api/docs/)
- `UNSPLASH_ACCESS_KEY` (https://unsplash.com/developers)

### Cover col titolo (banner articolo)

```bash
# Genera cover tipografica per articoli con image:""
python3 scripts/auto-cover-mancanti.py
```

### Audit e fix grammaticale

```bash
# Cerca errori (apostrofi finti, accenti mancanti, refusi italiani)
python3 scripts/audit-grammatica-italiana.py

# Applica fix automatici sicuri
python3 scripts/fix-grammatica-italiana.py --apply
```

### Bozze social

```bash
# UN articolo
bash scripts/genera-social.sh content/comunicazioni/<file>.md

# TUTTI gli articoli pubblicati senza bozze
bash scripts/genera-social.sh --all
```

## Flussi operativi

### Pubblicare un articolo nuovo

1. Apri [MANUALE-SITO.md](https://github.com/SviluppoItaliaDigitale/sito-pc-genzano/blob/main/MANUALE-SITO.md) (procedura completa).
2. Slug: `AAAA-MM-GG-titolo-breve`. File: `content/comunicazioni/<slug>.md`.
3. Frontmatter: `image: ""` (la cover col titolo si genera dopo).
4. Foto utente nel corpo come `{{< foto >}}`, fascia blu via `scripts/applica-fascia-foto.sh`. Mai nel campo `image:`.
5. Lancia `python3 scripts/auto-cover-mancanti.py` per generare la cover tipografica col titolo grande e popolare automaticamente `image:`.
6. (Opzionale) audit grammaticale: `python3 scripts/audit-grammatica-italiana.py` → se findings, lancia `--apply`.
7. Push: deploy + bozze social automatiche entro 5–10 min.

### Pubblicare da mobile (senza PC)

Workflow completo in [MANUALE-MOBILE.md](https://github.com/SviluppoItaliaDigitale/sito-pc-genzano/blob/main/MANUALE-MOBILE.md): app Claude Android + GitHub web mobile. Marker `# TODO-foto-*` per scaricare foto durante CI quando la sandbox locale blocca i domini esterni.

### Attivare modalità emergenza

Modifica `data/emergenza.json` (`"attiva": true`) — la homepage cambia layout, il banner appare in cima a tutte le pagine. Disattiva (`false`) appena finita.

### Aggiornare allerta meteo

Modifica `data/allerta.json` (`livello: verde|giallo|arancione|rosso`). Il workflow orario `check-allerta.yml` aggiorna automaticamente quando il bollettino DPC cambia.

## A chi chiedere aiuto

- **Gruppo Comunale Volontari di Protezione Civile di Genzano di Roma**: [segreteria@protezionecivilegenzano.it](mailto:segreteria@protezionecivilegenzano.it).
- Per problemi tecnici o evolutive del sito: aprire una [Issue](https://github.com/SviluppoItaliaDigitale/sito-pc-genzano/issues).
