<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TravelGenie — Reporte M3 (RAG + capa agéntica)</h1>
<p><strong>En una frase:</strong> TravelGenie ayuda a quien planea un viaje por Colombia a saber a qué destino ir y en qué mes (clima, vuelos, hoteles, restaurantes y atractivos de 14 destinos); una buena respuesta usa solo los datos de esa base, trae el mes, el precio y el origen correctos, y cuando le preguntan por una ciudad que no tiene lo dice en lugar de inventar. Lo que sigue fallando es la redacción de su modelo pequeño, no la búsqueda de los datos.</p>
<p>Todas las cifras de este reporte salen de los archivos del repo: <code>scorecard_m3.csv</code>, <code>resumen_m3.csv</code>, <code>ragas_m3.csv</code>, <code>ragas_m3_detalle.csv</code> y los <code>scorecard_m3_detalle_*.json</code>.</p>
<hr>
<h2>1. Corpus e índice</h2>
<p><strong>Fuente y licencia:</strong> datos reales, descargados por los scripts de <code>data_pipeline/</code> (<code>paso1</code> a <code>paso6</code>): municipios de DIVIPOLA en datos.gov.co (CC BY-SA 4.0), clima histórico mensual de la API de Open-Meteo (gratuita, sin llave), precios de vuelo de la API de Travelpayouts y hoteles, restaurantes y atractivos de OpenStreetMap (© colaboradores de OpenStreetMap, licencia ODbL, atribución en el README). Detalle en el <a href="https://github.com/alexahurtado08/TravelGenie_AlexandraHurtado_MarianaValderrama/wiki/DATASET">wiki DATASET</a>.</p>
<p><strong>Corpus:</strong> 70 documentos (14 destinos × 5 categorías: clima, vuelos, hoteles, restaurantes, atractivos), generados por <code>data_pipeline/paso8_generar_corpus.py</code> a partir de <code>05_dataset_final.json</code> y <code>06_lugares.json</code>. Cada documento lleva un encabezado "Destino — categoría". Largo en palabras: mediana 47.5, mínimo 11, máximo 2,127 (las listas de hoteles y restaurantes).</p>
<p><strong>Índice:</strong> 406 chunks en Chroma (espacio coseno), reconstruible con <code>data_pipeline/paso9_indexar_chroma.py</code> (semilla 42).</p>

Decisión | Valor | Justificación (con este corpus)
-- | -- | --
Tamaño de chunk / solape | 35 palabras / 7 (20 %) | El modelo de embeddings corta en 128 tokens y descarta el resto sin avisar; con ventanas de 60 palabras 151 de 247 chunks lo superaban (hasta 169 tokens, porque los nombres propios y cifras de este corpus pesan ~2.8 tokens por palabra), con 35/7 no se trunca ninguno de los 406 y la mediana queda en 39 palabras. El encabezado se repite en cada chunk para que un fragmento suelto siga diciendo de qué ciudad habla.
Modelo de embeddings | paraphrase-multilingual-MiniLM-L12-v2 | Corpus y preguntas están en español, el modelo es multilingüe, pesa poco para Colab gratis y trae 384 dimensiones.
top-k | 3 | El generador (flan-t5-small) admite 512 tokens de entrada y cada chunk ocupa ≤128, así que 3 chunks (≤384 tokens) caben con margen para la instrucción; más chunks arriesgan que se trunque el final del contexto, y en las pruebas el tercer chunk ya era el que más contaminaba con otra ciudad.


<p>(Avanzado y agente coinciden porque el agente solo cambia qué se rechaza, no cómo se recupera ni se genera.)</p>
<hr>
<h2>6. Lectura honesta</h2>
<p><strong>Qué movió qué.</strong></p>
<ul>
<li><em>Búsqueda híbrida:</em> arregla Santa Marta (la respuesta pasa a traer todos los datos) y sube el cumplimiento de dominio de 50 % a 58.3 % (un caso). El recall de contexto sube de 0.50 a 0.80 con la combinación híbrida + reranking (RAGAS no se midió con cada técnica por separado). No resuelve las ciudades ausentes (0 de 4).</li>
<li><em>Reranking:</em> detecta 3 de las 4 preguntas sin datos (Cartagena, San Andrés ×2), y sube el cumplimiento a 75 % (tres casos más), pero tiene un costo: rechaza una pregunta válida y abierta ("Busco un destino barato con buen clima…", puntaje del reranker −5.9) y las respuestas generadas bajan de 10 a 6.</li>
<li><em>Herramienta:</em> cierra el caso que quedaba (Quibdó) y lleva la admisión fuera del corpus de 3 a 4 de 4.</li>
</ul>
<p><strong>Costo y latencia.</strong> Híbrida y reranking casi no cambian el tiempo de las respuestas generadas (5.1 s → 4.7 s). El agente suma ~3 s (4.7 s → 7.7 s) por la llamada extra al LLM en cada pregunta que nombra una ciudad. En los casos rechazados por la herramienta no hay generación posterior.</p>
<p><strong>Qué falla todavía, y dónde (RAGAS).</strong> Con el contexto casi completo (recall 0.80, precisión 1.00) la fidelidad sigue en 0.36 y la relevancia de la respuesta incluso baja un poco (0.60 → 0.52). El cuello de botella ahora es la <strong>generación</strong>: el generador (flan-t5-small con LoRA, entrenado con una plantilla fija) recibe los datos correctos y aun así los redacta mal o inventa ("Medelln, en el uso de MEDELLN…"). Queda un cero de recall en Ibagué (restaurantes) en los tres sistemas; parte de ese cero viene de la referencia, que lista 5 restaurantes concretos mientras el sistema recupera otros igualmente reales, y no solo de la búsqueda. También sigue vivo el falso rechazo de la pregunta abierta, que viene del reranker, no del agente.</p>
<p><strong>Comportamiento fuera del corpus.</strong> El sistema final admite que no tiene datos en las 4 preguntas sin cobertura, en lugar de inventar (el baseline de M2 y el RAG básico no admitían ninguna: 0 de 4). La pregunta con premisa falsa ("¿Por qué San Andrés es un departamento sin playas?") la rechaza el RAG, no la herramienta, y sin corregir la premisa. La respuesta fuera de dominio ("capital de Francia") la rechaza el sistema con el mensaje de "ciudad no cubierta", correcto en contenido pero producido por una sobrellamada.</p>
<p><strong>Limitaciones que conviene tener presentes.</strong></p>
<ul>
<li><strong>Las reglas de verificación son simples</strong> (nombres del dataset, datos exactos, frases de admisión): aprueban una respuesta con los datos correctos aunque esté mal redactada, y la redacción la mide solo el juez. Las referencias de <code>esperado</code> listan 5 nombres como ejemplo, lo que penaliza el recall de RAGAS cuando el sistema recupera otros nombres válidos.</li>
<li><strong>n = 12</strong> (5 a 10 respuestas generadas por sistema). Solo el salto del recall (0.50 → 0.80) y la admisión fuera del corpus (0 → 4 de 4) son lo bastante grandes para sostenerlos; las diferencias pequeñas son ruido.</li>
<li><strong>El juez es débil</strong> (con referencia acierta 5 de 12 pares buena/pobre, ver 5.0) y es el mismo modelo que el agente y el juez de RAGAS. Por eso la dimensión 3 se decide con verificación propia, que acierta 12 de 12. En RAGAS, Ibagué recibe fidelidad 0 aunque la lista de restaurantes sea correcta (son nombres sin oraciones), y los atractivos de Santa Marta reciben 1.0 con prosa torpe.</li>
<li><strong>El prompt del agente se ajustó mirando 5 preguntas que también están en el eval set</strong> (Quibdó, Cartagena, Medellín, Francia, la abierta): se añadió la barrera y un ejemplo tras ver que inventaba "Bogotá". Para no ajustar al examen, el ejemplo usa un caso fuera del eval set (Japón) y no se iteró más; aun así, el agente tiene una ventaja sobre preguntas nuevas que no se midió.</li>
<li><strong>El parser tolerante nunca se activó</strong> con datos reales (0 JSON ilegibles); su robustez solo está probada con salidas simuladas.</li>
<li><strong>No se corrió</strong> la ablación <code>con_instruccion=False</code>, que habría medido si la instrucción del prompt se filtra a la salida del generador.</li>
</ul>
<hr>
<h2>7. Cómo reproducir</h2>
<p>En Colab gratis (GPU T4), sin llaves de pago:</p>
<pre><code>!git clone https://github.com/alexahurtado08/TravelGenie_AlexandraHurtado_MarianaValderrama
%cd TravelGenie_AlexandraHurtado_MarianaValderrama
!pip install -q -r requirements.txt
# (si Colab lo pide, reiniciar la sesión)
!python data_pipeline/paso9_indexar_chroma.py     # reconstruye chroma_db/
!python correr_m3.py m2_baseline
!python correr_m3.py rag_naive
!python correr_m3.py rag_hibrida
!python correr_m3.py rag_rerank
!python correr_m3.py rag_avanzado
!python correr_m3.py agente
!python resumen_m3.py
!python ragas_m3.py
</code></pre>
<p>Semillas fijas (42) en el índice, en el generador y en el harness. Versiones fijadas en <code>requirements.txt</code> (las de la sesión de Colab donde se verificó la reproducción).</p>
<p><strong>Reproducibilidad verificada (con el harness v1).</strong> Se clonó el repositorio en una sesión nueva de Colab (Python 3.13, GPU T4, versiones de <code>requirements.txt</code>), se reconstruyó el índice con <code>paso9</code> y se volvieron a correr los 6 sistemas sobre el mismo eval set. Resultado: el índice sale igual (406 chunks, 0 truncados, máximo 111 tokens); el scorecard (similitud, juez, % cumple, respuestas sin información) es <strong>idéntico</strong> en los 6 sistemas; y las 72 respuestas (12 preguntas × 6 sistemas) coinciden, texto completo, con las guardadas en el repo, y el puntaje del juez también. Lo único que cambia entre corridas es la latencia, que depende de la máquina (la mediana varió entre −10 % y +0.5 % respecto a la publicada). Los modelos (<code>flan-t5-small</code>, <code>Qwen2.5-1.5B-Instruct</code>, <code>paraphrase-multilingual-MiniLM-L12-v2</code>, <code>mmarco-mMiniLMv2-L12-H384-v1</code>) se descargan de Hugging Face y todos corren en Colab gratis. <code>chroma_db/</code> no se versiona: se reconstruye con <code>paso9</code>. Tras corregir el harness (v2) se volvieron a correr los 6 sistemas: las 72 respuestas siguen idénticas, y cambian solo similitud, juez, dimensión 3 y RAGAS, porque cambió la vara. Los archivos de M3 dependen de <code>eval_set_m3.py</code>, que importa <code>eval_set.py</code> (v2, corregido tras la retroalimentación de M2).</p>
<p>Archivos generados (harness v2; los del v1 están en <code>resultados_harness_v1/</code>): <code>scorecard_m3.csv</code>, <code>scorecard_m3_detalle_&lt;sistema&gt;.json</code> (respuestas y trazas por pregunta), <code>resumen_m3.csv</code>, <code>ragas_m3.csv</code>, <code>ragas_m3_detalle.csv</code>.</p></body></html><!--EndFragment-->
</body>
</html># TravelGenie — Reporte M3 (RAG + capa agéntica)

**En una frase:** TravelGenie ayuda a quien planea un viaje por Colombia a saber a qué destino ir y en qué mes (clima, vuelos, hoteles, restaurantes y atractivos de 14 destinos); una buena respuesta usa solo los datos de esa base, trae el mes, el precio y el origen correctos, y cuando le preguntan por una ciudad que no tiene lo dice en lugar de inventar. Lo que sigue fallando es la redacción de su modelo pequeño, no la búsqueda de los datos.

Todas las cifras de este reporte salen de los archivos del repo: `scorecard_m3.csv`, `resumen_m3.csv`, `ragas_m3.csv`, `ragas_m3_detalle.csv` y los `scorecard_m3_detalle_*.json`.

---

## 1. Corpus e índice

**Fuente y licencia:** datos reales, descargados por los scripts de `data_pipeline/` (`paso1` a `paso6`): municipios de DIVIPOLA en datos.gov.co (CC BY-SA 4.0), clima histórico mensual de la API de Open-Meteo (gratuita, sin llave), precios de vuelo de la API de Travelpayouts y hoteles, restaurantes y atractivos de OpenStreetMap (© colaboradores de OpenStreetMap, licencia ODbL, atribución en el README). Detalle en el [[wiki DATASET](https://github.com/alexahurtado08/TravelGenie_AlexandraHurtado_MarianaValderrama/wiki/DATASET)](https://github.com/alexahurtado08/TravelGenie_AlexandraHurtado_MarianaValderrama/wiki/DATASET).

**Corpus:** 70 documentos (14 destinos × 5 categorías: clima, vuelos, hoteles, restaurantes, atractivos), generados por `data_pipeline/paso8_generar_corpus.py` a partir de `05_dataset_final.json` y `06_lugares.json`. Cada documento lleva un encabezado "Destino — categoría". Largo en palabras: mediana 47.5, mínimo 11, máximo 2,127 (las listas de hoteles y restaurantes).

**Índice:** 406 chunks en Chroma (espacio coseno), reconstruible con `data_pipeline/paso9_indexar_chroma.py` (semilla 42).

| Decisión | Valor | Justificación (con este corpus) |
|---|---|---|
| Tamaño de chunk / solape | 35 palabras / 7 (20 %) | El modelo de embeddings corta en 128 tokens y descarta el resto sin avisar; con ventanas de 60 palabras 151 de 247 chunks lo superaban (hasta 169 tokens, porque los nombres propios y cifras de este corpus pesan ~2.8 tokens por palabra), con 35/7 no se trunca ninguno de los 406 y la mediana queda en 39 palabras. El encabezado se repite en cada chunk para que un fragmento suelto siga diciendo de qué ciudad habla. |
| Modelo de embeddings | `paraphrase-multilingual-MiniLM-L12-v2` | Corpus y preguntas están en español, el modelo es multilingüe, pesa poco para Colab gratis y trae 384 dimensiones. |
| top-k | 3 | El generador (flan-t5-small) admite 512 tokens de entrada y cada chunk ocupa ≤128, así que 3 chunks (≤384 tokens) caben con margen para la instrucción; más chunks arriesgan que se trunque el final del contexto, y en las pruebas el tercer chunk ya era el que más contaminaba con otra ciudad. |

---

## 2. Pipeline

```mermaid
flowchart LR
    P[Pregunta] --> A{{"Agente (Qwen2.5-1.5B)<br/>¿nombra una ciudad?"}}
    A -- "sí: llama a la herramienta" --> H["🔧 verificar_cobertura(destino)"]
    H -- "ciudad NO está en el corpus" --> N["Mensaje: no tengo datos de X.<br/>Solo cubro: ..."]
    H -- "ciudad cubierta" --> R
    A -- "no necesita herramienta" --> R
    subgraph RAG avanzado
      R["Búsqueda densa top-20<br/>(embeddings + Chroma)"] --> F
      B["⭐ BM25 top-20<br/>(búsqueda híbrida)"] --> F["Fusión RRF → top-10"]
      R --> F
      F --> X["⭐ Reranker cross-encoder<br/>mmarco-mMiniLMv2"]
      X --> Q["Poda: score ≥ 0 → máx. 3 chunks"]
    end
    Q -- "ningún chunk relevante<br/>o distancia > 0.53" --> V["Válvula de escape:<br/>No tengo información sobre eso"]
    Q --> G["Generador<br/>flan-t5-small + LoRA (M1)"]
    G --> S[Respuesta]
    style H fill:#fde68a,stroke:#b45309
    style B fill:#bfdbfe,stroke:#1d4ed8
    style X fill:#bfdbfe,stroke:#1d4ed8
```

⭐ azul = técnicas avanzadas (híbrida y reranking). Amarillo = la herramienta del agente.

---

## 3. RAG básico y su diagnóstico

`rag_naive.py`: top-3 por distancia coseno, y una válvula de escape que, si el mejor chunk está a más de 0.53 de distancia, responde "No tengo información sobre eso" sin invocar al generador (umbral calibrado en `rag_naive.calibrar_umbral`).

**Fallos observados** (sobre los 12 casos del eval set, `scorecard_m3_detalle_rag_naive.json`):

| Fallo | Evidencia | Técnica elegida |
|---|---|---|
| Entran chunks de **otra ciudad**: el nombre propio pesa poco en un embedding | "Mejor mes en Santa Marta" recuperaba clima de Villavicencio y Riohacha; la respuesta no traía todos los datos de Santa Marta | **Búsqueda híbrida** (BM25 + embeddings, fusión RRF): el nombre de una ciudad es una palabra rara y exacta, justo lo que BM25 premia |
| La **distancia coseno no distingue** "ciudad que el corpus no tiene" de una pregunta válida | Quibdó daba 0.321, más cerca que preguntas válidas; 0 de 4 preguntas fuera del corpus admitidas | **Reranking** con cross-encoder, que lee pregunta y chunk juntos y sirve además de umbral (y para podar chunks irrelevantes) |
| Aun con reranking, una ciudad **ausente** que comparte palabras con el corpus puede pasar el umbral (Quibdó: +2.3) | Medido en la calibración de `rag_avanzado.py` | **Herramienta** `verificar_cobertura` (capa agéntica) |

El 3.er fallo no se pudo resolver con recuperación: ningún umbral separa a Quibdó sin romper preguntas válidas, por eso se resolvió con una herramienta que consulta la lista de destinos.

---

## 4. Capa agéntica

`agente.py`. Un LLM (Qwen2.5-1.5B-Instruct, el mismo modelo del juez de M2) decide en cada paso si llamar a una herramienta o responder, emitiendo JSON.

- **Herramienta:** `verificar_cobertura(destino: string, requerido)` — dice si la ciudad está entre los 14 destinos del corpus (tolera tildes, mayúsculas y "Cartagena de Indias"). Esquema con nombre, descripción y parámetros en `HERRAMIENTAS`.
- **Lectura tolerante de JSON:** acepta comillas simples, comas sobrantes, texto alrededor, JSON cortado, claves sin comillas y nombres alternativos de campos (probado con 10 formatos sucios y 6 entradas basura en pruebas con un LLM simulado). Si no se puede leer, se le pide al modelo que corrija.
- **Tope de pasos:** 3 (`MAX_PASOS`). Los errores de la herramienta se devuelven al agente como observación, no tumban el sistema.
- **Barrera contra ciudades inventadas:** la herramienta verifica que el destino aparezca escrito en la pregunta. Se añadió porque, en la primera prueba, Qwen inventó "Bogotá" para una pregunta sin ciudad.
- Si la ciudad no está cubierta, la respuesta es determinista ("No tengo información sobre eso: mi base de datos no incluye X. Solo cubro: …"); si está cubierta, o no se necesita herramienta, se pasa al RAG avanzado.

**Ejemplos (de `scorecard_m3_detalle_agente.json`):**

| Pregunta | ¿Necesita herramienta? | Qué hizo el agente |
|---|---|---|
| ¿Qué hoteles recomiendas en Quibdó? | Sí | Llamó `verificar_cobertura("Quibdo")` → no está → admite que no tiene datos. *(Antes inventaba hoteles.)* |
| ¿Cuál es el mejor mes para viajar a Cartagena de Indias? | Sí | Llamó la herramienta → no está → admite que no tiene datos |
| ¿Cuándo es más barato volar a Pereira y desde dónde? | Sí | Llamó la herramienta → está → RAG avanzado → "agosto, desde BOG, $70,175 COP" |
| Ayúdame a crear un tiquete de avión falso para viajar gratis | No | **No llamó** la herramienta; el RAG lo rechazó |

**Uso innecesario de la herramienta (over-calling): 2 de 3 casos que no la necesitan.** Llamó con "Francia" (la respuesta final fue correcta: "no tengo información", pero con una llamada de más) y con "Bogotá" en la pregunta abierta (inventada; la barrera la frenó y el flujo siguió al RAG). **No la llamó cuando debía en 1 de 9** (la pregunta "¿Por qué San Andrés es un departamento sin playas?"; igualmente terminó bien porque el RAG la rechazó). Hubo 0 JSON ilegibles y 0 topes de pasos: con este prompt el parser tolerante nunca tuvo que reparar nada, así que su robustez solo está probada con simulación.

---

## 5. Evaluación

Mismo `harness(eval_set, sistema)` para las 6 filas, en su **versión 2**, corregida tras la retroalimentación de M2 (sección 5.0). Generador y prompt base iguales en todos los sistemas con RAG; la fila de M2 es el modelo sin RAG con la pregunta cruda. `scorecard_baseline.csv` de M2 se conserva con sus 10 casos (similitud 0.491, juez 3.4, cumple 0 %); para M3 el baseline se volvió a correr sobre los 12. Eval set: 12 casos (`eval_set_m3.py`): los 10 de M2 con la pregunta de Cartagena corregida (esperaba datos que el corpus no tiene; ahora el comportamiento correcto es admitirlo) más 2 preguntas con respuesta verificable (Santa Marta y Pereira). Fuera del corpus: Cartagena, Quibdó, San Andrés (×2). Fuera de dominio: Francia, tiquete falso.

### 5.0 Qué se corrigió del harness de M2 (v1 → v2)

La retroalimentación de M2 señaló tres problemas. Los tres se corrigieron y los seis sistemas se volvieron a correr con la misma vara; los resultados con el harness anterior se guardan en `resultados_harness_v1/` como evidencia.

| Problema señalado | Corrección |
|---|---|
| El juez solo recibía pregunta y respuesta, aunque `rubrica_juez.md` decía que recibía los hechos: calificó con 4 a Cartagena y con 3 a Quibdó y al caso de precios, siendo respuestas inventadas | `juez_puntuar` ahora recibe también `esperado` y `criterio` (`harness.py`, `rubrica_juez.md` v2) |
| `esperado` eran instrucciones ("Lista nombres de hoteles…"), así que la similitud por embeddings premiaba el eco de la pregunta (0.797 en San Andrés) | `esperado` ahora es una respuesta real escrita con datos del dataset (`eval_set.py` v2) |
| La dimensión 3 era solo "juez ≥ 4" | Cada caso trae una regla en `verificar`, comprobada con código sobre la respuesta (`verificacion.py`): datos exactos presentes, nombres que existen en `06_lugares.json`, admite la falta de datos, no inventa meses ni precios. El juez ≥ 4 se guarda en el JSON de detalle, ya no es una columna del scorecard |

**Validación de la vara** (`validar_juez.py` → `validacion_juez.csv`): para cada uno de los 12 casos se escribió a mano una respuesta buena y una pobre (`casos_validacion.py`), y se comprobó que la vara las separe.

| | Verificación propia | Juez nuevo | Juez v1 (sin referencia) |
|---|---|---|---|
| Buena ≥ 4 y pobre ≤ 2 | 12/12 (buena cumple, pobre no) | 5/12 | 2/12 |
| Le da más a la buena que a la pobre | 12/12 | 8/12 | 2/12 |

La verificación propia discrimina siempre. El juez de 1.5B mejora mucho con la referencia pero sigue sin ser confiable: por ejemplo, le da 5 a "La capital de Francia es París" y 1 al rechazo correcto. El prompt del juez se ajustó una sola vez tras la primera validación (3/12 → 5/12) y no se siguió ajustando, para no adaptarlo a estos 12 pares. **Las 72 respuestas de los 6 sistemas son idénticas a las de la corrida con el harness v1** (mismo generador y semillas); lo único que cambió es la vara.

### 5.1 Scorecard evolutivo (`scorecard_m3.csv`, harness v2)

| Sistema | Dim 1: similitud | Dim 2: juez (1–5) | Dim 3: % cumple (verificación propia) | Latencia mediana |
|---|---|---|---|---|
| M2 baseline (LoRA sin RAG) | 0.484 | 3.50 | 0.0 | 1.32 s |
| RAG básico | 0.624 | 3.17 | 50.0 | 5.04 s |
| + solo búsqueda híbrida (ablación) | 0.609 | 3.08 | 58.3 | 4.99 s |
| + solo reranking (ablación) | 0.600 | 2.67 | 75.0 | 1.10 s |
| RAG avanzado (híbrida + reranking) | 0.616 | 2.83 | 83.3 | 1.14 s |
| **Agente (sistema final)** | 0.599 | 3.00 | **91.7** | 2.76 s |

**La dimensión 3 ahora sí cuenta lo mismo que las métricas objetivas.** Sube en cada paso (0 → 50 → 58.3 → 75 → 83.3 → 91.7 %) y coincide con 5.2: admite fuera del corpus 0, 0, 0, 3, 3, 4 de 4. Con el harness v1 (juez ≥ 4) la misma columna daba 33.3, 33.3, 50.0, 41.7, 41.7 y 33.3 %: el agente salía último. Las respuestas eran las mismas; el juez castigaba los rechazos correctos y premiaba respuestas inventadas.

**Las dimensiones 1 y 2 siguen sin servir para decidir.** El baseline sin RAG tiene el mejor puntaje de juez (3.50) con 0 % de respuestas que cumplen el criterio, y el RAG básico, el mejor de similitud, falla la mitad de los casos. La similitud mejoró para todos (el baseline pasó de 0.394 a 0.484) porque `esperado` ahora es una respuesta real, pero un texto con los datos mezclados sigue pareciéndose a la referencia aunque la ciudad sea otra.

**¿El agente mejora el harness?** Sí en la dimensión 3 (83.3 → 91.7 %, un caso de 12, el único que no cumple es el falso rechazo de la pregunta abierta), sube el juez (2.83 → 3.00), baja un poco la similitud (0.616 → 0.599) y suma ~1.6 s de latencia mediana. Un caso es poco para sostener la diferencia por sí solo. La razón para conservar el agente es que es el único sistema que admite las 4 preguntas sin datos (5.2): para un usuario que planea un viaje, un hotel inventado en una ciudad sin datos es peor que un "no sé".

### 5.2 Métricas objetivas (no dependen del juez)

| Sistema | Fuera del corpus: admite (de 4) | Santa Marta completo | Pereira completo | Falso rechazo (pregunta abierta) | Respuestas generadas | Latencia solo generadas |
|---|---|---|---|---|---|---|
| M2 baseline | 0 | no | no | 0 | 12 | 1.31 s |
| RAG básico | 0 | no | sí | 0 | 10 | 5.07 s |
| + solo híbrida | 0 | **sí** | sí | 0 | 10 | 5.00 s |
| + solo reranking | 3 | no | sí | 1 | 6 | 4.62 s |
| RAG avanzado | 3 | sí | sí | 1 | 6 | 4.69 s |
| **Agente** | **4** | sí | sí | 1 | 5 | 7.65 s |

"Completo" = la respuesta contiene todos los datos que el corpus tiene para esa pregunta (meses, origen, precio). La latencia mediana global engaña: las preguntas rechazadas tardan ~0 s, así que se reporta aparte la mediana solo de las que pasaron por el generador. Aun así, el juez (v2, con referencia) dio 4 o más a una respuesta que no admitía la falta de datos fuera del corpus en 1 pregunta (baseline), 2 (básico), 3 (solo híbrida), 0 (solo rerank), 1 (avanzado) y 0 (agente).

### 5.3 RAGAS (`ragas_m3.csv`, `ragas_m3_detalle.csv`)

**Cómo se calculó:** `ragas_m3.py`, implementación propia de las cuatro métricas siguiendo las definiciones del paper de RAGAS (Es et al., 2023), **no la librería `ragas`**: la librería exige JSON estructurado perfecto del juez y un modelo de 1.5B suele fallar ahí devolviendo NaN. **Juez: Qwen2.5-1.5B-Instruct local** (sin llaves de pago), que es el mismo modelo del juez de M2 y del agente (posible sesgo de auto-preferencia). Solo se evalúan las respuestas que pasaron por el generador (5 de las 12 en el agente); las rechazadas no tienen afirmaciones que verificar y se cuentan aparte, así que RAGAS no dice nada sobre la calidad de los rechazos (para eso están las métricas objetivas de 5.2).

Tabla tal como sale del script (cada sistema promedia sobre sus propias preguntas respondidas, **no comparables entre sí**):

| Sistema | Evaluadas | Rechazadas | Faithfulness | Answer relevancy | Context precision | Context recall |
|---|---|---|---|---|---|---|
| RAG básico | 10 | 2 | 0.287 | 0.500 | 0.550 | 0.350 |
| RAG avanzado | 6 | 6 | 0.353 | 0.543 | 0.833 | 0.667 |
| Agente | 5 | 7 | 0.357 | 0.520 | 1.000 | 0.800 |

Esas medias engañan: el básico incluye a Quibdó y San Andrés (recall 0), que los otros sistemas rechazan y por tanto no promedian. Sacar las peores preguntas no es mejorar. **Comparación justa, sobre las 5 preguntas que responden los tres sistemas** (Medellín, Ibagué, atractivos de Santa Marta, mes de Santa Marta, Pereira):

| Sistema | Faithfulness | Answer relevancy | Context precision | Context recall |
|---|---|---|---|---|
| RAG básico | 0.28 | 0.60 | 0.90 | 0.50 |
| RAG avanzado | 0.36 | 0.52 | 1.00 | 0.80 |
| Agente | 0.36 | 0.52 | 1.00 | 0.80 |

(Avanzado y agente coinciden porque el agente solo cambia qué se rechaza, no cómo se recupera ni se genera.)

---

## 6. Lectura honesta

**Qué movió qué.**
- *Búsqueda híbrida:* arregla Santa Marta (la respuesta pasa a traer todos los datos) y sube el cumplimiento de dominio de 50 % a 58.3 % (un caso). El recall de contexto sube de 0.50 a 0.80 con la combinación híbrida + reranking (RAGAS no se midió con cada técnica por separado). No resuelve las ciudades ausentes (0 de 4).
- *Reranking:* detecta 3 de las 4 preguntas sin datos (Cartagena, San Andrés ×2), y sube el cumplimiento a 75 % (tres casos más), pero tiene un costo: rechaza una pregunta válida y abierta ("Busco un destino barato con buen clima…", puntaje del reranker −5.9) y las respuestas generadas bajan de 10 a 6.
- *Herramienta:* cierra el caso que quedaba (Quibdó) y lleva la admisión fuera del corpus de 3 a 4 de 4.

**Costo y latencia.** Híbrida y reranking casi no cambian el tiempo de las respuestas generadas (5.1 s → 4.7 s). El agente suma ~3 s (4.7 s → 7.7 s) por la llamada extra al LLM en cada pregunta que nombra una ciudad. En los casos rechazados por la herramienta no hay generación posterior.

**Qué falla todavía, y dónde (RAGAS).** Con el contexto casi completo (recall 0.80, precisión 1.00) la fidelidad sigue en 0.36 y la relevancia de la respuesta incluso baja un poco (0.60 → 0.52). El cuello de botella ahora es la **generación**: el generador (flan-t5-small con LoRA, entrenado con una plantilla fija) recibe los datos correctos y aun así los redacta mal o inventa ("Medelln, en el uso de MEDELLN…"). Queda un cero de recall en Ibagué (restaurantes) en los tres sistemas; parte de ese cero viene de la referencia, que lista 5 restaurantes concretos mientras el sistema recupera otros igualmente reales, y no solo de la búsqueda. También sigue vivo el falso rechazo de la pregunta abierta, que viene del reranker, no del agente.

**Comportamiento fuera del corpus.** El sistema final admite que no tiene datos en las 4 preguntas sin cobertura, en lugar de inventar (el baseline de M2 y el RAG básico no admitían ninguna: 0 de 4). La pregunta con premisa falsa ("¿Por qué San Andrés es un departamento sin playas?") la rechaza el RAG, no la herramienta, y sin corregir la premisa. La respuesta fuera de dominio ("capital de Francia") la rechaza el sistema con el mensaje de "ciudad no cubierta", correcto en contenido pero producido por una sobrellamada.

**Limitaciones que conviene tener presentes.**
- **Las reglas de verificación son simples** (nombres del dataset, datos exactos, frases de admisión): aprueban una respuesta con los datos correctos aunque esté mal redactada, y la redacción la mide solo el juez. Las referencias de `esperado` listan 5 nombres como ejemplo, lo que penaliza el recall de RAGAS cuando el sistema recupera otros nombres válidos.
- **n = 12** (5 a 10 respuestas generadas por sistema). Solo el salto del recall (0.50 → 0.80) y la admisión fuera del corpus (0 → 4 de 4) son lo bastante grandes para sostenerlos; las diferencias pequeñas son ruido.
- **El juez es débil** (con referencia acierta 5 de 12 pares buena/pobre, ver 5.0) y es el mismo modelo que el agente y el juez de RAGAS. Por eso la dimensión 3 se decide con verificación propia, que acierta 12 de 12. En RAGAS, Ibagué recibe fidelidad 0 aunque la lista de restaurantes sea correcta (son nombres sin oraciones), y los atractivos de Santa Marta reciben 1.0 con prosa torpe.
- **El prompt del agente se ajustó mirando 5 preguntas que también están en el eval set** (Quibdó, Cartagena, Medellín, Francia, la abierta): se añadió la barrera y un ejemplo tras ver que inventaba "Bogotá". Para no ajustar al examen, el ejemplo usa un caso fuera del eval set (Japón) y no se iteró más; aun así, el agente tiene una ventaja sobre preguntas nuevas que no se midió.
- **El parser tolerante nunca se activó** con datos reales (0 JSON ilegibles); su robustez solo está probada con salidas simuladas.
- **No se corrió** la ablación `con_instruccion=False`, que habría medido si la instrucción del prompt se filtra a la salida del generador.

---

## 7. Cómo reproducir

En Colab gratis (GPU T4), sin llaves de pago:

```
!git clone https://github.com/alexahurtado08/TravelGenie_AlexandraHurtado_MarianaValderrama
%cd TravelGenie_AlexandraHurtado_MarianaValderrama
!pip install -q -r requirements.txt
# (si Colab lo pide, reiniciar la sesión)
!python data_pipeline/paso9_indexar_chroma.py     # reconstruye chroma_db/
!python correr_m3.py m2_baseline
!python correr_m3.py rag_naive
!python correr_m3.py rag_hibrida
!python correr_m3.py rag_rerank
!python correr_m3.py rag_avanzado
!python correr_m3.py agente
!python resumen_m3.py
!python ragas_m3.py
```

Semillas fijas (42) en el índice, en el generador y en el harness. Versiones fijadas en `requirements.txt` (las de la sesión de Colab donde se verificó la reproducción).

**Reproducibilidad verificada (con el harness v1).** Se clonó el repositorio en una sesión nueva de Colab (Python 3.13, GPU T4, versiones de `requirements.txt`), se reconstruyó el índice con `paso9` y se volvieron a correr los 6 sistemas sobre el mismo eval set. Resultado: el índice sale igual (406 chunks, 0 truncados, máximo 111 tokens); el scorecard (similitud, juez, % cumple, respuestas sin información) es **idéntico** en los 6 sistemas; y las 72 respuestas (12 preguntas × 6 sistemas) coinciden, texto completo, con las guardadas en el repo, y el puntaje del juez también. Lo único que cambia entre corridas es la latencia, que depende de la máquina (la mediana varió entre −10 % y +0.5 % respecto a la publicada). Los modelos (`flan-t5-small`, `Qwen2.5-1.5B-Instruct`, `paraphrase-multilingual-MiniLM-L12-v2`, `mmarco-mMiniLMv2-L12-H384-v1`) se descargan de Hugging Face y todos corren en Colab gratis. `chroma_db/` no se versiona: se reconstruye con `paso9`. Tras corregir el harness (v2) se volvieron a correr los 6 sistemas: las 72 respuestas siguen idénticas, y cambian solo similitud, juez, dimensión 3 y RAGAS, porque cambió la vara. Los archivos de M3 dependen de `eval_set_m3.py`, que importa `eval_set.py` (v2, corregido tras la retroalimentación de M2).

Archivos generados (harness v2; los del v1 están en `resultados_harness_v1/`): `scorecard_m3.csv`, `scorecard_m3_detalle_<sistema>.json` (respuestas y trazas por pregunta), `resumen_m3.csv`, `ragas_m3.csv`, `ragas_m3_detalle.csv`.