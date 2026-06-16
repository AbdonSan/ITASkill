# GUÍA COMPLETA: POWER BI, PYTHON, LLMs Y ROADMAPS MICROSOFT
**Versión 2026 - Guía para equipo comercial**

---

## TABLA DE CONTENIDOS
1. [POWER BI - Guía Comercial](#power-bi---guía-comercial)
2. [PYTHON PARA DATOS Y AI](#python-para-datos-y-ai)
3. [MODELOS LLM - Identificación y Venta](#modelos-llm---identificación-y-venta)
4. [CURSOS MICROSOFT 2026](#cursos-microsoft-2026)
5. [ROADMAPS DE APRENDIZAJE MICROSOFT](#roadmaps-de-aprendizaje-microsoft)

---

---

# POWER BI - GUÍA COMERCIAL

## ¿QUÉ ES POWER BI?

**Power BI** es una herramienta de Business Intelligence (BI) de Microsoft que convierte datos en visualizaciones interactivas. Es lo que permite que un contador entienda datos complejos en 10 segundos.

**NO es:**
- Una base de datos (aunque puede conectar a cualquiera)
- Un sistema de automatización (aunque puede automatizar reportes)
- Sustituto de Excel (aunque lo supera)

**SÍ es:**
- Herramienta de visualización de datos
- Dashboard interactivo
- Reportería en tiempo real
- Análisis exploratorio

---

## CUANDO UN CLIENTE DICE "POWER BI"

### PREGUNTAS CLAVE PARA ENTENDER EL NIVEL

Cuando alguien pregunta por Power BI, pregunta ESTO:

#### **Nivel 1: PRINCIPIANTE (Usuarios de negocio)**
**Señales:**
- "Quiero hacer reportes desde mis datos"
- "Mi Excel está muy lento"
- "Necesito que mi jefe vea datos en tiempo real"
- "Queremos un dashboard"

**Qué necesitan:**
- Power BI Desktop (gratis)
- Capacitación en visualización básica
- Conexión a datos (Excel, SQL, etc.)
- Publicar en Power BI Service (necesita licencia)

**Curso ideal:** PL-300T00 (3 días) o empezar con curso básico

**Inversión:** Bajo (solo tiempo + licencia Power BI Service ~$10/mes por usuario)

---

#### **Nivel 2: INTERMEDIO (Analistas)**
**Señales:**
- "Necesito modeling de datos avanzado"
- "Debo conectar múltiples fuentes"
- "Necesito DAX para cálculos"
- "Power Query para transformar datos"
- "Seguridad de datos por usuario"

**Qué necesitan:**
- Power BI Desktop (construcción)
- Power BI Service (publicación)
- Entender datos + ETL (extraer, transformar, cargar)
- Lenguaje DAX (lenguaje de fórmulas Power BI)
- Power Query (transformación de datos)

**Curso ideal:** PL-300T00 (Design and manage analytics solutions using Power BI) - 3 días

**Requisitos previos:**
- Entender bases de datos SQL
- Familiaridad con Excel pivot tables
- Lógica de datos

**Investiga:**
- ¿Saben SQL? Si no → necesitan DP-080T00 (Transact-SQL basics)
- ¿Entienden datos? Si no → necesitan analytics basics

---

#### **Nivel 3: AVANZADO (Arquitectos de BI)**
**Señales:**
- "Necesito arquitectura de BI empresarial"
- "Integramos Power BI con Microsoft Fabric"
- "Automated refresh, datos en tiempo real"
- "Seguridad row-level (RLS) compleja"
- "Aplicación embebida en nuestra app"
- "Scala de 100+ usuarios"

**Qué necesitan:**
- Todo lo de Nivel 2 +
- Microsoft Fabric (unificación de datos)
- Data Lake (almacenamiento masivo)
- Pipelines de datos automatizados
- Gobernanza de datos
- Integración con Azure

**Curso ideal:**
1. PL-300T00 (Power BI - 3 días)
2. DP-600T00 (Microsoft Fabric - 4 días)
3. DP-700T00 (Data Engineering con Fabric - 4 días)
4. Opcional: Certificaciones Azure (AZ-104, AZ-305)

---

### MATRIZ DE EVALUACIÓN POWER BI

Cuando te pregunten, haz estas preguntas:

```
EVALUACIÓN DE CLIENTE POWER BI:

1. ¿Cuánta experiencia tiene con datos?
   [ ] Principiante (Excel básico)
   [ ] Intermedio (Excel avanzado, SQL básico)
   [ ] Avanzado (SQL, bases de datos)
   [ ] Experto (Data warehouse, BI)

2. ¿Qué volumen de datos?
   [ ] < 1 GB (Excel es suficiente)
   [ ] 1-100 GB (Power BI Desktop suficiente)
   [ ] > 100 GB (necesita Fabric + Azure)

3. ¿Cuántos usuarios acceden?
   [ ] 1-5 (licencia pro $10/mes suficiente)
   [ ] 5-50 (modelo premium)
   [ ] > 50 (arquitectura empresarial)

4. ¿Velocidad de datos?
   [ ] Diaria (refresh diario)
   [ ] Horaria (refresh cada hora)
   [ ] Tiempo real (streaming)

5. ¿Dónde están los datos?
   [ ] Excel (fácil)
   [ ] SQL Server (integración fácil)
   [ ] Múltiples fuentes (complejo)
   [ ] Data Lake / Cloud (muy complejo)
```

---

## POWER BI + MICROSOFT FABRIC

### ¿QUÉ ES MICROSOFT FABRIC?

**Fabric** es la nueva "suite unificada" de Microsoft que integra:
- Power BI (visualización)
- Data Lake (almacenamiento)
- Data Factory (pipelines)
- Databricks (machine learning)
- Real-Time Intelligence
- SQL Analytics

**Antes (viejo):**
- Datos en SQL Server
- ETL con Integration Services
- Almacenamiento en Data Warehouse
- Análisis con Analysis Services
- Visualización con Power BI

**Ahora (Fabric moderno):**
- Todo en un lugar (Fabric)
- Integración automática
- Scalabilidad infinita
- ML integrado

**Cuándo vender Fabric:**
- Cliente tiene > 1 TB de datos
- Necesita machine learning
- Quiere arquitectura moderna
- Múltiples herramientas de análisis

**Cursos Fabric:**
- DP-600T00: Implement analytics solutions using Microsoft Fabric (4 días)
- DP-700T00: Implement data engineering solutions using Microsoft Fabric (4 días)

---

## POWER BI + SQL SERVER / T-SQL

### LA CONEXIÓN CRÍTICA

Power BI SIN SQL es como tener un coche sin gasolina. Necesitas entender:

**¿Por qué SQL?**
- Power BI extrae datos
- SQL gestiona los datos
- T-SQL es el dialecto de SQL Server
- Power BI se conecta a SQL y EXTRAE datos

**Workflow típico:**
```
1. Datos en SQL Server
   ↓
2. Power BI conecta vía T-SQL query
   ↓
3. Extrae y transforma en Power Query
   ↓
4. Carga en modelo Power BI
   ↓
5. Crea visualizaciones
```

**Qué necesita saber:**
- SELECT básico (traer columnas)
- WHERE (filtrar)
- JOINs (relacionar tablas)
- GROUP BY (agregaciones)
- Funciones de SQL Server

**Curso para esto:**
- DP-080T00: Query and modify data with Transact-SQL (2 días)

**Pregunta a cliente:**
- ¿Saben escribir queries SQL? 
  - NO → necesitan DP-080T00 primero
  - SÍ → van directo a PL-300T00

---

## POWER BI + DATA LAKE

### ARQUITECTURA MODERNA

**Data Lake** es donde viven tus datos sin procesar:
- Almacenamientos masivos (terabytes)
- Barato (vs tradicional)
- Escalable infinito
- Integrado con Azure

**Flujo Data Lake → Power BI:**
```
Data Lake (Azure Data Lake Storage)
        ↓
   Fabric / Azure Data Factory (transformación)
        ↓
   SQL Database (datos limpios)
        ↓
   Power BI (visualización)
```

**Cuándo necesitan esto:**
- > 500 GB datos
- Datos de múltiples sistemas
- Necesitan histórico (data warehouse)
- Análisis complejo

**Cursos:**
1. DP-700T00: Data Engineering con Fabric (4 días) - **RECOMENDADO**
2. DP-750T00: Data Engineering con Azure Databricks (4 días)
3. AZ-305T00: Diseñar infraestructura Azure (4 días)

---

## STACK POWER BI TÍPICO

### PEQUEÑA EMPRESA (< 10 usuarios)
```
Excel / SQL Server
        ↓
Power BI Desktop
        ↓
Power BI Service (cloud)
        ↓
Licencia: ~$10/mes por usuario
Costo: $100-200/mes
```

### MEDIANA EMPRESA (10-100 usuarios)
```
SQL Server + Excel
        ↓
Power BI Desktop (desarrollo)
        ↓
Power BI Service Premium
        ↓
Licencia: $5,000/mes
+ Ingeniero BI (salary)
```

### EMPRESA GRANDE (> 100 usuarios)
```
SQL Server / Oracle / SAP
        ↓
Azure Data Lake / Fabric
        ↓
Data Factory (ETL)
        ↓
Power BI + Analytics
        ↓
Licencia: Enterprise
+ BI Team (5-10 personas)
```

---

## RESUMEN POWER BI PARA COMERCIALES

### PREGUNTAS ESTÁNDAR

**P: "¿Necesito saber SQL para Power BI?"**
R: No para visualizar, SÍ para análisis serio. Si tu cliente solo quiere dashboards simples → no. Si quiere cosas complejas → sí.

**P: "¿Power BI vs Tableau vs Looker?"**
R: 
- Power BI: mejor integración Microsoft, más barato
- Tableau: mejor UX, más caro
- Looker: mejor para Google Cloud
→ Power BI gana si usas Excel/SQL Server

**P: "¿Qué curso recomendamos?"**
R:
- Principiante: Buscar youtube "Power BI basics" (gratuito)
- Profesional: PL-300T00 (3 días, $$$)
- Arquitecto: DP-600T00 + DP-700T00 (8 días)

**P: "¿Cuánto cuesta?"**
R:
- Software: $10-5000/mes (según escala)
- Capacitación: $1000-10000 (cursos)
- Implementación: $10,000-100,000 (consulting)

---

---

# PYTHON PARA DATOS Y AI

## LOS 4 USOS DE PYTHON

### 1. ANÁLISIS DE DATOS (Data Analysis)

**¿Qué es?**
Explorar, entender y resumir datos para responder preguntas

**Típico:**
- "¿Cuál es nuestro cliente promedio?"
- "¿Qué mes fue mejor?"
- "¿Qué patrón ves en ventas?"

**Librerías:**
- **Pandas:** Manipular datos (Excel en esteroides)
- **NumPy:** Números y cálculos matemáticos
- **Matplotlib / Seaborn:** Gráficos
- **SciPy:** Estadística avanzada

**Código típico:**
```python
import pandas as pd
import matplotlib.pyplot as plt

# Cargar datos
df = pd.read_csv('ventas.csv')

# Análisis
promedio = df['monto'].mean()
por_mes = df.groupby('mes')['monto'].sum()

# Visualizar
plt.plot(por_mes)
plt.show()
```

**¿Cuándo venderlo?**
- Cliente tiene datos sin procesar
- Necesita reportes exploratorios
- Presupuesto limitado (es gratis)

**Nivel:** Intermedio
**Tiempo aprendizaje:** 2-4 semanas

---

### 2. INGENIERÍA DE DATOS (Data Engineering)

**¿Qué es?**
Construir pipelines que extraen, transforman y cargan datos automáticamente

**Típico:**
- Extraer datos de 10 sistemas diferentes
- Limpiar y transformar
- Cargar en data warehouse
- Ejecutar cada noche automáticamente

**Librerías:**
- **Apache Airflow:** Orquestar pipelines
- **Apache Spark:** Procesar big data
- **SQLAlchemy:** Conectar a bases de datos
- **Pandas:** Transformar datos

**Código típico:**
```python
from airflow import DAG
from airflow.operators.python_operator import PythonOperator
from datetime import datetime

def extract_data():
    # Extrae de SQL Server
    pass

def transform_data():
    # Limpia datos
    pass

def load_data():
    # Carga a warehouse
    pass

# Ejecutar pipeline
dag = DAG('ventas_pipeline', start_date=datetime(2026, 1, 1))
t1 = PythonOperator(task_id='extract', python_callable=extract_data, dag=dag)
t2 = PythonOperator(task_id='transform', python_callable=transform_data, dag=dag)
t3 = PythonOperator(task_id='load', python_callable=load_data, dag=dag)

t1 >> t2 >> t3  # Ejecuta en orden
```

**¿Cuándo venderlo?**
- Cliente tiene múltiples fuentes de datos
- Necesita datos actualizados automáticamente
- Grandes volúmenes (> 100 GB)

**Nivel:** Avanzado
**Tiempo aprendizaje:** 2-3 meses
**Salary típico:** $100k-$150k

---

### 3. MACHINE LEARNING (ML)

**¿Qué es?**
Entrenar modelos para hacer predicciones automáticas

**Tipos de ML:**

#### **Supervised Learning (Aprendizaje Supervisado)**
Tienes datos históricos + respuestas. Entrenar modelo para predecir futuro.

**Ejemplos:**
- Predecir si cliente cancelará suscripción (churn prediction)
- Predecir precio de casa
- Detectar fraude crediticio
- Predecir demanda de producto

**Librerías:**
- **Scikit-learn:** Modelos clásicos (regresión, árboles, clasificación)
- **XGBoost / LightGBM:** Modelos avanzados muy precisos
- **Statsmodels:** Series de tiempo

```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split

# Datos históricos
X = df[['edad', 'ingresos', 'meses_cliente']]  # Características
y = df['cancelo']  # Respuesta (sí/no)

# Dividir en entrenamiento y prueba
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)

# Entrenar modelo
modelo = RandomForestClassifier()
modelo.fit(X_train, y_train)

# Predecir
prediccion = modelo.predict(X_test)
accuracy = modelo.score(X_test, y_test)  # 85% correcto
```

#### **Unsupervised Learning (Sin supervisión)**
Tienes datos, pero NO tienes respuestas. Encontrar patrones.

**Ejemplos:**
- Segmentar clientes (clusters)
- Detección de anomalías
- Recomendaciones (Netflix)
- Reducir dimensionalidad de datos

```python
from sklearn.cluster import KMeans

# Clustering de clientes
modelo = KMeans(n_clusters=3)  # 3 segmentos
clusters = modelo.fit_predict(df[['ingresos', 'edad']])

# Ahora tenemos: cliente 1 → segmento A, cliente 2 → segmento B, etc.
```

#### **Deep Learning / Neural Networks**
Redes neuronales para problemas complejos

**Librerías:**
- **TensorFlow / Keras:** Deep learning
- **PyTorch:** Deep learning (preferred by researchers)

**Usar cuando:**
- Imágenes (CV)
- Texto complejo (NLP)
- Series de tiempo complejas
- Datos no estructurados

**¿Cuándo venderlo?**
- Cliente tiene 10k+ registros históricos
- Predicción criticial para el negocio
- ROI claro (predecir churn = ahorrar dinero)

**Nivel:** Muy Avanzado
**Tiempo aprendizaje:** 3-6 meses
**Salary típico:** $120k-$200k

**PERO:**
- 80% de ML projects fallan en empresas (no es magic)
- Necesitas calidad de datos (garbage in = garbage out)
- Requiere científico de datos dedicado

---

### 4. DEEP LEARNING / GENERATIVE AI

**¿Qué es?**
Redes neuronales profundas que aprenden patrones complejos

**Aplicaciones modernas (2026):**

#### **NLP (Natural Language Processing)**
Procesar texto, entender lenguaje natural

```python
from transformers import pipeline

# Usar modelo preentrenado
classifier = pipeline("sentiment-analysis")
resultado = classifier("Este producto es genial")
# Output: positive, confidence 95%
```

**Casos de uso:**
- Sentiment analysis (¿cliente feliz o enojado?)
- Clasificación automática de emails
- Resúmenes automáticos
- Traducción
- Chatbots

#### **Computer Vision (CV)**
Procesar imágenes y video

```python
from transformers import pipeline

# Detectar objetos en imagen
detector = pipeline("object-detection")
resultados = detector("imagen.jpg")
# Output: [{'label': 'person', 'score': 0.98, 'box': {...}}, ...]
```

**Casos de uso:**
- Reconocimiento facial
- Detección de defectos (manufacturing)
- Clasificación de imágenes médicas
- Análisis de documentos (OCR)

#### **Generative AI (LLMs)**
Ver sección abajo

**Librerías:**
- **Hugging Face Transformers:** Modelos preentrenados
- **OpenAI API:** GPT-4 via API
- **Anthropic Claude API:** Claude
- **LangChain:** Framework para LLM apps

---

## CUÁNDO UN CLIENTE PREGUNTA "PYTHON"

### IDENTIFICAR QUÉ NECESITAN

**Cliente dice:** "Queremos hacer Machine Learning"
**Preguntas tuyas:**
1. ¿Qué quieres predecir?
2. ¿Tienes datos históricos?
3. ¿Cuántos? (1000, 100k, 1M registros?)
4. ¿Qué tan buena debe ser la predicción?
5. ¿Cuál es el ROI si funciona?

**Respuestas típicas:**
- "Predecir si cliente se va" → Churn prediction, ML básico
- "Procesar 1M documentos" → NLP, LLMs
- "Reconocer caras en video" → Computer Vision
- "Generar reportes automáticos" → LLMs + Data analysis

---

## ROADMAP PYTHON PARA DATOS

### Nivel 1: PRINCIPIANTE ANALISTA (6 semanas)
```
1. Python basics (1 semana)
   - Variables, tipos, funciones, loops

2. Pandas (1 semana)
   - Cargar, filtrar, agrupar datos
   - Exportar/importar

3. Análisis descriptivo (1 semana)
   - Media, mediana, desviación estándar
   - Pandas groupby, pivot tables

4. Visualización (1 semana)
   - Matplotlib, Seaborn
   - Gráficos: barras, líneas, scatter

5. SQL + Python (1 semana)
   - Conectar a base de datos
   - Queries desde Python

6. Proyecto final: Análisis exploratorio (1 semana)

Resultado: Puedes explorar datos, crear reportes
Salary: $50k-$70k
```

### Nivel 2: INGENIERO DE DATOS (3 meses)
```
Prerequisito: Nivel 1 +

1. Programación avanzada (2 semanas)
   - POO (clases, objetos)
   - Funciones complejas

2. Git / Versionado (1 semana)

3. Bases de datos avanzadas (2 semanas)
   - Diseño de datos warehouse
   - Optimización de queries

4. Apache Airflow (2 semanas)
   - Pipelines de datos
   - Scheduling y monitoring

5. Spark / Big Data (2 semanas)
   - Procesar terabytes
   - Distributed computing

6. Cloud (AWS/Azure) (2 semanas)
   - S3 / Data Lake
   - Lambda functions

7. Proyectos reales (4 semanas)
   - Construir pipeline end-to-end

Resultado: Puedes construir sistemas de datos
Salary: $90k-$130k
```

### Nivel 3: DATA SCIENTIST / ML ENGINEER (6 meses)
```
Prerequisito: Nivel 2 +

1. Estadística avanzada (3 semanas)
   - Probabilidad
   - Hypothesis testing
   - Distributions

2. Scikit-learn (3 semanas)
   - Regresión
   - Clasificación
   - Clustering

3. Feature Engineering (2 semanas)
   - Seleccionar features
   - Crear nuevas features
   - Normalización

4. Modelo selection (2 semanas)
   - Cross-validation
   - Hyperparameter tuning
   - XGBoost, LightGBM

5. Deep Learning (4 semanas)
   - TensorFlow / PyTorch
   - CNNs, RNNs
   - Transfer learning

6. MLOps (3 semanas)
   - Versionado de modelos
   - Monitoring en producción
   - A/B testing

7. Proyectos (ongoing)

Resultado: Puedes entrenar y desplegar modelos complejos
Salary: $120k-$200k
```

---

## PYTHON EN MICROSOFT STACK

### Azure + Python

Microsoft tiene cursos específicos:

| Curso | Código | Duración | Tema |
|-------|--------|----------|------|
| Develop AI apps on Azure | AI-103T00 | 4 días | Python/AI en Azure |
| Data Engineering con Fabric | DP-700T00 | 4 días | Python + Spark + Fabric |
| Data Engineering con Databricks | DP-750T00 | 4 días | Python + Databricks |

---

---

# MODELOS LLM - IDENTIFICACIÓN Y VENTA

## ¿QUÉ ES UN LLM?

**LLM = Large Language Model** = Red neuronal gigante entrenada con toneladas de texto

**Analógía:** 
- Un diccionario te da palabras
- Un LLM predice la SIGUIENTE palabra basándose en contexto
- Repetir 1000 veces = "conversación inteligente"

**No es magic, es:**
- Aprendizaje estadístico muy complejo
- Biláteres, transformers (arquitectura neural)
- Billones de parámetros (~parameters = "memoria")

**No puede:**
- Pensar como humano
- Entender verdaderamente (simula entender)
- Acceder a internet (salvo con plugins)
- Tener sentimientos reales

---

## MODELOS LLM ACTUALES (2024-2026)

### Categoría 1: MODELOS FRONTIER (Más avanzados, de frontera)

#### **GPT-4o (OpenAI) - $0.03-0.15 por 1k tokens**
**Características:**
- Multimodal (texto, imagen, audio)
- Más inteligente
- Razonamiento complejo
- Conocimiento actualizado (abril 2024)

**Ventajas:**
- Mejor en tareas complejas
- Code generation excelente
- Creative writing
- Razonamiento lógico

**Desventajas:**
- Más caro
- Tasa de limite restrictiva sin plan
- "Lazy" (no siempre da respuesta completa)

**Cuándo vender:**
- Generación de contenido de calidad
- Code generation complejo
- Análisis profundo
- Reasoning tasks

---

#### **Claude 3.5 Sonnet (Anthropic) - $0.003-0.015 por 1k tokens**
**Características:**
- Análisis muy preciso
- Mejor en lectura de documentos largos
- Código limpio
- Menor hallucination (menos falsas respuestas)

**Ventajas:**
- Más barato que GPT-4
- Mejor para análisis
- Honesto sobre limitaciones
- Mejor para summarization
- 200k context (puede leer libros completos)

**Desventajas:**
- Menos actualizado (enero 2024)
- Menos creative que GPT-4
- Comunidad más pequeña

**Cuándo vender:**
- Análisis de documentos
- Code review
- Summarization
- Presupuesto limitado pero buena calidad

---

#### **Gemini 2.0 Flash (Google) - GRATIS hasta cierto límite, $0.075/1M tokens**
**Características:**
- Multimodal
- Integración Google Workspace
- Análisis de video
- Muy rápido

**Ventajas:**
- Integración Google Suite (Docs, Sheets, Drive)
- Precio muy bajo
- Fast response
- Google AI Studio (free playground)

**Desventajas:**
- Calidad variable (vs GPT-4/Claude)
- Menos documentación
- Comunidad pequeña
- Restricciones de contenido altas

**Cuándo vender:**
- Empresas Google-centric
- Presupuesto muy bajo
- Análisis de video/imagen
- Integración con Google Workspace

---

#### **Llama 3.1 (Meta) - OPEN SOURCE (gratis descargable)**
**Características:**
- Completamente open source
- Puede ejecutar localmente
- No hay costos de API
- 405B parámetros (enorme)

**Ventajas:**
- Costo = $0 (tu infraestructura)
- Privacidad (datos locales)
- Customizable
- Comunidad activa

**Desventajas:**
- Requiere GPU/infraestructura
- Setup complejo
- Rendimiento inferior a GPT-4
- Requires expertise

**Cuándo vender:**
- Cliente preocupado por privacidad
- Datos sensibles
- Presupuesto cero para APIs
- Ingeniería dedicada

---

### Categoría 2: MODELOS ESPECIALIZADOS

#### **Mistral AI - $0.002-0.01 por 1k tokens**
**Bueno para:** Presupuesto muy bajo, respuestas rápidas

#### **Qwen 2.5 (Alibaba) - Gratis/bajo costo**
**Bueno para:** Empresas chinas, integración local

#### **Grok (xAI) - $0.02-0.06 por 1k tokens**
**Bueno para:** Acceso a datos en tiempo real (web), "sarcástico"

#### **PaLM 2 / Bard (Google) - Deprecado, usar Gemini**

---

## CÓMO IDENTIFICAR QUÉS LLM NECESITA EL CLIENTE

### FRAMEWORK DE PREGUNTAS

Cuando cliente dice "Queremos usar AI":

**Pregunta 1: ¿VOLUMEN DE USO?**
- [ ] Bajo (< 1000 llamadas/mes)
  → Claude, Gemini free
- [ ] Medio (1000-1M llamadas/mes)
  → GPT-4, Claude, Mistral
- [ ] Alto (> 1M llamadas/mes)
  → Llama open source, Mistral, o negocia con OpenAI

**Pregunta 2: ¿TIPO DE TAREA?**
- [ ] Chat / Asistente
  → Claude o GPT-4
- [ ] Generación de código
  → GPT-4 > Claude > Gemini
- [ ] Análisis de documentos
  → Claude > GPT-4 (Claude maneja contexto mejor)
- [ ] Clasificación / Tagging
  → Cualquier modelo funciona
- [ ] Imagen/Video
  → GPT-4o, Gemini 2.0, LLava

**Pregunta 3: ¿PRESUPUESTO?**
- [ ] Sin presupuesto APIs
  → Llama 3.1 open source
- [ ] Bajo (< $100/mes)
  → Gemini free, Mistral
- [ ] Medio ($100-$1000/mes)
  → Claude, GPT-4, Mistral
- [ ] Alto (> $1000/mes)
  → GPT-4, Custom models, Fine-tuning

**Pregunta 4: ¿PRIVACIDAD?**
- [ ] Datos públicos
  → Cualquier modelo cloud
- [ ] Datos confidenciales/PII
  → Llama local, Azure OpenAI Service (privado)
- [ ] Regulación (HIPAA, GDPR)
  → Soluciones on-premise o Azure

**Pregunta 5: ¿LATENCY (velocidad)?**
- [ ] Puede esperar 5+ segundos
  → Cualquier modelo
- [ ] Necesita < 2 segundos
  → Mistral, Grok (fast)
- [ ] Necesita < 100ms (real-time)
  → Modelos pequeños, on-premise

---

## MATRIZ DE RECOMENDACIÓN LLM

| Cliente | Recomendación | Costo | Ventaja |
|---------|---------------|-------|---------|
| **Startup, presupuesto bajo** | Gemini free + Mistral | $0-$50/mes | Low cost |
| **Empresa mediana, general** | Claude 3.5 Sonnet | $200-$500/mes | Balance cost/quality |
| **Empresa grande, premium** | GPT-4o + Azure OpenAI | $1000+/mes | Best quality |
| **Preocupado privacidad** | Llama 3.1 self-hosted | $0 APIs + $500-2000 infra | Privacy |
| **Datos muy sensibles (HIPAA)** | Azure OpenAI (on-premise) | $5000+/mes | Compliance |
| **Análisis de documentos** | Claude (200k context) | $200-500/mes | Document analysis |
| **Generación de código** | GPT-4 o Codestral | $300-1000/mes | Code quality |

---

## CONVERSACIÓN CON CLIENTE SOBRE LLMs

### Script de venta:

**Cliente:** "Queremos usar ChatGPT para nuestra app"

**Tú:** "Perfecto, entiendo. Déjame hacerte algunas preguntas para recomendarte la solución ideal:

1. **¿Qué quieres que haga?** (generar contenido, analizar docs, atender clientes, etc.)
2. **¿Cuántos usuarios?** (100, 10,000, 1 millón?)
3. **¿Tus datos es confidencial?** (datos de clientes, financiero, etc.)
4. **¿Cuánto presupuesto tienes?** (no es lo mismo $100 que $10,000/mes)

Basándome en esas respuestas:
- Si datos confidenciales → Azure OpenAI o Llama local
- Si presupuesto bajo → Claude o Gemini
- Si mejor calidad → GPT-4
- Si análisis documentos → Claude
- Si código → GPT-4

¿Quieres que profundice en alguno?"

**Cliente:** "Sí, preferimos algo privado"

**Tú:** "Perfecto, tenemos dos opciones:

**Opción A: Azure OpenAI Service (Recomendado para empresas)**
- API de OpenAI pero hosteado en Azure (datos privados)
- Cumple GDPR/HIPAA
- Costo: similar a OpenAI API
- Setup: 2-3 semanas
- Curso: AZ-104T00 (4 días) + AI-103T00 (4 días)

**Opción B: Self-hosted Llama 3.1 (Máxima privacidad)**
- Ejecutar modelo en tu servidor
- Cero datos enviados afuera
- Costo: infraestructura (GPU)
- Setup: 1-2 meses
- Requiere ML engineer dedicado"

---

## CUÁNDO NO VENDER LLMs

**Rojo bandera = NO recomendar LLM:**

- [ ] "Solo queremos chatbot simple" → Usa bot framework (no LLM)
- [ ] "No tenemos data, solo especulación" → LLM no helps
- [ ] "Necesitamos 100% corrección" → LLM no es apropiado (siempre alucina)
- [ ] "Datos médicos/legal críticos sin revisión" → Legal liability
- [ ] "Presupuesto ultra limitado + alto volumen" → No funciona economically

**Verde = SÍ vender LLM:**
- Generación de contenido (emails, posts, etc.)
- Análisis de documentos (entender textos largos)
- Clasificación / Tagging automático
- Customer support / FAQ automation
- Code generation / Code review
- Summarization de datos largos
- Search/semantic matching
- Personalized recommendations

---

---

# CURSOS MICROSOFT 2026

## RESUMEN GENERAL

Microsoft ofrece **129 cursos** organizados en 6 áreas solución:

| Área | Cantidad | Trend |
|------|----------|-------|
| **Data & AI** | 33 cursos | ⬆️ En explosión (LLMs, ML, Fabric) |
| **Business Applications** | 31 cursos | ➡️ Estable (Power Platform) |
| **Modern Work** | 21 cursos | ⬆️ Creciendo (Copilot, Teams) |
| **Security** | 16 cursos | ⬆️ En demanda |
| **Infrastructure** | 15 cursos | ➡️ Estable |
| **Digital & App Innovation** | 13 cursos | ⬆️ DevOps, Cloud |

---

## ROADMAPS MICROSOFT

### ROADMAP 1: POWER PLATFORM (Power Apps, Power Automate, Power BI)

**Meta:** Crear aplicaciones low-code sin programar

```
┌─────────────────────────────────────────────────────────┐
│            POWER PLATFORM DEVELOPER PATH                 │
└─────────────────────────────────────────────────────────┘

NIVEL 1: INTRODUCCIÓN (1-2 semanas)
└─ PL-900T00: Introduction to Microsoft Power Platform
   - ¿Qué es Power Platform?
   - Casos de uso
   - Requisitos

NIVEL 2: FUNCIONAL (2-4 semanas)
├─ PL-7001: Create Canvas Apps
│  - UI design
│  - Conectar datos
│  - Fórmulas
│
├─ PL-7002: Automate Processes (Power Automate)
│  - Workflows
│  - Triggers and actions
│  - Cloud flows
│
└─ PL-7003: Model-Driven Apps
   - Dataverse
   - Schemas
   - Business logic

NIVEL 3: PROFESIONAL (4-8 semanas)
└─ PL-200T00: Power Platform Functional Consultant
   - Análisis de requerimientos
   - Diseño de soluciones
   - Implementation best practices
   - Exam prep

NIVEL 4: DESARROLLADOR (8-12 semanas)
├─ PL-400T00: Power Platform Developer
│  - C# / .NET
│  - Plugins
│  - Extensiones
│  - APIs
│
├─ PL-500T00: Power Automate RPA
│  - Robotic Process Automation
│  - Desktop flows
│  - Automation avanzada
│
└─ PL-7008: Copilot Studio (NUEVO)
   - Agentes AI
   - Integración con Copilot

NIVEL 5: ARQUITECTO (12+ semanas)
└─ PL-600T00: Power Platform Solution Architect
   - Diseño de soluciones complejas
   - Gobernanza
   - Security
   - Escalabilidad

TIMELINE RECOMENDADO:
┌─────────────┬──────────┬───────────┐
│   Funcional │ Professional │ Developer │
│   1-2 sem   │   2-4 sem    │  4-8 sem  │
└─────────────┴──────────┴───────────┘

CERTIFICACIONES:
✓ PL-900 (Intro)
✓ PL-200 (Functional Consultant)
✓ PL-400 (Developer)
✓ PL-600 (Architect)

SALARY TRAJECTORY:
Funcional: $50-70k
Consultant: $70-100k
Developer: $100-130k
Architect: $130-180k
```

---

### ROADMAP 2: POWER BI & ANALYTICS

**Meta:** Ser experto en Business Intelligence y análisis de datos

```
┌─────────────────────────────────────────────────────────┐
│          POWER BI & ANALYTICS PATH                       │
└─────────────────────────────────────────────────────────┘

PREREQUISITOS (Semanas 1-4):
├─ DP-080T00: Query with T-SQL (2 días)
│  - Necesario: entender SQL
│  - JOINs, GROUP BY, funciones
│  - Queries optimizadas
│
└─ Excel avanzado (autodidacta)
   - Pivot tables
   - VLOOKUP

NIVEL 1: ANALISTA (Semanas 4-10)
└─ PL-300T00: Design and manage analytics solutions
   - Power BI Desktop
   - Modelado de datos (DAX)
   - Visualizaciones
   - Power Query (transformación)
   - Publicar en Power BI Service

NIVEL 2: INGENIERO DE DATOS (Semanas 10-24)
├─ DP-600T00: Implement analytics with Fabric (4 días)
│  - Microsoft Fabric overview
│  - Workspace creation
│  - Data pipelines
│  - Semantic models
│
├─ DP-700T00: Data Engineering with Fabric (4 días)
│  - Lakehouse architecture
│  - ETL pipelines
│  - Spark
│  - Automación
│
└─ DP-601/602/603: Fabric especialización
   - Data Warehouse
   - Lakehouse
   - Real-Time Intelligence

NIVEL 3: DATA SCIENTIST (Semanas 24+)
├─ AI-300T00: Operationalize ML solutions (4 días)
│  - ML lifecycle
│  - Model deployment
│  - Monitoring
│
└─ AI-103T00: Develop AI apps on Azure (4 días)
   - Azure ML
   - Model training
   - MLOps

CERTIFICACIONES:
✓ DP-900 (Data Fundamentals)
✓ PL-300 (Power BI Analyst)
✓ DP-600 (Fabric)
✓ AI-300 (ML Operations)

TIMELINE:
┌──────┬─────────┬─────────────┬──────────┐
│ SQL  │ Power BI│ Fabric/Data │  ML/AI   │
│2 días│ 3 días  │   8 días    │  8 días  │
│      │ + labs  │   + practice│  + proj  │
└──────┴─────────┴─────────────┴──────────┘

TOTAL: 3-4 meses intensivo

SALARY:
Analista: $60-85k
Engineer: $85-120k
Scientist: $120-180k
```

---

### ROADMAP 3: AZURE CLOUD ENGINEERING

**Meta:** Ser experto en infraestructura Azure

```
┌─────────────────────────────────────────────────────────┐
│          AZURE CLOUD ENGINEER PATH                       │
└─────────────────────────────────────────────────────────┘

NIVEL 0: FUNDAMENTOS (1 semana)
└─ AZ-900T00: Introduction to Cloud
   - Conceptos cloud
   - Modelos (IaaS, PaaS, SaaS)
   - Azure overview

NIVEL 1: ADMINISTRADOR (3-4 semanas)
└─ AZ-104T00: Microsoft Azure Administrator
   - Virtual Machines
   - Storage
   - Networking
   - Databases
   - Security basics

NIVEL 2: ARQUITECTO (4-6 semanas)
├─ AZ-305T00: Design Azure Infrastructure
│  - Diseño de soluciones
│  - High availability
│  - Disaster recovery
│
└─ AZ-700T00: Design Azure Networks
   - VNets, subnets
   - Load balancing
   - VPN, ExpressRoute
   - Security

NIVEL 3: ESPECIALIDADES

Opción A - SECURITY:
└─ AZ-500T00: Azure Security Engineer
   - Identity (Entra ID)
   - Network security
   - Data protection
   - Compliance

Opción B - DEVELOPER:
├─ AZ-204T00: Develop Azure Solutions
│  - APIs
│  - Serverless
│  - Databases
│  - Messaging
│
└─ AZ-2003 / AZ-2007: Container Apps
   - Docker
   - Kubernetes
   - DevOps

Opción C - DevOps:
└─ AZ-400T00: Design DevOps Solutions
   - CI/CD pipelines
   - Infrastructure as Code
   - Monitoring
   - Release management

NIVEL 4: EXPERTO SAP

└─ AZ-120T00: Planning and Deploying SAP on Azure
   - SAP migration
   - Deployment
   - High availability

CERTIFICACIONES:
✓ AZ-900 (Fundamentals)
✓ AZ-104 (Administrator)
✓ AZ-305 (Solutions Architect)
✓ AZ-500 (Security Engineer) - optional
✓ AZ-204 (Developer) - optional
✓ AZ-400 (DevOps Engineer) - optional

TIMELINE:
┌────────┬──────────────┬─────────────┬──────────┐
│Cloud 101│ Administrator│ Architect   │ Specialty│
│1 semana │ 4 semanas    │ 6 semanas   │ 4 semanas│
└────────┴──────────────┴─────────────┴──────────┘

TOTAL: 4-5 meses

SALARY:
Admin: $80-110k
Architect: $120-160k
Security: $120-170k
DevOps: $110-150k
```

---

### ROADMAP 4: DATA & AI (COMPLETO)

**Meta:** Full stack de datos + AI

```
┌─────────────────────────────────────────────────────────┐
│          FULL DATA & AI ENGINEERING PATH                │
└─────────────────────────────────────────────────────────┘

FASE 1: FUNDAMENTOS (Semanas 1-2)
├─ DP-900T00: Azure Data Fundamentals
│  - Tipos de datos
│  - Workloads
│  - Overview de servicios
│
└─ AI-901T00: Introduction to AI in Azure
   - AI concepts
   - Services overview
   - Responsible AI

FASE 2: SQL & DATABASES (Semanas 3-4)
├─ DP-080T00: Query with Transact-SQL (2 días)
│
└─ DP-300T00: Implement Azure SQL Database (4 días)
   - Azure SQL
   - Performance tuning
   - Security
   - Backup/recovery

FASE 3: DATA ENGINEERING (Semanas 5-8)
├─ DP-600T00: Analytics with Fabric (4 días)
│  - Fabric workspace
│  - Semantic models
│  - Power BI integration
│
├─ DP-700T00: Data Engineering Fabric (4 días)
│  - Lakehouse
│  - ETL/ELT pipelines
│  - Spark
│  - Automation
│
└─ DP-750T00: Data Engineering Databricks (4 días)
   - Databricks ecosystem
   - Unity Catalog
   - Advanced Spark

FASE 4: ANALYTICS & BI (Semanas 9-10)
├─ PL-300T00: Power BI Design (3 días)
│  - Modelado DAX
│  - Visualizaciones avanzadas
│
└─ DP-420T00: Azure Cosmos DB (4 días)
   - NoSQL design
   - Distributed data

FASE 5: MACHINE LEARNING (Semanas 11-14)
├─ AI-103T00: Develop AI apps on Azure (4 días)
│  - AI services
│  - OpenAI integration
│  - Agents
│
├─ AI-300T00: Operationalize ML (4 días)
│  - ML lifecycle
│  - Model deployment
│  - MLOps
│
├─ AI-200T00: Develop AI Solutions (5 días)
│  - End-to-end ML
│  - AutoML
│  - Training at scale
│
└─ DP-604: Data Science Fabric (1 día)
   - ML experiments
   - Model tracking

FASE 6: ADVANCED AI/LLMs (Semanas 15-16)
└─ AI-3016/AI-3026: Generative AI
   - LLM applications
   - Prompt engineering
   - RAG (Retrieval Augmented Generation)
   - Fine-tuning

CERTIFICACIONES PRINCIPALES:
✓ DP-900 (Data Fundamentals)
✓ DP-300 (Azure SQL Engineer)
✓ DP-600 (Analytics with Fabric)
✓ AI-103 (AI Developer)
✓ AI-300 (ML Operations)

TIMELINE:
4-5 meses full-time
o 8-10 meses part-time

SALARY TRAJECTORY:
Data Analyst: $70-95k
Data Engineer: $100-140k
ML Engineer: $130-180k
AI Architect: $160-220k
```

---

### ROADMAP 5: SECURITY

**Meta:** Especialista en seguridad cloud

```
┌─────────────────────────────────────────────────────────┐
│          CYBERSECURITY PATH                              │
└─────────────────────────────────────────────────────────┘

NIVEL 1: FUNDAMENTOS (1 semana)
└─ SC-900T00: Security, Compliance, Identity Fundamentals
   - Security concepts
   - Identity
   - Compliance

NIVEL 2: OPERACIONES (4-5 semanas)
└─ SC-200T00: Defend against cyberthreats
   - Sentinel (SIEM)
   - Defender XDR
   - Incident response
   - Threat hunting

NIVEL 3: IDENTIDAD & ACCESO (4-5 semanas)
└─ SC-300T00: Microsoft Identity Administrator
   - Entra ID (Azure AD)
   - User provisioning
   - Authentication
   - Conditional access

NIVEL 4: INFRAESTRUCTURA (4-5 semanas)
├─ AZ-500T00: Azure Security Engineer
│  - Secure compute
│  - Secure data
│  - Network security
│  - Compliance
│
└─ SC-401T00: Purview & Data Protection
   - Data classification
   - DLP (Data Loss Prevention)
   - eDiscovery
   - Compliance

NIVEL 5: ARQUITECTO (4-6 semanas)
└─ SC-100T00: Cybersecurity Architect
   - Threat modeling
   - Security architecture
   - Governance
   - Strategy

CERTIFICACIONES:
✓ SC-900 (Fundamentals)
✓ SC-200 (Security Operations)
✓ SC-300 (Identity Admin)
✓ AZ-500 (Azure Security)
✓ SC-100 (Architect)

TIMELINE:
5-6 meses full-time

SALARY:
Analyst: $80-110k
Engineer: $110-150k
Architect: $150-200k+
```

---

### ROADMAP 6: MODERN WORK (Microsoft 365, Teams, Copilot)

**Meta:** Especialista en adopción de Microsoft 365

```
┌─────────────────────────────────────────────────────────┐
│          MODERN WORK & M365 PATH                         │
└─────────────────────────────────────────────────────────┘

NIVEL 1: INTRO (1 semana)
└─ AB-900T00: Introduction to Microsoft 365 & AI Admin
   - M365 overview
   - Services
   - Licensing

NIVEL 2: ADMINISTRACIÓN (4-5 semanas)
├─ MS-102T00: Microsoft 365 Administrator
│  - User management
│  - Licensing
│  - Tenant configuration
│  - Security
│
└─ MD-102T00: Endpoint Administrator
   - Device management (Intune)
   - BYOD
   - Security policies

NIVEL 3: TEAMS (2-3 semanas)
└─ MS-700T00: Manage collaboration with Teams
   - Teams administration
   - Configuration
   - Governance
   - Call management

NIVEL 4: COPILOT (1-2 semanas)
├─ AB-620T00: Build AI agents in Copilot Studio (NUEVO)
│  - Copilot customization
│  - Agent design
│  - Integration
│
└─ MS-4022: Extend Copilot in Copilot Studio
   - Declarative agents
   - Custom actions

NIVEL 5: EXPERTO (ongoing)
└─ AB-731T00: Drive AI Transformation
   - Change management
   - Adoption strategy
   - Governance

CERTIFICACIONES:
✓ AB-900 (M365 Admin basics)
✓ MS-102 (M365 Administrator)
✓ MD-102 (Endpoint Admin)
✓ MS-700 (Teams)

TIMELINE:
3-4 meses

SALARY:
Admin: $85-115k
Architect: $120-160k
```

---

## LISTADO COMPLETO DE CURSOS MICROSOFT

### DATA & AI SOLUTIONS

| Código | Título | Duración | Estado | Certificación |
|--------|--------|----------|--------|---------------|
| **DP-900T00** | Introduction to Azure Data | 1 día | Released | Exam |
| **DP-080T00** | Query with Transact-SQL | 2 días | Released | N/A |
| **DP-300T00** | Azure SQL Database | 4 días | Released | Exam |
| **DP-420T00** | Azure Cosmos DB | 4 días | Released | Exam |
| **DP-600T00** | Analytics with Microsoft Fabric | 4 días | Released | Exam |
| **DP-601T00** | Lakehouse with Fabric | 1 día | Released | N/A |
| **DP-602T00** | Data Warehouse with Fabric | 1 día | Released | Skills Assess |
| **DP-603T00** | Real-Time Intelligence Fabric | 1 día | Released | Skills Assess |
| **DP-604T00** | Data Science & ML Fabric | 1 día | Released | N/A |
| **DP-605T00** | Prepare data with Power BI | 1 día | Released | N/A |
| **DP-700T00** | Data Engineering Fabric | 4 días | Released | Exam |
| **DP-750T00** | Data Engineering Databricks | 4 días | Released | Exam |
| **DP-800T00** | AI-enabled Database Solutions | 3 días | Released | Exam |
| **PL-300T00** | Power BI Design | 3 días | Released | Exam |
| **AI-901T00** | Intro to AI in Azure | 1 día | Released | Exam |
| **AI-103T00** | Develop AI apps on Azure | 4 días | Released | Exam |
| **AI-200T00** | Develop AI cloud solutions | 5 días | Released | Exam |
| **AI-300T00** | Operationalize ML solutions | 4 días | Released | Exam |
| **AI-3003** | NLP solutions | 1 día | Released | Skills Assess |
| **AI-3008** | Visual data insights | 1 día | Released | N/A |
| **AI-3016** | Generative AI apps | 1 día | Released | Skills Assess |
| **AI-3019** | AI Apps with PostgreSQL | 1 día | Released | Skills Assess |
| **AI-3022** | Knowledge Mining (RETIRED) | 1 día | Closed | Skills Assess |
| **AI-3025** | Work smarter with AI | 3 horas | Released | N/A |
| **AI-3026** | AI agents on Azure | 1 día | Released | N/A |
| **DP-3001** | Migrate SQL Workload | 1 día | Released | Skills Assess |
| **DP-3011** | Analytics with Databricks | 1 día | Released | N/A |
| **DP-3014** | ML with Databricks | 1 día | Released | N/A |
| **DP-3015** | CosmosDB NoSQL | 1 día | Released | N/A |
| **DP-3020** | Data-driven Apps with SQL | 1 día | Released | Skills Assess |
| **DP-3021** | Azure PostgreSQL | 1 día | Released | Skills Assess |
| **DP-3028** | Generative AI with Databricks | 1 día | Released | N/A |
| **DP-3029** | Copilot in Microsoft Fabric | 1 día | Released | N/A |

---

### BUSINESS APPLICATIONS

| Código | Título | Duración | Estado |
|--------|--------|----------|--------|
| **AB-100T00** | Agentic AI Business Solutions | 3 días | Released |
| **AB-210T00** | AI in Sales Dynamics 365 | 3 días | In Dev |
| **AB-250T00** | AI Contact Center | 3 días | Released |
| **AB-410T00** | Build Intelligent Applications | 3 días | Released |
| **AB-6002** | Finance in Dynamics 365 | 1 día | Released |
| **AB-6003** | Sales in Dynamics 365 | 1 día | In Dev |
| **AB-6004** | Service in Dynamics 365 | 1 día | Released |
| **AB-6005** | Supply Chain Dynamics 365 | 1 día | In Dev |
| **MB-230T01** | Customer Service Solutions | 4 días | Released |
| **MB-240T00** | Field Service Solutions | 4 días | Released |
| **MB-280T01** | Configure CX Model Apps | 1 día | Released |
| **MB-280T02** | Empower Sellers (Sales) | 2 días | Released |
| **MB-280T03** | Customer Insights Design | 1 día | Released |
| **MB-280T04** | Configure CX Solution | 1 día | Released |
| **MB-310T00** | Finance Operations | 4 días | In Dev |
| **MB-330T00** | Supply Chain Management | 5 días | Released |
| **MB-335T00** | Advanced SCM | 5 días | Released |
| **MB-500T00** | Develop Finance Apps | 5 días | Released |
| **MB-700T00** | Architect Finance Apps | 5 días | Released |
| **MB-800T00** | Business Central | 5 días | In Dev |
| **MB-820T00** | Develop Business Central | 5 días | Released |
| **PL-200T00** | Power Platform Consultant | 5 días | Released |
| **PL-400T00** | Power Platform Developer | 5 días | Released |
| **PL-500T00** | Power Automate RPA | 5 días | Released |
| **PL-600T00** | Power Platform Architect | 4 días | Released |
| **PL-7001** | Canvas Apps with Power Apps | 1 día | Released |
| **PL-7002** | Power Automate Processes | 1 día | Released |
| **PL-7003** | Model-Driven Apps | 1 día | Released |
| **PL-7008** | Create Agents Copilot Studio | 1 día | Released |
| **PL-900T00** | Power Platform Intro | 2 días | In Dev |

---

### MODERN WORK

| Código | Título | Duración | Estado |
|--------|--------|----------|--------|
| **AB-6007** | Secure AI Agent Workforce | 4 horas | Released |
| **AB-620T00** | AI Agents Copilot Studio | 3 días | In Dev |
| **AB-730T00** | Generative AI Workflows | 1 día | Released |
| **AB-731T00** | AI Transformation | 1 día | Released |
| **AB-900T00** | M365 & AI Admin | 1 día | Released |
| **MD-102T00** | Endpoint Administrator | 5 días | In Dev |
| **MS-102T00** | M365 Administrator | 5 días | In Dev |
| **MS-700T00** | Teams Management | 4 días | Released |
| **MS-721T00** | Teams Planning | 5 días | In Dev |
| **MD-4011** | Intune with Security Copilot | 1 día | Released |
| **MS-4002** | Security & Compliance Copilot | 1 día | In Dev |
| **MS-4004** | M365 Copilot Use Cases | 1 día | Released |
| **MS-4010** | Copilot Studio Agents (RETIRED)** | 1 día | Closed |
| **MS-4014** | AI Agents Foundation | 3 horas | In Dev |
| **MS-4015** | Custom Agents SDK (RETIRED)** | 4 horas | Closed |
| **MS-4017** | Manage Copilot | 1 día | Released |
| **MS-4018** | Copilot for Productivity | 1 día | In Dev |
| **MS-4019** | Agents for Business | 1 día | Released |
| **MS-4021** | Copilot Experience | 2 horas | Released |
| **MS-4022** | Copilot Studio Extension | 4 horas | Released |
| **MS-4023** | Copilot Chat Basics | 3 horas | Released |

---

### INFRASTRUCTURE

| Código | Título | Duración | Estado |
|--------|--------|----------|--------|
| **AZ-040T00** | PowerShell Automation | 5 días | Released |
| **AZ-1002** | Secure Networks | 1 día | Released |
| **AZ-1003** | Secure Storage | 1 día | Released |
| **AZ-1004** | Azure Monitor | 1 día | Released |
| **AZ-1007** | Linux VMs | 1 día | Released |
| **AZ-1008** | Active Directory | 1 día | Released |
| **AZ-104T00** | Azure Administrator | 4 días | Released |
| **AZ-120T00** | SAP on Azure | 3 días | Released |
| **AZ-140T00** | Azure Virtual Desktop | 4 días | Released |
| **AZ-2006** | Azure Load Testing | 1 día | Released |
| **AZ-305T00** | Azure Infrastructure Design | 4 días | Released |
| **AZ-700T00** | Azure Networks | 3 días | Released |
| **AZ-800T00** | Windows Server Admin | 4 días | Released |
| **AZ-801T00** | Windows Server Advanced | 4 días | Released |
| **AZ-900T00** | Cloud Fundamentals | 1 día | Released |

---

### SECURITY

| Código | Título | Duración | Estado |
|--------|--------|----------|--------|
| **SC-900T00** | Fundamentals | 1 día | Released |
| **SC-100T00** | Cybersecurity Architect | 4 días | Released |
| **SC-200T00** | Security Operations | 4 días | Released |
| **SC-300T00** | Identity Administrator | 4 días | Released |
| **SC-401T00** | Purview Protection | 4 días | Released |
| **SC-500T00** | End-to-end Security (NEW) | 4 días | In Dev |
| **AZ-500T00** | Azure Security Engineer | 4 días | Released |
| **SC-5001** | Sentinel SIEM | 1 día | Released |
| **SC-5002** | Defender Compliance | 1 día | Released |
| **SC-5003** | Information Protection | 1 día | Released |
| **SC-5004** | Defender XDR | 1 día | Released |
| **SC-5006** | Security Copilot | 1 día | Released |
| **SC-5007** | Retention & eDiscovery | 1 día | Released |
| **SC-5008** | Entitlement with Entra | 1 día | Released |
| **SC-5009** | Secure AI in Cloud | 1 día | Released |
| **SC-5010** | Copilot Governance (NEW) | 1 día | In Dev |

---

### DIGITAL & APP INNOVATION

| Código | Título | Duración | Estado |
|--------|--------|----------|--------|
| **AZ-204T00** | Develop Azure Solutions | 5 días | Closed |
| **AZ-400T00** | DevOps Solutions | 4 días | Released |
| **AZ-2001** | Security Pipeline | 1 día | Released |
| **AZ-2003** | Container Apps | 1 día | Released |
| **AZ-2007** | AI-assisted Development | 1 día | Released |
| **AZ-2008** | DevOps Foundations | 1 día | Released |
| **AZ-2010** | Platform Engineering | 1 día | Released |
| **GH-100T00** | GitHub Admin Basics | 1 día | Released |
| **GH-200T00** | GitHub Actions | 1 día | Released |
| **GH-300T00** | GitHub Copilot | 1 día | Released |
| **GH-500T00** | GitHub Security | 1 día | Released |
| **GH-600T00** | Agentic AI with GitHub | 1 día | In Dev |
| **GH-900T00** | GitHub Fundamentals | 2 días | Released |

---

## CERTIFICACIONES MICROSOFT 2026

### Estructura de Certificaciones

**Tier 1: Fundamentals (Introducción)**
- AZ-900: Cloud Fundamentals
- DP-900: Data Fundamentals
- AI-901: AI Fundamentals
- SC-900: Security Fundamentals
- AB-900: M365 Admin Fundamentals

**Tier 2: Associate (Profesional)**
- AZ-104: Azure Administrator
- AZ-204: Azure Developer (CLOSED)
- AZ-305: Azure Architect
- DP-300: Azure SQL Engineer
- PL-200: Power Apps Consultant
- PL-300: Power BI Analyst
- SC-200: Security Operations
- SC-300: Identity Administrator
- MS-700: Teams Administrator

**Tier 3: Expert (Especialista)**
- AZ-500: Azure Security Engineer
- DP-600: Analytics Fabric
- DP-700: Data Engineering Fabric
- AI-103: AI Developer
- AI-300: MLOps Engineer
- PL-400: Power Apps Developer
- PL-600: Power Platform Architect
- SC-100: Cybersecurity Architect
- MS-102: M365 Administrator

**NEW 2026:**
- AB-100: Agentic AI
- AB-620: AI Agents Copilot Studio
- DP-800: AI-enabled Database
- SC-500: End-to-end Security Cloud

---

## RECOMENDACIONES POR PERFIL

### Desarrollador Backend → Azure
**Path:**
1. AZ-900 (1 día, estudio)
2. AZ-104 (4 días, admin basics)
3. AZ-204 o AZ-400 (4 días, dev/devops)
**Timeline:** 2 semanas
**Certificaciones:** AZ-104 + AZ-204/400

### Analista → Power BI/Fabric
**Path:**
1. DP-080 (2 días, SQL si no sabes)
2. PL-300 (3 días, Power BI)
3. DP-600 (4 días, Fabric)
**Timeline:** 2 semanas
**Certificaciones:** PL-300 + DP-600

### Administrador → Microsoft 365
**Path:**
1. AB-900 (1 día, intro)
2. MS-102 (5 días, M365 admin)
3. MS-700 (4 días, Teams) - optional
**Timeline:** 2 semanas
**Certificaciones:** MS-102

### Data Scientist → Completo
**Path:**
1. DP-900 (1 día)
2. DP-300 (4 días, SQL)
3. DP-700 (4 días, Data Eng)
4. AI-103 (4 días, AI dev)
5. AI-300 (4 días, MLOps)
**Timeline:** 5-6 semanas
**Certificaciones:** DP-900 + DP-700 + AI-103 + AI-300

---

---

## RESUMEN EJECUTIVO FINAL

### Para Vendedores

**Cuando cliente dice...**

"Queremos Power BI"
→ Pregunta: ¿Saben SQL? Si no → DP-080T00 + PL-300T00
→ Precio: ~$3000 (cursos)
→ Tiempo: 2-3 semanas

"Necesitamos datos en la nube"
→ Recomenda: AZ-104 + DP-600/700
→ Precio: ~$6000 (cursos + labDel)
→ Tiempo: 4-6 semanas

"AI/Machine Learning"
→ Evalúa: Datos sí/no, presupuesto, target
→ Path: AI-103 o AI-300
→ Precio: $5000+
→ Tiempo: 8+ semanas

"Copilot / Agentes AI"
→ NUEVO: AB-620T00 (July 2026)
→ Precio: $3000
→ Tiempo: 3 días

---

**DOCUMENTO PREPARADO PARA:** Equipo comercial
**ACTUALIZADO:** Junio 2026
**VALIDEZ:** 2026-2027 (con updates)
