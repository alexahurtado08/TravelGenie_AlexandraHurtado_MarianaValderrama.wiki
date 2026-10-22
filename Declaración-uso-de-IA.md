# Uso de IA

**Herramienta:** Claude Code (Anthropic), en sesiones de chat, durante M1, M2 y M3. No usamos ninguna otra herramienta de IA.

**En qué etapas se usó:**
- **Consultas:** resolver dudas sobre conceptos y decisiones del proyecto (RAG, búsqueda híbrida, reranking, RAGAS, cómo evaluar un juez) y sobre cómo ejecutar cada paso en Colab.
- **Revisión:** revisar nuestro trabajo contra la guía de cada entrega y contra la retroalimentación recibida, y detectar fallas (por ejemplo, que el juez automático calificaba bien respuestas incorrectas).
- **Depuración:** errores de entorno en Colab (versiones de dependencias, conflictos de `git pull`) y fallos en los scripts.
- **Mejoras y correcciones:** mejorar el código y la documentación, y aplicar las correcciones de M2 (el juez recibe la respuesta de referencia y el criterio, las respuestas de referencia son reales y la dimensión 3 se verifica con reglas propias).
- **Redacción de borradores:** versiones iniciales de código y textos (README, reporte, comentarios de los scripts) que después revisamos, ejecutamos y ajustamos.

**Cómo lo usamos:** pedimos explicaciones paso a paso, ejecutamos todo en Colab nosotras, comparamos las cifras del reporte con los archivos generados y reprodujimos la tabla completa en una sesión nueva con `requirements.txt`. Las decisiones de diseño se tomaron entre el equipo, y pedimos cambios cuando algo no nos convencía (por ejemplo, comentarios más cortos y en lenguaje natural).

**Los modelos que forman parte del sistema** (flan-t5-small con LoRA, Qwen2.5-1.5B como agente y juez, y los modelos de embeddings y reranking) son componentes de TravelGenie y no cuentan como asistencia de IA.

**Responsabilidad:** el equipo es responsable de todo el contenido presentado: el código, los resultados, el reporte, las decisiones y las conclusiones. Entendemos lo que entregamos, lo ejecutamos y lo verificamos, y respondemos por ello.