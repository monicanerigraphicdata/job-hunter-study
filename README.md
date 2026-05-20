# 🎯 Job Hunter Agent - Monica Neri

> **Agente automatizzato di job hunting che scrapes 8+ siti di lavoro, filtra intelligentemente e genera report HTML.**  
> **Portfolio Project** - Dimostra competenze in web scraping, automazione e data processing

[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Production-brightgreen.svg)]()

---

## 📸 Demo

```
🚀 MONICA'S JOB HUNTER - 20/05/2026 10:30:45
======================================================================
🔍 Scraping Infojobs...
  ✓ Trovati 8 annunci su Infojobs

🔍 Scraping Subito.it...
  ✓ Trovati 3 annunci su Subito.it

... [più siti] ...

✨ TOTALE ANNUNCI TROVATI: 42
✓ CSV salvato: job_results/job_results_20250520_103045.csv
✓ HTML Report salvato: job_results/job_report_20250520_103045.html

✅ Ricerca completata con successo!
```

**Report HTML generato:** Bellissimo, responsive, mobile-friendly 📱

---

## 🎯 Obiettivo

Questo progetto nasce da un'esigenza pratica: automatizzare la ricerca di annunci lavorativi due volte a settimana senza dover setacciare manualmente 8+ siti diversi.

**Risultato:** Un agente intelligente che:
- ✅ Scrapes **8+ siti di lavoro** (Italia + Internazionali)
- ✅ Filtra con **keyword intelligenti** (matching rilevanza)
- ✅ Esclude automaticamente annunci non pertinenti
- ✅ Genera **report HTML + CSV**
- ✅ Gira **automaticamente** 2x a settimana
- ✅ **Zero costi** (completamente gratuito)
- ✅ **Zero dipendenze esterne** (niente API pagate)

---

## 🚀 Features

### Scraping Multi-Sito
- **Italia (prioritari):** Infojobs, Subito.it, Freelanceboard, LinkedIn, Indeed
- **Remoto + Startup:** Wellfound, Remote.it, We Work Remotely
- **Freelance Int.:** Upwork, PeoplePerHour
- **Grafica/Design:** Dribbble

### Filtri Intelligenti
```python
✓ Parole chiave prioritarie (front-end, React, grafica, junior, ecc.)
✓ Esclusioni automatiche (senior, 5+ anni, marketing, ecc.)
✓ Deduplicazione per URL
✓ Filtro ricency (ultimi 7 giorni)
✓ Ordinamento per priorità di fonte
```

### Output Professionali
- **CSV:** Tracking dei candidati, integrazione Excel/CRM
- **HTML Report:** Design responsive, statistiche, link diretti

### Automazione
- **Scheduler integrato:** Lunedì + Giovedì 09:00
- **Windows Task Scheduler:** Setup istruito
- **Cron (Mac/Linux):** Pronto all'uso

---

## 📋 Tech Stack

| Tecnologia | Uso |
|-----------|-----|
| **Python 3.8+** | Linguaggio principale |
| **Requests** | HTTP requests |
| **BeautifulSoup4** | Web scraping HTML parsing |
| **Schedule** | Automazione ricorrente |
| **Feedparser** | Parsing RSS feeds |
| **Lxml** | Parser XML/HTML veloce |

**Zero dipendenze database, cloud, API pagate.**

---

## ⚡ Quickstart

### 1. Installa dipendenze
```bash
pip install requests beautifulsoup4 schedule feedparser lxml
```

### 2. Esegui una ricerca
```bash
python job_hunter_monica.py --now
```

### 3. Vedi i risultati
```
Apri: job_results/job_report_*.html
```

### 4. Attiva scheduler (opzionale)
```bash
python job_hunter_monica.py --schedule
```

---

## 📖 Documentazione Completa

### Installazione Dettagliata
👉 **[SETUP_GUIDE_IT.md](SETUP_GUIDE_IT.md)** - Guida passo-passo completa

### Personalizzazione
Modifica `config.ini` per:
- Aggiungere keyword personalizzate
- Escludere siti che non ti interessano
- Preferenze geografiche
- Tipo di contratto

### File Principali
```
📁 job_hunter_monica/
├── job_hunter_monica.py        ← Script principale
├── config.ini                  ← Configurazione (edit qui!)
├── SETUP_GUIDE_IT.md           ← Guida completa
├── job_results/                ← Output automatico
│   ├── job_results_*.csv
│   └── job_report_*.html
└── README.md                   ← Questo file
```

---

## 🛠️ Uso

### Comando principale
```bash
python job_hunter_monica.py [OPZIONI]
```

### Opzioni
```
--now        Esegui ricerca subito (test immediato)
--schedule   Attiva scheduler (lun/gio 09:00)
--help       Mostra questo messaggio
```

### Esempi
```bash
# Test immediato
python job_hunter_monica.py --now

# Attiva scheduler (mantiene il terminale aperto)
python job_hunter_monica.py --schedule

# Oppure integra con Windows Task Scheduler (vedi guida)
```

---

## 📊 Output Spiegato

### CSV Format
```csv
Title,Company,Source,Location,Type,Description,URL,Date_Found,Relevance
"Front-end Junior React","TechCorp","Infojobs","Bologna","Dipendente","...",https://...,2025-05-20,⭐⭐⭐
"UI Designer Freelance","Studio X","Freelanceboard","Remote","Freelance","...",https://...,2025-05-20,⭐⭐
```

**Utile per:**
- Tracking candidati in Excel
- CRM integration
- Analisi trend

### HTML Report
- 📊 Statistiche (tot annunci, per fonte, tipi contratto)
- 🎨 Design moderno e responsive
- 🔗 Link diretti a ogni offerta
- 📱 Mobile-friendly

---

## ⚙️ Configurazione Avanzata

### Aggiungere Custom Keyword
Modifica `config.ini`:
```ini
[KEYWORDS]
CUSTOM_KEYWORDS = [
    "Python",
    "Data Science",
    "Machine Learning"
]
```

### Escludere Siti
```ini
[SITES]
UPWORK = False          # Non cercare su Upwork
LINKEDIN_ITALY = False  # Non cercare su LinkedIn
```

### Cambiare Giorno/Ora Scheduler
Nel codice (riga ~500):
```python
# Lunedì e mercoledì alle 14:00
schedule.every().monday.at("14:00").do(run_job_search)
schedule.every().wednesday.at("14:00").do(run_job_search)
```

---

## 🔄 Flusso di Esecuzione

```
┌─────────────────────────────────────┐
│   Esecuzione Job Hunter             │
└─────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────┐
│   1. Setup cartella output          │
└─────────────────────────────────────┘
                    ↓
        ┌─────────────────────┐
        │   Scraping Sites    │
        ├─────────────────────┤
        │ • Infojobs     → 8  │
        │ • Subito       → 3  │
        │ • Wellfound    → 5  │
        │ • ...          → ?  │
        └─────────────────────┘
                    ↓
┌─────────────────────────────────────┐
│   2. Filtra per keyword             │
│   3. Deduplica per URL              │
│   4. Ordina per priorità            │
└─────────────────────────────────────┘
                    ↓
        ┌─────────────────────┐
        │   Genera Output     │
        ├─────────────────────┤
        │ • CSV file          │
        │ • HTML Report       │
        └─────────────────────┘
                    ↓
┌─────────────────────────────────────┐
│   ✅ Ricerca completata            │
│   42 annunci trovati, 8 fonti       │
└─────────────────────────────────────┘
```

---

## 🧪 Testing

### Test veloce
```bash
python job_hunter_monica.py --now
```

### Verifica output
```bash
# Controlla CSV
cat job_results/job_results_*.csv | head

# Apri HTML report nel browser
open job_results/job_report_*.html  # Mac
start job_results/job_report_*.html # Windows
```

---

## ⚠️ Limitazioni & Prossimi Step

### Limitazioni attuali
- Alcuni siti cambiano HTML → scraper potrebbe fallare
- LinkedIn/Upwork hanno proteste anti-scraping (parsing limitato)
- No autenticazione (solo ricerca pubblica)

### Prossimi Step (Roadmap)
- [ ] Email notifications (inviare report a Gmail)
- [ ] Telegram integration (notifiche istantanee)
- [ ] Dashboard web (visualizzare trend con Plotly)
- [ ] Database persistente (tracciare candidati nel tempo)
- [ ] Cloud deployment (AWS Lambda, Heroku, Render)
- [ ] Config file dinamico (edit senza riavviare)
- [ ] Logging avanzato (debug e error tracking)

---

## 🐛 Troubleshooting

### Errore: "ModuleNotFoundError"
```bash
pip install --upgrade pip
pip install requests beautifulsoup4 schedule feedparser lxml
```

### Alcuni siti non trovano annunci
- Normale! HTML cambia frequentemente
- Disabilita il sito in `config.ini`
- Oppure contatta per aggiornamento scraper

### Task Scheduler non esegue (Windows)
1. Apri Visualizzatore eventi
2. Controlla log Task Scheduler
3. Verifica percorso Python e cartella

### Timeout errors
Aumenta in `config.ini`:
```ini
REQUEST_TIMEOUT = 15  # Da 10 a 15 secondi
```

---

## 🎓 Cosa Impari da Questo Progetto

✓ **Web Scraping** - BeautifulSoup, Requests, HTML parsing  
✓ **Automazione** - Schedule, Task Scheduler, Cron  
✓ **Data Processing** - Filtri, deduplicazione, sorting  
✓ **HTML/CSS** - Report design responsive  
✓ **Python Advanced** - OOP, Error handling, File I/O  
✓ **DevOps basics** - Scheduling, logging, automation  

---

## 📚 Risorse Utili

- [BeautifulSoup Docs](https://www.crummy.com/software/BeautifulSoup/)
- [Requests Docs](https://docs.python-requests.org/)
- [Schedule Docs](https://schedule.readthedocs.io/)
- [Python Official](https://www.python.org/docs/)

---

## 📄 License

MIT License - Libero di usare, modificare e distribuire.

---

## 👤 Autore

**Monica Neri** - Graphic Designer & Front-end Developer Junior

- 🔗 [LinkedIn](https://www.linkedin.com/in/monica-neri-graphic-data)
- 📧 nerimonica.grafica@gmail.com
- 🌐 linktr.ee/monica_neri_graphic_data
- 📍 Bologna, Italia

---

## 💬 Feedback & Contributions

Idee per migliorare? Apri una **Issue** o contattami!

```
🚀 Happy Job Hunting! 🚀
```

---

## 📈 Stats

- ⏱️ **Dev time:** 3 ore
- 🐍 **Lines of code:** ~800
- 📦 **Dependencies:** 6 (tutte leggere)
- 💰 **Cost:** $0
- 🎯 **Effectiveness:** Molto alta

---

## Ver. History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-05-20 | Initial release |
| - | - | - |

---

**Made with ❤️ for job hunting automation**
