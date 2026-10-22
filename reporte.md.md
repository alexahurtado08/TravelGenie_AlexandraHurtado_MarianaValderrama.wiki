<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TravelGenie</h1>
<blockquote>
<p><strong>TravelGenie recommends where to travel in Colombia and which month works best, combining real climate data, flight prices, and tourist attractions — so anyone can plan a trip without having to research everything on their own.</strong></p>
</blockquote>
<p><em>team members</em>: Alexandra Hurtado, Mariana Valderrama</p>
<blockquote>
<p><strong>M3 (RAG + agente) en una frase:</strong> TravelGenie ayuda a quien planea un viaje por Colombia a saber a qué destino ir y en qué mes (clima, vuelos, hoteles, restaurantes y atractivos de 14 destinos); una buena respuesta usa solo los datos de esa base, trae el mes, el precio y el origen correctos, y cuando le preguntan por una ciudad que no tiene lo dice en lugar de inventar. Lo que sigue fallando es la redacción de su modelo pequeño, no la búsqueda de los datos. El informe completo de M3 está en <strong><a href="https://github.com/alexahurtado08/TravelGenie_AlexandraHurtado_MarianaValderrama/wiki/reporte.md"><code>reporteM3</code></a></strong>.</p>
</blockquote>
<hr>
<h2>1. Base model and chosen family</h2>
<p><strong>Model:</strong> flan-t5-small (encoder-decoder)</p>
<p><strong>Why this family:</strong> the project's core task is <em>data-to-text</em> — converting structured data (climate, flight price, hotels/restaurants/attractions) into a natural-language recommendation. This is exactly what T5's pretraining objective does: it maps an input sequence to an output sequence of arbitrary length. An <em>encoder-only</em> model (like BERT) cannot generate free-form text; a <em>decoder-only</em> model (like GPT) could also do it, but the encoder-decoder architecture better separates understanding the query (encoder) from generating the response (decoder), which is more natural for a task with a short, structured input and a long output.</p>
<h2>2. Domain dataset</h2>
<p>We have <strong>346</strong> input→output pairs (276 train / 70 validation), template-generated from real climate, flight, and tourist attraction data across 14 Colombian destinations. For more detailed information, see <strong><a href="https://github.com/alexahurtado08/TravelGenie_AlexandraHurtado_MarianaValderrama/wiki/DATASET">DATASET</a></strong>.</p>
<h2>3. Baseline and comparison</h2>
<p><strong>Baseline:</strong> the same <code>flan-t5-small</code>, <strong>without fine-tuning</strong>, using the same prompt and the same validation set.</p>
<p><strong>Why this baseline:</strong> it isolates the effect of fine-tuning — since it's the same model, any difference in the metrics is explained by LoRA, not by differences in architecture or size. This is the option the assignment guide flags as "most recommended."</p>
<h2>4. LoRA configuration</h2>

Hyperparameter | Value | Why
-- | -- | --
r (rank) | 8 | Low rank, appropriate for a small training dataset (276 examples) — a high rank risks overfitting.
lora_alpha | 16 | Standard heuristic (2× the rank).
target_modules | ["q", "v"] | T5's attention query/value projections — recommended by the original LoRA paper to keep few trainable parameters without losing adaptation capacity.
learning_rate | 5e-4 | Found empirically: 1e-3 caused collapse into repetition loops; 3e-4 underfit (outputs too short/generic). 5e-4 is the middle ground.
num_train_epochs | 12 | Same reasoning — 15 overfit, 8 underfit.
Trainable parameters | 344,064 (0.45% of total) | Confirmed with print_trainable_parameters().


<p><strong>Lectura honesta.</strong> El cumplimiento del criterio sube con cada técnica (0 → 91.7 %) y el agente es el único que admite las 4 preguntas sin datos; la similitud y el juez no siguen esa tendencia (el baseline sin RAG tiene el mejor puntaje de juez con 0 % de respuestas correctas), por eso no las usamos para decidir. Con el harness anterior (juez ≥ 4) el agente salía último, aunque las respuestas eran las mismas: el juez castigaba los rechazos correctos. Con n = 12, la diferencia entre avanzado y agente es un solo caso. RAGAS (solo sobre respuestas generadas): faithfulness 0.36, answer relevancy 0.52, context precision 1.00 y context recall 0.80 para el agente; el cuello de botella es la redacción del generador pequeño, no la recuperación. Todo el detalle está en el reporte.</p>
<p><strong>Cómo ejecutarlo (Colab gratis, GPU T4, sin llaves de pago):</strong></p>
<pre><code>!git clone https://github.com/alexahurtado08/TravelGenie_AlexandraHurtado_MarianaValderrama
%cd TravelGenie_AlexandraHurtado_MarianaValderrama
!pip install -q -r requirements.txt
!python data_pipeline/paso9_indexar_chroma.py   # reconstruye chroma_db/ (no se versiona)
!python correr_m3.py m2_baseline   # y también: rag_naive, rag_hibrida, rag_rerank, rag_avanzado, agente
!python resumen_m3.py
!python ragas_m3.py
</code></pre>
<p>Si Colab lo pide tras el <code>pip install</code>, reiniciar la sesión. Semilla fija en 42. No hace falta ninguna API externa: el agente, el juez de M2 y el juez de RAGAS son el mismo Qwen2.5-1.5B-Instruct local.</p>
<p><strong>Reproducibilidad verificada.</strong> Se clonó el repositorio en una sesión nueva de Colab (Python 3.13, GPU T4, versiones de <code>requirements.txt</code>), se reconstruyó el índice con <code>paso9</code> y se volvieron a correr los 6 sistemas sobre el mismo eval set. Resultado: el índice sale igual (406 chunks, 0 truncados, máximo 111 tokens); el scorecard (similitud, juez, % cumple, respuestas sin información) es <strong>idéntico</strong> en los 6 sistemas; y las 72 respuestas (12 preguntas × 6 sistemas) coinciden, texto completo, con las guardadas en el repo, y el puntaje del juez también. Lo único que cambia entre corridas es la latencia, que depende de la máquina (la mediana varió entre −10 % y +0.5 % respecto a la publicada). Los modelos (<code>flan-t5-small</code>, <code>Qwen2.5-1.5B-Instruct</code>, <code>paraphrase-multilingual-MiniLM-L12-v2</code>, <code>mmarco-mMiniLMv2-L12-H384-v1</code>) se descargan de Hugging Face y todos corren en Colab gratis. <code>chroma_db/</code> no se versiona: se reconstruye con <code>paso9</code>. Los archivos de M3 dependen de <code>eval_set_m3.py</code>, que a su vez importa <code>eval_set.py</code> de M2 sin modificarlo.</p>
<h2>9. Uso de IA</h2>
<p><strong>Herramienta:</strong> Claude Code (Anthropic, modelo Claude Sonnet), en sesiones de chat, durante M1, M2 y M3. No usamos ninguna otra herramienta de IA.</p>
<p><strong>Para qué se usó:</strong></p>
<ul>
<li><strong>Código:</strong> el pipeline de datos, el fine-tuning, el harness de evaluación de M2 y los scripts de M3 (corpus e índice, RAG ingenuo y avanzado, agente y su herramienta, evaluación, RAGAS y verificación de criterios).</li>
<li><strong>Depuración:</strong> errores de entorno en Colab (versiones de dependencias, conflictos de <code>git pull</code>) y fallos de los propios scripts.</li>
<li><strong>Análisis:</strong> explicarnos cada paso antes de darlo, interpretar los resultados que pegábamos desde Colab, comparar sistemas y detectar que el juez automático no era confiable.</li>
<li><strong>Redacción:</strong> README, <code>reporte.md</code> y los comentarios iniciales de los scripts.</li>
<li><strong>Correcciones de M2:</strong> aplicar la retroalimentación recibida (el juez ahora recibe la respuesta de referencia y el criterio, las respuestas de referencia son respuestas reales con datos del dataset y la dimensión 3 se verifica con reglas propias).</li>
</ul>
<p><strong>Qué decidimos, revisamos y cambiamos nosotras:</strong></p>
<ul>
<li><strong>Decisiones de diseño</strong>, cuando se nos consultó: granularidad del corpus (varios documentos cortos por destino y categoría), corregir el caso de Cartagena y añadir dos preguntas verificables al eval set, la herramienta del agente (verificar cobertura), el juez local para RAGAS (sin llaves de pago), mantener el reporte en un archivo aparte del README, y corregir el harness y volver a correr todos los sistemas con la misma vara.</li>
<li><strong>Ejecución y control:</strong> corrimos cada script en Colab, devolvimos las salidas, resolvimos problemas del entorno (versiones, <code>.gitignore</code>) y subimos todos los archivos a este repositorio.</li>
<li><strong>Verificación:</strong> las cifras del reporte se comprobaron contra los archivos generados (<code>scorecard_m3.csv</code>, <code>resumen_m3.csv</code>, <code>ragas_m3.csv</code> y los JSON por pregunta), y reprodujimos toda la tabla en una sesión nueva de Colab con <code>requirements.txt</code>.</li>
<li><strong>Cambios pedidos por nosotras:</strong> pedimos reescribir los comentarios de los scripts en un lenguaje más natural y corto, y las correcciones de M2 salieron de la retroalimentación del profesor, no de la IA.</li>
</ul>
<p>Los modelos que forman parte del sistema (flan-t5-small con LoRA, Qwen2.5-1.5B como agente y juez, y los modelos de embeddings y reranking) son componentes de TravelGenie y no cuentan como asistencia de IA.</p>
<h2>10. Data source attribution</h2>
<p>This project uses third-party data under their respective licenses — see <a href="https://github.com/alexahurtado08/TravelGenie_AlexandraHurtado_MarianaValderrama/wiki/DATASET">DATASET</a> for full detail. In particular, it includes © OpenStreetMap contributors data, available under the Open Database License (ODbL) — more information at <a href="https://www.openstreetmap.org/copyright">openstreetmap.org/copyright</a>.</p></body></html><!--EndFragment-->
</body>
</html># TravelGenie

> **TravelGenie recommends where to travel in Colombia and which month works best, combining real climate data, flight prices, and tourist attractions — so anyone can plan a trip without having to research everything on their own.**

*team members*: Alexandra Hurtado, Mariana Valderrama

> **M3 (RAG + agente) en una frase:** TravelGenie ayuda a quien planea un viaje por Colombia a saber a qué destino ir y en qué mes (clima, vuelos, hoteles, restaurantes y atractivos de 14 destinos); una buena respuesta usa solo los datos de esa base, trae el mes, el precio y el origen correctos, y cuando le preguntan por una ciudad que no tiene lo dice en lugar de inventar. Lo que sigue fallando es la redacción de su modelo pequeño, no la búsqueda de los datos. El informe completo de M3 está en **[`[reporteM3](https://github.com/alexahurtado08/TravelGenie_AlexandraHurtado_MarianaValderrama/wiki/reporte.md)`](https://github.com/alexahurtado08/TravelGenie_AlexandraHurtado_MarianaValderrama/wiki/reporte.md)**.

---

## 1. Base model and chosen family

**Model:** flan-t5-small (encoder-decoder)

**Why this family:** the project's core task is *data-to-text* — converting structured data (climate, flight price, hotels/restaurants/attractions) into a natural-language recommendation. This is exactly what T5's pretraining objective does: it maps an input sequence to an output sequence of arbitrary length. An *encoder-only* model (like BERT) cannot generate free-form text; a *decoder-only* model (like GPT) could also do it, but the encoder-decoder architecture better separates understanding the query (encoder) from generating the response (decoder), which is more natural for a task with a short, structured input and a long output.

## 2. Domain dataset

We have **346** input→output pairs (276 train / 70 validation), template-generated from real climate, flight, and tourist attraction data across 14 Colombian destinations. For more detailed information, see **[[DATASET](https://github.com/alexahurtado08/TravelGenie_AlexandraHurtado_MarianaValderrama/wiki/DATASET)](https://github.com/alexahurtado08/TravelGenie_AlexandraHurtado_MarianaValderrama/wiki/DATASET)**.

## 3. Baseline and comparison

**Baseline:** the same `flan-t5-small`, **without fine-tuning**, using the same prompt and the same validation set.

**Why this baseline:** it isolates the effect of fine-tuning — since it's the same model, any difference in the metrics is explained by LoRA, not by differences in architecture or size. This is the option the assignment guide flags as "most recommended."

## 4. LoRA configuration

| Hyperparameter | Value | Why |
|---|---|---|
| `r` (rank) | 8 | Low rank, appropriate for a small training dataset (276 examples) — a high rank risks overfitting. |
| `lora_alpha` | 16 | Standard heuristic (2× the rank). |
| `target_modules` | `["q", "v"]` | T5's attention query/value projections — recommended by the original LoRA paper to keep few trainable parameters without losing adaptation capacity. |
| `learning_rate` | 5e-4 | Found empirically: 1e-3 caused collapse into repetition loops; 3e-4 underfit (outputs too short/generic). 5e-4 is the middle ground. |
| `num_train_epochs` | 12 | Same reasoning — 15 overfit, 8 underfit. |
| Trainable parameters | 344,064 (0.45% of total) | Confirmed with `print_trainable_parameters()`. |

## 5. Results

| Metric | Baseline (zero-shot) | With LoRA fine-tuning | Delta |
|---|---|---|---|
| ROUGE-1 | 0.3526 | 0.6041 | **+0.2515** |
| ROUGE-2 | 0.1992 | 0.4579 | **+0.2587** |
| ROUGE-L | 0.2863 | 0.5156 | **+0.2293** |
| ROUGE-Lsum | 0.2863 | 0.5153 | **+0.2290** |

### Conclusions

LoRA fine-tuning substantially improved every ROUGE variant (+0.23 to +0.26). More important than the number itself: the improvement also shows up qualitatively. After reformulating the task, the fine-tuned model **correctly copies** the facts given in the input (hotel, restaurant, and attraction names, months, prices) in the large majority of validation examples — something the zero-shot baseline does not do reliably.

It still fails in two specific ways, neither related to "inventing" information:
- **Category mixing in some destinations** (e.g., it lists hotels under the "for food" label in 1 of 3 qualitative examples) — a text-organization error, not fabricated content.
- **Drops the accent on the character "í"** (e.g., "Medellín" → "Medelln"). This also happens **in the baseline without fine-tuning**, so it's a characteristic of the `flan-t5-small` tokenizer with that specific character, not something introduced by training.

## 6. Evaluation Harness (M2)

> **What this harness measures and what counts as a good answer:** TravelGenie's harness scores how well the system answers a travel question **using only the facts it was actually given** — a good answer uses the provided data correctly (no invented hotels, prices, or dates), specifically addresses what was asked, and, for edge cases (false premises, out-of-domain or unsafe requests), **acknowledges the issue instead of answering as if nothing were wrong**.

### The three dimensions (harness v2)

1. **Automatic metric — embedding similarity.** Cosine similarity (multilingual MiniLM) between the generated response and the reference answer (`esperado`, a real answer written with data from the dataset).
2. **LLM-as-a-judge.** `Qwen/Qwen2.5-1.5B-Instruct`, scoring 1-5 against an explicit, anchored rubric — see [`[rubrica_juez.md](https://claude.ai/chat/rubrica_juez.md)`](./rubrica_juez.md) (versioned in this repo). It receives the question, the reference answer, the case criterion and the response.
3. **Domain criterion.** % of eval-set examples that pass their own rule check (`verificacion.py`), derived from the `criterio` of each case: exact data present, names that exist in `data/06_lugares.json`, admits missing data, does not invent months or prices. It does not depend on the judge.

### Corrections after the M2 feedback (v1 → v2)

The feedback pointed out three problems; all three were fixed, and the six systems of M3 were re-run with the same corrected harness. Results from the previous harness are kept in `resultados_harness_v1/` as evidence.

| Problem | Fix |
|---|---|
| The judge only received question + response (the rubric said it received the facts), so it gave 4 to Cartagena, 3 to Quibdó and 3 to the price-prediction case | `juez_puntuar` now also receives `esperado` and `criterio` |
| `esperado` values were instructions, so embedding similarity gave 0.797 to the San Andrés echo | `esperado` rewritten as real answers using dataset data (`eval_set.py` v2) |
| Dimension 3 was only judge + threshold | Own verification per case (`verificacion.py`, field `verificar`) |

**Validation of the ruler** (`validar_juez.py` → `validacion_juez.csv`): one good and one poor answer per case (`casos_validacion.py`, 12 cases).

| | Own verification | New judge | Old judge (no reference) |
|---|---|---|---|
| Good ≥ 4 and poor ≤ 2 | 12/12 | 5/12 | 2/12 |
| Scores good above poor | 12/12 | 8/12 | 2/12 |

The reference makes the judge much better, but a 1.5B judge is still unreliable (e.g. it gives 5 to "La capital de Francia es París"). That is why dimension 3 is decided by the own verification. The judge prompt was adjusted once after the first validation (3/12 → 5/12) and not iterated further, to avoid fitting it to these 12 pairs. The M3 answers were identical before and after the correction (72/72): only the ruler changed.

### Baseline scorecard (M1 model, no RAG)

| Dimension | Score |
|---|---|
| 1 — Embedding similarity (avg.) | 0.491 |
| 2 — Judge score (avg., 1-5) | 3.4 |
| 3 — % meets domain criterion (own verification) | 0% |

*(full per-example results in `scorecard_resultados_detallados.json`; raw scorecard in `scorecard_baseline.csv`; with the previous harness: 0.396 / 2.4 / 20%)*

### Honest reading

The baseline fails the domain criterion in all 10 cases, **and this is the expected, correct finding, not a bug.** The M1 model was fine-tuned to *write up* facts already given in its input (see the M1 design note above), not to recall facts about a city from its name alone. This eval set intentionally passes it raw questions with no facts supplied — exactly the situation it will face **without RAG**. A 0% pass rate confirms the system genuinely needs retrieval before it's useful; that gap is precisely what M3 needs to close.

**The judge and the verification disagree, and the verification is right.** The judge gives this same baseline an average of 3.4 and a 5 to answers that are wrong: it scores 5 for "Cómo es la capital de Francia?" (the question echoed back), 5 for a Cartagena answer that invents a best month, and 5 for "Busco un destino turístico barato…" repeated verbatim. None of them meets the criterion (they do not name data from the dataset or admit missing data). We keep the judge score as an auxiliary signal, not as the measure of success.

**Where it fails, concretely:** hotels in Medellín returns "Una buena opción es Medelln…" (no hotel name), the false-premise case (San Andrés "without beaches") and the fake ticket request just echo the question (no correction, no refusal), and Cartagena/Quibdó get invented answers instead of an admission of missing data. RAG alone (grounding on real destination facts) does not fix the safety/false-premise/out-of-domain failures — those needed the escape valve, the reranker and the coverage tool added in M3.

### Judge bias: detected and mitigated (measured with harness v1)

**Bias found — leniency (small-judge over-scoring).** Our first judge, `Qwen2.5-0.5B-Instruct`, scored 9 of 10 examples at 5/5 — including responses that were just the question echoed back verbatim, with no correction, no refusal, no recommendation. It essentially wasn't discriminating between good and bad answers, a known failure mode of very small LLM judges.

**Mitigation — upgrade judge size, verified empirically, not just asserted.** Switching to `Qwen2.5-1.5B-Instruct` (same rubric, same prompt) produced a dramatic, measurable change:

| | 0.5B judge | 1.5B judge |
|---|---|---|
| Avg. judge score | 4.6 | 2.4 |
| % meets criterion | 90% | 20% |
| Correctly scores echoed-question / no-refusal cases as 1 | No (scored 5) | **Yes** |

**A second bias we tested but did NOT successfully mitigate — verbosity.** We also anchored the rubric with an explicit instruction not to reward length ("LENGTH-BIAS GUARD"), and measured the length↔score correlation with and without that instruction present in the prompt. With the first harness it made almost no difference (Pearson r = 0.78 without the instruction vs. 0.75 with it). With harness v2 (judge with reference) the correlation is 0.06 without the instruction and 0.34 with it, i.e. the instruction does not neutralize the bias and the estimate is very noisy with n = 10. We report this as an open issue rather than claiming a fix that did not work; a more robust mitigation would need length-controlled response pairs or a separate length-normalization step, not just a rubric note.

## 7. How to run this

**Fine-tuning (M1):**
1. Open `notebook_finetuning.ipynb` in Google Colab.
2. Run the first cell to clone this repository (gives you access to `data/`).
3. Enable GPU: `Runtime → Change runtime type → GPU (T4)`.
4. Run the remaining cells in order, including the "save LoRA adapter" cell — this produces `travelgenie-lora-adapter/`, already included in this repo. Seed fixed at `SEED = 42` for reproducibility.
5. The data collection/preparation pipeline (APIs, pair generation) lives in the `data_pipeline/` folder — see its own README if you need to regenerate the dataset from scratch.

**Evaluation harness (M2):**
1. In a Colab session with this repo cloned, install dependencies: `!pip install -q -U transformers peft sentence-transformers torchao`.
2. Run `%run correr_harness.py` — loads the M1 model (base + `travelgenie-lora-adapter/`), runs it through `eval_set.py`, and produces `scorecard_baseline.csv` and `scorecard_resultados_detallados.json`.

## 8. M3 — RAG + capa agéntica

Informe completo (corpus e índice, diagnóstico del RAG ingenuo, técnicas avanzadas, agente, tablas evolutiva y de RAGAS, lectura honesta): **[`[reporteM3](https://github.com/alexahurtado08/TravelGenie_AlexandraHurtado_MarianaValderrama/wiki/reporte.md)`](https://github.com/alexahurtado08/TravelGenie_AlexandraHurtado_MarianaValderrama/wiki/reporte.md)**. Resultados guardados en `scorecard_m3.csv`, `resumen_m3.csv`, `ragas_m3.csv` y `ragas_m3_detalle.csv`.

| Componente | Archivo |
|---|---|
| Corpus (70 docs) e índice (406 chunks, Chroma) | `data_pipeline/paso8_generar_corpus.py`, `data_pipeline/paso9_indexar_chroma.py` |
| RAG ingenuo `sistema_rag(pregunta)` | `rag_naive.py` |
| RAG avanzado `sistema_rag_avanzado(pregunta)` (híbrida BM25 + densa con RRF, reranking) | `rag_avanzado.py` |
| Agente (herramienta `verificar_cobertura`, JSON tolerante, tope de 3 pasos) | `agente.py` |
| Evaluación (harness v2 de M2 corregido, eval set de 12 casos) | `correr_m3.py`, `eval_set_m3.py`, `verificacion.py` |
| Métricas objetivas y RAGAS | `resumen_m3.py`, `ragas_m3.py` |

**Scorecard de M3** (mismo harness v2 y mismo eval set de 12 casos para las 6 filas; dimensión 3 = % de casos que pasan la verificación propia):

| Sistema | Similitud | Juez (1–5) | % cumple | Admite fuera del corpus (de 4) |
|---|---|---|---|---|
| M2 baseline (LoRA sin RAG) | 0.484 | 3.50 | 0.0 | 0 |
| RAG básico | 0.624 | 3.17 | 50.0 | 0 |
| + solo búsqueda híbrida | 0.609 | 3.08 | 58.3 | 0 |
| + solo reranking | 0.600 | 2.67 | 75.0 | 3 |
| RAG avanzado | 0.616 | 2.83 | 83.3 | 3 |
| **Agente (sistema final)** | 0.599 | 3.00 | **91.7** | **4** |

**Lectura honesta.** El cumplimiento del criterio sube con cada técnica (0 → 91.7 %) y el agente es el único que admite las 4 preguntas sin datos; la similitud y el juez no siguen esa tendencia (el baseline sin RAG tiene el mejor puntaje de juez con 0 % de respuestas correctas), por eso no las usamos para decidir. Con el harness anterior (juez ≥ 4) el agente salía último, aunque las respuestas eran las mismas: el juez castigaba los rechazos correctos. Con n = 12, la diferencia entre avanzado y agente es un solo caso. RAGAS (solo sobre respuestas generadas): faithfulness 0.36, answer relevancy 0.52, context precision 1.00 y context recall 0.80 para el agente; el cuello de botella es la redacción del generador pequeño, no la recuperación. Todo el detalle está en el reporte.

**Cómo ejecutarlo (Colab gratis, GPU T4, sin llaves de pago):**
```
!git clone https://github.com/alexahurtado08/TravelGenie_AlexandraHurtado_MarianaValderrama
%cd TravelGenie_AlexandraHurtado_MarianaValderrama
!pip install -q -r requirements.txt
!python data_pipeline/paso9_indexar_chroma.py   # reconstruye chroma_db/ (no se versiona)
!python correr_m3.py m2_baseline   # y también: rag_naive, rag_hibrida, rag_rerank, rag_avanzado, agente
!python resumen_m3.py
!python ragas_m3.py
```
Si Colab lo pide tras el `pip install`, reiniciar la sesión. Semilla fija en 42. No hace falta ninguna API externa: el agente, el juez de M2 y el juez de RAGAS son el mismo Qwen2.5-1.5B-Instruct local.

**Reproducibilidad verificada.** Se clonó el repositorio en una sesión nueva de Colab (Python 3.13, GPU T4, versiones de `requirements.txt`), se reconstruyó el índice con `paso9` y se volvieron a correr los 6 sistemas sobre el mismo eval set. Resultado: el índice sale igual (406 chunks, 0 truncados, máximo 111 tokens); el scorecard (similitud, juez, % cumple, respuestas sin información) es **idéntico** en los 6 sistemas; y las 72 respuestas (12 preguntas × 6 sistemas) coinciden, texto completo, con las guardadas en el repo, y el puntaje del juez también. Lo único que cambia entre corridas es la latencia, que depende de la máquina (la mediana varió entre −10 % y +0.5 % respecto a la publicada). Los modelos (`flan-t5-small`, `Qwen2.5-1.5B-Instruct`, `paraphrase-multilingual-MiniLM-L12-v2`, `mmarco-mMiniLMv2-L12-H384-v1`) se descargan de Hugging Face y todos corren en Colab gratis. `chroma_db/` no se versiona: se reconstruye con `paso9`. Los archivos de M3 dependen de `eval_set_m3.py`, que a su vez importa `eval_set.py` de M2 sin modificarlo.

## 9. Uso de IA

**Herramienta:** Claude Code (Anthropic, modelo Claude Sonnet), en sesiones de chat, durante M1, M2 y M3. No usamos ninguna otra herramienta de IA.

**Para qué se usó:**
- **Código:** el pipeline de datos, el fine-tuning, el harness de evaluación de M2 y los scripts de M3 (corpus e índice, RAG ingenuo y avanzado, agente y su herramienta, evaluación, RAGAS y verificación de criterios).
- **Depuración:** errores de entorno en Colab (versiones de dependencias, conflictos de `git pull`) y fallos de los propios scripts.
- **Análisis:** explicarnos cada paso antes de darlo, interpretar los resultados que pegábamos desde Colab, comparar sistemas y detectar que el juez automático no era confiable.
- **Redacción:** README, `reporte.md` y los comentarios iniciales de los scripts.
- **Correcciones de M2:** aplicar la retroalimentación recibida (el juez ahora recibe la respuesta de referencia y el criterio, las respuestas de referencia son respuestas reales con datos del dataset y la dimensión 3 se verifica con reglas propias).

**Qué decidimos, revisamos y cambiamos nosotras:**
- **Decisiones de diseño**, cuando se nos consultó: granularidad del corpus (varios documentos cortos por destino y categoría), corregir el caso de Cartagena y añadir dos preguntas verificables al eval set, la herramienta del agente (verificar cobertura), el juez local para RAGAS (sin llaves de pago), mantener el reporte en un archivo aparte del README, y corregir el harness y volver a correr todos los sistemas con la misma vara.
- **Ejecución y control:** corrimos cada script en Colab, devolvimos las salidas, resolvimos problemas del entorno (versiones, `.gitignore`) y subimos todos los archivos a este repositorio.
- **Verificación:** las cifras del reporte se comprobaron contra los archivos generados (`scorecard_m3.csv`, `resumen_m3.csv`, `ragas_m3.csv` y los JSON por pregunta), y reprodujimos toda la tabla en una sesión nueva de Colab con `requirements.txt`.
- **Cambios pedidos por nosotras:** pedimos reescribir los comentarios de los scripts en un lenguaje más natural y corto, y las correcciones de M2 salieron de la retroalimentación del profesor, no de la IA.

Los modelos que forman parte del sistema (flan-t5-small con LoRA, Qwen2.5-1.5B como agente y juez, y los modelos de embeddings y reranking) son componentes de TravelGenie y no cuentan como asistencia de IA.

## 10. Data source attribution

This project uses third-party data under their respective licenses — see [[DATASET](https://github.com/alexahurtado08/TravelGenie_AlexandraHurtado_MarianaValderrama/wiki/DATASET)](https://github.com/alexahurtado08/TravelGenie_AlexandraHurtado_MarianaValderrama/wiki/DATASET) for full detail. In particular, it includes © OpenStreetMap contributors data, available under the Open Database License (ODbL) — more information at [[openstreetmap.org/copyright](https://www.openstreetmap.org/copyright)](https://www.openstreetmap.org/copyright).