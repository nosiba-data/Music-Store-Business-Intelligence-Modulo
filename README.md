# Music Store Business Intelligence – Chinook

Progetto finale del **Modulo 5 (dbt e Power BI)**: analisi delle vendite di un negozio di musica digitale a partire dal dataset **Chinook**, con una pipeline progettata in **dbt** e un report realizzato in **Power BI Desktop**, integrato con visualizzazioni **Python**.

---

## Obiettivo

Trasformare i dati grezzi del negozio (fatture, righe fattura, brani, album, artisti, generi, clienti) in un report interattivo che permetta di analizzare:

- le **vendite** complessive e il valore degli ordini;
- i **prodotti** (generi, artisti, brani) che generano più fatturato;
- i **clienti** e la loro distribuzione geografica;
- l'**andamento nel tempo** del fatturato, con confronto rispetto all'anno precedente.

---

## Strumenti utilizzati

| Strumento | Utilizzo |
|---|---|
| **dbt** (con DuckDB) | Progettazione teorica della pipeline: modelli di staging, materializzazioni, test di qualità dei dati |
| **Power BI Desktop** | Power Query (pulizia e trasformazione), modello dati a stella, misure DAX, report |
| **Python 3.13** (pandas, matplotlib) | Oggetti visivi Python all'interno del report |
| **Git / GitHub** | Versionamento e consegna del progetto |

---

## Struttura del repository

```
Chinook_BI/
├── README.md         ← questa pagina
├── Chinook_BI.pbix   ← report Power BI (modello, misure DAX, oggetti visivi Python)
└── Chinook_BI.pdf    ← esportazione PDF del report, con la documentazione completa
```

Il codice SQL dei modelli e dei test dbt e gli script Python sono riportati nelle pagine *Documentazione* del report; gli script Python sono inoltre visibili all'interno dei relativi oggetti visivi nel file .pbix.

---

## Come aprire il progetto

1. Aprire **Chinook_BI.pbix** con **Power BI Desktop** (versione gratuita).
2. Per visualizzare gli oggetti visivi Python è necessario avere Python installato con le librerie indicate sotto e configurarlo in **File → Opzioni e impostazioni → Opzioni → Scripting Python**.
3. In alternativa, il file **Chinook_BI.pdf** mostra tutte le pagine del report senza bisogno di installare nulla.

Versioni delle librerie Python utilizzate:

```
numpy==2.1.3
pandas==2.2.3
matplotlib==3.9.4
```

---

## Modello dati

Schema a stella con una tabella dei fatti e tre dimensioni (relazioni molti-a-uno, filtro a direzione singola):

| Tabella | Tipo | Contenuto | Righe |
|---|---|---|---|
| **FactSales** | Fatti | Righe di vendita: brano, prezzo unitario, quantità, data, cliente | 2.240 |
| **DimTrack** | Dimensione | Brano, album, artista, genere, durata, prezzo | 3.503 |
| **DimCustomer** | Dimensione | Cliente, città, paese, referente commerciale | 59 |
| **DimDate** | Dimensione | Calendario 2021–2025 (tabella calcolata DAX, contrassegnata come tabella data) | 1.826 |

Lo schema del modello e lo screenshot della configurazione di Python sono riportati nelle pagine *Documentazione* del report.

---

## Pagine del report

| Pagina | Contenuto |
|---|---|
| **Panoramica** | KPI principali (fatturato, ordini, brani venduti, valore medio ordine), andamento e filtro per anno |
| **Analisi vendite** | Fatturato per anno e per mese, confronto con l'anno precedente, crescita % |
| **Analisi Prodotti** | Fatturato per genere, top artisti, quota % di ogni genere |
| **Analisi Clienti** | Clienti attivi, fatturato per cliente, fatturato per paese e per referente commerciale |
| **Andamento temporale** | Fatturato YTD, confronto mensile con l'anno precedente |
| **Documentazione** | Risposte teoriche su dbt e Power BI Service, log delle trasformazioni, modello, misure DAX e Python |

---

## Misure DAX principali e risultati

| Misura | Valore complessivo |
|---|---|
| Fatturato Totale | 2.328,60 € |
| Brani Venduti | 2.240 |
| Numero Ordini | 412 |
| Valore Medio Ordine | 5,65 € |
| Clienti Attivi | 59 |
| Fatturato per Cliente | 39,47 € |
| Fatturato Rock | 826,65 € (35,50 % del totale) |

Sono state create anche misure di **Time Intelligence**: *Fatturato YTD*, *Fatturato Anno Precedente* e *Crescita %*.

---

## Principali osservazioni

- **Rock** è il genere che genera più fatturato (oltre un terzo del totale), seguito da Latin e Metal.
- Gli **USA** sono il primo mercato per numero di clienti e fatturato, seguiti dal **Canada**: il fatturato per paese cresce in modo quasi proporzionale al numero di clienti.
- Il fatturato annuo è **stabile** nel periodo 2021–2025, con variazioni contenute rispetto all'anno precedente.

---

## Documentazione completa

La documentazione dettagliata di tutte le fasi (dbt, Power Query, modello dati, misure DAX, Python e Power BI Service) si trova nelle pagine **Documentazione** del report, consultabili sia nel file **Chinook_BI.pbix** sia nel file **Chinook_BI.pdf**.

---

## Strumenti di supporto

È stato utilizzato un assistente AI come supporto per la revisione e la stesura della documentazione, e per la verifica del codice SQL, DAX e Python.
