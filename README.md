# Pipeline de MLOps para predecir enfermedades comunes y huérfanas

Reestructuración de la propuesta de pipeline de la semana 1 con lo visto en el curso. El documento describe el proceso completo, desde los datos hasta la operación del modelo, con las tecnologías de cada etapa, la razón para elegirlas y los supuestos sobre los que se construye. La idea es que un equipo de ML pueda tomarlo y ponerlo en marcha.

La propuesta original está en [propuesta-semana-1](propuesta-semana-1/PIPELINE.md) y los cambios frente a ella están en el [CHANGELOG](CHANGELOG.md).

![Diagrama general del pipeline](imgs/diagrama-pipeline.png)

## Contenido

1. [Problema y alcance](#1-problema-y-alcance)
2. [Supuestos generales](#2-supuestos-generales)
3. [Vista general y tecnologías](#3-vista-general-y-tecnologías)
4. [Datos](#4-datos)
5. [Modelado](#5-modelado)
6. [Integración y despliegue](#6-integración-y-despliegue)
7. [Operación](#7-operación)
8. [Orquestación](#8-orquestación)
9. [Infraestructura, seguridad y cumplimiento](#9-infraestructura-seguridad-y-cumplimiento)
10. [Organización del código y pruebas](#10-organización-del-código-y-pruebas)
11. [Equipo y responsabilidades](#11-equipo-y-responsabilidades)
12. [Plan de implementación](#12-plan-de-implementación)
13. [Costos estimados](#13-costos-estimados)
14. [Riesgos](#14-riesgos)
15. [Referencias](#15-referencias)

## 1. Problema y alcance

El médico ingresa los datos de un paciente (edad, sexo, síntomas y, si los tiene, temperatura y frecuencia cardíaca) y el sistema le dice, para cada enfermedad que conoce, si es posible que el paciente la tenga. La respuesta es una lista corta de enfermedades candidatas ordenada por probabilidad, con los síntomas que más pesaron en cada una.

Debe funcionar para dos tipos de enfermedades:

- Comunes: tienen miles de casos en las historias clínicas y se pueden aprender con un modelo supervisado.
- Huérfanas: en Colombia son las que tienen una prevalencia menor a 1 por cada 5.000 personas (Ley 1392 de 2010, modificada por la Ley 1438 de 2011). Son miles y de la mayoría no hay casos locales, o hay muy pocos.

### Formulación

El problema se trata como un conjunto de clasificadores binarios, uno por enfermedad, que responden "¿es posible que este paciente tenga esta enfermedad?". Las probabilidades se calibran y se ordenan para mostrar las cinco más altas. Esta formulación sigue el enunciado, permite que un paciente tenga más de una enfermedad, deja fijar un umbral distinto para cada enfermedad y permite agregar una enfermedad nueva sin re-entrenar las demás.

El sistema se puede abstener. Si ninguna enfermedad tiene una probabilidad suficiente o el paciente se parece poco a los datos de entrenamiento, la respuesta es "no concluyente" y se sugiere remitir al especialista. Si una enfermedad huérfana supera su umbral, aparece una alerta aparte aunque no esté entre las cinco primeras, porque con estas enfermedades lo importante es que el médico sospeche de ellas a tiempo.

### Alcance de la versión 1

| Incluido en la versión 1 | Para fases posteriores |
|---|---|
| Síntomas codificados con HPO, edad, sexo, temperatura y frecuencia cardíaca | Notas clínicas en texto libre (NLP) |
| Las 150 enfermedades comunes más frecuentes en los datos de la red aliada | Resultados de laboratorio e imágenes |
| Enfermedades huérfanas con fenotipo anotado en Orphanet y HPO | Historial de varias consultas del mismo paciente |
| Interfaz web y API, en la nube o en el computador del médico | Integración embebida en la historia clínica con CDS Hooks |

### Restricciones

| Restricción | Consecuencia en el diseño |
|---|---|
| Los datos de salud son datos sensibles (Ley 1581 de 2012) y la historia clínica es reservada (Resolución 1995 de 1999) | Se desidentifican antes de llegar al equipo de ML y todo acceso queda auditado |
| Un software que apoya diagnósticos es un dispositivo médico regulado por el INVIMA (Decreto 4725 de 2005) | Cada predicción debe poder rastrearse hasta el modelo, el código y los datos que la produjeron |
| Las clases están muy desbalanceadas, sobre todo las huérfanas | Una rama aparte para huérfanas y pesos por clase en la rama común |
| Un falso negativo cuesta más que un falso positivo | Umbrales por enfermedad elegidos por sensibilidad |
| El médico necesita entender la sugerencia | Cada candidata trae los síntomas que más aportaron |
| El desempeño puede variar entre grupos de pacientes | Métricas por sexo, grupo de edad y región en la evaluación y en el monitoreo |
| El médico puede correrlo en su computador o consultarlo en un servidor | Un modelo liviano que corre en CPU, empaquetado en una sola imagen para los dos modos |

### Requisitos no funcionales

| Requisito | Valor |
|---|---|
| Latencia por predicción (p95) | 300 ms o menos con 2 vCPU |
| Memoria del servicio | 1.5 GB o menos |
| Disponibilidad en la nube | 99.5% en horario de atención (6:00 a 20:00) |
| Modo local | Funciona sin internet |
| Trazabilidad | Cada predicción guarda la versión del modelo que la produjo |

## 2. Supuestos generales

El enunciado es abierto, así que estos supuestos fijan el punto de partida. Cada etapa tiene además los suyos. Todos están numerados para citarlos en los riesgos y en el CHANGELOG.

| # | Supuesto | Implicación |
|---|---|---|
| S1 | Hay al menos una red de IPS aliada que entrega las historias clínicas de los últimos 3 años, unas 300.000 consultas de 100.000 pacientes, bajo un acuerdo de uso de datos y con la autorización de los pacientes que exige la Ley 1581. | Hay datos suficientes para la rama común. Si el acuerdo no existe, la versión 1 arranca solo con la rama de huérfanas, que no necesita casos locales, y la rama común espera a tener datos. |
| S2 | Los síntomas se pueden expresar con términos de la Human Phenotype Ontology (HPO). En la interfaz el médico los elige de un buscador en español; en los datos históricos se mapean desde CIE-10 y SNOMED CT. | La entrada del modelo es una lista de códigos, no texto libre. Lo que no se pueda mapear se pierde, por eso la cobertura del mapeo se mide en la validación. |
| S3 | La etiqueta es el diagnóstico confirmado: un código CIE-10 en la historia clínica para las comunes y un código ORPHA confirmado por un especialista para las huérfanas. | Los diagnósticos presuntivos no se usan como etiqueta. Las etiquetas llegan con días o semanas de retraso, lo que retrasa la medición del desempeño en producción. |
| S4 | El sistema sugiere y el médico decide. El diagnóstico que el médico confirma vuelve al pipeline como etiqueta. | El modelo puede abstenerse y priorizar la sensibilidad. Cada confirmación o corrección es un dato nuevo. |
| S5 | El computador del médico tiene un procesador de 64 bits con al menos 2 núcleos, 8 GB de RAM y 3 GB libres en disco, sin GPU, con Windows, macOS o Linux. La conexión a internet puede ser intermitente. | El modelo tiene que correr en CPU con poca memoria. Eso descarta para la versión 1 los modelos que necesitan GPU para inferir, como los transformers. |
| S6 | El servicio en la nube recibe menos de 5.000 predicciones al día, con picos en horario de consulta. | No se necesita Kubernetes ni procesamiento distribuido para servir. Un servicio serverless alcanza. |
| S7 | La nube es Google Cloud (GCP). El equipo ya la conoce y tiene un servicio específico para datos clínicos (Cloud Healthcare API). | Las piezas centrales (Docker, MLflow, DVC, Airflow, Evidently) son de código abierto, así que cambiar de proveedor solo afecta la capa de infraestructura. |
| S8 | El equipo es de cinco personas más un grupo de médicos de apoyo ([sección 11](#11-equipo-y-responsabilidades)). | Se prefieren servicios administrados y herramientas que una sola persona pueda operar. |
| S9 | El código vive en GitHub y el equipo trabaja con ramas, pull requests y GitHub Actions. | CI/CD y la promoción de modelos se apoyan en pull requests revisados. |
| S10 | Los umbrales numéricos de este documento son valores iniciales que el líder clínico valida antes de la primera versión. | Los números pueden cambiar, pero la compuerta es automática y cada decisión queda registrada. |

## 3. Vista general y tecnologías

El pipeline tiene cuatro bloques, que son las columnas del diagrama:

1. Datos: trae las historias clínicas y las bases de conocimiento, las desidentifica, las valida, construye las features y versiona los datos.
2. Modelado: entrena las dos ramas, las combina, evalúa el resultado y decide si el modelo puede pasar a producción.
3. Integración y despliegue: prueba el código, empaqueta el modelo en una imagen y la despliega en la nube o en el computador del médico.
4. Operación: atiende al médico, guarda las predicciones, monitorea el servicio y el modelo, y dispara el re-entrenamiento.

Debajo de los cuatro bloques hay piezas transversales: Airflow orquesta los procesos por lotes, Terraform crea la infraestructura y un conjunto de controles protege los datos. Todo el código es Python 3.12, salvo las consultas SQL en BigQuery.

| Etapa | Tecnologías | Por qué |
|---|---|---|
| Ingesta y anonimización | Cloud Storage, Cloud Healthcare API | Recibe HL7 FHIR de forma nativa, desidentifica sin código propio y exporta a BigQuery |
| Validación | Pandera | Los esquemas son código Python versionado y se reutilizan en las pruebas de CI |
| Curado y features | BigQuery, Polars, paquete propio `medpredict-features` | SQL para cruzar tablas, Polars para matrices en memoria y un solo código de features para entrenar y servir |
| Versionado de datos | DVC con remoto en Cloud Storage | Versiona datos como Git versiona código y permite reconstruir cualquier dataset |
| Etiquetado | Label Studio | Código abierto, se instala dentro del proyecto restringido y los datos no salen |
| Entrenamiento | scikit-learn, LightGBM, pyhpo, Optuna, Cloud Run Jobs | Modelos livianos que corren en CPU y trabajos que solo se pagan mientras corren |
| Experimentos y registro | MLflow Tracking y Model Registry | Código abierto, guarda parámetros, métricas y artefactos, y maneja versiones con alias |
| Evaluación | scikit-learn, Fairlearn, SHAP, phenopacket-store | Métricas por enfermedad y por subgrupo, explicaciones y un benchmark público de casos raros |
| CI/CD | GitHub, GitHub Actions, Trivy, cosign, Artifact Registry | Lo usado en la unidad 2, más escaneo de vulnerabilidades y firma de imágenes |
| Servicio | FastAPI, Pydantic, Uvicorn, Docker | Valida la entrada por tipos, documenta la API sola y corre igual en la nube y en local |
| Despliegue en la nube | Cloud Run, Cloud Load Balancing, Cloud Armor, Identity Platform | Contenedores sin administrar servidores, con revisiones para canario y rollback |
| Despliegue local | Docker o Podman | La misma imagen que se probó en CI corre en el computador del médico |
| Monitoreo | Cloud Monitoring, Evidently, BigQuery, Looker Studio | Métricas del servicio incluidas en Cloud Run, drift con código abierto y tableros sin costo de licencia |
| Orquestación | Apache Airflow | DAGs en Python con reintentos, historial y operadores para GCP |
| Infraestructura y seguridad | Terraform, IAM, Secret Manager, VPC Service Controls | Infraestructura reproducible y revisada en PR, y datos clínicos dentro de un perímetro |

Estas alternativas se evaluaron y no se usan en la versión 1:

| Alternativa | Por qué no |
|---|---|
| Apache Spark (Dataproc) | Los datos caben en la memoria de una máquina (S1). Spark agrega un clúster que cuesta y hay que operar. Se reconsidera si se suman muchas IPS y el volumen llega a terabytes. |
| Kubernetes (GKE) con KServe | Con el tráfico de S6, Cloud Run da escalado, revisiones y rollback sin operar un clúster. |
| Feature store (Feast, Vertex AI Feature Store) | Las features llegan completas en la petición del médico y no hay agregaciones en línea. Un paquete compartido entre entrenamiento y servicio evita el desfase con menos piezas. |
| Vertex AI Pipelines o Kubeflow | Son más potentes, pero más difíciles de operar para un equipo de cinco personas. Airflow con Cloud Run Jobs cubre un entrenamiento trimestral. |
| Cloud Composer (Airflow administrado) | Tiene un costo mensual fijo alto para cinco DAGs. Se migra si los DAGs crecen. |
| Amazon SageMaker | Implica cambiar de nube (S7) y cuesta más para este volumen. |
| Flask (unidades 1 y 2) | FastAPI valida la entrada con Pydantic, responde 422 sin código adicional y genera la documentación OpenAPI. |

## 4. Datos

Recorrido de una exportación de historia clínica hasta el dataset de entrenamiento:

```mermaid
flowchart TB
    subgraph restringido["Proyecto restringido"]
        direction LR
        ips["HCE de la IPS<br/>FHIR Bulk Data"] --> aterrizaje["Bucket de aterrizaje<br/>Cloud Storage"]
        aterrizaje --> fhir["FHIR store<br/>Cloud Healthcare API"]
        fhir -->|desidentificación| fhirdeid["FHIR store<br/>desidentificado"]
    end
    subgraph ml["Proyecto de ML"]
        direction LR
        bronce[("BigQuery<br/>clinico_bronce")] --> validar{"Validación<br/>Pandera"}
        validar -->|lote válido| plata[("clinico_plata")]
        validar -->|lote con errores| cuarentena[("clinico_cuarentena")]
        plata --> oro[("clinico_oro")]
        oro -->|dvc push| dvc["Snapshot Parquet<br/>remoto DVC"]
    end
    restringido -->|exportación a BigQuery| ml
```

### 4.1 Fuentes

| Fuente | Contenido | Uso | Frecuencia |
|---|---|---|---|
| Historias clínicas de las IPS aliadas (HL7 FHIR R4: Patient, Encounter, Condition, Observation) | Consultas, síntomas, signos vitales y diagnósticos | Entrenamiento de la rama común y etiquetas | Semanal |
| Casos de enfermedades huérfanas notificados al SIVIGILA (INS) o registrados por especialistas | Casos confirmados con código ORPHA | Etiquetas y evaluación local de la rama de huérfanas | Mensual |
| HPO: ontología y anotaciones enfermedad-fenotipo (`phenotype.hpoa`) | Síntomas de cada enfermedad con su frecuencia | Rama de huérfanas y mapeo de síntomas | Con cada versión de HPO, más o menos mensual |
| Orphadata (Orphanet) | Catálogo ORPHA, prevalencias, clasificación y alineación con CIE-10 | Alcance de la rama de huérfanas y mapeo de etiquetas | Con cada versión |
| phenopacket-store (Monarch Initiative) | Casos publicados de enfermedades raras en formato GA4GH Phenopacket | Benchmark de la rama de huérfanas | Con cada versión |
| Synthea | Pacientes sintéticos en FHIR | Desarrollo y pruebas en CI sin datos reales | Se genera una vez y se puede regenerar |

### 4.2 Ingesta y anonimización

1. Cada IPS exporta los recursos nuevos desde la última exportación con FHIR Bulk Data (`$export`, archivos NDJSON) a un bucket de aterrizaje en un proyecto de GCP restringido. Si una IPS no soporta FHIR, el ingeniero de datos escribe un adaptador que convierte su extracto a FHIR.
2. El DAG `ingesta_hce` importa los archivos a un FHIR store de Cloud Healthcare API.
3. La operación de desidentificación de Cloud Healthcare API crea un segundo FHIR store sin nombres, documentos, direcciones ni teléfonos. El identificador del paciente se reemplaza por un seudónimo (HMAC-SHA256 con una llave guardada en Secret Manager), las fechas se desplazan un número fijo de días por paciente para conservar los intervalos y la edad se conserva en años, agrupando a los mayores de 89.
4. Las notas clínicas y demás recursos con texto libre no se exportan en la versión 1, porque es donde más se escapan datos personales.
5. El FHIR store desidentificado exporta a BigQuery, al dataset `clinico_bronce`.
6. Los archivos del bucket de aterrizaje se borran a los 7 días con una regla de ciclo de vida.

Las bases de conocimiento (HPO, Orphadata y phenopacket-store) las descarga de sus fuentes oficiales el DAG `actualizar_conocimiento`, que guarda cada versión en `gs://medpredict-conocimiento/<fuente>/<versión>/` y la registra con DVC.

Cloud Healthcare API se eligió porque entiende FHIR, el estándar que se está adoptando en Colombia para la historia clínica electrónica interoperable (Ley 2015 de 2020). Además hace la desidentificación con una configuración declarativa, sin código propio que habría que auditar, y registra cada acceso en los logs de auditoría. Cloud Storage sirve como zona de aterrizaje barata y con reglas de retención.

| # | Supuesto | Implicación |
|---|---|---|
| S11 | Las IPS pueden exportar en FHIR R4 o entregar extractos que se convierten a FHIR. | Cada IPS sin FHIR suma un adaptador que mantiene el ingeniero de datos. |
| S12 | El volumen semanal es de cientos de MB como máximo. | La ingesta es por lotes; no hace falta streaming. |
| S13 | Solo la cuenta de servicio de desidentificación puede leer la llave del seudónimo. El equipo de ML nunca ve identificadores. | Si hay que volver a identificar un caso, la solicitud pasa por la IPS, que tiene su propia tabla de correspondencia. |
| S14 | El acceso a los casos del SIVIGILA se obtiene por convenio con el INS. | Sin convenio, la evaluación de huérfanas depende de phenopacket-store y de los casos de las IPS aliadas. |

### 4.3 Validación de datos

Cada lote que llega a `clinico_bronce` pasa por estas reglas antes de entrar a la capa curada:

| Regla | Ejemplo | Si falla |
|---|---|---|
| Esquema | Columnas y tipos esperados | Se bloquea el lote |
| Rangos fisiológicos | Temperatura entre 34 y 43 °C, frecuencia cardíaca entre 30 y 220, edad entre 0 y 120 | El valor pasa a nulo; si afecta más del 2% de las filas, se bloquea el lote |
| Duplicados | Mismo seudónimo, encuentro y fecha | Se eliminan |
| Faltantes | Porcentaje de nulos por columna | Alerta si supera el histórico en 5 puntos |
| Códigos válidos | CIE-10, HPO y ORPHA que existan en la versión del catálogo | El registro se descarta y se cuenta |
| Cobertura del mapeo a HPO | Al menos 90% de los síntomas mapeados | Alerta al líder clínico |
| Consistencia clínica | Diagnóstico compatible con el sexo y la edad | El registro se descarta |
| Distribución frente al lote anterior | Edad, sexo y frecuencia de síntomas | Alerta, no bloquea |

Un lote válido pasa a `clinico_plata`. Un lote bloqueado queda en `clinico_cuarentena`, se avisa al ingeniero de datos y no entra a ningún entrenamiento hasta que se resuelva. El resultado de cada validación se guarda en la tabla `calidad_lotes` para auditoría.

Se usa Pandera porque los esquemas se escriben en Python al lado del código, se versionan en Git y corren igual en la tarea de Airflow y en las pruebas de CI con datos de Synthea. Se evaluó Great Expectations, que genera documentación de datos más completa pero exige más configuración; el reporte en BigQuery con Looker Studio cubre esa necesidad. Los rangos se definen en un módulo compartido que también usa la API ([sección 6.7](#67-servicio-de-predicción)), así que los datos de entrenamiento y las peticiones del médico se validan con las mismas reglas.

| # | Supuesto | Implicación |
|---|---|---|
| S15 | Los umbrales de bloqueo y alerta (2%, 5 puntos y 90%) son iniciales. | Se ajustan después de los tres primeros lotes reales. |

### 4.4 Curado y features

Los síntomas de la historia clínica vienen como códigos CIE-10 del capítulo R (síntomas y signos) o como SNOMED CT. Se mapean a HPO con las referencias cruzadas que publica HPO y con una tabla manual (`mapeo_sintomas.csv`) que mantiene el líder clínico para los que no tienen referencia. Los diagnósticos comunes se toman con los tres primeros caracteres del código CIE-10. Las huérfanas se identifican por código ORPHA, usando la alineación CIE-10 a ORPHA de Orphadata cuando la historia solo trae CIE-10.

| Feature | Construcción |
|---|---|
| Síntomas | Vector con una posición por término HPO: 1 si está presente, -1 si el médico lo descartó y 0 si no se sabe. Cada síntoma presente marca también a sus ancestros en la ontología, para que "fiebre alta" cuente como "fiebre". |
| Edad | En años y en grupo (0 a 17, 18 a 39, 40 a 64, 65 o más) |
| Sexo | F, M o indeterminado |
| Signos vitales | Temperatura y frecuencia cardíaca, con nulos permitidos (LightGBM los maneja) |
| Número de síntomas | Conteo de síntomas presentes |

Las transformaciones viven en el paquete `medpredict-features`, que usan tanto el entrenamiento como la API. Una prueba de CI verifica que un mismo paciente produce exactamente el mismo vector por los dos caminos, para evitar el desfase entre entrenamiento y servicio.

El procesamiento usa SQL en BigQuery para cruzar tablas y construir la capa `clinico_oro`, y Polars para armar las matrices dispersas en memoria. Con el volumen de S1 esto cabe en una máquina de 32 GB.

La partición es por paciente: todas las consultas de un paciente quedan en el mismo conjunto, para que el modelo no vea al mismo paciente en entrenamiento y en prueba. Además es temporal:

| Conjunto | Datos | Uso |
|---|---|---|
| Entrenamiento | Hasta 6 meses antes de la fecha de corte | Ajustar los modelos |
| Validación | Entre 6 y 3 meses antes del corte | Hiperparámetros, calibración y umbrales |
| Prueba temporal | Últimos 3 meses | Métricas de la compuerta |
| Prueba externa | Todos los datos de una segunda IPS, si existe | Generalización a otra población |

| # | Supuesto | Implicación |
|---|---|---|
| S16 | Los datos de entrenamiento caben en la memoria de una máquina (decenas de GB como máximo). | BigQuery y Polars alcanzan. Si el volumen llega a terabytes se re-evalúa Spark en Dataproc. |
| S17 | El mapeo de CIE-10 y SNOMED a HPO tiene errores. | El líder clínico revisa los 300 síntomas más frecuentes antes de la versión 1, y la cobertura se mide en cada lote. |

### 4.5 Versionado de datos

Cada conjunto de entrenamiento se exporta como Parquet a `datos/entrenamiento/<fecha de corte>/` y se registra con DVC (`dvc add` y `dvc push` al remoto `gs://medpredict-dvc`). El archivo `.dvc` queda en Git. Las bases de conocimiento y la tabla de mapeo también se versionan con DVC.

Cada corrida de MLflow guarda el commit de Git y el hash de DVC. Con esos dos valores cualquier persona del equipo reconstruye el código y los datos exactos de un modelo (`git checkout <commit>` y luego `dvc pull`). Estas copias hacen falta porque BigQuery solo conserva 7 días de historia (time travel).

### 4.6 Etiquetado y revisión clínica

La mayoría de las etiquetas llega sola: es el diagnóstico confirmado de la historia clínica. Hay tres tipos de caso que revisan médicos en Label Studio:

1. Todos los casos con diagnóstico de enfermedad huérfana, porque son pocos y cada error pesa mucho.
2. Los casos donde el diagnóstico confirmado contradice una predicción con probabilidad mayor a 0.8.
3. Una muestra aleatoria del 2% de los casos, para medir la calidad de las etiquetas.

Cada caso lo revisan dos médicos y, si no coinciden, decide el líder clínico. El acuerdo entre revisores (kappa de Cohen) se reporta en cada ciclo. Label Studio se instala dentro del proyecto restringido y muestra los casos seudonimizados.

| # | Supuesto | Implicación |
|---|---|---|
| S18 | Hay entre 3 y 5 médicos con 4 horas al mes para revisar casos. | La cola se prioriza en el orden de la lista anterior y tiene un tope de 200 casos al mes. |

## 5. Modelado

### 5.1 Entrenamiento y experimentos

El entrenamiento es un comando del paquete (`medpredict entrenar --config configs/entrenamiento.yaml`) empaquetado en una imagen Docker de entrenamiento, distinta de la del servicio. Airflow lo ejecuta como un Cloud Run Job de 8 vCPU y 32 GB; una corrida completa debería tomar menos de una hora. Los desarrolladores corren la misma imagen en su máquina con una muestra de Synthea.

Los notebooks de Jupyter se usan para exploración. Lo que va a producción se pasa al paquete y entra por pull request.

Cada corrida registra en MLflow:

- Parámetros y semilla.
- Métricas globales y por enfermedad.
- Modelos, calibradores, umbrales y el resumen de SHAP.
- Commit de Git, hash de DVC, versiones de HPO y Orphadata, y digest de la imagen de entrenamiento.

El servidor de MLflow corre en Cloud Run, con Cloud SQL (PostgreSQL) para los metadatos y Cloud Storage para los artefactos, detrás de autenticación de Google (IAP). Se eligió MLflow porque es código abierto, registra automáticamente scikit-learn y LightGBM, su registro de modelos maneja alias y no ata el proyecto a un proveedor.

Optuna busca hiperparámetros (50 intentos con TPE) y cada intento queda en MLflow. Las dependencias se fijan con versiones exactas y hashes para que el entrenamiento sea reproducible.

### 5.2 Rama de enfermedades comunes

- Línea base: regresión logística con regularización L2, un modelo por enfermedad. Sirve de referencia: un modelo más complejo que no la supere claramente no se justifica.
- Modelo principal: LightGBM, un clasificador binario por enfermedad (150 modelos). Maneja bien features dispersas y valores faltantes, entrena en minutos en CPU y cada modelo pesa uno o dos MB, así que el conjunto cabe en el modo local (S5). XGBoost da resultados parecidos; LightGBM usa menos memoria con datos dispersos.
- Desbalance: peso de la clase positiva por enfermedad (`scale_pos_weight`) y submuestreo de negativos cuando superan a los positivos 50 a 1.
- Calibración: isotónica para las enfermedades con al menos 1.000 casos positivos y sigmoide (Platt) para las demás, porque la isotónica se sobreajusta con pocos positivos. Ambas con scikit-learn sobre el conjunto de validación.
- Umbral por enfermedad: se elige en validación para alcanzar una sensibilidad de 0.90 en las enfermedades que el líder clínico marca como "no se pueden pasar por alto" (por ejemplo, meningitis o apendicitis) y de 0.80 en las demás.
- Explicación: SHAP (TreeExplainer) da los tres síntomas que más subieron la probabilidad de cada candidata. Con modelos de árboles es rápido en CPU.

### 5.3 Rama de enfermedades huérfanas

Esta rama tiene tres niveles según cuántos casos confirmados haya de cada enfermedad:

| Nivel | Casos locales | Método |
|---|---|---|
| 0 | Ninguno | Similitud fenotípica |
| 1 | De 1 a 19 | Similitud fenotípica calibrada con pacientes sintéticos y validada con los casos reales |
| 2 | 20 o más | La enfermedad entra a la rama supervisada como un modelo LightGBM más, entrenado con casos reales y sintéticos |

La similitud fenotípica compara los síntomas del paciente con los síntomas anotados de cada enfermedad en HPO y Orphadata. Usa la similitud de Resnik, que se basa en el contenido de información de cada término en la ontología, combinada con el promedio de mejores coincidencias (best match average). Se pondera por la frecuencia con que el síntoma aparece en la enfermedad y se penaliza cuando el médico descartó un síntoma que la enfermedad suele tener. Se implementa con pyhpo. Funciona sin casos locales porque usa conocimiento curado de la literatura, y es fácil de explicar: la respuesta muestra qué síntomas del paciente coinciden con los de la enfermedad. Es la misma idea de herramientas de priorización de enfermedades raras como Phenomizer y Exomiser.

Para cada enfermedad se generan 200 pacientes sintéticos, tomando síntomas según la frecuencia anotada en HPO (muy frecuente: 80 a 99%, frecuente: 30 a 79%, ocasional: 5 a 29%, muy raro: 1 a 4%) y agregando como ruido síntomas de enfermedades comunes. Sirven para convertir el puntaje de similitud en una probabilidad calibrada y para fijar el umbral de alerta de cada enfermedad. En el nivel 2 se suman al entrenamiento con un peso menor (0.3) que los casos reales.

| # | Supuesto | Implicación |
|---|---|---|
| S19 | Las anotaciones de HPO y Orphanet describen bien cómo se presentan las enfermedades en pacientes colombianos. | Esas anotaciones vienen sobre todo de literatura de otras poblaciones. Se valida con casos locales y del SIVIGILA, y las métricas se miden por región. |
| S20 | Con 20 casos confirmados un modelo supervisado empieza a superar a la similitud sola. | Es un valor inicial. El paso del nivel 1 al 2 exige además que el modelo supere a la similitud en leave-one-out. |

### 5.4 Combinación y abstención

Las dos ramas producen probabilidades calibradas, así que se pueden ordenar en una sola lista:

1. Se juntan las probabilidades de las 150 comunes y de las huérfanas.
2. Se muestran las cinco con mayor probabilidad.
3. Si una huérfana supera su umbral, se agrega en `alerta_huerfana` aunque no esté entre las cinco, con la recomendación de remitir a genética clínica o al especialista.
4. La respuesta es `NO_CONCLUYENTE` si la probabilidad más alta es menor a 0.30, si el paciente tiene menos de dos síntomas o si un Isolation Forest entrenado con los vectores de entrenamiento lo marca como fuera de distribución.

| # | Supuesto | Implicación |
|---|---|---|
| S21 | El umbral de abstención de 0.30 deja una tasa de abstención entre 5% y 20%. | Se ajusta en validación con el líder clínico. Una tasa más alta haría inútil el sistema y una más baja mostraría sugerencias poco confiables. |

### 5.5 Evaluación

| Conjunto | Para qué |
|---|---|
| Prueba temporal (últimos 3 meses) | Métricas de la compuerta de la rama común |
| Prueba externa (otra IPS) | Generalización a otra población |
| phenopacket-store | Benchmark de la rama de huérfanas con casos publicados |
| Casos locales de huérfanas, con leave-one-out | Desempeño de huérfanas en la población propia |
| Golden set | 200 casos que arma el líder clínico con la respuesta esperada; funciona como prueba de regresión |

Métricas:

- Rama común: top-5 recall (el diagnóstico confirmado aparece entre las cinco primeras), PR-AUC por enfermedad y su promedio, sensibilidad y especificidad en el umbral elegido, Brier y error de calibración esperado (ECE).
- Rama de huérfanas: top-1 y top-10 recall en phenopacket-store y en los casos locales, y tasa de alertas de huérfanas en pacientes que tenían una enfermedad común, que son falsas alarmas.
- Sistema: tasa de abstención, latencia p95 y memoria.
- Equidad: sensibilidad y top-5 recall por sexo, grupo de edad y región, calculadas con Fairlearn (MetricFrame).
- Explicaciones: el líder clínico revisa 50 casos con su explicación SHAP buscando atajos, por ejemplo un modelo que decide casi solo por la edad.

Pruebas de comportamiento, escritas con pytest:

- Invariancia: cambiar el orden de los síntomas no cambia la respuesta.
- Dirección: agregar un síntoma muy frecuente de una enfermedad no baja su probabilidad en más de 0.05.
- Golden set: cada caso tiene el diagnóstico esperado entre las cinco primeras candidatas.

| # | Supuesto | Implicación |
|---|---|---|
| S22 | Los casos de phenopacket-store se parecen a los pacientes reales. | Los casos publicados suelen ser más completos y típicos que los de consulta, así que el benchmark sobreestima el desempeño. Por eso la compuerta lo usa para comparar contra el modelo anterior y no como medida absoluta. |

### 5.6 Compuerta y registro

La compuerta es una tarea del DAG de entrenamiento que lee las métricas de MLflow y escribe `compuerta.json` con el resultado de cada criterio. Los umbrales iniciales (S10) son:

| Criterio | Umbral |
|---|---|
| Top-5 recall de la rama común en la prueba temporal | Al menos 0.85, y no menor que el del champion menos 0.01 |
| Sensibilidad en las enfermedades que no se pueden pasar por alto | Al menos 0.90 en cada una |
| ECE | 0.05 o menos |
| Top-10 recall de huérfanas en phenopacket-store | No menor que el del champion. La primera versión debe superar a una similitud simple sin frecuencias |
| Alertas de huérfanas en casos comunes | 5% o menos |
| Brecha de sensibilidad entre subgrupos | 5 puntos o menos |
| Golden set y pruebas de comportamiento | Pasan todas |
| Latencia p95 con 2 vCPU | 300 ms o menos |
| Memoria del servicio | 1.5 GB o menos |

Si todo pasa, el modelo se registra en MLflow Model Registry con el alias `challenger` y se abre el PR de promoción ([sección 6.1](#61-código-y-revisión)). Si algo falla, el modelo queda como corrida de experimento y el reporte llega al canal del equipo.

El registro tiene un modelo, `medpredict`, con dos alias: `champion` es el de producción y `challenger` el candidato. Cada versión lleva las etiquetas `commit`, `dvc_hash`, `compuerta=ok` y, después de la aprobación, `aprobado_por`.

Cada versión genera automáticamente una model card en Markdown con el uso previsto, los datos de entrenamiento, las métricas por subgrupo, las enfermedades que no se pudieron evaluar y las limitaciones conocidas. Se guarda en MLflow y la API la muestra en `GET /v1/modelo`.

El paquete del modelo es un directorio con los modelos LightGBM en formato texto, los calibradores, los umbrales en YAML, las versiones de HPO y Orphadata usadas, el Isolation Forest y la model card. Pesa entre 200 y 300 MB.

## 6. Integración y despliegue

### 6.1 Código y revisión

El código está en un monorepo en GitHub ([sección 10](#10-organización-del-código-y-pruebas)). La rama `main` está protegida: no acepta commits directos y exige un PR con una aprobación y los checks de CI en verde. Se usan commits convencionales y versionado semántico con tags.

La versión del modelo que va a producción está fijada en el archivo `modelo.lock` (nombre del modelo, versión en MLflow y SHA-256 del paquete). Cuando un modelo pasa la compuerta, el DAG de entrenamiento abre un PR que cambia ese archivo y comenta el reporte de evaluación, igual que el workflow de la unidad 2 comentaba el resultado de las pruebas. Un archivo CODEOWNERS exige que ese PR lo aprueben el líder clínico y el líder de ML. Hacer merge es aprobar la promoción, y así cada despliegue queda asociado a un commit y a un modelo.

### 6.2 Integración continua

| Workflow | Disparador | Pasos |
|---|---|---|
| `ci.yaml` | PR a `main` | ruff, mypy, pytest (unitarias, paridad de features, esquemas Pandera con Synthea), pruebas de comportamiento y golden set con el modelo de `modelo.lock`, construcción de la imagen, escaneo con Trivy (falla con vulnerabilidades críticas o altas) y comentario en el PR con el resultado |
| `cd.yaml` | Push a `main` | Construye la imagen, la publica en Artifact Registry, la firma con cosign, la despliega en staging, corre smoke tests y una prueba de carga con Locust, y espera aprobación manual para producción |
| `entrenamiento.yaml` | PR que toca `src/medpredict/entrenamiento` | Corre un entrenamiento corto con Synthea para verificar que el pipeline no se rompió |
| `infra.yaml` | PR o push que toca `infra/` | `terraform fmt`, `validate` y `plan` comentado en el PR; `apply` al hacer merge, con aprobación |
| `release-local.yaml` | Tag `v*` | Publica la imagen firmada para el modo local y un archivo `.tar` para instalaciones sin internet |

GitHub Actions se autentica en GCP con Workload Identity Federation, sin llaves JSON guardadas como secretos. Dependabot abre PRs para actualizar dependencias y acciones.

### 6.3 Empaquetado

La imagen del servicio se construye con un Dockerfile de varias etapas sobre `python:3.12-slim` y corre con un usuario sin privilegios. Durante la construcción descarga de MLflow el paquete del modelo que indica `modelo.lock` y verifica su SHA-256. La imagen queda autocontenida (código, modelo, ontología e interfaz), y eso es lo que permite usarla sin internet en el modo local.

La etiqueta de la imagen combina la versión del servicio y la del modelo, por ejemplo `1.4.0-m2.3.0`, y la imagen lleva además el SHA del commit como etiqueta. Se publica en Artifact Registry, que también escanea vulnerabilidades, y se firma con cosign para que las instalaciones locales verifiquen que es la imagen publicada por el equipo. Pesa unos 1.2 GB.

### 6.4 Despliegue continuo

Camino de un modelo nuevo desde el registro hasta los usuarios:

```mermaid
flowchart TB
    subgraph promocion["Promoción"]
        direction LR
        reg["MLflow<br/>alias challenger"] --> pr["PR que cambia<br/>modelo.lock"]
        pr -->|aprobación clínica y merge| cd["GitHub Actions<br/>cd.yaml"]
        cd --> staging["Cloud Run<br/>staging"]
    end
    subgraph gradual["Producción gradual"]
        direction LR
        sombra["Sombra"] --> canario["Canario<br/>grupo piloto"]
        canario --> general["General<br/>alias champion"]
        general -->|2 semanas después| local["Imagen para<br/>modo local"]
    end
    promocion -->|aprobación manual| gradual
```

| Fase | Qué pasa | Duración | Para avanzar |
|---|---|---|---|
| Staging | Despliegue automático en cada merge, smoke tests y prueba de carga | Minutos | Pruebas en verde y aprobación manual |
| Sombra | El servicio de producción carga el challenger junto al champion. Solo se muestra la respuesta del champion; la del challenger se registra | De 2 a 4 semanas, o hasta tener 500 diagnósticos confirmados | El challenger iguala o supera al champion en los casos confirmados y no hay errores nuevos |
| Canario | El challenger se despliega como una revisión nueva con la etiqueta `canario` y sin tráfico general. Un grupo piloto de 5 a 10 médicos usa la URL de esa etiqueta | 2 semanas | Tasa de aceptación y errores no peores que con el champion, y ningún incidente clínico |
| General | La revisión nueva recibe el 100% del tráfico y pasa a ser `champion` en MLflow | | |

El modo sombra se hace dentro del mismo servicio porque Cloud Run no copia tráfico entre revisiones. Cuando la variable `MODELO_SOMBRA` está definida, el servicio carga los dos paquetes y calcula la predicción del challenger en una tarea en segundo plano, después de responder, para no sumar latencia.

El canario se hace por grupo de médicos y no por porcentaje de peticiones, para que un mismo médico no reciba respuestas de dos modelos distintos para pacientes parecidos.

Volver a la versión anterior es un comando que mueve el tráfico a la revisión previa:

```bash
gcloud run services update-traffic medpredict-api --to-revisions=medpredict-api-00012-abc=100
```

Se hace si la tasa de errores supera 2% durante 10 minutos, si la latencia p95 supera 1 segundo durante 15 minutos, si se reporta un incidente clínico o si la tasa de aceptación cae más de 15 puntos frente a la versión anterior. Después se devuelve el alias `champion` a la versión anterior en MLflow y se abre un PR que revierte `modelo.lock`.

Las instalaciones locales reciben una versión nueva dos semanas después del despliegue general en la nube, cuando ya pasó por sombra, canario y producción.

### 6.5 Modo nube

```mermaid
flowchart TB
    subgraph local["Modo local"]
        direction LR
        m2["Médico<br/>navegador"] -->|localhost:8000| cont["Contenedor medpredict<br/>Docker o Podman"]
        cont --> sqlite[("SQLite")]
    end
    subgraph nube["Modo nube"]
        direction LR
        m1["Médico<br/>navegador"] -->|HTTPS y OIDC| lb["Load Balancer<br/>Cloud Armor"]
        lb --> run["Cloud Run<br/>medpredict-api"]
        run --> bq[("BigQuery<br/>predicciones")]
    end
    local -.->|sincronización opcional de registros| nube
```

Las peticiones del médico llegan por HTTPS a Cloud Load Balancing, donde Cloud Armor aplica reglas de firewall de aplicación y un límite de 60 peticiones por minuto por usuario, y de ahí al servicio de Cloud Run `medpredict-api`. El servicio tiene 2 vCPU y 4 GB de memoria (para que quepan champion y challenger durante la fase de sombra), concurrencia de 20, una instancia mínima para evitar arranques en frío y un máximo de 10.

Los médicos se autentican con Identity Platform usando las cuentas institucionales de su IPS (OIDC o SAML). La API valida el token y maneja dos roles: médico y auditor. Cada predicción se escribe en Cloud Logging en formato estructurado y un sink la lleva a la tabla `predicciones` de BigQuery.

La región se elige con el área legal según las reglas de transferencia internacional de datos de la Superintendencia de Industria y Comercio. A la nube no llegan nombres ni documentos del paciente: la API solo recibe edad, sexo, síntomas y signos vitales.

Se eligió Cloud Run porque corre el mismo contenedor que el modo local, escala según el tráfico, mantiene revisiones que permiten el canario y el rollback inmediato, cobra por uso y no tiene un clúster que administrar (S6).

| # | Supuesto | Implicación |
|---|---|---|
| S23 | Las IPS tienen un proveedor de identidad (Google Workspace, Microsoft Entra ID u otro compatible con OIDC o SAML). | Si no lo tienen, Identity Platform maneja usuarios con correo, contraseña y segundo factor. |

### 6.6 Modo local

| Criterio | Local | Nube |
|---|---|---|
| Conectividad | Intermitente o nula | Estable |
| Médicos | Uno o pocos en un consultorio | Muchos o varias sedes |
| Soporte de TI | Alguien que instale Docker o Podman | Ninguno en el consultorio |
| Actualizaciones | Manuales, cuando TI las aplica | Automáticas |
| Monitoreo | Diferido, depende de la sincronización | En tiempo real |
| Datos del paciente | No salen del equipo | Viajan cifrados al servicio |

El computador debe cumplir los requisitos de S5. Docker Desktop es gratuito para organizaciones pequeñas (menos de 250 empleados y menos de 10 millones de dólares de ingresos al año); una IPS más grande necesita licencia, así que puede usar Podman Desktop, que es gratuito y corre la misma imagen. La instalación es un comando:

```bash
docker run -d --name medpredict -p 127.0.0.1:8000:8000 -v medpredict-datos:/datos --restart unless-stopped us-docker.pkg.dev/medpredict-prod/medpredict/api:1.4.0-m2.3.0
```

Después el médico abre <http://localhost:8000>. Donde no hay internet, TI copia el archivo `.tar` de la versión, verifica su firma con cosign y lo carga con `docker load -i medpredict-1.4.0-m2.3.0.tar`.

En este modo el servicio:

- No necesita internet para predecir: el modelo, la ontología y la interfaz están dentro de la imagen.
- Solo escucha en `127.0.0.1`, así que no es accesible desde otros equipos de la red.
- Guarda predicciones y retroalimentación en SQLite, en el volumen `medpredict-datos`.
- Si la institución lo habilita (`SINCRONIZAR=true`) y hay internet, envía esos registros a `POST /v1/sincronizacion` del servicio en la nube con un token de la instalación. Solo viajan los datos que recibe el modelo, la predicción y el diagnóstico confirmado.
- Cuando hay internet consulta `GET /v1/version` y la interfaz avisa si hay una versión nueva. TI la instala con `docker pull` y conserva la etiqueta anterior para volver atrás si hace falta.

Usa alrededor de 1 GB de RAM y 1.2 GB de disco. Las pruebas de latencia de la compuerta se corren con 2 vCPU justamente para cubrir este caso.

Se usa Docker y no un instalador nativo porque así el artefacto que se probó en CI es el mismo que corre en el computador del médico. Si Docker resulta una barrera para los consultorios, en una fase posterior se evalúa un instalador con PyInstaller.

| # | Supuesto | Implicación |
|---|---|---|
| S24 | El área de TI de la institución puede instalar Docker o Podman y aplicar actualizaciones. | Sin TI no se recomienda el modo local; se usa el modo nube. |
| S25 | El cifrado del disco del computador (BitLocker o FileVault) es responsabilidad de la institución. | Las predicciones locales no tienen identificadores directos, pero siguen siendo datos de salud. |
| S26 | Las instalaciones locales aceptan sincronizar. | Las que no lo hagan no aportan al monitoreo ni al re-entrenamiento, y su desempeño no se puede medir. |

### 6.7 Servicio de predicción

El servicio usa FastAPI con Pydantic y Uvicorn. En las unidades 1 y 2 se usó Flask; FastAPI se prefiere aquí porque valida la entrada a partir de los tipos, responde 422 sin código adicional, publica la documentación OpenAPI en `/docs` y permite tareas en segundo plano, que se usan para el modo sombra y el registro de predicciones.

| Método y ruta | Uso |
|---|---|
| `POST /v1/predicciones` | Predicción para un paciente |
| `POST /v1/retroalimentacion` | El médico confirma o corrige el diagnóstico de una predicción |
| `GET /v1/sintomas?q=` | Buscador de términos HPO en español para la interfaz |
| `GET /v1/modelo` | Versión del modelo, fecha de entrenamiento y model card |
| `GET /v1/version` | Última versión publicada, para las instalaciones locales |
| `POST /v1/sincronizacion` | Recibe registros de las instalaciones locales (solo en la nube) |
| `GET /salud` | Estado del servicio para Cloud Run y los smoke tests |

Ejemplo de petición:

```json
{
  "edad": 34,
  "sexo": "F",
  "sintomas_presentes": ["HP:0001945", "HP:0002315", "HP:0003326", "HP:0012735"],
  "sintomas_ausentes": ["HP:0002013"],
  "temperatura": 38.6,
  "frecuencia_cardiaca": 104
}
```

Los síntomas presentes son fiebre, cefalea, mialgia y tos; el ausente es vómito. Respuesta:

```json
{
  "id_prediccion": "5f2c9a1e-7b1d-4c58-9f0a-2d6e8b3c4a10",
  "version_modelo": "2.3.0",
  "estado": "CONCLUYENTE",
  "candidatas": [
    {
      "codigo": "J11",
      "sistema": "CIE-10",
      "nombre": "Influenza debida a virus no identificado",
      "tipo": "comun",
      "probabilidad": 0.58,
      "supera_umbral": true,
      "sintomas_que_aportan": ["Fiebre", "Mialgia", "Tos"]
    },
    {
      "codigo": "J06",
      "sistema": "CIE-10",
      "nombre": "Infecciones agudas de las vías respiratorias superiores",
      "tipo": "comun",
      "probabilidad": 0.27,
      "supera_umbral": true,
      "sintomas_que_aportan": ["Tos", "Fiebre"]
    }
  ],
  "alerta_huerfana": null
}
```

Las probabilidades no suman 1 porque cada enfermedad tiene su propio clasificador. Cuando hay una alerta, `alerta_huerfana` trae el código ORPHA, el nombre, la probabilidad, los síntomas que coinciden y la recomendación, por ejemplo:

```json
{
  "codigo": "ORPHA:324",
  "nombre": "Enfermedad de Fabry",
  "probabilidad": 0.21,
  "sintomas_coincidentes": ["Acroparestesia", "Angioqueratomas", "Hipohidrosis"],
  "recomendacion": "Remitir a genética clínica"
}
```

Reglas de validación de la petición:

- `edad`: entero entre 0 y 120.
- `sexo`: F, M o I (indeterminado).
- `sintomas_presentes`: entre 1 y 50 códigos con formato `HP:` y 7 dígitos que existan en la versión de HPO del modelo.
- `sintomas_ausentes`: hasta 50 códigos con el mismo formato.
- `temperatura` (34 a 43) y `frecuencia_cardiaca` (30 a 220): opcionales, con los mismos rangos de la validación de datos.
- Cualquier otro campo se rechaza (`extra="forbid"`), así que la API no puede recibir por error un nombre o un documento.

Si algo no cumple, la API responde 422 con el detalle del error.

La interfaz web la sirve el mismo contenedor: un buscador de síntomas en español, la lista de candidatas con barras de probabilidad, los síntomas que aportaron y un botón para confirmar o corregir el diagnóstico cuando el médico lo tenga.

| # | Supuesto | Implicación |
|---|---|---|
| S27 | Se usan las etiquetas en español que publica el proyecto HPO; los términos sin traducción los traduce y valida el líder clínico. | La calidad del buscador depende de la traducción, por eso los términos más buscados se revisan primero. |

## 7. Operación

### 7.1 Uso clínico y retroalimentación

El médico registra los síntomas, recibe las candidatas y decide qué exámenes pedir. La interfaz guarda la lista de sus casos pendientes de confirmar con el `id_prediccion` de cada uno. Cuando tiene el diagnóstico, lo registra con `POST /v1/retroalimentacion`, indicando el código confirmado y si la sugerencia le sirvió.

Esa retroalimentación se usa para medir el desempeño en producción y entra como dato etiquetado al siguiente entrenamiento. La fuente principal de entrenamiento sigue siendo la historia clínica que llega con la ingesta semanal, que incluye pacientes con los que no se usó el modelo.

Existe un riesgo de ciclo: el modelo puede influir en el diagnóstico que después se vuelve su etiqueta. Para detectarlo se mantiene la auditoría aleatoria del 2% ([sección 4.6](#46-etiquetado-y-revisión-clínica)) y se compara el desempeño en casos donde se usó el modelo contra casos de la historia clínica donde no se usó.

### 7.2 Registro de predicciones

Cada predicción guarda el `id_prediccion`, la fecha y hora, la versión del modelo, el seudónimo del médico (o el identificador de la instalación local), las entradas, las candidatas, el estado y la latencia. En la nube se guarda en la tabla `predicciones` de BigQuery, particionada por fecha; en local, en SQLite hasta que se sincroniza.

| # | Supuesto | Implicación |
|---|---|---|
| S28 | Las predicciones se conservan 5 años, salvo que el acuerdo con las IPS diga otra cosa. | Son la evidencia de trazabilidad del dispositivo médico. El costo de almacenamiento en BigQuery para este volumen es bajo. |

### 7.3 Monitoreo

| Capa | Qué se mide | Herramienta | Frecuencia | Alerta | Acción |
|---|---|---|---|---|---|
| Servicio | Latencia p95, errores 5xx, disponibilidad, instancias activas | Cloud Monitoring (métricas nativas de Cloud Run) | Continua | p95 mayor a 500 ms o errores mayores a 1% durante 10 minutos | Revisa el ingeniero de guardia; rollback si coincide con un despliegue |
| Datos de entrada | PSI de edad y sexo, cambio en la frecuencia de cada síntoma (chi cuadrado), síntomas nuevos o no mapeados | Evidently en el DAG `monitoreo_modelo` | Semanal | PSI mayor a 0.2 en una variable clave o más del 10% de los síntomas con cambio significativo | Se investiga la causa; si se sostiene dos semanas, se re-entrena |
| Predicciones | Distribución de la primera candidata, tasa de abstención, tasa de alertas de huérfanas | Evidently y BigQuery | Diaria | Abstención fuera del rango de 5% a 20%, o alertas de huérfanas al doble de lo histórico | Revisión del equipo de ML |
| Desempeño | Top-5 recall con diagnósticos confirmados en ventana de 30 días, ECE, sensibilidad en enfermedades que no se pueden pasar por alto | BigQuery y Evidently | Semanal | Caída de más de 5 puntos frente a la prueba temporal, o ECE mayor a 0.08 | Recalibración o re-entrenamiento |
| Equidad | Sensibilidad por sexo, grupo de edad y región | Fairlearn en el DAG | Mensual | Brecha mayor a 5 puntos | Análisis con el líder clínico y plan de corrección |
| Uso clínico | Tasa de aceptación de las sugerencias, correcciones, médicos activos | Looker Studio | Semanal | Caída de más de 15 puntos en la aceptación | Reunión con los médicos usuarios |
| Instalaciones locales | Versión instalada y fecha de la última sincronización | BigQuery | Semanal | Dos versiones de atraso, o más de 30 días sin sincronizar | Contacto con TI de la institución |

El equipo clínico ve un tablero en Looker Studio sobre BigQuery, que no tiene costo de licencia. Los ingenieros usan los tableros de Cloud Monitoring. Las alertas salen de políticas de Cloud Monitoring y de los callbacks de fallo de Airflow hacia el correo y el canal del equipo. Los reportes HTML de Evidently se guardan en Cloud Storage como evidencia para auditoría.

Se eligió Evidently porque es de código abierto, trae las pruebas de drift listas (PSI, chi cuadrado y otras) y corre como una tarea de Python dentro de Airflow. Vertex AI Model Monitoring solo funciona con endpoints de Vertex AI, y servicios como Arize o WhyLabs implicarían enviar datos de salud a un tercero.

Las métricas de desempeño solo usan predicciones con diagnóstico confirmado, que llegan con 2 a 6 semanas de retraso (S3). Mientras tanto, el drift de entrada y la tasa de aceptación sirven como señales tempranas.

### 7.4 Re-entrenamiento

| Disparador | Qué se hace | Quién aprueba |
|---|---|---|
| Calendario trimestral | Re-entrenamiento completo de las dos ramas con la ventana de datos más reciente | Compuerta y líder clínico |
| Versión nueva de HPO u Orphadata (mensual) | Se actualiza la base de conocimiento y se corre el benchmark de huérfanas; la rama común no se re-entrena | Compuerta y líder de ML |
| Drift sostenido dos semanas | Re-entrenamiento con los datos recientes | Compuerta y líder clínico |
| Caída de desempeño o de calibración | Recalibración si solo falla el ECE; re-entrenamiento completo si cae el recall | Compuerta y líder clínico |
| Una huérfana llega a 20 casos confirmados | Pasa al nivel 2 de la rama de huérfanas | Compuerta y líder clínico |
| Una enfermedad común nueva entra al top 150 | Se entrena su clasificador binario | Compuerta y líder clínico |

Todos los disparadores ejecutan el DAG `entrenamiento`:

```mermaid
flowchart TB
    subgraph datos["Preparación de datos"]
        direction LR
        a[extraer_snapshot] --> b[validar] --> c[construir_features] --> d[versionar_dvc]
    end
    subgraph modelos["Entrenamiento y compuerta"]
        direction LR
        e1[entrenar_comun] --> f[combinar]
        e2[entrenar_huerfanas] --> f
        f --> g[evaluar] --> h{compuerta}
        h -->|cumple| i[registrar_challenger] --> j[abrir_pr_promocion]
        h -->|no cumple| k[notificar_equipo]
    end
    datos --> modelos
```

Ningún modelo llega a producción sin aprobación humana. El re-entrenamiento es automático hasta el PR de promoción; desde ahí sigue el camino de la [sección 6.4](#64-despliegue-continuo).

## 8. Orquestación

| DAG | Frecuencia | Qué hace |
|---|---|---|
| `ingesta_hce` | Semanal | Importa la exportación FHIR, desidentifica, exporta a BigQuery y valida el lote |
| `actualizar_conocimiento` | Mensual | Descarga HPO, Orphadata y phenopacket-store, los valida, los versiona con DVC y corre el benchmark de huérfanas |
| `entrenamiento` | Trimestral o por disparador | Ver [sección 7.4](#74-re-entrenamiento) |
| `monitoreo_modelo` | Diario y semanal | Reportes de Evidently, métricas de desempeño y equidad, y alertas |
| `retroalimentacion` | Diario | Une la retroalimentación con las predicciones y arma la cola de Label Studio |

Airflow corre en una VM de Compute Engine (e2-standard-2) con el docker compose oficial y el LocalExecutor. Su base de metadatos está en la misma instancia de Cloud SQL que usa MLflow, en una base de datos aparte. Las tareas pesadas no corren en la VM: se lanzan como Cloud Run Jobs con `CloudRunExecuteJobOperator`, así que la VM puede ser pequeña. Los DAGs viven en la carpeta `dags/` del monorepo y CI los despliega al hacer merge. Cada tarea tiene 3 reintentos con espera exponencial y, si falla, avisa al canal del equipo.

Se eligió Airflow porque los DAGs son Python que se revisa en PR, trae programación, reintentos, historial, re-ejecución de fechas pasadas y operadores para GCP, y es la herramienta que propone el repositorio de ejemplo del curso. Un cron no da dependencias entre tareas, reintentos ni historial.

| # | Supuesto | Implicación |
|---|---|---|
| S29 | Airflow en una sola VM no es de alta disponibilidad. | Si la VM falla, los procesos por lotes se retrasan, pero el servicio de predicción no se afecta. Terraform la recrea y los DAGs se ponen al día solos. |

## 9. Infraestructura, seguridad y cumplimiento

### Proyectos de GCP

| Proyecto | Contenido | Acceso |
|---|---|---|
| `medpredict-datos-restringido` | Bucket de aterrizaje, FHIR stores, desidentificación y Label Studio | Ingeniero de datos y cuentas de servicio, dentro de un perímetro de VPC Service Controls |
| `medpredict-ml` | BigQuery (capas curadas), remoto de DVC, MLflow, Airflow y Cloud Run Jobs | Equipo de ML |
| `medpredict-staging` | Servicio de staging | Equipo y CI |
| `medpredict-prod` | Servicio de producción, balanceador, Cloud Armor, Identity Platform y predicciones en BigQuery | CI para desplegar; el equipo solo con lectura |

Toda la infraestructura está en `infra/terraform`, con el estado en un bucket de Cloud Storage con versionado. Los cambios entran por PR con el `plan` comentado, así que nadie crea recursos a mano.

### Controles de seguridad

- Cuentas de servicio por componente con los permisos mínimos.
- Workload Identity Federation para GitHub Actions, sin llaves de larga duración.
- Secretos (llave del seudónimo, contraseñas de base de datos, tokens de sincronización) en Secret Manager, nunca en el código.
- Cifrado en reposo por defecto de Google Cloud, con llaves propias (CMEK) si una IPS lo exige, y TLS en tránsito.
- VPC Service Controls alrededor del proyecto restringido para evitar que los datos salgan.
- Logs de auditoría de acceso a datos activados en BigQuery, Cloud Storage y Cloud Healthcare API.
- Contenedores con imagen mínima, usuario sin privilegios, escaneo con Trivy y firma con cosign.
- La API exige autenticación, valida toda entrada, rechaza campos desconocidos, limita la tasa de peticiones con Cloud Armor y no escribe datos personales en los logs.
- En modo local el servicio solo escucha en `127.0.0.1`.

### Cumplimiento

| Norma | Qué exige | Cómo se cumple |
|---|---|---|
| Ley 1581 de 2012 y Decreto 1377 de 2013 | Autorización, finalidad y seguridad para datos sensibles | Acuerdos de uso con las IPS, seudonimización, mínimo de datos necesario y auditoría de accesos |
| Resolución 1995 de 1999 | Reserva de la historia clínica | Los datos identificados nunca salen del proyecto restringido |
| Ley 1392 de 2010 | Definición y registro de enfermedades huérfanas | El alcance de la rama de huérfanas sigue el listado oficial del Ministerio de Salud |
| Decreto 4725 de 2005 (INVIMA) | Registro sanitario y vigilancia de dispositivos médicos | Trazabilidad completa, model card por versión, gestión de cambios por PR y reporte de incidentes |

La trazabilidad funciona así: cada predicción guarda la versión del modelo; la versión apunta a una corrida de MLflow; la corrida guarda el commit y el hash de DVC; el hash identifica el snapshot de datos, y el snapshot se construyó a partir de lotes de ingesta con su reporte de calidad. Con eso se puede responder, para cualquier predicción, con qué código y con qué datos se produjo.

## 10. Organización del código y pruebas

| Ruta | Contenido |
|---|---|
| `src/medpredict/datos` | Ingesta y esquemas de validación |
| `src/medpredict/features` | Paquete compartido de features |
| `src/medpredict/entrenamiento` | Ramas, calibración, combinación, evaluación y compuerta |
| `src/medpredict/servicio` | API e interfaz web |
| `src/medpredict/monitoreo` | Reportes de drift, desempeño y equidad |
| `dags/` | DAGs de Airflow |
| `configs/` | Configuración de entrenamiento y umbrales |
| `datos/` | Archivos `.dvc` |
| `infra/terraform/` | Infraestructura |
| `docker/` | Dockerfiles de entrenamiento y de servicio |
| `tests/` | Pruebas |
| `modelo.lock` | Versión del modelo en producción |
| `.github/workflows/` | CI/CD |

| Tipo de prueba | Qué verifica | Dónde corre |
|---|---|---|
| Unitarias | Funciones de features, validación y combinación | CI en cada PR |
| Paridad de features | Mismo vector en el camino de entrenamiento y en la API | CI en cada PR |
| Datos | Esquemas de Pandera | CI con Synthea y Airflow con cada lote real |
| Comportamiento y golden set | Invariancia, dirección y casos esperados | CI y compuerta |
| Contrato de la API | Respuestas 200 y 422 y esquema OpenAPI | CI en cada PR |
| Entrenamiento corto | El pipeline corre de punta a punta con Synthea | CI cuando cambia el código de entrenamiento |
| Carga | Latencia p95 con 50 usuarios concurrentes (Locust) | Staging, en cada despliegue |
| Smoke | `/salud` y una predicción conocida | Staging y producción, después de desplegar |

La cobertura mínima del paquete es 80%, y CI falla si baja de ese valor.

## 11. Equipo y responsabilidades

| Rol | Dedicación | Responsabilidades |
|---|---|---|
| Ingeniero de datos | Tiempo completo | Ingesta, desidentificación, validación, BigQuery y DAGs de datos |
| Ingenieros de ML (2) | Tiempo completo | Features, ramas, evaluación, MLflow y model card |
| Ingeniero de MLOps | Tiempo completo | CI/CD, Terraform, Cloud Run, monitoreo y guardia |
| Líder clínico (internista o genetista) | Medio tiempo | Alcance, mapeos, umbrales, revisión de etiquetas y aprobación de modelos |
| Médicos revisores (3 a 5) | 4 horas al mes | Etiquetado en Label Studio y grupo piloto del canario |
| Oficial de protección de datos de cada IPS | Según se necesite | Acuerdos de uso de datos y auditorías |

## 12. Plan de implementación

| Fase | Duración | Entregables | Criterio de salida |
|---|---|---|---|
| 0. Bases | 4 semanas | Proyectos de GCP con Terraform, monorepo con CI, MLflow, Airflow e ingesta con datos de Synthea | El pipeline corre de punta a punta con datos sintéticos |
| 1. Datos reales y primer modelo | 8 semanas | Ingesta de la IPS aliada, validación, rama común, rama de huérfanas en nivel 0 y compuerta | Primer challenger que pasa la compuerta |
| 2. Piloto | 8 semanas | Despliegue en sombra y canario, monitoreo y retroalimentación | Las métricas en sombra cumplen la compuerta y no hay incidentes |
| 3. Producción y modo local | 4 semanas | Despliegue general en la nube, imagen local firmada y sincronización | Modo local instalado en dos consultorios piloto |
| 4. Extensiones | Continua | NLP sobre notas, integración con CDS Hooks y resultados de laboratorio | Según la priorización del líder clínico |

## 13. Costos estimados

Costo mensual aproximado de la infraestructura en la nube, con precios de lista de Google Cloud en dólares:

| Componente | USD al mes |
|---|---|
| Cloud Run de producción (una instancia mínima) y staging | 30 a 60 |
| Cloud Load Balancing y Cloud Armor | 25 a 35 |
| Cloud SQL (PostgreSQL pequeño para MLflow y Airflow) | 30 a 40 |
| VM de Airflow (e2-standard-2) | 50 a 60 |
| VM de Label Studio en el proyecto restringido (e2-small) | 15 |
| Cloud Healthcare API | 5 a 20 |
| BigQuery, Cloud Storage y Cloud Logging | 10 a 30 |
| Cloud Run Jobs de entrenamiento | Menos de 10 |
| Total | 180 a 270 |

El modo local no tiene costo de nube por médico, solo el de distribución y soporte. El costo dominante del proyecto es el del equipo. Estos valores se recalculan con la calculadora de precios de Google Cloud antes de aprobar el presupuesto.

## 14. Riesgos

| Riesgo | Supuesto relacionado | Mitigación |
|---|---|---|
| No se firma el acuerdo de datos con la IPS | S1 | Arrancar con la rama de huérfanas y datos públicos, y desarrollar con Synthea |
| Las anotaciones de HPO no representan a la población colombiana | S19 | Validar con casos locales y del SIVIGILA, y medir por región |
| El modelo influye en el diagnóstico que luego es su etiqueta | S4 | Auditoría aleatoria del 2% y comparación con casos donde no se usó el modelo |
| Los médicos dejan de registrar la retroalimentación | S4 | Las métricas también se calculan con la historia clínica de la ingesta; integración con CDS Hooks en la fase 4 |
| Instalaciones locales desactualizadas o sin sincronizar | S24, S26 | Aviso en la interfaz, monitoreo de versiones y contacto con TI |
| Una versión nueva de HPO cambia términos usados por el modelo | S2 | Conocimiento versionado con DVC y benchmark antes de actualizar |
| El INVIMA exige requisitos adicionales para el registro | Restricciones | Trazabilidad y documentación desde el diseño, y gestión de cambios por PR |
| Fuga de datos | S13 | Seudonimización, perímetro de VPC Service Controls, permisos mínimos y auditoría |

## 15. Referencias

- Propuesta de la semana 1: <https://github.com/santiagobarrazas/pipelines-mlops-docker>
- Repositorio de ejemplo del curso: <https://github.com/avila196/mlops-sample>
- Human Phenotype Ontology: <https://hpo.jax.org>
- Orphadata: <https://www.orphadata.com>
- phenopacket-store: <https://github.com/monarch-initiative/phenopacket-store>
- pyhpo: <https://github.com/Centogene/pyhpo>
- Synthea: <https://synthetichealth.github.io/synthea/>
- Cloud Healthcare API, desidentificación: <https://cloud.google.com/healthcare-api/docs/concepts/de-identification>
- Cloud Run: <https://cloud.google.com/run/docs>
- MLflow: <https://mlflow.org/docs/latest/>
- DVC: <https://dvc.org/doc>
- Apache Airflow: <https://airflow.apache.org/docs/>
- Evidently: <https://docs.evidentlyai.com>
- Fairlearn: <https://fairlearn.org>
- Pandera: <https://pandera.readthedocs.io>
- Label Studio: <https://labelstud.io>
- CDS Hooks: <https://cds-hooks.org>
- Köhler S. et al. Clinical diagnostics in human genetics with semantic similarity searches in ontologies. American Journal of Human Genetics, 2009.
