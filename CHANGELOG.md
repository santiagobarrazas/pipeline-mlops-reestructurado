# Changelog

Cambios de la propuesta de pipeline entre la versión de la semana 1 y la reestructuración. El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/): cada versión agrupa lo agregado, cambiado, eliminado y corregido. Antes de las listas hay una tabla que compara etapa por etapa.

La versión 1.0.0 está en [propuesta-semana-1](propuesta-semana-1/PIPELINE.md) y la 2.0.0 en el [README](README.md). En el historial de Git también se ve el paso de una a otra.

## [2.0.0] - 2026-12-01

Reestructuración completa con lo visto en el curso. La propuesta original describía bien qué hacer en cada etapa, pero no decía con qué tecnología, bajo qué supuestos ni con qué criterios numéricos. Tampoco contemplaba que el médico corriera el modelo en su computador. Esta versión agrega todo eso y recorta el alcance de la primera versión para que sea implementable.

### Comparación por etapa

| Etapa | Semana 1 (1.0.0) | Reestructuración (2.0.0) |
|---|---|---|
| Formulación | Clasificación multietiqueta en el texto y "multiclase/multietiqueta" en el diagrama, top-k con probabilidad calibrada y abstención | Un clasificador binario por enfermedad, ranking de las cinco más probables, abstención con criterios numéricos y alerta aparte para huérfanas |
| Supuestos | No estaban escritos | 29 supuestos numerados, cada uno con su implicación (S1 a S29) |
| Alcance | Datos tabulares, códigos, notas clínicas, series de tiempo y ontologías, todo a la vez | La versión 1 usa síntomas HPO, edad, sexo y signos vitales; notas, laboratorio e historial pasan a fases posteriores |
| Requisitos no funcionales | No existían | Latencia, memoria, disponibilidad, funcionamiento sin internet y trazabilidad con valores concretos |
| Fuentes de datos | HCE, laboratorio, registros de huérfanas, Orphanet, HPO, literatura y MIMIC | HCE en FHIR, SIVIGILA, HPO, Orphadata, phenopacket-store y Synthea |
| Ingesta y anonimización | Ingesta periódica y seudonimización, sin decir cómo | FHIR Bulk Data a Cloud Storage, desidentificación con Cloud Healthcare API, seudónimo HMAC con llave en Secret Manager, sin texto libre y borrado del aterrizaje a los 7 días |
| Validación de datos | Esquema, rangos, duplicados y faltantes | Ocho reglas con la acción de cada una, cuarentena de lotes y reporte de calidad, con Pandera |
| Features y versionado | "Versionado de datos y features", sin herramienta | Paquete de features compartido con prueba de paridad, DVC con remoto en Cloud Storage y hash de datos en cada corrida |
| Etiquetado | Un médico revisa los casos raros | Label Studio con tres colas priorizadas, doble revisión y medición del acuerdo entre revisores |
| Rama común | Regresión logística, XGBoost o LightGBM, y un transformer si se usan notas | Regresión logística como línea base y LightGBM por enfermedad, calibración según el número de positivos y umbral por sensibilidad |
| Rama huérfanas | Cinco técnicas en paralelo: similitud HPO, few-shot, transfer learning, pesos o focal loss con sintéticos, y clasificación jerárquica | Tres niveles según los casos disponibles: similitud fenotípica, similitud calibrada con sintéticos y modelo supervisado desde 20 casos |
| Ensamble | Calibración con Platt o isotónica y abstención | Combinación de probabilidades calibradas de cada rama, Isolation Forest para casos fuera de distribución y umbrales de abstención |
| Experimentos | No se mencionaban | MLflow Tracking, Optuna y Cloud Run Jobs |
| Evaluación | Partición por paciente, validación cruzada, leave-one-out, validación temporal y externa, métricas y SHAP | Lo anterior más phenopacket-store, golden set, pruebas de comportamiento, equidad con Fairlearn y regla de no inferioridad |
| Compuerta | "Supera al modelo actual y cumple los umbrales clínicos" | Nueve criterios con umbral numérico, evaluados automáticamente, y aprobación clínica por PR |
| Registro | "Registro de modelos", sin herramienta | MLflow Model Registry con alias `champion` y `challenger`, model card y archivo `modelo.lock` |
| CI/CD | "Un flujo de CI/CD corre las pruebas y construye la imagen" | Cinco workflows de GitHub Actions, Trivy, firma con cosign y Workload Identity Federation |
| Despliegue | API REST integrada con la HCE, con sombra, grupo pequeño y general | Modo nube en Cloud Run y modo local con Docker o Podman, sombra dentro del servicio, canario por grupo de médicos y criterios de rollback |
| Servicio | API REST sin contrato | FastAPI con contrato de entrada y salida, reglas de validación, ejemplos y endpoints documentados |
| Monitoreo | Cuatro capas sin herramientas ni umbrales | Siete capas, cada una con herramienta, frecuencia, umbral de alerta y acción |
| Re-entrenamiento | Trimestral, por drift o caída de desempeño, por casos de huérfanas o por versiones de Orphanet y HPO | Seis disparadores con su acción y su aprobador, ejecutados por un DAG, sin promoción automática a producción |
| Orquestación | No se mencionaba | Airflow con cinco DAGs y tareas pesadas en Cloud Run Jobs |
| Infraestructura y seguridad | No se mencionaba | Cuatro proyectos de GCP creados con Terraform y una lista de controles de seguridad |
| Regulación | Ley 1581 de 2012 e INVIMA | Más Decreto 1377 de 2013, Resolución 1995 de 1999, Ley 1392 de 2010, Decreto 4725 de 2005 y la cadena de trazabilidad |
| Equipo, plan, costos y riesgos | No existían | Secciones 11 a 14 del README |
| Diagrama | Tres columnas (diseño, desarrollo y producción) sin tecnologías | Cuatro columnas y una banda transversal con las tecnologías de cada etapa, más cuatro diagramas Mermaid de detalle |

### Agregado

- Supuestos explícitos con su implicación, numerados de S1 a S29 y citados en la tabla de riesgos.
- Tecnología y justificación para cada etapa, y una tabla de alternativas que se evaluaron y no se usan (Spark, Kubernetes, feature store, Vertex AI Pipelines, Cloud Composer, SageMaker y Flask).
- Modo local: la misma imagen corre en el computador del médico sin internet, con sincronización opcional de registros. La propuesta original solo contemplaba una API integrada con la historia clínica.
- Requisitos de hardware del computador del médico (S5) y criterios para elegir entre modo local y modo nube.
- Contrato de la API con ejemplos de petición y respuesta, reglas de validación y lista de endpoints.
- Versionado de datos con DVC y seguimiento de experimentos con MLflow, con el commit y el hash de datos en cada corrida.
- Benchmark de la rama de huérfanas con casos publicados (phenopacket-store) y datos sintéticos de Synthea para desarrollo y CI.
- Golden set, pruebas de comportamiento y prueba de paridad de features.
- Compuerta con umbrales numéricos y promoción de modelos por pull request (`modelo.lock` con CODEOWNERS).
- Detalle de cómo se hace el modo sombra en Cloud Run, del canario por grupo de médicos y de los criterios de rollback.
- Monitoreo de las instalaciones locales y de la tasa de aceptación de los médicos.
- Orquestación con Airflow, infraestructura con Terraform y controles de seguridad.
- Model card generada para cada versión.
- Equipo, plan por fases, costos estimados y riesgos.

### Cambiado

- La formulación pasa a un clasificador binario por enfermedad. Responde directamente la pregunta del enunciado ("si es posible o no que sufra de alguna enfermedad"), permite un umbral por enfermedad y agregar enfermedades sin re-entrenar las demás.
- La rama de huérfanas deja de combinar cinco técnicas a la vez y pasa a tres niveles según los casos disponibles. La similitud fenotípica es el método base porque funciona sin casos locales y explica la sugerencia.
- Los datos sintéticos de huérfanas se generan a partir de las frecuencias anotadas en HPO, en lugar de "datos sintéticos revisados por médicos" sin método definido.
- La calibración se elige según el número de positivos de cada enfermedad: isotónica con al menos 1.000 y Platt con menos.
- La validación pasa a una partición por paciente y temporal con conjuntos fijos (entrenamiento, validación, prueba temporal y prueba externa). El leave-one-out queda solo para los casos locales de huérfanas.
- La integración con la historia clínica pasa de la primera versión a la fase 4, usando el estándar CDS Hooks. La versión 1 se usa por interfaz web o API.
- El re-entrenamiento ya no promueve modelos solo: llega hasta un PR que el líder clínico aprueba.
- El diagrama se rehízo con las tecnologías de cada etapa y el ciclo de re-entrenamiento.

### Eliminado

- NLP sobre notas clínicas y el transformer. No caben en el modo local (S5), el texto libre es donde más se filtran datos personales y no hay un corpus clínico anotado en español. Pasan a la fase 4.
- Series de tiempo de consultas sucesivas. La versión 1 recibe una consulta, y enlazar consultas exigiría que la API reciba identificadores del paciente.
- Resultados de laboratorio como entrada. En la primera consulta el médico normalmente no los tiene. Pasan a la fase 4.
- MIMIC para preentrenar. Es una población de cuidados intensivos de Estados Unidos, distinta a la consulta externa en Colombia, y su licencia es para investigación.
- Few-shot con redes prototípicas y transfer learning para huérfanas. Necesitan GPU para entrenar, son difíciles de validar con tan pocos casos y no explican la sugerencia.
- Clasificación jerárquica por grupo de enfermedad. Agregaba un modelo más sin un beneficio claro sobre los clasificadores binarios.
- Focal loss. LightGBM no la trae de forma nativa y los pesos por clase resuelven el desbalance.

### Corregido

- La formulación era inconsistente: el texto decía multietiqueta y el diagrama "multiclase/multietiqueta". Ahora hay una sola.
- El texto proponía un transformer para la rama común y el diagrama decía "redes". Los dos se eliminaron de la versión 1.
- La caja de CI/CD del diagrama decía "escaneo" sin decir de qué. Ahora es el escaneo de vulnerabilidades de la imagen con Trivy.
- El modo sombra se nombraba sin decir cómo se ejecuta. Ahora está definido dentro del servicio, porque Cloud Run no copia tráfico entre revisiones.

## [1.0.0] - 2026-11-08

Propuesta inicial de la semana 1, entregada en el repositorio [pipelines-mlops-docker](https://github.com/santiagobarrazas/pipelines-mlops-docker).

### Agregado

- Pipeline en tres etapas: diseño, desarrollo y producción.
- Definición del problema, restricciones y tipos de datos.
- Fuentes de datos, ingesta con seudonimización, validación, features, versionado y etiquetado.
- Dos ramas de modelos (comunes y huérfanas) combinadas en un ensamble con calibración y abstención.
- Validación por paciente, temporal y externa, con métricas clínicas y SHAP.
- Despliegue con Docker y API REST, en sombra, grupo pequeño y general, con rollback.
- Monitoreo de datos, modelo, servicio y uso, y re-entrenamiento con diagnósticos confirmados.
- Diagrama del pipeline.
