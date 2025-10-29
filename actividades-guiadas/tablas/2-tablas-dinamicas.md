1. Vamos a insertar "Tabla dinamica"

Queremos analizar simultaneamente los distribuidores con los generos principales. para tablas dinamcias sion perfectas nos permite analizar 2 dimensiones al mismo tiempo

dimension en fila y otra en columna


## COnfiguracion

- Dimension de periodo: Fecha de estreno
- Dimension de la fila: Distribuidor
- Dimension de la columna: Genero principal 1

(Universal picture tuvo 3 peliculas de Animation entre las top 100 con mas ingresos en 2019)

## Metrica
  - Tenemos Record Count tenemos una pelicula por fila asi que record count seria lo mismo que numero de peliculas.

## Siempre en COnfiguracion
- Filas
 - Busca la opcion donde dice "Mostrar la suma total" y marcala (ejemplo hubo 16 de animacion y asi sucesivamente)
- Columnas
 - Habilita la opción "Mostrar la suma total".


## Orden

- Fila 1
  - Prueba cambiando los valores de Descendente y Ascendente. (prueba cambiando por distribuidor se ordenaria por el nombre)
  - con record count tengo aquellos proveedores con mas peliculas.

- Columna 1

  - Prueba ordenarlo por genero principal 1 y de manera Ascendente.


  En conclusion: 
  1.  Fila 1 : el distribuidor por numero de peliculas Descendente (Record Count permite eso)
  2. Columna1: Genero principal 1 en orden alfabetico "Ascendente".



## Estilos

- Busca la opcion colores de la tabla.

 Cambiar el color de resaltado, donde se cruzan los valores de las dimensiones cambialo

- Siempre en estilos ve a metrica 1,  cambia de barras a mapa de calor.

El mapa de calor nos permite de ver de una manera muy facile cuales son distrubiudores con sus generos que tienen un numero mayor de peliculas. vemos en azul oscuro aquellos distribiidores que tienen un alto numero de peliculas en generos determinados


## Formato condicional

Nos permite resaltar una celda en base a su valor. 

1. Tipo de color (Marcamos un solo color)

2. Reglas de formato
 Metric -> Record Count -> Superior igual a : 3

3. Color y estilo color de fondo verde y letra blanca.

