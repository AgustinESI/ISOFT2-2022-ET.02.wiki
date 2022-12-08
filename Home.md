## Introdicción
En esta documentación se desarrollará la documentación necesaria para las pruebas del primer ejercicio teórico.


## Enunciado

### ET.02.00 Problema Segundo Trabajo Teórico

En este ejercicio, se pide que, en parejas, realicéis el testing correspondiente a cada uno de los tres 
problemas propuestos al final de este documento.
Para ello se pide:
1) Escribir, al menos el pseudocódigo correspondiente al método o a los métodos identificados
1
.
2) Identificar las variables que se deben tener en cuenta para probar el método de interés.
3) Identificar los valores de pruebas para cada una de las variables anteriores usando las tres 
técnicas vistas en teoría, especificando para cada una cual es la que ha sido usada.
4) Calcular el número máximo posible de casos de pruebas que se podrían generar a partir de los 
valores de pruebas (combinatoria). 
5) Defina un conjunto de casos de pruebas para cumplir con each use (cada valor una vez)
6) Defina conjuntos de pruebas para alcanzar cobertura pairwaise usando el algoritmo explicado 
en clase. Se pueden comprobar los resultados con el programa PICT2
7) Para los trozos de código que incluyan decisiones, proponga conjunto de casos de prueba para 
alcanzar cobertura de decisiones
8) Para los trozos de código que incluyan decisiones, proponga conjunto de casos de prueba para 
alcanzar cobertura MC/DC.
9) Comente los resultados del número de los casos de pruebas conseguidos en los apartados 4, 5 y 
6 ¿qué podría decirse algo de la cobertura alcanzada?

### ET.02.01 Aspectos generales

En los siguientes problemas (todos de dificultad similar) se trata de desarrollar una aplicación con al 
menos tres clases (la que tenga el main y otra que contenga al menos el método o los métodos que se
pretenden probar) y una última que contenga las clases de prueba.
La idea es hacer para el trabajo teórico los apartados que se piden y para las prácticas de laboratorio la 
implementación de las pruebas obtenidas (apartados 5 a 8 con jUnit), creando los informes con Maven 
más los plugins especificados en el enunciado de las prácticas (Jacoco y Surefire). El Software producido 
tiene que subirse a repositorios en GitHub que se llamarán de la siguiente forma: ISO2-2022-GrupoTesting-Pn, donde Grupo será vuestro grupo de trabajo (p.ej., BC01, A02, …) y n será el problema elegido
(1 a 3). Importante: cada pareja crea su propio repositorio. Los tres repositorios se enlazarán en la wiki 
del proyecto principal y se les dará acceso a los profesores de prácticas.
Como recomendación en general, en aquellos casos en lo que sea preciso puede considerarse que los 
datos vienen encapsulados en las correspondientes clases (para facilitar la testabilidad y la 
mantenibilidad) y que se disparan las excepciones correspondientes. Se recomienda que se asuma el 
mayor nivel de generalidad posible, y sin caer en complicaciones excesivas, que se cubran la mayor parte 
de los aspectos. No obstante, deben presentarse los ejercicios teóricos y de laboratorios por separado
usando los mecanismos correspondientes y además solo una entrega por cada equipo en cada caso.

### ET.02.03 Segundo Problema

Escriba y pruebe un método que, aceptando un objeto triángulo (atributos lados y ángulos),
determine el tipo de triángulo que es. En caso de que se les pasen números negativos o letras 
se tiene que lanzar una excepción que indique esta situación.

![image](https://user-images.githubusercontent.com/73068658/206498427-d9f34e2b-8663-479a-a8c8-8079a34d62f2.png)
