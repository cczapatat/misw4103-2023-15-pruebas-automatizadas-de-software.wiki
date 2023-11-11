## Bienvenido a la Wiki de **misw4103-2023-15-pruebas-automatizadas-de-software**!

Aquí se detallará los siguientes puntos:

* Funcionalidades utilizadas para los escenarios de pruebas.
* Los escenarios de pruebas.
* Pros y Contras de las herramientas utilizaas (Kraken y Cypress).
* Intregantes del equipo.

***

## Funcionalidades utilizada

Para la selección de las siguientes funcionalidades se dió importancía a la experiencia de actividades previas como fueron las pruebas exploratorias de semana 1 y las actividades relacionadas a la generación de presupuesto y estrategía de pruebas.

| Funcionalidad |
|---------------|
| Login |
| Logout |
| Crear un Post |
| Editar un Post |
| Eliminar un Post |
| Listar Posts de forma simple y con filtros |
| Crear una Página |
| Editar un Página |
| Eliminar una Página |
| Listar Páginas de forma simple y con filtros |
| Crea un Tag |
| Listar Tags |

***

## Escenarios de pruebas.

Los siguientes escenarios fueron diseñados con el objetivo de validar ciertas combinaciones de las funcionalidades anteriormente descritas.

**Consideración**, para la ejecución de cada escenario se establecieron pasos previos y pasos finales, los pasos previos involucran hacer login, limpiar información previa (post, pages, tags), ubicarnos en la vista principal.

| #  | Descripción | Resultado Esperado | Responsable |
|----|-------------|--------------------|-------------|
| 01 | Hacer login, ir a la vista de Post | Se espera no ver Posts. | |
| 02 | Hacer login, ir a la vista de Post, crear un nuevo Post, publicar dicho Post, ir a la vista de Posts, | Se espera evidenciar el post previamente creado. | |
| 03 | Hacer login, ir a la vista de Post, crear un nuevo Post, publicar dicho Post, ir a la vista de Posts, validar la existencia del Post, Eliminar el Post, volver a la vista de Posts | Se espera no ver Posts. | |
| 04 | Hacer login, ir a la vista de Post, crear un nuevo Post, ir a la vista de Post, ir a la vista de Post tipo Draft. | Se espera ver un post listado en formato draft. | |
| 05 | Hacer login, ir a la vista de Post, crear un nuevo Post, Publicar de forma programa el Post, ir a la vista de Post programados. | Se espera ver dicho Post en la vista de programdos. |
| 06 | Hacer login, ir a la vista de Post, crear un nuevo Post, ir a la vista de Post, ir a la vista de Post tipo Draft, selecionar el post y editar, publicar el post, ir a la vista de Post, ir a la vista de Post tipo Draft. | Se espera no ver el Post en la lista de Draft. | |
| 07 | Hacer login, ir a la vista de Post, crear un nuevo Post, Publicar de forma programada el Post, ir a la vista de Post tipo programados, validar la existencia del Post, editar el Post, Cancelar la publicación del Post, ir a la vista de Post, ir a la vista de Post programados. | Se espera no ver un Post en la lista de programados. | |
| 08 | Hacer login, ir a la vista de Post, agregar un nuevo Post, ir a la vista de Post Draft, selecionar Post, editar Post, Publicar de forma programada, ir a la vista de Post, ir a la vista de Post tipo Draft. | Se espera no ver el Post en esta vista. | |
| 09 | Hacer login, ir a la vista de Post, crear un nuevo Post, Publicar Post, ir a la vista de Post, selecionar y editar Post, Eliminar Post, ir a la vista de Post. | Se espera no ver el Post en la vista de lista de Post. | |
| 10 | Hacer login, ir a la vista de Tags, crear un nuevo Tag sin prefijo #, ir a la vista de lista de Tags. | Se esperar ver el tag listado en estado público. | |
| 11 | Hacer login, ir a la vista de Tags, crear un nuevo Tag con prefijo #, ir a la vista de lista de Tags. | Se esperar ver el tag listado en estado interno. | |
| 12 |
| 13 |
| 14 |
| 15 |
| 16 |
| 17 |
| 18 |
| 19 |
| 20 |