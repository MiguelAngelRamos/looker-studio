## Serie temporales

1. Añadimos Serie temporal
  - Dimesion de Periodo debe estar fecha de lanzamiento
  - Dimension fecha de lanzamiento
  - Metrica 'record count' (record count cuenta el numnero de filas tengo una cancion por fila me da el numero total de canciones)
2. Record me esta mostrar el numero total de canciones


3. Observo que me muestra las canciones desde 1930

4. Cambiare de dia a por mes para detectar mejor las tendencias.  doy click en desglozar informacion observo que me aparece

  - Año
  - Año y Mes
  - Fecha de lanzamiento

  En el Nivel de desglose predeterminado, selecciono Año y Mes (Observo si el grafico a mejorado)
5. Desactiva ahora Desglozar informacion y fecha seleccionar fecha de lazamiento en "Dimension"

6. Ahora selecciona fecha de lazamiento en el icono de calendario y selecciona "Año y mes"


7. Sigue siendo dificil de leer asi que me voy a "Periodo predeterminado" y de automatico lo cambio a personzalizado y selecciono
  aqui selecciono desde 1 de enero de 2021 a 31 de diciembre del 2023

  Desde enero del 2021 donde hubo un numero mayor de lanzamiento de canciones que estan entre las top 1000 con reproducciones este año fue en mayo de 2022

  75 de casi el top 1000 de canciones se lanzaron en mayo del 2022


8. Puedes ir a estilo y cambiar de linea a barras, puedes habilitar el "Mostrar etiquetas de datos", puedes habilitar numeros compactos

9. Si das click en acumulado, acumula el numero de canciones lanzadas mes a mes (desactivamos esto)

10. Puede ocurrir que hay ausencia de datos quita barra y vuelve a linea, busco la opcion en estilo donde dice general y busco "Ausencia de datos", puedo usar que la linea vaya a cero o seleccionar "Saltos de linea" o interpolacion lineal que salta de mes a mes con datos. LA DEJAMOS EN CERO


Me quede hasta el minuto 7:27


## Comienzo ahora con el grafico de areas apiladas.

1. Copio el grafico existente y ahora lo cambiare por el de grafico de areas apiladas
2. Tengamos en cuenta que la diferencia con el grafico anterior el grafico de areas apildas siempre necesita una dimension de desglose, por defecto selecciono "cancion", pero lo cambiaremos por "modo"

VEMOS QUE EL MODO MINOR ESTA EN COLOR MAS CLARO Y EL MODO MAYOR EN MODO MAS OSCURO


Si nos preguntaramos que canciones,  que modo a tenido un mayor numero de canciones lanzadas es facil ver que ha sido mayor
lo importante es ver aqui que estamos trabajando con un grafico apilado. al estar apilado menor no empieza desde cero. empieza donde termina las canciones de grado mayor

Vamos a estilo, vemos que mostrar la pila esta activo si la desactivo veo sin apilar. y ahi se arregla el asunto por que el modo mayor tiene mayor canciones 
lanzadas.


Perfecto 👌
En la pestaña **Spotify** del archivo **Datasets Looker Studio.xlsx**, la columna **“Modo”** se refiere al **modo musical de cada pista**, un concepto proveniente de la teoría musical y usado en la API de Spotify.

---

### 🎵 Significado técnico

* **Modo** indica **si una canción está en modo mayor o menor**, lo que describe su carácter o “tono emocional”.

| Valor | Significado       | Descripción musical                                                                   |
| ----- | ----------------- | ------------------------------------------------------------------------------------- |
| **1** | **Mayor (Major)** | Sonidos alegres, brillantes o positivos. Ej.: canciones pop, dance, rock clásico.     |
| **0** | **Menor (Minor)** | Sonidos tristes, melancólicos o más introspectivos. Ej.: baladas, blues, trap, indie. |

---

### 📊 Ejemplo interpretativo

Si en tus datos aparece algo así:

| Canción            | Energía | Modo |
| ------------------ | ------- | ---- |
| “Happy”            | 0.85    | 1    |
| “Someone Like You” | 0.32    | 0    |

➡️ “Happy” está en **modo mayor** (1), mientras que “Someone Like You” está en **modo menor** (0).

---

### 💡 Uso analítico

En **Looker Studio** o cualquier dashboard, esta columna puede servir para:

* Clasificar canciones según su **tono emocional**.
* Cruzarla con métricas como **energía**, **bailabilidad** o **popularidad**.
* Crear gráficos tipo “% de canciones en modo mayor vs menor”.

---

