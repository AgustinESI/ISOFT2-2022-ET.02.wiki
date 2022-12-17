Tras la ejecución y respectiva comprobación obtenemos los siguientes cambios

## Mantenimiento correctivo.
Localizar y eliminar defectos que potencialmente pueden causar fallos.

| **ID** | **Plugin** | **Clase**                          | **Error**                                                                                                                                    | **Impacto** | **Prioridad** | **Asignación**           | **Fecha inicio** | **Fecha fin** | **Issue**                                                      |
|--------|------------|------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|-------------|---------------|--------------------------|------------------|---------------|----------------------------------------------------------------|
| 1      | FindBugs   | ISOFT2_2022_ET.ISOFT2_2022_ET.Main | Found reliance on default encoding in ISOFT2_2022_ET.ISOFT2_2022_ET.Main.<static initializer for Main>(): new java.util.Scanner(InputStream) | Alto        | 2             | Agustín Sánchez          | 17-12-2022       | 17-12-2022    | [#2](https://github.com/AgustinESI/ISOFT2-2022-ET.02/issues/2) |
| 2      | FindBugs   | ISOFT2_2022_ET.ISOFT2_2022_ET.Main | Possible null pointer dereference of value in ISOFT2_2022_ET.ISOFT2_2022_ET.Main.leerEnteros() on exception path                             | Media       | 3             | Enrique Sánchez-Migallón | 17-12-2022       | 17-12-2022    | [#3](https://github.com/AgustinESI/ISOFT2-2022-ET.02/issues/3) |

## Mantenimiento perfectivo.

## Mantenimiento preventivo.

## Mantenimiento adaptativo.