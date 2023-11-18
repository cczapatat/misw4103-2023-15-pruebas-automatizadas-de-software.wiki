## Reporte de Pruebas VRT

Aquí se detallará los siguientes puntos:

* [Evidencias Reporte](https://uniandes-my.sharepoint.com/:f:/g/personal/c_zapatat_uniandes_edu_co/EnUNGiY18TlHggg4oBkc2o0B9Ac1OewDzjArNLharPirXg?e=aVX2by)
* [Funcionalidades utilizadas para los escenarios de prueba.](#funcionalidades-utilizada)
* [Los escenarios de pruebas](#Escenarios-de-pruebas).
* [Pros y Contras de las herramientas utilizas (Kraken y Cypress).](#Pros-y-contras-de-las-herramientas-utilizas)
* [Intregantes del equipo.](#Intregantes-del-equipo)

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

1. 

2.

3.

4. 

5.

#### Contras

1.

2.

3.

4.

5.

6.

### Backstop JS

#### Pros
1. 

2. 

3. 

4. 

5.

6.

7.

#### Contras

1.

2.

3.

4. 

5.

## Intregantes del equipo

|Integrante | Email uniandes | Usuario github |
|-----------|----------------|----------------|
| Jhon Muñoz | je.munozr1@uniandes.edu.co | @icgodmemAndes |
| Cristian Eduardo Parada Criales | c.paradac@uniandes.edu.co | @cparadac |
| Juan Carlos Torres | jc.torresm1@uniandes.edu.co | @jctorresm1 |
| Cristian Camilo Zapata Torres | c.zapatat@uniandes.edu.co | @cczapatat |