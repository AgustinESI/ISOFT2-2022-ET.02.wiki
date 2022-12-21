# Mantenimiento
# Informe de diagnóstico
Tras la ejecución del comando `mvn site:site` obtenemos la siguiente [información](https://agustinesi.github.io/), partiendo de aqui generamos un informe de diagnóstico con los respectivos cambios.

## Mantenimiento correctivo.
**Objetivo**: Localizar y eliminar defectos que potencialmente pueden causar fallos.

| **ID** | **Plugin** | **Clase**                          | **Error**                                                                                                                                    | **Impacto** | **Prioridad** | **Asignación**           | **Fecha inicio** | **Fecha fin** | **Issue**                                                      |
|--------|------------|------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|-------------|---------------|--------------------------|------------------|---------------|----------------------------------------------------------------|
| 1      | FindBugs   | ISOFT2_2022_ET.ISOFT2_2022_ET.Main | Found reliance on default encoding in ISOFT2_2022_ET.ISOFT2_2022_ET.Main.<static initializer for Main>(): new java.util.Scanner(InputStream) | Alto        | 2             | Agustín Sánchez          | 17-12-2022       | 17-12-2022    | [#2](https://github.com/AgustinESI/ISOFT2-2022-ET.02/issues/2) |
| 2      | FindBugs   | ISOFT2_2022_ET.ISOFT2_2022_ET.Main | Possible null pointer dereference of value in ISOFT2_2022_ET.ISOFT2_2022_ET.Main.leerEnteros() on exception path                             | Media       | 3             | Enrique Sánchez-Migallón | 17-12-2022       | 17-12-2022    | [#3](https://github.com/AgustinESI/ISOFT2-2022-ET.02/issues/3) |

## Mantenimiento perfectivo.
**Objetivo**: Mejorar o añadir funcionalidad debido a cambios en losrequisitos de un producto software.

| **ID** | **Plugin** | **Clase**                                               | **Error**                                                                                       | **Impacto** | **Prioridad** | **Asignación** | **Fecha inicio** | **Fecha fin** | **Issue**                                                    |
| ---------- | -------------- | ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------- | ----------------- | ------------------ | -------------------- | ----------------- | ---------------------------------------------------------------- |
| 1          | \-             | ISOFT2\_2022\_ET.ISOFT2\_2022\_ET.model.TrianguloController | Remplazar la funcionalidad y añadirla a la clase Triangulo para mejorar la eficiencia y compresión. | Medio           | 4                 | Enrique Sánchez-Migallón    | 18-12-2022           | 18-12-2022        | [#1](https://github.com/AgustinESI/ISOFT2-2022-ET.02/issues/4) |

## Mantenimiento preventivo.
**Objetivo**: Modificar el software para mejorar sus propiedades sin alterar sus especificaciones funcionales.

| **ID** | **Plugin** | **Clase** | **Error**                                                                                                                                                      | **Impacto** | **Prioridad** | **Asignación**       | **Fecha inicio** | **Fecha fin** | **Issue**                                                    |
| ---------- | -------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- | ----------------- | ------------------------ | -------------------- | ----------------- | ---------------------------------------------------------------- |
| 1          | Javadoc        | \-            | Ampliar la documentación de las clases como se indica en el plugin [JavaDoc](https://agustinesi.github.io/apidocs/index.html)                                    | Bajo            | 1                 | Agustín Sánchez          | 18/12/2022           | 18/12/2022        | [#1](https://github.com/AgustinESI/ISOFT2-2022-ET.02/issues/5) |
| 2          | Checkstyle     | \-            | Solucionar los problemas de codificación existentes en la aplicación acorde a los indicados en  la [documentación](https://agustinesi.github.io/checkstyle.html) | Alto            | 4                 | Enrique Sánchez-Migallón | 18/12/2022           | 18/12/2022        | [#2](https://github.com/AgustinESI/ISOFT2-2022-ET.02/issues/6) |


## Mantenimiento adaptativo.
**Objetivo**: Adaptarse a cambios en el entorno de trabajo

| **ID** | **Plugin** | **Clase** | **Error**                                                                                                        | **Impacto** | **Prioridad** | **Asignación** | **Fecha inicio** | **Fecha fin** | **Issue**                                                    |
| ---------- | -------------- | ------------- | -------------------------------------------------------------------------------------------------------------------- | --------------- | ----------------- | ------------------ | -------------------- | ----------------- | ---------------------------------------------------------------- |
| 1          | Maven          | pom.xml       | Actualizar la versión de Junit por una [vulenrabilidad](https://nvd.nist.gov/vuln/detail/cve-2020-15250) existente | Alto            | 4                 | Agustín Sánchez    | 18/12/2022           | 18/12/2022        | [#1](https://github.com/AgustinESI/ISOFT2-2022-ET.02/issues/7) |


# Informe de ejecución
Creada a rama [mantenimiento](https://github.com/AgustinESI/ISOFT2-2022-ET.02/tree/mantenimiento). No vemos la necesidad de crear subramas para la resolución de los diferentes cambios propuestos anteriormente, las issues han sido credas para cada uno de los problemas encontrados y asignadas a un desarrollador, ajustando a una fecha.
Tras la realización de cambios se realiza un [Pull Request](https://github.com/AgustinESI/ISOFT2-2022-ET.02/pull/8). Se ejecuta otra vez el comando `mvn site:site` y se obtiene el siguiente [resultado](https://enriquesmo.github.io/).

| **Pre-Mantenimiento**                     | **Post-Mantenimiento**                    |
|-------------------------------------------|-------------------------------------------|
| [Enlace 1](https://agustinesi.github.io/) | [Enlace 2](https://enriquesmo.github.io/) |
