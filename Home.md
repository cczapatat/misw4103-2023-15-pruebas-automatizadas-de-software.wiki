## Bienvenido a la Wiki de **misw4103-2023-15-pruebas-automatizadas-de-software**!

Aquí se detallará los siguientes puntos:

* [Funcionalidades utilizadas para los escenarios de prueba.](#funcionalidades-utilizada)
* [Los escenarios de pruebas](#Escenarios-de-pruebas).
* [Instrucciones ejecución pruebas con Kraken](#Instrucciones-de-ejecucion-pruebas-Kraken)
* [Pros y Contras de las herramientas utilizas (Kraken y Cypress).](#Pros-y-contras-de-las-herramientas-utilizas)
* [Intregantes del equipo.](#Intregantes-del-equipo)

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
| 01 | Hacer login, ir a la vista de Post | Se espera no ver Posts. | @cparadac |
| 02 | Hacer login, ir a la vista de Post, crear un nuevo Post, publicar dicho Post, ir a la vista de Posts, | Se espera evidenciar el post previamente creado. | @cparadac |
| 03 | Hacer login, ir a la vista de Post, crear un nuevo Post, publicar dicho Post, ir a la vista de Posts, validar la existencia del Post, Eliminar el Post, volver a la vista de Posts | Se espera no ver Posts. | @jctorresm1 |
| 04 | Hacer login, ir a la vista de Post, crear un nuevo Post, ir a la vista de Post, ir a la vista de Post tipo Draft. | Se espera ver un post listado en formato draft. | @jctorresm1 |
| 05 | Hacer login, ir a la vista de Post, crear un nuevo Post, Publicar de forma programa el Post, ir a la vista de Post programados. | Se espera ver dicho Post en la vista de programdos. | @cparadac |
| 06 | Hacer login, ir a la vista de Post, crear un nuevo Post, ir a la vista de Post, ir a la vista de Post tipo Draft, selecionar el post y editar, publicar el post, ir a la vista de Post, ir a la vista de Post tipo Draft. | Se espera no ver el Post en la lista de Draft. | @icgodmemAndes |
| 07 | Hacer login, ir a la vista de Post, crear un nuevo Post, Publicar de forma programada el Post, ir a la vista de Post tipo programados, validar la existencia del Post, editar el Post, Cancelar la publicación del Post, ir a la vista de Post, ir a la vista de Post programados. | Se espera no ver un Post en la lista de programados. | @cczapatat |
| 08 | Hacer login, ir a la vista de Post, agregar un nuevo Post, ir a la vista de Post Draft, selecionar Post, editar Post, Publicar de forma programada, ir a la vista de Post, ir a la vista de Post tipo Draft. | Se espera no ver el Post en esta vista. | @cczapatat |
| 09 | Hacer login, ir a la vista de Post, crear un nuevo Post, Publicar Post, ir a la vista de Post, selecionar y editar Post, Eliminar Post, ir a la vista de Post. | Se espera no ver el Post en la vista de lista de Post. | @icgodmemAndes |
| 10 | Hacer login, ir a la vista de Tags, crear un nuevo Tag sin prefijo #, ir a la vista de lista de Tags. | Se esperar ver el tag listado en estado público. | @jctorresm1 |
| 11 | Hacer login, ir a la vista de Tags, crear un nuevo Tag con prefijo #, ir a la vista de lista de Tags. | Se esperar ver el tag listado en estado interno. | @icgodmemAndes |
| 12 | Hacer login, ir a la vista de Tags, crear un nuevo Tag de forma pública, ir a la vista de Post, crear un nuevo Post, agregar tag previo al Post, publicar Post, ir a la vista de Post, filtrar Post por el tag previo. | Se espera ver el Post en la lista con el filtro de tag. | @cczapatat | 
| 13 | Hacer login, ir a la vista de Tags, crear un nuevo Tag sin usar prefijo de #, ir a la vista de Tags, selecionar el tag previo, editar el tag, eliminar el tag, ir a la vista de Tags. | Se espera no ver el tag en el listado. | @icgodmemAndes |
| 14 | Hacer login, ir a la vista de Page | Se espera no ver Pages. | @cparadac |
| 15 | Hacer login, ir a la vista de Page, crear una nueva Page, publicar dicha Page, ir a la vista de Page, | Se espera evidenciar la page previamente creada. | @cparadac |
| 16 | Hacer login, ir a la vista de Page, crear una nueva Page, publicar dicha Page, ir a la vista de Page, selecionar la Page, eliminar la Page, ir a la vista de Pages. | Se espera no ver la Page en el listado. | @icgodmemAndes |
| 17 | Hacer login, ir a la vista de Page, crear una nueva Page, ir a la vista de Page, filtra page por Draft. | Se espera ver la Page en el listado de Page tipo Draft. | @jctorresm1 |
| 18 | Hacer login, ir a la vista de Page, crear una nueva Page, Publicar la Page de forma programada, ir a la vista de Pages, filtrar por tipo programadas. | Se espera ver la Page en el listado de tipo programadas. | @cczapatat |
| 19 | Hacer login, ir a la vista de Tags, crear una nueva tag sin el prefijo #, ir a la vista de Tags, ir a la vista de Page, crear una nueva Page, agregar el Tag previo a la Page, publicar Page, ir a la vista de Page, filtrar Page usado el tag previo. | Se espera ver la Page en el listado filtrado por el tag. | @jctorresm1 |
| 20 | Hacer login, ir a la vista de Page, crear una nueva Page, publicar Page, ir a la vista principal, hacer click en el buscador, buscar por el titúlo del Page previo, hacer click en el resultado. | Se espera ver la Page en modo edición. | @cczapatat |

***

## Instrucciones-de-ejecucion-pruebas-Kraken

- Instale el aplicativo kraken en su computador siguiendo las instrucciones que se encuentra en: https://thesoftwaredesignlab.github.io/Kraken/#installation
- Despliegue la aplicación Ghost de forma local siguiendo este tutorial: https://misovirtual.virtual.uniandes.edu.co/codelabs/ghost-local-deployment/index.html#0
- Descargue este repositorio ejecutando en su consola el comando 
```
git clone https://github.com/cczapatat/misw4103-2023-15-pruebas-automatizadas-de-software.git
```
- Desde la consola entre a la carpeta creada al clonar el repositorio
- Ubique la consola dentro de la carpeta Kraken con el comando CD
```
cd kraken
```
- Dentro de la carpeta kraken del proyecto ejecute el comando npm install
- Puede usar el comando `npx kraken-node run` ó `kraken-node run` para correr las pruebas
- En el archivo properties.json que se encuentra dentro de la carpeta kraken debe cambiar la variable `BASE_URL` a `http://localhost:2368`.


## Pros y Contras de las herramientas utilizas

### Kraken

#### Pros

#### Contras

### Cypress

#### Pros

#### Contras

***

## Intregantes del equipo

|Integrante | Email uniandes | Usuario github |
|-----------|----------------|----------------|
| Jhon Muñoz | je.munozr1@uniandes.edu.co | @icgodmemAndes |
| Cristian Eduardo Parada Criales | c.paradac@uniandes.edu.co | @cparadac |
| Juan Carlos Torres | jc.torresm1@uniandes.edu.co | @jctorresm1 |
| Cristian Camilo Zapata Torres | c.zapatat@uniandes.edu.co | @cczapatat |