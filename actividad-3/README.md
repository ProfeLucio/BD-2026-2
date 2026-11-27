# Actividad 3 · El territorio en datos

**Bases de Datos · MySQL · Trabajo en equipo y entrega individual**

En equipo, resuelvan las preguntas de su grupo y los pasos comunes sobre la base de datos `geografia`. Cada integrante deberá publicar en su propio repositorio el script completo que ejecutó, las evidencias de cada ejercicio y la identificación de su grupo.

## Fechas de la actividad

| Momento | Qué deben hacer |
| --- | --- |
| **Viernes 27 de noviembre de 2026 · Durante la clase** | Completen el **check-in presencial** con el profesor durante el espacio de trabajo en clase. |
| **Martes 1 de diciembre de 2026 · Hasta las 11:59 p. m. (hora de Colombia)** | Cada integrante debe haber subido a su repositorio de GitHub el script completo, el README de su entrega y todas las capturas. |

## Check-in en clase · Viernes 27 de noviembre

Durante el espacio de trabajo en clase, **todos los estudiantes** deben resolver y ejecutar estas tres tareas en MySQL:

1. Ejecuten la **consulta 1** y la **consulta 2** de su grupo, en la sección **Consultas sobre la carga original**, justo después de importar el script y antes de modificar la base.
2. Completen el **paso C1** de la preparación común con `ALTER TABLE` y comprueben que el atributo quedó agregado a la tabla de ciudades.
3. Presenten al profesor las dos consultas con sus resultados y la ejecución de C1 con su comprobación. El profesor registra el **check-in del grupo** cuando valida las tres tareas.

Después de la validación, continúen con las preguntas 3 y 4. Como esas consultas también se evalúan sobre la carga original, ejecútenlas en una copia local sin cambios o recarguen el script después de guardar la evidencia de C1. Si recargan el script, vuelvan a aplicar C1 antes de seguir con C2.

## Descargar los datos de práctica

- [Descargar data_geografia.sql](./data_geografia.sql?raw=true)
- [Descargar data_geografia.zip](./data_geografia.zip?raw=true)

El ZIP contiene el mismo script. Si eligen el ZIP, descomprímanlo antes de importar el archivo SQL en MySQL.

## Orden de trabajo

1. Importen [`data_geografia.sql`](./data_geografia.sql) en una base local de práctica. El archivo elimina y vuelve a crear la base `geografia`.
2. Resuelvan las **preguntas 1 y 2** con los datos originales y completen el check-in en clase. Luego resuelvan las **preguntas 3 y 4** sobre la carga original.
3. Con C1 ya aplicado en la base de trabajo, completen los **pasos C2 a C9** de la preparación común. Luego resuelvan las **preguntas 5 y 6** de su grupo.
4. Resuelvan desde la **pregunta 7** hasta la última de su grupo, en el orden indicado. Comprueben qué registros se afectan antes y después de cada cambio. Usen una copia desechable cuando el enunciado lo indique y hagan los cambios mediante SQL.

## Entrega individual en GitHub

Cada estudiante debe publicar en su propio repositorio una carpeta `actividad-3/` con estos elementos:

- **`README.md` de la entrega.** Indique su nombre completo, el número de grupo tal como aparece en esta guía y los nombres de todos sus integrantes. Enlace el script y identifique cada captura con el paso común o la pregunta que documenta.
- **`actividad-3.sql`.** Guarde la solución completa acordada por el grupo y ejecutada por usted. Incluya las consultas, la preparación común y las operaciones asignadas de actualización, eliminación u otros cambios. Identifique cada bloque con un comentario, por ejemplo, `-- Paso común C1` o `-- Pregunta 1`. Siga el orden de trabajo de esta guía.
- **`evidencias/`.** Incluya capturas legibles de cada paso común y de cada pregunta de su grupo. Para cada consulta, muestre el resultado tal como aparece en MySQL, incluso si devuelve cero filas. Si el enunciado pide dos versiones, muestre ambos resultados. Para los cambios de estructura o datos, muestre las comprobaciones de antes y después. Si una operación es rechazada, capture el mensaje de MySQL y la comprobación del estado de los datos.

## Sustentación grupal

De las **preguntas 1 a 6** de su grupo, escojan las **cinco consultas** que les hayan resultado más retadoras. Para cada una, expliquen el requerimiento, por qué la eligieron y cómo construyeron la solución. Ejecútenla e interpreten sus resultados. Todos los integrantes deben estar preparados para explicar cualquiera de las cinco. Las consultas que solo verifican cambios quedan fuera de esta selección.

## Preparación común para todos los grupos

Los **pasos C1 a C9** son obligatorios para todos los grupos. Hagan **C1 durante el check-in**, después de las preguntas 1 y 2. Hagan **C2 a C9** después de las preguntas 3 y 4 y antes de las preguntas 5 y 6 de su grupo. En los pasos C1 a C6, usen `ALTER TABLE` para cambiar la estructura de las tablas. En los pasos C7 a C9, trabajen con los registros. Los datos de práctica son ficticios.

- **Paso C1.** Agregue a la tabla de ciudades el atributo de población estimada en habitantes. Debe admitir números enteros mayores o iguales a cero y permitir que el dato quede sin valor cuando se desconozca.
- **Paso C2.** Agregue a la tabla de ciudades el atributo de superficie en kilómetros cuadrados, con dos decimales. Si la superficie se conoce, debe ser mayor que cero. Si se desconoce, deje el dato sin valor.
- **Paso C3.** Agregue a la tabla de ciudades un atributo para indicar si un registro está activo o inactivo. Los registros existentes deben quedar activos y los nuevos deben quedar activos por defecto.
- **Paso C4.** Agregue a la tabla de ciudades el atributo de año de referencia de las estimaciones. Permita que quede sin valor cuando el año se desconozca.
- **Paso C5.** Cambie la longitud máxima del atributo de nombre en la tabla de ciudades a 200 caracteres. Conserve las restricciones que ya tiene ese atributo.
- **Paso C6.** Agregue a la tabla de departamentos un atributo temporal de observaciones de hasta 250 caracteres. Compruebe que el atributo quedó creado y después elimínelo sin perder los demás datos.

| Código DIVIPOLA | Ciudad | Población | Superficie (km²) |
|---|---|---:|---:|
| 05001 | Medellín | 2500000 | 380.00 |
| 05088 | Bello | 550000 | 150.00 |
| 76001 | Cali | 2200000 | 560.00 |
| 76109 | Buenaventura | 310000 | 6078.00 |
| 76520 | Palmira | 350000 | 1160.00 |
| 76834 | Tuluá | 210000 | 910.00 |
| 27001 | Quibdó | 130000 | 3300.00 |
| 19001 | Popayán | 320000 | 512.00 |
| 52001 | Pasto | 400000 | 1100.00 |
| 52356 | Ipiales | 115000 | 1700.00 |

- **Paso C7.** Actualice los registros de las diez ciudades con la población y la superficie indicadas en la tabla de datos de práctica. Use 2026 como año de referencia. No modifique las demás ciudades.
- **Paso C8.** Agregue a la tabla de divisiones administrativas un registro ficticio llamado «Zona de Pruebas» en Colombia, con código internacional CO-ZPR, sin código local y tipo «Zona experimental».
- **Paso C9.** Agregue a la tabla de ciudades dos registros ficticios asociados con la Zona de Pruebas. Para Puerto Laboratorio, registre 12000 habitantes y 40 km². Para Villa Ensayo, registre 8000 habitantes y 25 km². Ambos registros deben quedar sin código DIVIPOLA y con año de referencia 2026.

## Grupos y preguntas

Busquen su nombre y resuelvan las preguntas del grupo al que pertenecen. La numeración empieza en 1 en cada grupo.

### Grupo 01

**Integrantes**

- Balanta Moreno Ruby Yajaira
- Angulo Panameño Wainer Jesus
- Dajome Mosquera Jhoyner Duvan
- Castillo Lozano Maycol Estiwar

**Consultas sobre la carga original**

- **Pregunta 1.** Liste los países y territorios de la tabla correspondiente con sus nombres y códigos internacionales de dos y tres caracteres, ordenado alfabéticamente por nombre.
- **Pregunta 2.** Presente cada país o territorio junto con el nombre del continente al que pertenece.
- **Pregunta 3.** Presente todos los países y territorios junto con sus divisiones administrativas. Conserve también aquellos que no tienen divisiones registradas.
- **Pregunta 4.** Identifique el mayor y el menor número de ciudades registradas por división administrativa colombiana, considerando también las divisiones sin ciudades.

**Consultas de análisis después de la preparación común**

- **Pregunta 5.** Calcule la población acumulada de las ciudades con estimaciones conocidas en cada departamento colombiano. Distinga los departamentos sin estimaciones de aquellos con población conocida.
- **Pregunta 6.** Construya un informe único para Chocó, Valle del Cauca, Cauca y Nariño que incluya los cuatro departamentos, cantidad de ciudades registradas, cantidad con estimaciones completas, población acumulada, superficie acumulada de las ciudades con estimaciones completas, densidad conjunta y población promedio conocida. Conserve los departamentos sin estimaciones y distinga datos desconocidos de ceros reales.

**Operaciones de mantenimiento**

- **Pregunta 7.** Actualice a 320000 habitantes la población de Buenaventura, conservando su superficie y año de referencia.
- **Pregunta 8.** En una copia desechable de la base, retire las ciudades de Colombia cuyo nombre comienza por «San» y cuya población es desconocida. Documente los registros afectados y restaure la copia a su estado anterior.

### Grupo 02

**Integrantes**

- Ciro Garcia Daniel Fernando
- Vallecilla Riascos Angel Ali
- Montaño Valverdes Elcy Jireth

**Consultas sobre la carga original**

- **Pregunta 1.** Identifique los países y territorios cuyo nombre comienza por la letra C.
- **Pregunta 2.** Elabore un directorio de las divisiones administrativas de Colombia, Perú y Ecuador, indicando nombre, tipo y país.
- **Pregunta 3.** Presente todas las divisiones administrativas junto con sus ciudades, incluso cuando no exista ninguna ciudad registrada.
- **Pregunta 4.** Calcule el promedio de ciudades registradas por división administrativa de Colombia, incluyendo las divisiones sin ciudades.

**Consultas de análisis después de la preparación común**

- **Pregunta 5.** Calcule la superficie total registrada y la población promedio de las ciudades con estimaciones conocidas de cada departamento.
- **Pregunta 6.** Elabore un informe de prioridades de actualización que identifique los departamentos colombianos con al menos una ciudad registrada y más de la mitad de sus ciudades sin población conocida. Incluya cantidad total, cantidad pendiente y porcentaje pendiente; ordene de mayor a menor prioridad.

**Operaciones de mantenimiento**

- **Pregunta 7.** Incremente en un 5 % la población registrada de las ciudades del Valle del Cauca que tienen estimaciones conocidas. Redondee al habitante más cercano.
- **Pregunta 8.** En una copia desechable, intente retirar el departamento Valle del Cauca mientras conserve ciudades asociadas. Documente el resultado y explique cómo se protege la integridad de la información. No desactive las restricciones de integridad.

### Grupo 03

**Integrantes**

- Valdelamar Celorio Harvey Hernando
- Sinisterra Paredes Yenifer Paola
- Castro Olaya Sandra Nahomy

**Consultas sobre la carga original**

- **Pregunta 1.** Identifique los países y territorios cuyo nombre termina en «ia».
- **Pregunta 2.** Presente las ciudades del Valle del Cauca junto con el código internacional de su departamento.
- **Pregunta 3.** Identifique los países y territorios que no tienen divisiones administrativas registradas.
- **Pregunta 4.** Identifique las divisiones administrativas colombianas cuya cantidad de ciudades registradas supera el promedio de ciudades por división administrativa de Colombia. Incluya las divisiones sin ciudades en el cálculo del promedio.

**Consultas de análisis después de la preparación común**

- **Pregunta 5.** Identifique los departamentos cuya población acumulada registrada supera un millón de habitantes.
- **Pregunta 6.** Presente un informe de calidad por continente con cantidad de países y territorios, cantidad sin divisiones administrativas y porcentaje de países y territorios sin divisiones. Incluya todos los continentes y evite duplicidades.

**Operaciones de mantenimiento**

- **Pregunta 7.** Cambie a 2027 el año de referencia de las ciudades del Valle del Cauca que tienen población y superficie conocidas.
- **Pregunta 8.** En una copia desechable, retire las divisiones administrativas de Ecuador que no tengan ciudades asociadas, conservando el país y las divisiones de los demás países. Compruebe el resultado y restaure la copia.

### Grupo 04

**Integrantes**

- Micolta Garces Jorge Ivan
- Vivas Moreno Luygy Ruben
- Estupiñan Valenzuela Erika Alexandra

**Consultas sobre la carga original**

- **Pregunta 1.** Encuentre los países y territorios que contienen la palabra «Isla» en su nombre.
- **Pregunta 2.** Construya la ficha geográfica de Buenaventura: ciudad, código DIVIPOLA, departamento, país y continente.
- **Pregunta 3.** Identifique las divisiones administrativas de Colombia que no tienen ciudades registradas.
- **Pregunta 4.** Presente por continente la cantidad de países y territorios, divisiones administrativas y ciudades registradas, evitando contabilizar varias veces un mismo país, división administrativa o ciudad.

**Consultas de análisis después de la preparación común**

- **Pregunta 5.** Presente la mayor y menor población conocida de las ciudades de cada departamento con estimaciones disponibles.
- **Pregunta 6.** Elabore una consulta que muestre, por departamento colombiano, la cantidad de ciudades registradas, cuántas tienen población conocida y la suma de esa población. Con los resultados, explique por qué esa suma no representa la población real de Colombia y por qué la ausencia de registros no demuestra que un departamento carezca de ciudades.

**Operaciones de mantenimiento**

- **Pregunta 7.** Marque como inactivas las ciudades de Antioquia cuya población todavía sea desconocida.
- **Pregunta 8.** Reactive las ciudades de Antioquia que fueron desactivadas en el requerimiento anterior.
- **Pregunta 9.** En una copia desechable de la base, retire las ciudades de Colombia cuyo nombre comienza por «San» y cuya población es desconocida. Documente los registros afectados y restaure la copia a su estado anterior.

### Grupo 05

**Integrantes**

- Vidal Sinisterra Antony Yesid
- Valencia Portocarrero Dylan Enrique
- Ruiz Hinestroza Paola Andrea
- Celorio Garces David Ferney

**Consultas sobre la carga original**

- **Pregunta 1.** Identifique las ciudades cuyo nombre comienza por «San» o «Santa».
- **Pregunta 2.** Presente las ciudades registradas de Chocó, Valle del Cauca, Cauca y Nariño, indicando su departamento y país.
- **Pregunta 3.** Presente todas las divisiones administrativas de Perú y Ecuador y el nombre de sus ciudades, cuando existan.
- **Pregunta 4.** Determine la cantidad total de registros de cada una de las cuatro tablas.

**Consultas de análisis después de la preparación común**

- **Pregunta 5.** Identifique el nombre de la ciudad o ciudades con la mayor población conocida de la tabla de ciudades, incluyendo empates.
- **Pregunta 6.** Presente todos los departamentos colombianos con la cantidad total de ciudades, cantidad de ciudades con población conocida y porcentaje de cobertura de ese dato. Para departamentos sin ciudades, indique cobertura no aplicable.

**Operaciones de mantenimiento**

- **Pregunta 7.** Cambie el nombre de Villa Ensayo por Villa Experimental, conservando el mismo registro y los valores de los demás atributos.
- **Pregunta 8.** Traslade Villa Experimental al Valle del Cauca sin crear un nuevo registro ni perder sus datos.
- **Pregunta 9.** Elimine de la tabla de ciudades el registro de Villa Experimental. Verifique que los demás registros de ciudades del Valle del Cauca permanezcan intactos.

### Grupo 06

**Integrantes**

- Marquinez Rebolledo Miguel Fidencio
- Perea Micolta Rosa Maria
- Ramirez Ramos Sebastian

**Consultas sobre la carga original**

- **Pregunta 1.** Presente las ciudades cuyo nombre contiene la secuencia «a» y cuyo código DIVIPOLA comienza por 76.
- **Pregunta 2.** Identifique las divisiones administrativas que tienen el mismo nombre en países diferentes. Muestre cada pareja una sola vez.
- **Pregunta 3.** Construya un directorio de países, divisiones administrativas y ciudades que conserve todos los países, aun cuando falten los niveles inferiores.
- **Pregunta 4.** Determine cuántos países y territorios están registrados en cada continente.

**Consultas de análisis después de la preparación común**

- **Pregunta 5.** Identifique el nombre de la ciudad o ciudades con la menor superficie conocida, incluyendo empates.
- **Pregunta 6.** Identifique los departamentos con cobertura de población inferior al 50 %, excluyendo los que no tienen ciudades registradas.

**Operaciones de mantenimiento**

- **Pregunta 7.** Retire las ciudades que todavía pertenecen a la Zona de Pruebas, sin afectar ciudades de otras divisiones.
- **Pregunta 8.** Retire la Zona de Pruebas una vez que no tenga ciudades asociadas. Compruebe que Colombia y sus demás divisiones permanezcan intactas.

### Grupo 07

**Integrantes**

- Bolaños Salcedo Juan Camilo
- Giraldo Manjarres Alison Andrea
- Ruiz Gil Miguel Angel

**Consultas sobre la carga original**

- **Pregunta 1.** Encuentre las divisiones administrativas que no tienen código local registrado.
- **Pregunta 2.** Presente los países de América cuyos nombres contienen la letra «a» y que tienen divisiones administrativas registradas. No repita países.
- **Pregunta 3.** Identifique los continentes que tienen países o territorios registrados, pero ninguna ciudad registrada.
- **Pregunta 4.** Determine cuántas divisiones administrativas tiene registradas cada país, incluyendo aquellos con cero registros.

**Consultas de análisis después de la preparación común**

- **Pregunta 5.** Calcule la densidad poblacional de cada ciudad que tenga población y superficie conocidas, expresada en habitantes por kilómetro cuadrado con dos decimales.
- **Pregunta 6.** Presente por país la población acumulada de las ciudades con estimaciones conocidas y la cantidad de ciudades que aportaron al cálculo. Incluya todos los países, aun si no tienen estimaciones.

**Operaciones de mantenimiento**

- **Pregunta 7.** Actualice a 320000 habitantes la población de Buenaventura, conservando su superficie y año de referencia.
- **Pregunta 8.** En una copia desechable, retire las divisiones administrativas de Ecuador que no tengan ciudades asociadas, conservando el país y las divisiones de los demás países. Compruebe el resultado y restaure la copia.

### Grupo 08

**Integrantes**

- Foronda Sanchez Juan Pablo
- Mena Clarete Ana Sofia
- Torres Cortes Valery Nikolle

**Consultas sobre la carga original**

- **Pregunta 1.** Presente los diferentes tipos de división administrativa existentes, sin repetirlos.
- **Pregunta 2.** Presente las ciudades de Colombia cuyo nombre comienza por «B», acompañadas del nombre del departamento y del país.
- **Pregunta 3.** Presente todas las divisiones administrativas de América, con sus ciudades cuyo nombre empieza por «San». Las divisiones sin ciudades que cumplan esa condición también deben aparecer.
- **Pregunta 4.** Determine cuántas ciudades tiene registradas cada división administrativa de Colombia, incluyendo las que tienen cero.

**Consultas de análisis después de la preparación común**

- **Pregunta 5.** Calcule la densidad conjunta de las ciudades con ambos datos conocidos de cada departamento, utilizando la población acumulada y la superficie acumulada correspondientes.
- **Pregunta 6.** Identifique las ciudades cuya población conocida supera el promedio de las ciudades con población conocida de su propio departamento.

**Operaciones de mantenimiento**

- **Pregunta 7.** Incremente en un 5 % la población registrada de las ciudades del Valle del Cauca que tienen estimaciones conocidas. Redondee al habitante más cercano.
- **Pregunta 8.** En una copia desechable de la base, retire las ciudades de Colombia cuyo nombre comienza por «San» y cuya población es desconocida. Documente los registros afectados y restaure la copia a su estado anterior.

### Grupo 09

**Integrantes**

- Angulo Garces Valentina
- Gomez Martinez Dylan David
- Angulo Ramos Julio Cesar

**Consultas sobre la carga original**

- **Pregunta 1.** Identifique las ciudades cuyo código DIVIPOLA está comprendido entre 05000 y 05999, inclusive.
- **Pregunta 2.** Identifique los países que tienen al menos una ciudad registrada en el sistema, sin repetirlos.
- **Pregunta 3.** Genere dos versiones independientes del directorio de divisiones administrativas y sus ciudades, conservando todas las divisiones aunque no tengan ciudades: una comenzando por la tabla de divisiones administrativas y otra comenzando por la tabla de ciudades. Ambas deben conservar exactamente las mismas divisiones y producir el mismo conjunto de resultados.
- **Pregunta 4.** Identifique los departamentos colombianos con más de dos ciudades registradas.

**Consultas de análisis después de la preparación común**

- **Pregunta 5.** Identifique los departamentos con al menos dos ciudades con población conocida y cuyo promedio de población supera los 300000 habitantes.
- **Pregunta 6.** Presente los tres departamentos con mayor población acumulada conocida, excluyendo los que no tienen estimaciones. En caso de empate, ordene por nombre.

**Operaciones de mantenimiento**

- **Pregunta 7.** Cambie a 2027 el año de referencia de las ciudades del Valle del Cauca que tienen población y superficie conocidas.
- **Pregunta 8.** En una copia desechable, intente retirar el departamento Valle del Cauca mientras conserve ciudades asociadas. Documente el resultado y explique cómo se protege la integridad de la información. No desactive las restricciones de integridad.

### Grupo 10

**Integrantes**

- Mosquera Martinez Eder Santiago
- Ramirez Castaño Ethan Steven
- Garcia Machado Oscar David

**Consultas sobre la carga original**

- **Pregunta 1.** Presente las diez primeras ciudades en orden alfabético inverso.
- **Pregunta 2.** Elabore un directorio de ciudades cuyos departamentos tengan un código local registrado, incluyendo todos los niveles geográficos.
- **Pregunta 3.** Genere dos versiones independientes del directorio de países y territorios con sus divisiones administrativas, conservando todos los países y territorios aunque no tengan divisiones, intercambiando el orden de las dos tablas de origen. Explique por qué ambas conservan los mismos países.
- **Pregunta 4.** Identifique los continentes con al menos veinte países o territorios registrados.

**Consultas de análisis después de la preparación común**

- **Pregunta 5.** Calcule la población acumulada de las ciudades con estimaciones conocidas en cada departamento colombiano. Distinga los departamentos sin estimaciones de aquellos con población conocida.
- **Pregunta 6.** Identifique los departamentos con cobertura de población inferior al 50 %, excluyendo los que no tienen ciudades registradas.

**Operaciones de mantenimiento**

- **Pregunta 7.** Actualice a 320000 habitantes la población de Buenaventura, conservando su superficie y año de referencia.
- **Pregunta 8.** En una copia desechable, retire las divisiones administrativas de Ecuador que no tengan ciudades asociadas, conservando el país y las divisiones de los demás países. Compruebe el resultado y restaure la copia.

### Grupo 11

**Integrantes**

- De La Ossa Cali Santiago
- Payan Lopez Joan Esteban
- Rivas Caicedo Laura Valentina

**Consultas sobre la carga original**

- **Pregunta 1.** Liste los países y territorios de la tabla correspondiente con sus nombres y códigos internacionales de dos y tres caracteres, ordenado alfabéticamente por nombre.
- **Pregunta 2.** Presente todas las divisiones administrativas junto con sus ciudades, incluso cuando no exista ninguna ciudad registrada.
- **Pregunta 3.** Presente los países con más de veinte divisiones administrativas registradas.
- **Pregunta 4.** Determine cuántas divisiones administrativas de cada tipo existen en cada país.

**Consultas de análisis después de la preparación común**

- **Pregunta 5.** Identifique el nombre de la ciudad o ciudades con la mayor población conocida de la tabla de ciudades, incluyendo empates.
- **Pregunta 6.** Identifique las ciudades cuya población conocida supera el promedio de las ciudades con población conocida de su propio departamento.

**Operaciones de mantenimiento**

- **Pregunta 7.** Cambie a 2027 el año de referencia de las ciudades del Valle del Cauca que tienen población y superficie conocidas.
- **Pregunta 8.** En una copia desechable de la base, retire las ciudades de Colombia cuyo nombre comienza por «San» y cuya población es desconocida. Documente los registros afectados y restaure la copia a su estado anterior.
