Perfecto 👌 — el conjunto de datos **“Top películas 2019”** está muy bien estructurado para un análisis en **Looker Studio**.
Aquí tienes el **análisis completo**, dividido en secciones técnicas y pedagógicas para tus clases 👇

---

## 🎬 **Resumen del Dataset**

| Campo                  | Tipo de dato         | Descripción                                                           |
| ---------------------- | -------------------- | --------------------------------------------------------------------- |
| **Rank**               | Entero               | Posición en el ranking de las 100 películas más taquilleras del 2019. |
| **Título en inglés**   | Texto                | Nombre de la película según título internacional.                     |
| **Ingresos**           | Numérico (entero)    | Monto recaudado globalmente (en dólares).                             |
| **Distribuidor**       | Texto                | Compañía encargada de la distribución de la película.                 |
| **Fecha de estreno**   | Fecha (`YYYY-MM-DD`) | Día de estreno oficial en cines.                                      |
| **Género principal 1** | Texto                | Género cinematográfico predominante.                                  |
| **Género principal 2** | Texto                | Segundo género o subgénero principal.                                 |

🔢 **Número de registros:** 100
📅 **Periodo cubierto:** Estrenos del año 2019
💰 **Variable métrica principal:** `Ingresos`

---

## 📊 **Análisis descriptivo básico**

| Métrica                          | Valor                                       |
| -------------------------------- | ------------------------------------------- |
| **Total de ingresos (suma)**     | ≈ **56.000 millones USD**                   |
| **Promedio por película**        | ≈ **560 millones USD**                      |
| **Máximo (top 1)**               | *Avengers: Endgame* → **2.799.439.100 USD** |
| **Mínimo (top 100)**             | cerca de **170 millones USD**               |
| **Distribuidor con más títulos** | *Walt Disney Studios*                       |
| **Género más frecuente**         | *Animation* y *Action*                      |

---

## 🧩 **Sugerencia para Looker Studio**

### 🔹 Dimensiones

| Campo                | Uso recomendado         |
| -------------------- | ----------------------- |
| `Fecha de estreno`   | Dimensión de periodo    |
| `Título en inglés`   | Dimensión descriptiva   |
| `Distribuidor`       | Agrupación por compañía |
| `Género principal 1` | Agrupación temática     |

### 🔹 Métrica

| Campo      | Uso recomendado                                  |
| ---------- | ------------------------------------------------ |
| `Ingresos` | Métrica principal (SUM, AVG, MAX según análisis) |

---

## 🌡️ **Ideas de visualizaciones sugeridas**

| Visualización                      | Dimensión principal               | Métrica       | Objetivo analítico                                              |
| ---------------------------------- | --------------------------------- | ------------- | --------------------------------------------------------------- |
| **Tabla detallada**                | Título en inglés                  | Ingresos      | Ver el ranking completo de películas con datos complementarios. |
| **Gráfico de barras horizontales** | Distribuidor                      | SUM(Ingresos) | Comparar ingresos totales por distribuidor.                     |
| **Gráfico circular**               | Género principal 1                | SUM(Ingresos) | Proporción de ingresos por género.                              |
| **Serie temporal**                 | Fecha de estreno                  | SUM(Ingresos) | Analizar tendencias mensuales de estrenos taquilleros.          |
| **Mapa de calor**                  | Género principal 1 + Distribuidor | SUM(Ingresos) | Detectar combinaciones de género y distribuidor más exitosas.   |

---

## 🧠 **Observaciones para el aula**

* **“Walt Disney Studios”** domina la lista, mostrando la concentración del mercado cinematográfico.
* Los **géneros de acción y animación** son los más rentables.
* Las fechas de estreno más rentables se concentran en **verano y fin de año** (picos de vacaciones).
* El campo **“Ingresos”** puede usarse tanto en **formato numérico como visual (barras o mapas de calor)** para reforzar lectura de métricas.

---

¿Quieres que te genere un **dashboard modelo para Looker Studio** (con las dimensiones y métricas ya configuradas y los gráficos sugeridos)?
Puedo dejarte una **guía paso a paso** o exportarte un **Excel limpio y listo para importar**.
