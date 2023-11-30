## Reporte de Pruebas VRT

Aquí se detallará los siguientes puntos:

* [Video](https://uniandes-my.sharepoint.com/:v:/g/personal/c_zapatat_uniandes_edu_co/EX9CekpxZoxGnh_jmBUBuKEBnTIG6AEukxO4ySjG_0G7Ig?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=aYIKfY)
* [Evidencias Reporte](#Evidencias)
* [Funcionalidades utilizadas para los escenarios de prueba.](#funcionalidades-utilizada)
* [Los escenarios de pruebas](#Escenarios-de-pruebas).
* [Pros y Contras de las herramientas utilizas (ResembleJS y Backstop JS).](#Pros-y-contras-de-las-herramientas-utilizas)
* [Intregantes del equipo.](#Intregantes-del-equipo)

***

## Evidencias

* [Evidencias Reporte Semana 5](https://uniandes-my.sharepoint.com/:f:/g/personal/c_zapatat_uniandes_edu_co/EnUNGiY18TlHggg4oBkc2o0B9Ac1OewDzjArNLharPirXg?e=aVX2by)
* [Evidencias Reporte Semana 6](https://uniandes-my.sharepoint.com/:f:/g/personal/c_zapatat_uniandes_edu_co/EtNqBJCW8UxCrJRyCIidgUcBfv7fJsM4KGApa4DDwOPU6Q?e=YCkAHl)

***

## Funcionalidades utilizada

Las siguientes son las funcionalidades de la ABP utilizadas esta semana para ejecutar las pruebas VRT:

| Funcionalidad |
|---------------|
| Login |
| Logout |
| Crear un Post |
| Editar un Post |
| Eliminar un Post |
| Listar Posts de forma simple y con filtros |
| Crea un Tag |
| Listar Tags |

***

## Escenarios de pruebas seleccionados para VRT.

Una vez ajustamos los escenarios que construimos durante la semana 5 para que pudieran ser ejecutados en la **version v5.8.0 de ghost**, se seleccionaron los siguientes para la ejecución de pruebas VRT:

**Consideración**, tal y como se mencionó en la semana 5, para la ejecución de cada escenario se establecieron pasos previos y pasos finales, los pasos previos involucran hacer login, limpiar información previa (post, pages, tags), ubicarnos en la vista principal.

| #  | Descripción | Resultado Esperado | Responsable |
|----|-------------|--------------------|-------------|
| 01 | Hacer login, ir a la vista de Post | Se espera no ver Posts. | @cparadac |
| 02 | Hacer login, ir a la vista de Post, crear un nuevo Post, publicar dicho Post, ir a la vista de Posts, | Se espera evidenciar el post previamente creado. | @cparadac |
| 03 | Hacer login, ir a la vista de Post, crear un nuevo Post, publicar dicho Post, ir a la vista de Posts, validar la existencia del Post, Eliminar el Post, volver a la vista de Posts | Se espera no ver Posts. | @jctorresm1 |
| 04 | Hacer login, ir a la vista de Post, crear un nuevo Post, ir a la vista de Post, ir a la vista de Post tipo Draft. | Se espera ver un post listado en formato draft. | @jctorresm1 |
| 05 | Hacer login, ir a la vista de Post, crear un nuevo Post, Publicar de forma programa el Post, ir a la vista de Post programados. | Se espera ver dicho Post en la vista de programados. | @cparadac |
| 06 | Hacer login, ir a la vista de Post, crear un nuevo Post, ir a la vista de Post, ir a la vista de Post tipo Draft, selecionar el post y editar, publicar el post, ir a la vista de Post, ir a la vista de Post tipo Draft. | Se espera no ver el Post en la lista de Draft. | @icgodmemAndes |
| 07 | Hacer login, ir a la vista de Post, crear un nuevo Post, Publicar de forma programada el Post, ir a la vista de Post tipo programados, validar la existencia del Post, editar el Post, Cancelar la publicación del Post, ir a la vista de Post, ir a la vista de Post programados. | Se espera no ver un Post en la lista de programados. | @cczapatat |
| 08 | Hacer login, ir a la vista de Post, agregar un nuevo Post, ir a la vista de Post Draft, selecionar Post, editar Post, Publicar de forma programada, ir a la vista de Post, ir a la vista de Post tipo Draft. | Se espera no ver el Post en esta vista. | @cczapatat |
| 09 | Hacer login, ir a la vista de Post, crear un nuevo Post, Publicar Post, ir a la vista de Post, selecionar y editar Post, Eliminar Post, ir a la vista de Post. | Se espera no ver el Post en la vista de lista de Post. | @icgodmemAndes |
| 10 | Hacer login, ir a la vista de Tags, crear un nuevo Tag sin prefijo #, ir a la vista de lista de Tags. | Se esperar ver el tag listado en estado público. | @jctorresm1 |

***

## Pros y Contras de las herramientas utilizas

### Resemble JS

#### Pros

1. **Configuración Sencilla y Rápida:** La simplicidad en la configuración de ResembleJS facilita la adopción y puesta en marcha del proceso de pruebas visuales.
2. **Metodología Iterativa para Comparaciones:** La orientación hacia iteraciones en la metodología de ResembleJS facilita la realización de comparaciones visuales de manera estructurada y repetitiva.
3. **Compatibilidad con Múltiples Navegadores:** La capacidad de ejecución en múltiples navegadores amplía el alcance de las pruebas visuales, asegurando una mayor cobertura y confiabilidad.
4. **Compatibilidad con Cualquier Framework de JavaScript:** La versatilidad para integrarse con cualquier framework de JavaScript brinda flexibilidad a los equipos de desarrollo, permitiéndoles utilizar sus herramientas preferidas.

#### Contras

1. **Generación Manual de Reportes HTML**: La necesidad de generar manualmente los informes HTML podría resultar en una carga adicional para los usuarios, sugiriendo la posible mejora de una generación automática.

2. **Validación Manual de Resultados**: La dependencia de la validación manual para establecer si la prueba falla o pasa podría aumentar el riesgo de interpretaciones subjetivas y ralentizar el proceso de corrección.

3. **Documentación Insuficiente**: La falta de documentación puede representar un desafío para nuevos usuarios, lo que destaca la importancia de una documentación más completa y accesible.

### Backstop JS

#### Pros
1. **Generación Automática de Reportes VRT:** La capacidad de BackstopJS para generar automáticamente informes de pruebas visuales simplifica la revisión y comprensión de los resultados.

2. **Validación Automática en Pruebas VRT:** La validación automática de pruebas visuales contribuye a una mayor fiabilidad y confianza en los resultados, reduciendo la carga de trabajo manual.

3. **Integración Sencilla en CI/CD:** La facilidad de integración en entornos de Integración Continua/Despliegue Continuo (CI/CD) mejora la eficiencia y la rapidez del proceso de desarrollo.

4. **Adaptabilidad al Motor de Pruebas Necesario:** La capacidad para ajustarse al motor de pruebas necesario brinda una mayor flexibilidad, permitiendo a los equipos adaptarse a sus preferencias.

5. **Personalización del Tamaño de Pantalla:** La capacidad de personalizar el tamaño de pantalla mejora la versatilidad de las pruebas, asegurando una cobertura más realista.


#### Contras

1. **Limitación a Google Chrome:** La restricción de BackstopJS a Google Chrome como navegador puede limitar la cobertura, especialmente en entornos donde se utilizan otros navegadores.

2. **Falta de Documentación Suficiente:** La carencia de una documentación exhaustiva puede complicar la adopción de BackstopJS para nuevos usuarios, lo que destaca la importancia de mejorar la documentación disponible.

## Intregantes del equipo

|Integrante | Email uniandes | Usuario github |
|-----------|----------------|----------------|
| Jhon Muñoz | je.munozr1@uniandes.edu.co | @icgodmemAndes |
| Cristian Eduardo Parada Criales | c.paradac@uniandes.edu.co | @cparadac |
| Juan Carlos Torres | jc.torresm1@uniandes.edu.co | @jctorresm1 |
| Cristian Camilo Zapata Torres | c.zapatat@uniandes.edu.co | @cczapatat |