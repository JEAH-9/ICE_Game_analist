# 🎮 Análisis de Ventas de Videojuegos y Factores de Éxito

## 📌 Descripción del Proyecto

Este proyecto analiza datos históricos de ventas de videojuegos provenientes de distintas regiones del mundo con el objetivo de identificar **patrones que expliquen el éxito comercial de los juegos**.

El análisis se realiza para **Ice**, una tienda online que vende videojuegos globalmente. A partir de datos históricos disponibles hasta **2016**, se busca identificar tendencias que permitan **planificar campañas publicitarias para 2017** y detectar proyectos con mayor potencial de éxito.

El estudio considera variables como:

* plataforma de lanzamiento
* género del juego
* reseñas de usuarios y críticos
* clasificación ESRB
* ventas por región

---

## 🎯 Objetivos del Análisis

* Identificar **patrones que influyen en el éxito comercial de un videojuego**.
* Analizar las **plataformas más exitosas y su evolución a lo largo del tiempo**.
* Determinar los **géneros con mayor potencial de ventas**.
* Evaluar la influencia de **reseñas de usuarios y críticos en las ventas**.
* Analizar las **preferencias de mercado por región (NA, EU, JP)**.
* Validar hipótesis estadísticas relacionadas con las **calificaciones de usuarios**.

---

## 📂 Dataset

Fuente de datos:

`/datasets/games.csv`

El dataset contiene información histórica sobre videojuegos lanzados en múltiples plataformas.

### Variables principales

* `name` — nombre del videojuego
* `platform` — plataforma en la que se lanzó
* `year_of_release` — año de lanzamiento
* `genre` — género del juego
* `na_sales` — ventas en Norteamérica (millones USD)
* `eu_sales` — ventas en Europa (millones USD)
* `jp_sales` — ventas en Japón (millones USD)
* `other_sales` — ventas en otras regiones
* `critic_score` — puntuación de críticos (0–100)
* `user_score` — puntuación de usuarios (0–10)
* `rating` — clasificación ESRB

Se añadió una columna adicional:

* `global_sales` — suma de ventas en todas las regiones.

---

## 🔎 Preparación de los Datos

Durante la etapa de limpieza se realizaron las siguientes acciones:

* Conversión de nombres de columnas a **minúsculas**.
* Conversión de tipos de datos a formatos adecuados.
* Identificación y tratamiento de **valores ausentes**.
* Manejo de valores **TBD ("to be determined")** en las calificaciones de usuarios.
* Creación de una nueva variable **global_sales** para calcular las ventas totales de cada juego.

También se analizaron posibles causas de datos faltantes, incluyendo:

* juegos recientes con evaluaciones aún no publicadas
* información incompleta en fuentes abiertas.

---

## 📊 Análisis Exploratorio de Datos (EDA)

El análisis incluyó:

### Tendencias de Lanzamiento

* número de juegos lanzados por año
* identificación de períodos relevantes para el análisis

### Evolución de Plataformas

Se analizaron:

* plataformas con mayores ventas totales
* ciclo de vida de plataformas
* aparición de nuevas plataformas y declive de otras

Esto permitió seleccionar **un período relevante para proyectar tendencias hacia 2017**.

### Comparación de Plataformas

Se crearon:

* **diagramas de caja (boxplots)** de ventas globales por plataforma
* análisis de diferencias en ventas promedio entre plataformas.

---

## ⭐ Impacto de Reseñas en las Ventas

Se analizó la relación entre:

* **critic_score**
* **user_score**
* **ventas globales**

Para una plataforma popular se realizaron:

* gráficos de dispersión
* cálculo de **correlación**

Esto permitió evaluar si las calificaciones influyen en el desempeño comercial de un juego.

---

## 🎮 Análisis por Género

Se estudió la distribución de juegos por género para identificar:

* géneros con mayores ventas
* géneros con menor desempeño comercial
* tendencias de consumo en la industria.

---

## 🌎 Perfil de Usuario por Región

Se analizaron tres mercados principales:

* **Norteamérica (NA)**
* **Europa (EU)**
* **Japón (JP)**

Para cada región se identificaron:

### Plataformas más populares

Top 5 plataformas por ventas.

### Géneros más populares

Top 5 géneros en cada región.

### Influencia de clasificación ESRB

Se evaluó si las clasificaciones de edad afectan las ventas en distintos mercados.

---

## 📈 Pruebas de Hipótesis

Se evaluaron dos hipótesis principales.

### Hipótesis 1

Las calificaciones promedio de usuarios para **Xbox One y PC son iguales**.

* **H₀:** las medias son iguales
* **H₁:** las medias son diferentes

---

### Hipótesis 2

Las calificaciones promedio de usuarios para los géneros **Acción y Deportes son diferentes**.

* **H₀:** las medias son iguales
* **H₁:** las medias son diferentes

Para ambas pruebas se utilizó una **prueba t para muestras independientes** con un nivel de significancia α definido durante el análisis.

---

## 🛠 Tecnologías Utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* Jupyter Notebook

---

## 📁 Estructura del Repositorio

```
ICE_Games_analist/
datasets/
- games.csv
Industria_de_videojuegos.ipynb/
README.md
```

---

## 📌 Conclusión

Este análisis permitió identificar tendencias clave en la industria de videojuegos, incluyendo plataformas dominantes, géneros con mayor potencial comercial y diferencias regionales en las preferencias de los jugadores.

Los resultados proporcionan información valiosa para:

* orientar campañas de marketing
* identificar plataformas con mayor crecimiento
* priorizar géneros con mayor potencial de ventas
* comprender el comportamiento de los mercados regionales.

---

## 👤 Autor

**Eduardo Aranda**
Data Analyst

LinkedIn: (https://www.linkedin.com/in/juan-eah/)

