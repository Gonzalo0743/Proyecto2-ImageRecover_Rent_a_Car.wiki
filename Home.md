# Rent A Car & Image Recovery

### Instituto Tecnológico de Costa Rica
Área Académica Ingeniería en Computadores

Algoritmos y Estructuras de Datos II - II Proyecto Programado

II Semestre 2021

* Gonzalo Acuña Madrigal - 2020113084
* Mauro Navarro Obando - 2018170753
* Yordan Rojas Díaz - 2019072623

Planificación (Azure Devops):

https://dev.azure.com/mauronav006/Image%20Recovery-Rent%20a%20Car


## a. Descripción del problema

Esta es la Wiki asignada para el Proyecto 2 del curso de Algoritmos y estructruas de datos 2. 

Este proyecto busca evidenciar el conocimiento adquirido con respecto a los temas de diseño de algorítmos, algorítmos genéticos y algorítmo de backtracking. Para esto el proyecto plantea la creación de una aplicación que a su vez está compuesta por dos aplicaciones que van orientadas a objetivos diferentes.

La primera es la aplicación basada en la elaboración de un algorítmo genético que debe ser utilizado para la reconstrucción de una imagen. Para esto se debe proporcionar una imagen a la aplicación a la cual le falte un segmento o exista la posibilidad de eliminar dicho segmento de algún modo. Con esto, el algorítmo deberá determinar una aproximación del segmento faltante a lo largo de **n** iteraciones. Es imprescindible que se utilicen cada uno de los conceptos vistos en clase con respecto a estos algorítmos, tales como : Desarrollo de un genoma, Generación de poblaciones, Función que califique individuos (fitness), mezcla de individuos (crossover), mutación e inversión. Una vez que el algorítmo encuentra la solución o una aproximación aceptable debe mostrarla al usuario.

La segunda aplicación está enfocada en el desarrollo de un algorítmo de backtracking que se utlice para encontrar el mejor camino posible entre dos ciudades. Para ello se requerirá del uso de un grafo como estructura de datos para almacenar la información de las cuidades. El usuario debe ser capaz de seleccionar 2 cuidades aleatorias entre las opciones que se presentan en el grafo, posteriormente, el algorítmo de backtracking inicia su labor, comparando los caminos (valores de las aristas del grafo) para determinar cual es el camino que requiere menor gasto de gasolina para viajar de la cuidad inicial a la final. Cabe recalcar que acá se simula que esto es orientado a una empresa de alquiler de automóviles, por lo que al encontrar la mejor ruta, se le debe presentar al cliente la mejor opción para alquilar de entre los autos disponibles.

En ambas aplicaciones se deben utilizar buenas prácticas para el diseño y elaboración de algorítmos. 


## b. Diagramas de clases


![DiagramadeClases-Proyecto2](https://user-images.githubusercontent.com/50973343/139526429-d651b54f-243d-49ca-8af9-5876e3d2053d.png)


## c. Descripción de las estructuras de datos desarrolladas.

### c.1 Qt
Qt es un Framework utilizado para crear interfaces de usuario y aplicaciones multiplataforma. En esta ocasión, es utilizada para crear los elementos de la interfaz como las ventanas y los botones de las mismas. Además, las ventanas dirigidas también son creadas con Qt.

[[https://github.com/Gonzalo0743/Proyecto2-ImageRecover_Rent_a_Car/blob/master/Wiki/Qt%20Example.png]]

### c.2 Estructura Grafo
Un grafo en el ámbito de las ciencias de la computación es un tipo abstracto de datos, que consiste en un conjunto de nodos y un conjunto de arcos que establecen relaciones entre los nodos. En este caso los Nodos representarán la información de las cuidades a las entre las cuales puede viajar un usuario. Las aristas o arcos representan las distacias entre cuidades. 

***


## d. Descripción detallada de los algoritmos desarrollados.

### d.1 Algorítmo Genético:

Se desarrolla un algorítmo genético el cual se utiliza para dar tratamiento a una imágen, con el objetivo principal de reconstruir una sección de la imágen utilizando los conceptos que conforman una estructura correcta de un algortímo genético. En este caso dicho algorítmo se ha orientado al tratamiento de una matriz, la cual como tal es una representación interna de una imagen; el algorítmo determina un sector de la imagen que se encuentre completo y utiliza este como objetivo, de este modo genera una población inicial del tamaño del sector faltante y empieza a generar poblaciones conformadas por individuos que son sub imagenes, a estas se les determina un valor de proximidad con respecto al objetivo basándose en algunas reglas que hemos determinado.
Con forme las generaciones pasan el objetivo es que el algoritmo vaya acercándose al objetivo hasta que tenga logre generar la imagen que va en el segmento faltante, ya sea la imagen enxacta o una apriximación bastante cercana.
El algoritmo se basa en la generación de una población inicial y luego un ciclo de iteraciones que califica a los individuos de la población y si aun no hay un resultado certero se hace una reproducción de individuos para generar una nueva población de imágenes.

### d.2 Algorítmo de Backtracking:

El algorítmo de backtracking para este proyecto va orientado al recorrido de un grafo, esto con la intención de poder viajar entre cada uno de los nodos del grafo y determinar cuál es el camino más óptimo para un supuesto automóvil si el cuaal requiere viajar de un punto A a un punto B.
El algorítmo de back tracking tomará una de las soluciones, hasta encontrar una combinacón que se acomode a los requerimientos, y a continúa hasta llegar al punto B, si en una de las iteraciones, una solución no cumple el objetivo, el algoritmo retrocederá hasta la última solución que se acomode al objetivo y de acá intentará con otro camino del grafo hasta encontrar el más óptimo para la solución.

## e. Probelmas encontrados.

### e.1  Descomposición de una imagen en una matriz de colores: 

Hubo diversos problemas para lograr representar una imagen como una mátriz con codigos de colores. Logramos solucionar este problema utilizando la librería de OpenCV para C++.

### e.2 Unión de librerías de Qt y OpenCV: 

Las imagenes se representaban y creaban con la librería de OpenCV y la interfaz on Qt por tanto debimo unir ambas librerías para trabajar correctamente.


***

