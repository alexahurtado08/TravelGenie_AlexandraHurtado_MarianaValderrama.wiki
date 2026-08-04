<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Descripción del dataset — TravelGenie</h1>
<h2>Fuente</h2>
<p>El dataset de fine-tuning <strong>no es texto natural recolectado de usuarios reales</strong>: es texto en español <strong>generado por plantilla</strong>, combinando datos reales de 4 fuentes:</p>

Fuente | Qué aporta | Cómo se obtuvo
-- | -- | --
DIVIPOLA (datos.gov.co, dataset gdxc-w37w) | Departamento, municipio, coordenadas de los 1122 municipios de Colombia | API SODA (Socrata), pública
Open-Meteo Archive API | Temperatura y precipitación promedio mensual (últimos 5 años) por departamento | API REST, gratuita, sin key
Travelpayouts Data API (v2/prices/month-matrix) | Precio más barato encontrado por mes, para rutas desde 4 ciudades hub (Bogotá, Medellín, Cali, Barranquilla) hacia 19 destinos | API REST, requiere token de cuenta gratuita
OpenStreetMap (vía Overpass API) | Nombres de hoteles, restaurantes y atractivos turísticos por destino | Overpass API, servidor público


<p>Estos datos crudos se combinaron y se usaron para <strong>rellenar plantillas de texto en español</strong> (frases con variación aleatoria controlada por semilla) que simulan cómo un sistema le respondería a alguien que pregunta por un destino. El <em>input</em> de cada par también es una plantilla (ej. "¿Cuál es el mejor mes para viajar a {municipio}?"), no una pregunta real escrita por un usuario.</p>
<p><strong>Por qué esta decisión:</strong> no existe una base de datos de conversaciones reales de recomendación de viajes en Colombia con esta estructura específica (destino + clima + vuelo + lugares). Generar el texto por plantilla a partir de datos reales fue la alternativa más honesta disponible para un dataset de dominio tan específico en el tiempo de este módulo.</p>
<h2>Tamaño</h2>
<ul>
<li><strong>384 pares</strong> entrada→salida en total.</li>
<li>Split: <strong>307 train / 77 validation</strong> (80/20, split reproducible con semilla fija).</li>
<li>Cubre <strong>16 de 19 destinos</strong> planeados (3 no consiguieron datos de vuelo suficientes vía la API).</li>
</ul>
<h2>Idioma</h2>
<p>Español (Colombia). Sin mezcla de idiomas intencional (aunque el modelo base, al no estar afinado, sí responde parcialmente en inglés en el baseline zero-shot).</p>
<h2>Licencia</h2>
<p>No hay una licencia única porque el dataset combina varias fuentes, cada una con la suya:</p>
<ul>
<li><strong>DIVIPOLA / datos.gov.co</strong>: <strong>CC BY-SA 4.0</strong> (licencia abierta de datos del Estado colombiano) — permite uso, transformación y redistribución citando la fuente.</li>
<li><strong>Open-Meteo</strong>: uso gratuito bajo atribución (CC BY 4.0) para fines no comerciales/académicos.</li>
<li><strong>Travelpayouts</strong>: uso sujeto a sus Términos de Servicio como programa de afiliados — <strong>no es una licencia abierta</strong>; los datos se usaron para este proyecto académico, no deberían redistribuirse comercialmente fuera de este contexto.</li>
<li><strong>OpenStreetMap</strong>: <strong>Open Database License (ODbL)</strong> — requiere atribución. Este README cumple ese requisito: © OpenStreetMap contributors, datos disponibles en <a href="https://www.openstreetmap.org/copyright">openstreetmap.org/copyright</a>.</li>
</ul>
<p><strong>El dataset generado (los 384 pares) se distribuye para fines académicos de este curso</strong>, con las mismas condiciones de atribución que sus fuentes.</p>
<h2>Tarea</h2>
<p><strong>Generación condicionada de texto (data-to-text / seq2seq), con los hechos dados en el input.</strong></p>
<ul>
<li><strong>Input:</strong> un bloque de datos estructurados en texto (destino, mejor mes por clima, precio/mes de vuelo más económico, y nombres de hoteles/restaurantes/atractivos disponibles) seguido de la pregunta del usuario en lenguaje natural.</li>
<li><strong>Output esperado:</strong> una redacción en lenguaje natural de esos mismos datos, en forma de recomendación de viaje.</li>
</ul>

<h2>Sesgos y limitaciones conocidas</h2>
<ol>
<li><strong>Texto sintético, no natural.</strong> Ya declarado arriba — es la limitación más importante. El modelo aprende el estilo de las plantillas, no la variedad real del lenguaje con que la gente pregunta por viajes.</li>
<li><strong>Cobertura geográfica muy desigual.</strong> Solo 16 de 1122 municipios de Colombia tienen dataset de entrenamiento completo (los que tienen aeropuerto comercial evaluado). El sistema no tiene forma de recomendar destinos no-tradicionales o rurales.</li>
<li><strong>Entidades de baja frecuencia (mitigado, no eliminado).</strong> Cada hotel/restaurante/atractivo aparece en pocos ejemplos. Con la formulación original del input (solo la pregunta, sin los hechos) esto causaba alucinaciones frecuentes de nombres incorrectos. Se corrigió incluyendo los hechos directamente en el input (ver README, sección "Nota de diseño"), lo que redujo mucho el problema — pero persisten errores menores de <strong>organización</strong> (ej. el modelo a veces reporta un hotel bajo la categoría "restaurantes"), documentados en la lectura honesta del README.</li>
<li><strong>Precios de vuelo dispersos en el tiempo.</strong> La API de Travelpayouts solo cachea precios que otros usuarios ya buscaron, así que la cobertura mensual de cada ruta es parcial (no los 12 meses del año para todas las rutas).</li>
<li><strong>Snapshot temporal.</strong> Los precios y datos de disponibilidad son de finales de julio/agosto de 2026 — cambian constantemente, el dataset no se actualiza solo.</li>
<li><strong>Bug de municipios homónimos (corregido, pero documentado):</strong> Colombia tiene municipios con nombres repetidos en distintos departamentos (ej. "San Andrés" existe en el archipiélago y en Santander). Una versión temprana del pipeline los confundió por cruzar solo por nombre; se corrigió cruzando por (municipio, departamento), pero es un recordatorio de que pueden existir otras colisiones no detectadas en los 1122 municipios.</li>
</ol></body></html><!--EndFragment-->
</body>
</html># Descripción del dataset — TravelGenie

## Fuente

El dataset de fine-tuning **no es texto natural recolectado de usuarios reales**: es texto en español **generado por plantilla**, combinando datos reales de 4 fuentes:

| Fuente | Qué aporta | Cómo se obtuvo |
|---|---|---|
| **DIVIPOLA** (`datos.gov.co`, dataset `gdxc-w37w`) | Departamento, municipio, coordenadas de los 1122 municipios de Colombia | API SODA (Socrata), pública |
| **Open-Meteo Archive API** | Temperatura y precipitación promedio mensual (últimos 5 años) por departamento | API REST, gratuita, sin key |
| **Travelpayouts Data API** (`v2/prices/month-matrix`) | Precio más barato encontrado por mes, para rutas desde 4 ciudades hub (Bogotá, Medellín, Cali, Barranquilla) hacia 19 destinos | API REST, requiere token de cuenta gratuita |
| **OpenStreetMap** (vía Overpass API) | Nombres de hoteles, restaurantes y atractivos turísticos por destino | Overpass API, servidor público |

Estos datos crudos se combinaron y se usaron para **rellenar plantillas de texto en español** (frases con variación aleatoria controlada por semilla) que simulan cómo un sistema le respondería a alguien que pregunta por un destino. El *input* de cada par también es una plantilla (ej. "¿Cuál es el mejor mes para viajar a {municipio}?"), no una pregunta real escrita por un usuario.

**Por qué esta decisión:** no existe un corpus abierto de conversaciones reales de recomendación de viajes en Colombia con esta estructura específica (destino + clima + vuelo + lugares). Generar el texto por plantilla a partir de datos reales fue la alternativa más honesta disponible para un dataset de dominio tan específico en el tiempo de este módulo.

## Tamaño

- **384 pares** entrada→salida en total.
- Split: **307 train / 77 validation** (80/20, split reproducible con semilla fija).
- Cubre **16 de 19 destinos** planeados (3 no consiguieron datos de vuelo suficientes vía la API).

## Idioma

Español (Colombia). Sin mezcla de idiomas intencional (aunque el modelo base, al no estar afinado, sí responde parcialmente en inglés en el baseline zero-shot).

## Licencia

No hay una licencia única porque el dataset combina varias fuentes, cada una con la suya:

- **DIVIPOLA / datos.gov.co**: **CC BY-SA 4.0** (licencia abierta de datos del Estado colombiano) — permite uso, transformación y redistribución citando la fuente.
- **Open-Meteo**: uso gratuito bajo atribución (CC BY 4.0) para fines no comerciales/académicos.
- **Travelpayouts**: uso sujeto a sus Términos de Servicio como programa de afiliados — **no es una licencia abierta**; los datos se usaron para este proyecto académico, no deberían redistribuirse comercialmente fuera de este contexto.
- **OpenStreetMap**: **Open Database License (ODbL)** — requiere atribución. Este README cumple ese requisito: © OpenStreetMap contributors, datos disponibles en [[openstreetmap.org/copyright](https://www.openstreetmap.org/copyright)](https://www.openstreetmap.org/copyright).

**El dataset generado (los 384 pares) se distribuye para fines académicos de este curso**, con las mismas condiciones de atribución que sus fuentes.

## Tarea

**Generación condicionada de texto (data-to-text / seq2seq), con los hechos dados en el input.**

- **Input:** un bloque de datos estructurados en texto (destino, mejor mes por clima, precio/mes de vuelo más económico, y nombres de hoteles/restaurantes/atractivos disponibles) seguido de la pregunta del usuario en lenguaje natural.
- **Output esperado:** una redacción en lenguaje natural de esos mismos datos, en forma de recomendación de viaje.

**Nota de diseño:** la primera versión de este dataset tenía el input = solo la pregunta (sin los hechos), esperando que el modelo "recordara" qué le corresponde a cada ciudad. Se cambió a esta versión porque memorizar decenas de nombres propios únicos con ~300 ejemplos de entrenamiento no es una expectativa realista para un modelo de este tamaño — el detalle completo de por qué está en el README principal, sección "Nota de diseño importante". Con el cambio, la tarea pasó de "recordar hechos" a "redactar hechos ya dados", que es lo que se reporta aquí y en los resultados.

No es clasificación ni extracción — es generación libre condicionada a hechos estructurados ya presentes en el input, evaluada con ROUGE contra la referencia generada por plantilla.

## Sesgos y limitaciones conocidas

1. **Texto sintético, no natural.** Ya declarado arriba — es la limitación más importante. El modelo aprende el estilo de las plantillas, no la variedad real del lenguaje con que la gente pregunta por viajes.
2. **Cobertura geográfica muy desigual.** Solo 16 de 1122 municipios de Colombia tienen dataset de entrenamiento completo (los que tienen aeropuerto comercial evaluado). El sistema no tiene forma de recomendar destinos no-tradicionales o rurales.
3. **Entidades de baja frecuencia (mitigado, no eliminado).** Cada hotel/restaurante/atractivo aparece en pocos ejemplos. Con la formulación original del input (solo la pregunta, sin los hechos) esto causaba alucinaciones frecuentes de nombres incorrectos. Se corrigió incluyendo los hechos directamente en el input (ver README, sección "Nota de diseño"), lo que redujo mucho el problema — pero persisten errores menores de **organización** (ej. el modelo a veces reporta un hotel bajo la categoría "restaurantes"), documentados en la lectura honesta del README.
4. **Precios de vuelo dispersos en el tiempo.** La API de Travelpayouts solo cachea precios que otros usuarios ya buscaron, así que la cobertura mensual de cada ruta es parcial (no los 12 meses del año para todas las rutas).
5. **Snapshot temporal.** Los precios y datos de disponibilidad son de finales de julio/agosto de 2026 — cambian constantemente, el dataset no se actualiza solo.
6. **Bug de municipios homónimos (corregido, pero documentado):** Colombia tiene municipios con nombres repetidos en distintos departamentos (ej. "San Andrés" existe en el archipiélago y en Santander). Una versión temprana del pipeline los confundió por cruzar solo por nombre; se corrigió cruzando por (municipio, departamento), pero es un recordatorio de que pueden existir otras colisiones no detectadas en los 1122 municipios.
