# Creación de pruebas
![build](https://img.shields.io/badge/build-passing-green?style=flat-square&logo=Java&logoColor=white)
![coverage](https://img.shields.io/badge/coverage-88%25-green?style=flat-square) 
![execution](https://img.shields.io/badge/coverage-Tests%20run%3A%2015%2C%20Failures%3A%200%2C%20Errors%3A%200-blue?style=flat-square) 
![JUnit](https://img.shields.io/badge/JUnit-4.13.2-blue?style=flat-square) 
![JaCoCo](https://img.shields.io/badge/JaCoCo-0.8.7-blue?style=flat-square) 
![Surefire](https://img.shields.io/badge/Maven%20Surefire-3.0.0--M7-blue?style=flat-square&logo=Apache%20Maven)
![doxia-site-renderer](https://img.shields.io/badge/doxia--site--renderer-1.9.2-blue?style=flat-square)
![PMD](https://img.shields.io/badge/PMD-3.8-blue?style=flat-square)
![FindBugs](https://img.shields.io/badge/findbugs-latest-blue?style=flat-square)
![CheckStyle](https://img.shields.io/badge/checkstyle-latest-blue?style=flat-square)
![JXR](https://img.shields.io/badge/jxr-latest-blue?style=flat-square)
![JavaDoc](https://img.shields.io/badge/javadoc-latest-blue?style=flat-square)


## Build y Deploy
Cada vez que se ejecuta un commit, en el propio repositorio en el `Actions` hay una tarea que se está en cargada de generar un compilado del código, automáticamente se realiza un build y deploy obteniendo así los resultados de los tests y publicados en el siguiente [enlace](https://agustinesi.github.io/).

![image](https://user-images.githubusercontent.com/73068658/207105894-17503b6d-ec03-44b2-8bff-f6068a1f8d9d.png)



## Código de casos de prueba 
Siguiendo la teoría de cobertura de código MC/DC hemos creado 15 casos de pruebas, todos ellos en la clase [TrianguloTest](https://github.com/AgustinESI/ISOFT2-2022-ET.02/blob/main/src/test/java/ISOFT2_2022_ET/ISOFT2_2022_ET/TrianguloTest.java).

Todos ellos siguen dos formatos:
* Test que controlan que se lanza una excepción
```java
@Test(expected = NumerosValidosException.class)
public void cdp1() {
	Triangulo triangulo = new Triangulo();
	...
	trianguloController.tipoDeTriangulo(triangulo);
}
```

* Test que comprueba que el funcionamiento es correcto
```java
@Test()
public void cdp8() {
	Triangulo triangulo = new Triangulo();
	...
	assertEquals(trianguloController.tipoDeTriangulo(triangulo), "Isosceles Acutangulo");
}
```

# Pruebas
Los resultados de los tests y cobertura alcanzada se pueden comprobar en los enlaces de la parte inferior. La cobertura ha sido del `86%` en la clase `TrianguloController` que es donde se encuentra la lógica de negocio.

| **Pre-Mantenimiento**                     | **Post-Mantenimiento**                    |
|-------------------------------------------|-------------------------------------------|
| [Enlace 1](https://agustinesi.github.io/) | [Enlace 2](https://enriquesmo.github.io/) |
