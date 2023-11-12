## Bienvenido a la Wiki de **misw4103-2023-15-pruebas-automatizadas-de-software**!

Aquí se detallará los siguientes puntos:

* [Funcionalidades utilizadas para los escenarios de prueba.](#funcionalidades-utilizada)
* [Los escenarios de pruebas](#Escenarios-de-pruebas).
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

## Pros y Contras de las herramientas utilizas

### Kraken

#### Pros

1. **Automatización Avanzada:** Kraken es una herramienta de pruebas de extremo a extremo (E2E) que realiza pruebas automatizadas en aplicaciones Android y web. Permite la validación exhaustiva de escenarios complejos que implican interacciones entre múltiples usuarios, lo que agiliza el proceso de verificación de funcionalidades críticas.

2. **Testing sin Acceso al Código Fuente:** Funciona en un enfoque de "Caja Negra", lo que significa que no necesita acceder al código fuente de la aplicación. Esto posibilita las pruebas mediante el archivo APK de Android y las URLs de las páginas web, ofreciendo flexibilidad y capacidad de prueba independientemente del acceso al código fuente.

3. **Coordinación de Comunicación entre Dispositivos:** Kraken emplea un protocolo de señalización que permite la coordinación efectiva de la comunicación entre varios dispositivos. Este enfoque es fundamental para validar escenarios complejos que involucran la interacción y colaboración entre diferentes aplicaciones y usuarios.

4. **Pruebas de Escenarios Diversos:** En un entorno donde las aplicaciones gestionan interacciones entre usuarios, versiones diferentes de una aplicación o incluso aplicaciones completamente distintas, Kraken permite la verificación exhaustiva de todas estas posibles interacciones, garantizando una cobertura de prueba integral.

5. **Escala y Compatibilidad:** Parcialmente respaldado por una Beca de Investigación de Google Latin America, Kraken está diseñado para escalar y ser compatible con diversas plataformas. Esto significa que puede adaptarse a entornos tecnológicos variados, proporcionando un conjunto de herramientas robustas y adaptadas para pruebas en distintos contextos.

#### Contras

1. **Proceso de Instalación Complejo:** La instalación de Kraken puede ser complicada debido a la necesidad de configurar el Android SDK, establecer variables de entorno, y en particular, en sistemas Windows, puede requerir pasos adicionales. Esto puede dificultar la configuración inicial para algunos usuarios.

2. **Dependencia de Versiones Específicas de Node:** La dependencia de versiones específicas de Node, como la 16.20.2, limita la flexibilidad de los usuarios, lo que puede resultar en conflictos con otras aplicaciones o librerías que podrían requerir diferentes versiones de Node.js.

3. **Problemas de Ejecución en Windows:** En comparación con sistemas UNIX, la ejecución en Windows puede presentar dificultades, ya que no todos los features se ejecutan correctamente, a menudo requiriendo una ejecución manual de cada uno. Esta disparidad entre sistemas operativos puede generar inconsistencias y pérdida de tiempo en entornos Windows.

4. **Complejidad en la Implementación de Funciones:** El proceso de encapsular pasos en JavaScript para definir comandos como 'When' o 'Then' requiere un sólido conocimiento de WebDriver.IO y JavaScript. Esto puede representar una curva de aprendizaje significativa y un desafío para aquellos con menos experiencia en estas tecnologías.

5. **Documentación Limitada y Falta de Ejemplos Detallados:** La documentación de Kraken carece de una cantidad suficiente de ejemplos prácticos y detalles en los pasos de instalación. Esta falta de información adicional puede dificultar la comprensión y la implementación para los usuarios, prolongando el proceso de aprendizaje y configuración.

6. **Falta de Reportes Detallados:** Kraken carece de la capacidad para generar informes detallados o estadísticas de los resultados de las pruebas ejecutadas. La ausencia de informes claros que indiquen dónde y por qué fallaron o pasaron las pruebas dificulta la identificación rápida y precisa de problemas o errores en el proceso de desarrollo. Esto puede ralentizar la resolución de problemas y la optimización del rendimiento de las pruebas.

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