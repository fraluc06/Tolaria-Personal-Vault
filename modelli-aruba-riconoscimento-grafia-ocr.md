---
type: Note
status: Active
url: https://www.aruba.ai/ai-models/#models
---

# Modelli Aruba AI per grafia e OCR

Confronto aggiornato al **31 dicembre 2026** tra i modelli vision elencati da Aruba AI, disponibili e indicati come “presto disponibili”. Criterio principale: riconoscimento della **grafia reale**. Criterio secondario: OCR di testo stampato e documenti.

## Conclusione rapida

- **Prima fascia per grafia: Gemma-4-31B-IT-NVFP4 e Qwen3.5-122B-A10B-FP8**. Gemma ha la migliore evidenza su appunti moderni reali tra i modelli provati in quel test; Qwen3.5-122B è risultato molto migliore di Gemma su documenti storici manoscritti.
- **Migliore per OCR documentale/stampato: Qwen3.5-122B-A10B-FP8**.
- **Migliore alternativa futura da provare: DeepSeek-V4.1-Flash-1214**, molto forte sullo stampato e buona sulla grafia, ma dietro Gemma nel test su appunti moderni e dietro Qwen3.5-122B in quello storico.
- **LightOnOCR-3-0.8B** è interessante per stampato, layout, tabelle e moduli, ma non come unico lettore per corsivo reale.

Per ordini scritti a mano con codici colore/profilo e matching fuzzy sul database, la configurazione consigliata è:

1. **Gemma-4-31B e Qwen3.5-122B** da confrontare sulle foto reali degli ordini; finché non c’è quel test, Gemma è il candidato principale per grafia moderna e Qwen la seconda lettura forte.
2. Trascrizione letterale, campi estratti, alternative per cifre ambigue e indicazione di incertezza.
3. Matching sul database per scegliere codice colore/profilo.
4. Seconda lettura con l’altro modello quando il primo è incerto, i candidati del database sono vicini o le cifre sono molto piccole.
5. Conferma umana con ritaglio della riga se anche la seconda lettura non risolve l’ambiguità.

Il modello non dovrebbe “indovinare” da solo il codice corretto: deve leggere e segnalare alternative; la scelta finale spetta al matching sul database.

## Classifica pratica

| Posizione | Modello | Stato su Aruba al 31/12/2026 | Valutazione |
|---:|---|---|---|
| 1 | **Gemma-4-31B-IT-NVFP4** | Disponibile | Migliore evidenza su appunti moderni reali tra i modelli provati; ottimo anche sullo stampato. Attenzione alle cifre molto piccole. |
| 1 | **Qwen3.5-122B-A10B-FP8** | Disponibile | Migliore su documenti storici manoscritti nel confronto Genea e probabilmente migliore per OCR documentale/stampato; non era presente nel test Tagged Sync su appunti moderni. |
| 3 | **DeepSeek-V4.1-Flash-1214** | Presto disponibile | Stampato eccellente, grafia buona ma dietro Gemma nel test reale; possibile ricostruzione/invenzione su numeri piccoli. |
| 4 | **Qwen3.8-27B** | Presto disponibile | Buona grafia e ottimo stampato, ma risultati reali inferiori a Gemma. |
| 5 | **GLM-5.3-Flash** | Presto disponibile | Interessante per moduli/campi, evidenze sulla calligrafia libera meno comparabili. |
| 5 | **Nemotron-3.5-Super-VL** | Presto disponibile | Interessante per documenti e campi strutturati, evidenze sulla calligrafia libera meno comparabili. |
| 7 | **Qwen3.5-9B** | Presto disponibile | Alternativa leggera/economica, non prima scelta per accuratezza. |
| 8 | **Mistral-Small-3.2-24B-Instruct-2506** | Disponibile | Valido ed economico, ma più vecchio e meno convincente sulla grafia. |
| 9 | **LightOnOCR-3-0.8B** | Presto disponibile | Eccellente per stampato/layout/moduli; debole rispetto ai grandi modelli vision sul corsivo reale. Da usare al massimo come controllo incrociato. |

GLM-5.3-Flash e Nemotron-3.5-Super-VL sono “wildcard”: potrebbero fare bene su moduli e campi, ma i dati disponibili non permettono una classifica precisa sulla calligrafia libera.

## Evidenze principali

### Grafia reale

Test indipendente Tagged Sync su **264 pagine manoscritte reali**:

- 172 foto di appunti inglesi di oltre cento autori;
- 77 scansioni di testi tedeschi scritti a mano da autori diversi;
- 15 pagine scritte su tablet da un solo autore.

Risultati rilevanti:

| Modello | CER scansioni tedesche | Parole recuperate nelle foto inglesi |
|---|---:|---:|
| **Gemma 4 31B** | **0,82%** | **94,1%** |
| Qwen3.8-27B | 1,54% | 92,7% |
| Qwen3.5-9B | 1,63% | 92,9% |
| DeepSeek V4.1 Flash | 1,69% | 93,8% |

CER significa *character error rate*: più basso è, meglio è. Un CER dello 0,82% corrisponde circa a 8 caratteri da correggere ogni 1.000.

Limiti del test:

- Gemma, Qwen3.8 e Qwen3.5-9B sono stati provati localmente in formato 4-bit e con thinking disattivato; non è esattamente la configurazione dell’endpoint Aruba.
- DeepSeek è stato provato tramite DeepInfra a precisione ridotta.
- Le pagine sono in inglese/tedesco, non ordini italiani con codici e abbreviazioni.
- **Qwen3.5-122B non era tra i modelli provati**, quindi questo test non dimostra che Gemma sia migliore di Qwen3.5-122B.

#### Documenti storici manoscritti: Qwen davanti a Gemma

La classifica Genea/OpenTranscribe usa decine di documenti storici reali in inglese e tedesco Kurrent, dal XVII al XIX secolo, trascritti più volte e valutati sul risultato mediano.

| Modello | Parole corrette | CER |
|---|---:|---:|
| **Qwen3.5-122B-A10B** | **95,06%** | **0,98%** |
| GLM-5.3-Flash | 93,96% | 1,52% |
| Qwen3.8-27B | 93,96% | 1,69% |
| DeepSeek-V4.1-Flash | 94,75% | 1,84% |
| Gemma-4-31B-IT | 92,55% | 3,81% |
| Nemotron-3.5-Super-VL | 90,98% | 4,52% |

Quindi sì: **in questo studio Qwen è nettamente meglio di Gemma per la grafia**. La differenza rispetto a Tagged Sync è il tipo di materiale: documenti storici/Kurrent contro appunti moderni. Per ordini contemporanei nessuno dei due test è decisivo da solo, soprattutto perché Qwen3.5-122B manca dal test moderno.

### OCR stampato/documentale

Punteggi OCRBench pubblicati dai produttori e raccolti da Sugra:

- **Qwen3.5-122B-A10B: 92,1**
- **Gemma 4 31B: 86,1**

OCRBench non è un test puro di calligrafia: mescola documenti, scene text, estrazione di informazioni e formule manoscritte. È però un buon segnale per OCR documentale e stampato.

In un confronto su pagine stampate sintetiche, DeepSeek-V4.1-Flash ha ottenuto CER molto bassi, circa **0,10–0,38%** a seconda della degradazione; Qwen3.8-27B circa **0,20–0,36%**; Gemma 4 31B circa **0,48–1,12%**. Le immagini manoscritte di quel confronto erano sintetiche, quindi il risultato va usato solo come supporto.

### LightOnOCR-3-0.8B

Aruba elenca la versione **0.8B**, non la 4B usata in molti benchmark più favorevoli.

Nel benchmark francese fr-bench-pdf2md pubblicato da LightOn:

| Modello | Stampato baseline | Pagine manoscritte |
|---|---:|---:|
| LightOnOCR-3-0.8B | 98,4 | 33,3 |
| LightOnOCR-3-4B | 98,3 | 46,1 |

Quindi LightOn è molto forte su stampato e layout, ma cala molto sulle pagine manoscritte. Inoltre accetta essenzialmente prompt vuoto per trascrizione Markdown oppure `grounding` per blocchi/coordinate: non è adatto a chiedere alternative ragionate per cifre ambigue come un modello vision generale.

Il recupero del 94% dei valori manoscritti citato in alcuni confronti riguardava moduli sintetici e la versione 4B; non va interpretato come accuratezza attesa su ordini reali in corsivo.

## Prezzi Aruba noti al 31/12/2026

Prezzi IVA esclusa indicati nel catalogo Aruba per i modelli già disponibili:

| Modello | Input €/Mtoken | Output €/Mtoken |
|---|---:|---:|
| Mistral-Small-3.2-24B-Instruct-2506 | 0,0614 | 0,1637 |
| Gemma-4-31B-IT-NVFP4 | 0,0982 | 0,2948 |
| Qwen3.5-122B-A10B-FP8 | 0,2128 | 1,7027 |

Stima puramente indicativa con 3.000 token input e 500 token output per ordine:

- Gemma: circa **0,00044 €/ordine**;
- Qwen3.5-122B: circa **0,0015 €/ordine**;
- Mistral: circa **0,00027 €/ordine**.

Il numero reale di token immagine dipende dall’endpoint Aruba e dalla risoluzione/elaborazione dell’immagine.

## Prova decisiva da fare

Prima di scegliere definitivamente, provare **30–50 foto reali di ordini** con Gemma-4-31B e Qwen3.5-122B, aggiungendo DeepSeek-V4.1-Flash quando Aruba lo renderà disponibile.

Metrica principale:

- codice colore corretto dopo matching sul database;
- profilo corretto dopo matching sul database;
- percentuale di ordini che richiedono conferma umana;
- errori su cifre piccole, abbreviazioni, cancellature e parole attaccate.

Non basta misurare l’OCR generico: conta il risultato finale dopo il matching fuzzy.

## Fonti

1. [Catalogo modelli Aruba AI](https://www.aruba.ai/ai-models/#models) — fonte ufficiale per modelli, disponibilità e prezzi.
2. [Tagged Sync — Best local handwriting OCR](https://taggedsync.com/blog/best-local-model-for-handwriting) — fonte principale per Gemma-4-31B, Qwen3.8-27B e Qwen3.5-9B su 264 pagine manoscritte reali.
3. [Tagged Sync — Best LLM for handwriting OCR](https://taggedsync.com/blog/best-cloud-model-for-handwriting) — stesse pagine, usata soprattutto per DeepSeek-V4.1-Flash.
4. [Benchmarks.site — OCR: handwritten notes, boards and textbook pages](https://benchmarks.site/ocr-handwriting-boards-textbooks/) — confronto su grafia sintetica, numeri piccoli e stampato; usato solo come supporto.
5. [Sugra — OCRBench results by model](https://sugra.systems/blog/llm-bench/tests/ocrbench) — punteggi OCRBench pubblicati dai produttori, inclusi Qwen3.5-122B 92,1 e Gemma-4-31B 86,1.
6. [LightOn — LightOnOCR-3](https://huggingface.co/blog/lightonai/lightonocr-3) — fonte ufficiale LightOn per benchmark, prompt e caratteristiche.
7. [AI Multiple — TableBench Handwritten](https://aimultiple.com/handwriting-recognition) — test su 50 tabelle copiate a mano; metrica exact-match molto severa.
8. [17th Street Labs — OCR, Translation & Security Evals](https://17thstreetlabs.com/blog/holy-model-release-week/) — fonte secondaria per GLM-5.3-Flash su campi manoscritti.
9. [BioRaptor — Nemotron 3.5 Super VL on Batch Records](https://www.bioraptor.ai/news-insights/early-access-nvidia-nemotron-3-5-super-vl) — fonte secondaria per Nemotron-3.5-Super-VL su documenti con valori manoscritti e campi strutturati.
10. [Genea — AI Handwriting Transcription Rankings](https://www.genea.ca/rankings/) — confronto su documenti storici manoscritti inglesi e tedeschi Kurrent; Qwen3.5-122B 0,98% CER contro Gemma-4-31B 3,81%.
