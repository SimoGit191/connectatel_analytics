# 📱 Análisis de uso de clientes — ConnectaTel

Proyecto de análisis exploratorio de datos para **ConnectaTel**, una empresa de telecomunicaciones con operaciones en **México y Colombia**. El objetivo es entender cómo usan los clientes los servicios móviles (llamadas y mensajes), detectar comportamientos atípicos y descubrir qué segmentos necesitan ofertas diferenciadas.

---

## 🎯 Objetivo

Explorar, limpiar y analizar tres fuentes de datos para construir una visión clara, confiable y accionable del comportamiento de los clientes, y responder estas preguntas del negocio:

- ¿Qué segmentos de clientes muestran mayor o menor uso de llamadas y mensajes?
- ¿Qué usuarios presentan valores atípicos que puedan indicar comportamientos inusuales, fraude o errores de registro?
- ¿Cómo varía el uso según la edad y el tipo de plan contratado?
- ¿Qué patrones pueden ayudar a diseñar mejores planes y mejorar la satisfacción del cliente?

---

## 🗂️ Datasets

| Archivo | Descripción |
|---|---|
| `plans.csv` | Catálogo de planes: precio, minutos incluidos, GB incluidos y costo por extra. |
| `users_latam.csv` | Información de cada cliente: edad, ciudad, fecha de registro, plan contratado y churn. |
| `usage.csv` | Detalle del uso real: llamadas (duración) y mensajes (longitud). |

> Los datos están registrados hasta el año **2024**. Cualquier fecha posterior se considera un error de captura.

---

## 🔄 Etapas del análisis

| Paso | Qué se hizo | Resultado |
|---|---|---|
| **1. Cargar y explorar** | Carga de los tres datasets, revisión de dimensiones, tipos de datos y primeras filas. | Visión clara de la estructura de cada tabla. |
| **2. Calidad de datos** | Conteo de nulos, detección de valores centinela (sentinels) y revisión de fechas fuera de rango. | Lista de problemas que podían sesgar el análisis. |
| **3. Limpieza básica** | Reemplazo de sentinels, conversión de fechas, marcado de fechas imposibles como nulas y verificación de nulos MAR. | Datos consistentes y listos para el análisis. |
| **4. Estadísticas por usuario** | Agregación de `usage` por `user_id` (mensajes, llamadas y minutos) y unión con `users`. | Perfil de uso por cliente. |
| **5. Visualización y outliers** | Histogramas por plan, boxplots y límites con el método IQR. | Detección de sesgos y valores extremos. |
| **6. Segmentación** | Segmentos por nivel de uso y por grupo de edad, con gráficos de conteo. | Segmentos accionables para el negocio. |
| **7. Insight ejecutivo** | Conclusiones y recomendaciones comerciales. | Respuestas a las preguntas del negocio. |

### Reglas de limpieza aplicadas

- **`age`**: el valor centinela `-999` se reemplaza por la mediana de la columna.
- **`city`**: el valor `"?"` se reemplaza por nulo (`pd.NA`).
- **`reg_date`**: las fechas posteriores a 2024 se marcan como nulas.
- **`duration` y `length`**: los nulos dependen de la columna `type` (las llamadas no tienen longitud y los mensajes no tienen duración). Se verifican como MAR y se dejan como nulos.

### Reglas de segmentación

**Por nivel de uso**

| Segmento | Condición |
|---|---|
| Bajo uso | Llamadas < 5 y mensajes < 5 |
| Uso medio | Llamadas < 10 y mensajes < 10 |
| Alto uso | Resto de casos |

**Por edad**

| Segmento | Condición |
|---|---|
| Joven | Edad < 30 |
| Adulto | Edad < 60 |
| Adulto Mayor | Resto de casos |

---

## 📊 Principales hallazgos

> *Completa esta sección con los resultados de tu notebook.*

- **Calidad de datos:** [problemas detectados y porcentaje de filas afectadas].
- **Segmentos por edad:** [grupo más grande y cómo se comporta].
- **Segmentos por uso:** [distribución de Bajo uso, Uso medio y Alto uso].
- **Outliers:** [qué variables tienen valores extremos y qué decisión se tomó].
- **Recomendaciones:** [ajustes a planes, migraciones de plan o campañas sugeridas].

---

## ▶️ Cómo ejecutar el notebook

1. Clona o descarga este repositorio.
2. Abre el notebook en **Google Colab** o **Jupyter Notebook**.
3. Ubica los tres archivos CSV en la ruta `/datasets/` o ajusta las rutas de carga en la primera sección del notebook.
4. Ejecuta las celdas en orden, de arriba hacia abajo.

### Guía rápida de reproducción

```bash
# 1. Clonar el repositorio
git clone https://github.com/<tu-usuario>/<tu-repositorio>.git
cd <tu-repositorio>

# 2. Instalar las dependencias
pip install pandas numpy seaborn matplotlib jupyter

# 3. Abrir el notebook
jupyter notebook
```

---

## 🛠️ Herramientas

- **Python 3**
- **pandas** y **numpy** para manipulación y análisis de datos
- **seaborn** y **matplotlib** para visualización
- **Jupyter Notebook** para documentar el proceso

---

## 📁 Estructura del repositorio

```
├── notebooks/
│   └── analisis_connectatel.ipynb
├── README.md
```

---

## 👤 Autor

**Simón Gómez**
Proyecto 6 — Sprint 7: Análisis estadístico para detectar patrones.
