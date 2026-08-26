<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Dataset Description — TravelGenie</h1>
<h2>Source</h2>
<p>The fine-tuning dataset is <strong>not natural text collected from real users</strong>: it is Spanish text <strong>generated from templates</strong>, combining real data from 4 sources:</p>

Source | What it provides | How it was obtained
-- | -- | --
DIVIPOLA (datos.gov.co, dataset gdxc-w37w) | Department, municipality, coordinates for Colombia's 1,122 municipalities | SODA API (Socrata), public
Open-Meteo Archive API | Average monthly temperature and precipitation (last 5 years) per department | REST API, free, no key required
Travelpayouts Data API (v2/prices/month-matrix) | Cheapest price found per month, for routes from 4 hub cities (Bogotá, Medellín, Cali, Barranquilla) to 19 destinations | REST API, requires a free account token
OpenStreetMap (via Overpass API) | Names of hotels, restaurants, and tourist attractions per destination | Overpass API, public server


<p>This raw data was combined and used to <strong>fill in Spanish-language text templates</strong> (sentences with seed-controlled random variation) that simulate how a system would respond to someone asking about a destination. The <em>input</em> of each pair is also a template (e.g., "What's the best month to travel to {municipality}?"), not a real question written by a user.</p>
<p><strong>Why this decision:</strong> there is no open corpus of real travel-recommendation conversations for Colombia with this specific structure (destination + climate + flight + places). Generating the text from templates based on real data was the most honest alternative available for such a domain-specific dataset within this module's timeframe.</p>
<h2>Size</h2>
<ul>
<li><strong>346 pairs</strong> total (input→output).</li>
<li>Split: <strong>276 train / 70 validation</strong> (80/20, reproducible split with a fixed seed).</li>
<li>Covers <strong>14 of 19</strong> planned destinations. 5 destinations (Cartagena de Indias, Santiago de Cali, San José de Cúcuta, San Andrés, and Bogotá D.C.) have confirmed flight data (<code>04_vuelos.json</code>) but did not make it into the final joined dataset in this run — a pipeline-ordering issue after a Colab runtime reset, documented in the project history. Recovering them only requires re-running the data pipeline from the existing flight data, no new API calls needed for that step, though the places lookup (Overpass) for those 5 would need to be re-run.</li>
</ul>
<h2>Language</h2>
<p>Spanish (Colombia). No intentional language mixing (though the base model, being unfine-tuned, does respond partly in English in the zero-shot baseline).</p>
<h2>License</h2>
<p>There is no single license because the dataset combines several sources, each with its own:</p>
<ul>
<li><strong>DIVIPOLA / datos.gov.co</strong>: <strong>CC BY-SA 4.0</strong> (Colombian government's open data license) — allows use, transformation, and redistribution with attribution.</li>
<li><strong>Open-Meteo</strong>: free use with attribution (CC BY 4.0) for non-commercial/academic purposes.</li>
<li><strong>Travelpayouts</strong>: use subject to its Terms of Service as an affiliate program — <strong>not an open license</strong>; the data was used for this academic project and should not be redistributed commercially outside this context.</li>
<li><strong>OpenStreetMap</strong>: <strong>Open Database License (ODbL)</strong> — requires attribution. This README fulfills that requirement: © OpenStreetMap contributors, data available at <a href="https://www.openstreetmap.org/copyright">openstreetmap.org/copyright</a>.</li>
</ul>
<p><strong>The generated dataset (the 346 pairs) is distributed for the academic purposes of this course</strong>, under the same attribution conditions as its sources.</p>
<h2>Task</h2>
<p><strong>Conditioned text generation (data-to-text / seq2seq), with the facts given in the input.</strong></p>
<ul>
<li><strong>Input:</strong> a block of structured data as text (destination, best month by climate, cheapest flight price/month, and names of available hotels/restaurants/attractions) followed by the user's question in natural language.</li>
<li><strong>Expected output:</strong> a natural-language write-up of that same data, framed as a travel recommendation.</li>
</ul>
<p><strong>Design note:</strong> the first version of this dataset had input = only the question (without the facts), expecting the model to "remember" what corresponds to each city. This was changed because memorizing dozens of unique proper nouns with ~300 training examples is not a realistic expectation for a model of this size — the full explanation is in the main README, "Important design note" section. With this change, the task shifted from "recalling facts" to "writing up facts already given," which is what is reported here and in the results.</p>
<p>This is not classification or extraction — it is free generation conditioned on structured facts already present in the input, evaluated with ROUGE against the template-generated reference.</p>
<h2>Known biases and limitations</h2>
<ol>
<li><strong>Synthetic, not natural, text.</strong> Already stated above — this is the most important limitation. The model learns the style of the templates, not the real variety of language people use when asking about travel.</li>
<li><strong>Highly uneven geographic coverage.</strong> Only 14 of Colombia's 1,122 municipalities have a complete training dataset (the ones with an evaluated commercial airport). The system has no way to recommend non-traditional or rural destinations.</li>
<li><strong>Low-frequency entities (mitigated, not eliminated).</strong> Each hotel/restaurant/attraction appears in few examples. With the original input formulation (only the question, without the facts), this caused frequent hallucinations of incorrect names. It was fixed by including the facts directly in the input (see README, "Design note" section), which greatly reduced the problem — but minor <strong>organization</strong> errors persist (e.g., the model sometimes lists a hotel under the "restaurants" category), documented in the README's honest assessment.</li>
<li><strong>Flight prices scattered over time.</strong> The Travelpayouts API only caches prices other users have already searched for, so monthly coverage per route is partial (not all 12 months for every route).</li>
<li><strong>Temporal snapshot.</strong> Prices and availability data are from late July/August 2026 — they change constantly, and the dataset does not update itself.</li>
<li><strong>Homonymous municipality bug (fixed, but documented):</strong> Colombia has municipalities with repeated names in different departments (e.g., "San Andrés" exists both in the archipelago and in Santander). An early version of the pipeline confused them by matching on name alone; this was fixed by matching on (municipality, department) instead, but it's a reminder that other undetected collisions may exist among the 1,122 municipalities.</li>
<li><strong>Incomplete final join (see "Size" above).</strong> 5 destinations with valid flight data did not make it into the committed <code>05_dataset_final.json</code> / training pairs due to a pipeline step being run out of order after a session reset. This is a data-completeness gap, not a data-quality bug — the underlying source data for those 5 destinations is correct where it does exist (<code>04_vuelos.json</code>).</li>
</ol></body></html><!--EndFragment-->
</body>
</html># Dataset Description — TravelGenie

## Source

The fine-tuning dataset is **not natural text collected from real users**: it is Spanish text **generated from templates**, combining real data from 4 sources:

| Source | What it provides | How it was obtained |
|---|---|---|
| **DIVIPOLA** (`datos.gov.co`, dataset `gdxc-w37w`) | Department, municipality, coordinates for Colombia's 1,122 municipalities | SODA API (Socrata), public |
| **Open-Meteo Archive API** | Average monthly temperature and precipitation (last 5 years) per department | REST API, free, no key required |
| **Travelpayouts Data API** (`v2/prices/month-matrix`) | Cheapest price found per month, for routes from 4 hub cities (Bogotá, Medellín, Cali, Barranquilla) to 19 destinations | REST API, requires a free account token |
| **OpenStreetMap** (via Overpass API) | Names of hotels, restaurants, and tourist attractions per destination | Overpass API, public server |

This raw data was combined and used to **fill in Spanish-language text templates** (sentences with seed-controlled random variation) that simulate how a system would respond to someone asking about a destination. The *input* of each pair is also a template (e.g., "What's the best month to travel to {municipality}?"), not a real question written by a user.

**Why this decision:** there is no open corpus of real travel-recommendation conversations for Colombia with this specific structure (destination + climate + flight + places). Generating the text from templates based on real data was the most honest alternative available for such a domain-specific dataset within this module's timeframe.

## Size

- **346 pairs** total (input→output).
- Split: **276 train / 70 validation** (80/20, reproducible split with a fixed seed).
- Covers **14 of 19** planned destinations. 5 destinations (Cartagena de Indias, Santiago de Cali, San José de Cúcuta, San Andrés, and Bogotá D.C.) have confirmed flight data (`04_vuelos.json`) but did not make it into the final joined dataset in this run — a pipeline-ordering issue after a Colab runtime reset, documented in the project history. Recovering them only requires re-running the data pipeline from the existing flight data, no new API calls needed for that step, though the places lookup (Overpass) for those 5 would need to be re-run.

## Language

Spanish (Colombia). No intentional language mixing (though the base model, being unfine-tuned, does respond partly in English in the zero-shot baseline).

## License

There is no single license because the dataset combines several sources, each with its own:

- **DIVIPOLA / datos.gov.co**: **CC BY-SA 4.0** (Colombian government's open data license) — allows use, transformation, and redistribution with attribution.
- **Open-Meteo**: free use with attribution (CC BY 4.0) for non-commercial/academic purposes.
- **Travelpayouts**: use subject to its Terms of Service as an affiliate program — **not an open license**; the data was used for this academic project and should not be redistributed commercially outside this context.
- **OpenStreetMap**: **Open Database License (ODbL)** — requires attribution. This README fulfills that requirement: © OpenStreetMap contributors, data available at [[openstreetmap.org/copyright](https://www.openstreetmap.org/copyright)](https://www.openstreetmap.org/copyright).

**The generated dataset (the 346 pairs) is distributed for the academic purposes of this course**, under the same attribution conditions as its sources.

## Task

**Conditioned text generation (data-to-text / seq2seq), with the facts given in the input.**

- **Input:** a block of structured data as text (destination, best month by climate, cheapest flight price/month, and names of available hotels/restaurants/attractions) followed by the user's question in natural language.
- **Expected output:** a natural-language write-up of that same data, framed as a travel recommendation.

**Design note:** the first version of this dataset had input = only the question (without the facts), expecting the model to "remember" what corresponds to each city. This was changed because memorizing dozens of unique proper nouns with ~300 training examples is not a realistic expectation for a model of this size — the full explanation is in the main README, "Important design note" section. With this change, the task shifted from "recalling facts" to "writing up facts already given," which is what is reported here and in the results.

This is not classification or extraction — it is free generation conditioned on structured facts already present in the input, evaluated with ROUGE against the template-generated reference.

## Known biases and limitations

1. **Synthetic, not natural, text.** Already stated above — this is the most important limitation. The model learns the style of the templates, not the real variety of language people use when asking about travel.
2. **Highly uneven geographic coverage.** Only 14 of Colombia's 1,122 municipalities have a complete training dataset (the ones with an evaluated commercial airport). The system has no way to recommend non-traditional or rural destinations.
3. **Low-frequency entities (mitigated, not eliminated).** Each hotel/restaurant/attraction appears in few examples. With the original input formulation (only the question, without the facts), this caused frequent hallucinations of incorrect names. It was fixed by including the facts directly in the input (see README, "Design note" section), which greatly reduced the problem — but minor **organization** errors persist (e.g., the model sometimes lists a hotel under the "restaurants" category), documented in the README's honest assessment.
4. **Flight prices scattered over time.** The Travelpayouts API only caches prices other users have already searched for, so monthly coverage per route is partial (not all 12 months for every route).
5. **Temporal snapshot.** Prices and availability data are from late July/August 2026 — they change constantly, and the dataset does not update itself.
6. **Homonymous municipality bug (fixed, but documented):** Colombia has municipalities with repeated names in different departments (e.g., "San Andrés" exists both in the archipelago and in Santander). An early version of the pipeline confused them by matching on name alone; this was fixed by matching on (municipality, department) instead, but it's a reminder that other undetected collisions may exist among the 1,122 municipalities.
7. **Incomplete final join (see "Size" above).** 5 destinations with valid flight data did not make it into the committed `05_dataset_final.json` / training pairs due to a pipeline step being run out of order after a session reset. This is a data-completeness gap, not a data-quality bug — the underlying source data for those 5 destinations is correct where it does exist (`04_vuelos.json`).