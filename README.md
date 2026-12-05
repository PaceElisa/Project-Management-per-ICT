# Progetti Project Management per l'ICT 

Progetti di gruppo sviluppato per il corso di **Project Management per l'ICT** (A.A. 2023/2024) presso l'**Università Politecnica delle Marche (UNIVPM)**.

## 📝Progetto 1: Proposta di Progetto - PlantBuddy🐞

### Panoramica del Progetto
**PlantBuddy** è una proposta progettuale simulata commissionata dall'azienda agricola biologica *PAOLFRUTTA SRL*. L'obiettivo è diversificare il business aziendale e abbattere l'uso di pesticidi chimici attraverso la costruzione di un **laboratorio di 400 mq** (affiancato da serre dedicate) per l'allevamento controllato di insetti entomofagi (*Cryptolaemus montrouzieri*, *Diglyphus isaea*, *Encarsia formosa*), destinati sia alla protezione delle colture interne sia alla vendita B2B/B2C tramite piattaforma e-commerce.

### Struttura del Documento
Il deliverable segue rigorosamente gli standard **PMI (Project Management Institute)** e le linee guida del **PMBOK®**, articolandosi lungo l'intero ciclo di vita del progetto:
1. **Avvio e Analisi Finanziaria:** Business Case, Cash Flow in esercizio, Project Charter e Registro degli Stakeholder (con matrice Potere/Interesse/Impatto e strategie di engagement).
2. **Pianificazione dell'Ambito e Requisiti:** Documento dei requisiti, Matrice di tracciabilità, Descrizione dell'ambito, WBS (articolata in 9 obiettivi/Work Package principali) e Dizionario della WBS.
3. **Pianificazione Tempi, Risorse e Costi:** Reticolo di progetto (metodo CPM), Baseline dei tempi e Diagramma di Gantt, OBS, Matrice RACI, Baseline dei costi e Curva ad S.
4. **Piani Ausiliari e Controllo:** Piano di gestione della qualità (metriche AQ/CQ), Piano dei rischi (analisi qualitativa, EMV e matrici probabilità-impatto), Piano delle comunicazioni e Piano degli approvvigionamenti (analisi Make-or-Buy).

### Strumenti Utilizzati
* **Microsoft Project:** Schedulazione delle attività, calcolo del cammino critico (CPM), allocazione delle risorse e generazione dei diagrammi di Gantt.
* **Microsoft Excel:** Analisi economico-finanziaria (NPV, IRR, Cash Flow), calcolo dell'EMV dei rischi, baseline dei costi e generazione della Curva ad S.
* **Microsoft Word:** Redazione e impaginazione strutturata dell'intera documentazione progettuale secondo i template aziendali simulati.

# 📊Progetto 2: Analisi Statistica e Business Intelligence — Salari Data Science & Costo della Vita

Progetto focalizzato sull'esplorazione statistica e sulla visualizzazione interattiva dei dati mediante piattaforme di Business Intelligence.

### Obiettivo e Dataset
L'analisi mette in relazione le retribuzioni e le offerte lavorative nel settore **Data Science** (periodo 2020–2023) con il contesto macroeconomico, il potere d'acquisto e il costo della vita a livello internazionale. Sono stati integrati due dataset principali:
* **`jobs_in_data.csv`:** 12 attributi relativi a ruoli, macro-categorie professionali, livelli di seniority, tipologie contrattuali, modalità di lavoro (remoto, ibrido, in presenza), dimensione aziendale e retribuzioni convertite in USD.
* **`world-data-2023.csv`:** 35 indicatori socio-economici, demografici e sanitari per singolo paese (PIL pro capite, Indice dei Prezzi al Consumo - CPI, carico fiscale, salario minimo orario, tasso di istruzione terziaria, aspettativa di vita).

### Pipeline di Preprocessing (ETL)
* **Standardizzazione e Data Cleaning:** Riconciliazione delle discrepanze geografiche tra i due dataset (es. standardizzazione di *Republic of Ireland*, accorpamento di territori come *Puerto Rico*, *Gibraltar*, *Hong Kong* agli stati di riferimento), rimozione dei caratteri non numerici (`$`, `%`) e conversione dei formati in virgola mobile.
* **Data Enrichment e Aggregazione:** Generazione di tabelle aggregate per paese, livello di esperienza e tipologia contrattuale (calcolo di media, mediana, minimo, massimo e moda) e isolamento del sottoinsieme `jobs_2023.csv` per garantire la coerenza temporale nelle join con gli indicatori globali del 2023.

### Analisi Svolte per Piattaforma BI

1. **Qlik Sense (Associative Analytics):**
   * *Mercato e Seniority:* Analisi del salto retributivo tra profili Mid-level e Senior (+44.840 $ medi) e confronto tra domanda e compenso per ruolo (*Machine Learning & AI*; *Data Science & Research* leader per volumi).
   * *Geografia e Fiscalità:* Calcolo delle correlazioni tra stipendi e indicatori macroeconomici.
   * *Lavoro da Remoto:* Confronto tra modalità lavorative e polarizzazione geografica del remote working.

2. **Tableau Desktop (Visual Discovery & Analisi Temporali):**
   * *Distribuzione Salariale e Box Plot:* Analisi dei percentili retributivi per seniority e drill-down sui segmenti *Entry-level* ed *Executive* (evidenziando l'elevata competitività dei ruoli ML/AI già a livello junior).
   * *Matrice Ricchezza, Costo della Vita e Benessere:* Scatter plot a quattro quadranti tra PIL pro capite e CPI medio, integrato con aspettativa di vita, medici per 1.000 abitanti e salario minimo orario.
   * *Trend Temporali (2020–2023):* Evoluzione storica che mostra il sorpasso retributivo del lavoro *Remote* sull'*In-person* nel 2023 e l'espansione della varietà dei job title trainata dalle fasce Entry e Mid-level.

3. **Microsoft Power BI (Data Modeling & DAX):**
   * *Analisi Dimensione Aziendale:* Sviluppo di misure DAX per quantificare il gap retributivo (tra grandi e piccole imprese e nel segmento AI/ML) e identificare nelle medie imprese (M) il principale motore occupazionale (contratti full-time).
   * *Indicatori di Competitività dei Paesi:* Creazione di KPI compositi (`Salary_vs_GDPpc`, `Salary_vs_MinWage`, `Salary_vs_EduEnroll`, `Salary_vs_CPI`, `DistinctTitles Share`) per distinguere mercati maturi (es. Australia), mercati elitari importatori di talenti (es. Qatar), ecosistemi ad alta diversificazione (USA con 86 ruoli distinti) e anomalie statistiche dovute a bassa numerosità campionaria.

### Strumenti Utilizzati
* **Qlik Sense** (Data Manager, Associative Engine)
* **Tableau Desktop** (Data Blending/Join, Box Plot, Mappe Coropletiche, Trend Analysis)
* **Microsoft Power BI** (Power Query Editor, Modellazione Relazionale 1:N, Misure Calcolate DAX)



## Autori
* **Simone Giano**
* **Marco Incipini**
* **Elisa Pace**
* **Federico Paolucci**
