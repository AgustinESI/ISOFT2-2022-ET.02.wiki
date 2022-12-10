Siguiendo la teoría de cobertura de código MC/DC hemos creado 15 casos de pruebas, todos ellos en la clase [TrianguloTest](https://github.com/AgustinESI/ISOFT2-2022-ET.02/blob/main/src/test/java/ISOFT2_2022_ET/ISOFT2_2022_ET/TrianguloTest.java).

Todos ellos siguen dos formatos:
* Test que controlan que se lanza una excepción
```java
@Test(expected = NumerosValidosException.class)
public void cdp1() {
	Triangulo triangulo = new Triangulo();
	triangulo.setLado1(0);
	triangulo.setLado2(0);
	triangulo.setLado3(0);
	triangulo.setAngulo1(0);
	triangulo.setAngulo2(0);
	triangulo.setAngulo3(0);
	trianguloController.tipoDeTriangulo(triangulo);
}
```

* Test que comprueba que el funcionamiento es correcto
```java
@Test()
public void cdp8() {
	Triangulo triangulo = new Triangulo();
	triangulo.setLado1(5);
	triangulo.setLado2(7);
	triangulo.setLado3(5);
	triangulo.setAngulo1(60);
	triangulo.setAngulo2(60);
	triangulo.setAngulo3(60);
	assertEquals(trianguloController.tipoDeTriangulo(triangulo), "Isosceles Acutangulo");
}
```


Los resultados de los tests y cobertura alcanzada se pueden comprobar en el siguiente [enlace](https://agustinesi.github.io/).

