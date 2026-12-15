🎗️ ML Multimodal para la Prevención y Detección Temprana del Cáncer Maligno 🎗️

Pipeline de Ingeniería de Datos y Deep Learning Multimodal construido sobre Databricks Lakehouse, Delta Lake y PyTorch. El proyecto transforma registros clínicos heterogéneos, biomarcadores oncológicos e informes radiológicos de resonancia magnética (MRI) en tensores estructurados para estimar el riesgo de malignidad y apoyar la detección temprana.

Arquitectura Lakehouse AI (Medallion + Tensores):
El flujo integra ingeniería de datos gobernada con procesamiento de tensores en una arquitectura de tres capas:

[Matriz Clínica Cruda (TCIA)] ──► (Transposición & Pandas/Spark) ──► [BRONZE: bronze_breast_dx]
                                                                              │
                                                        (Normalización Biomarcadores + NLP Prep)
                                                                              ▼
                                                                   [SILVER: silver_breast_dx_clean]
                                                                              │
                                                    ┌─────────────────────────┴─────────────────────────┐
                                                    ▼                                                   ▼
                                     [Tensor Tabular (Biomarcadores)]                    [Tensor Texto (TF-IDF MRI)]
                                     (ER, PR, HER2, Escala BI-RADS)                      (Hallazgos Radiológicos)
                                                    │                                                   │
                                                    └─────────────────────────┬─────────────────────────┘
                                                                              ▼
                                                            [Red Neuronal Multimodal (PyTorch)]
                                                                              │
                                                                              ▼
                                                             [GOLD: gold_breast_dx_predictions]

Etapas del Pipeline:

1. Capa Bronze (bronze_breast_dx):
	• Ingesta de datos clínicos del estudio abierto Breast-Diagnosis (The Cancer Imaging Archive - TCIA).
	• Reestructuración y transposición de matrices clínicas (conversión de pacientes en filas y variables diagnósticas en columnas) persistidas en formato Delta Lake.
2. Capa Silver (silver_breast_dx_clean):
	• Estandarización de biomarcadores inmunohistoquímicos (ER, PR, HER2) y extracción numérica segura (try_cast) de la escala radiológica BI-RADS.
	• Generación de etiquetas clínicas (target_malignant) y consolidación narrativa de los informes de resonancia magnética (MRI Impression).
3. Tensorización y Modelado Multimodal (PyTorch):
	• Rama Tabular: Escalado estándar (StandardScaler) de biomarcadores y BI-RADS convertidos a tensores torch.float32.
	• Rama de Lenguaje Natural (NLP): Vectorización de hallazgos radiológicos (TfidfVectorizer) transformados en tensores densos.
	• Fusión de Tensores: Arquitectura neuronal de doble entrada (ModeloOncologicoMultimodal) que concatena ambas representaciones latentes para calcular la probabilidad de malignidad (BCELoss + optimizador Adam).
4. Capa Gold (gold_breast_dx_predictions):
	• Almacenamiento de las inferencias y probabilidades del modelo en Unity Catalog, listas para consumo analítico y auditoría clínica.

Resultados y Hallazgos Destacados

• Convergencia del entrenamiento: Reducción consistente de la función de pérdida (BCELoss) desde 0.3957 hasta 0.1019 en 50 épocas.
• Detección de discordancias clínicas: En casos con etiquetas textuales ambiguas (ej. "stromal hyperplasia no CA"), la fusión de tensores de biomarcadores e imagenología permitió al modelo asignar una probabilidad baja (0.1607), demostrando utilidad como sistema de segunda lectura y control de calidad clínica.

Consideraciones Técnicas y Próximos Pasos:

Este proyecto constituye una prueba de concepto (PoC) de arquitectura Lakehouse AI:
• Prevención de Fuga de Datos (Data Leakage): Para su despliegue en un entorno estrictamente preventivo previo a la biopsia, se proyecta filtrar menciones post-biopsia dentro de los reportes de MRI.
• Evolución de la arquitectura: Incorporación de embeddings clínicos preentrenados (BioClinicalBERT) y una tercera rama convolucional 3D para integrar directamente las imágenes DICOM del estudio.

Stack Tecnológico:

• Plataforma & Gobernanza: Databricks (Serverless Compute), Unity Catalog, Delta Lake.
• Ingeniería de Datos: Apache Spark (PySpark), Spark SQL, Pandas.
• Deep Learning & Tensorización: PyTorch (torch.nn), Scikit-Learn (StandardScaler, TfidfVectorizer).
