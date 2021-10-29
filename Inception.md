# Objetivos
* Desarrollar la  aplicación Android nativa, que usa el patrón Model-View-ViewModel (MVVM) y consume servicios expuestos en una API REST para la aplicación web _Vinilos_
* Usar buenas prácticas para prevenir errores de desempeño, en aplicaciones móviles, que están relacionados con consumo de recursos (memoria, CPU)
* Evaluar la calidad de una aplicación Android nativa, mediante el uso de herramientas para automatización de pruebas de fragmentación, reconocimiento, de extremo a extremo y basadas en APIs
* Aplicar técnicas y prácticas de ingeniería de software ágil para desarrollo de aplicaciones móviles

# Descripción
El equipo ha sido contratado por la empresa The Software Design Company (TSDC) para crear la versión para dispositivos móviles de la aplicación _Vinilos_. Para la versión móvil se usará una API REST que está previamente desarrollada y es muy similar a la API que estamos usando en la versión web de _Vinilos_. El reto principal con la versión móvil de _Vinilos_ es replicar la funcionalidad existente, teniendo en cuenta las restricciones de diseño que imponen los dispositivos móviles a nivel de hardware, políticas del sistema operativo Android y su modelo de programación. El desarrollo del proyecto sera realizado usando el lenguaje de programanción Kotlin.

## Enunciado del proyecto Vinilos
Pese al auge de las plataformas digitales de música como iTunes o Spotify, existe un creciente grupo de personas que prefieren escuchar música en formatos tradicionales como los discos en vinilo. Es por esta razón que se quiere desarrollar una aplicación que proporcione al coleccionista aficionado la posibilidad de adquirirlos nuevos o usados, ya sea mediante compra o intercambio.<br>
Se espera que por medio de este sistema los usuarios visitantes y los coleccionistas puedan conocer los vinilos disponibles. Por cada uno, la información de los músicos, las canciones y, para los artistas, los premios que el artista ha recibido (si es que tiene alguno). Adicionalmente, un coleccionista debe poder comprar, vender o intercambiar álbumes.<br>
Un coleccionista puede ser comprador, vendedor o ambos. La información del coleccionista debe incluir su nombre, información de contacto (teléfono y correo electrónico) la cual es privada para el sistema, y sus artistas favoritos.<br>
Un coleccionista puede ser comprador, vendedor o ambos. La información del coleccionista debe incluir su nombre, información de contacto (teléfono y correo electrónico) la cual es privada para el sistema, y sus artistas favoritos<br>
La aplicación debe ser muy llamativa para los usuarios e incluir una galería en donde sea fácil filtrar y buscar por distintos criterios como el nombre del album, del artista, de la casa discográfica o del género.<br>
Cada álbum debe caracterizarse por un nombre, la imagen de la carátula, la fecha de salida al mercado, una descripción, el género, la casa discográfica, el artista (o lista de artistas) y el listado de tracks. Los usuarios registrados en la aplicación pueden hacer comentarios sobre los álbumes.<br>
Del artista (que puede ser un músico o una banda) se requiere información como su nombre, una fotografía y un texto con una breve descripción. Si es una banda se debe conocer la fecha de formación, mientras que si es un músico se requiere su fecha de nacimiento.<br>
También es importante conocer los premios que ha recibido el artista y la organización que otorga los premios.
### Modelo conceptual
![](https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/modelo_conceptual.png)

# Backlog
En el siguiente proyecto sólo se listan las HU que pertenecen al Backlog del proyecto de acuerdo a las iteraciones planificadas.
https://github.com/mgaitans/MISW-4203-MOVIL/projects/2

# Tablero del proyecto
Los issues estan organizados por labels: `HU` y `subtask`. Así mismo se crearon 3 Milestones `Sprint 1` `Sprint 2` y `Sprint 3` según las iteraciones planteadas pare el proyecto. Se decidio que en este proyecto solo se tendran listadas las subtareas para tener un mejor entendiemiento del estatus de los issues en el transcurso del Sprint.
https://github.com/mgaitans/MISW-4203-MOVIL/projects/1

# Mapa de Historias de Usuario

Enlace a Miro: [Mapa de Historias de Usuario](https://miro.com/app/board/o9J_lqcJt1Q=/)

![Mapa HU](https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/mapa_hu.jpg)

# Formato cálculo de velocidad
Para el `Sprint 1` la velocidad da un total de 25 puntos.
[Formato Calculo de velocidad](https://docs.google.com/spreadsheets/d/1tnp21qBWpwl3cun-OoNq9KmhyzM6byV0/edit#gid=659416104)


# Reunión de equipo
### Planeación
Para la estimación de las HU se uso la técnica **T-Shirt Sizing**, consiste en que miembro del equipo indica si considera que la tarea a estimar es: _XS (Extra Small)_, _S (Small)_, _M (Medium)_, _L (Large_), _XL (extra-large)_ o _XXL (Double Extra-Large)_.
Se considera que la talla L equivale a 8 puntos de HU según la secuencia de Fibonacci, esto solo para ayudarnos a estimar los puntos de HU a partir la HU base y realizar el cálculo de velocidad.

[Reunión de planeación](https://drive.google.com/file/d/1v7a_14DGbpUaDqb3D7SwQ-dz6QcLN9_d/view?usp=sharing)

### Inception
#### Semana 1
##### Paticipantes
| Nombre                | Correo                     |
|-----------------------|----------------------------|
| Ginett Rosales        | g.rosales@uniandes.edu.co  |
| Carlos Pinto          | c.pintov@uniandes.edu.co   |
| Maria Angelica Gaitan | m.gaitans@uniandes.edu.co  |
| Daniel Quiceno        | d.quicenoc@uniandes.edu.co |
##### Temas y acuerdos alcanzados en la reunión
1. Conformacición del equipo
2. Accuerdos
3. Metodología
4. Establecer la reunión de planeación
5. Distribuir las HU para realizar el detalle antes de la planeación
6. Se estrableción la metodología de trabajo para la gestión de tareas en GitHub
7. Se estableció la herraienta [https://uizard.io/](Uizard.io) para crear el prototipo de la aplicación
8. Se revisó el enunciado del proyecto y las HU

#### Semana 2
##### Paticipantes
| Nombre                | Correo                     |
|-----------------------|----------------------------|
| Ginett Rosales        | g.rosales@uniandes.edu.co  |
| Carlos Pinto          | c.pintov@uniandes.edu.co   |
| Maria Angelica Gaitan | m.gaitans@uniandes.edu.co  |
| Daniel Quiceno        | d.quicenoc@uniandes.edu.co |
##### Temas y acuerdos alcanzados en la reunión
1. Revisión de ambiente local
2. Revision de feedback del tutor
2. Asignación de tareas

##### Video de la reunión de grupo
[Reunión Semana 2](https://drive.google.com/file/d/1fzm-vrXMiSwa9H5E2smwBGoQz6W7Zanv/view?usp=sharing)

# Prototipo digital 
### Para interactuar con el prototipo: https://app.uizard.io/p/282d1f0e

![Prototipo general](https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/prototipo.png) 
### Navegación
![Navegación](https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/prototipo_navegacion.png)
# Retrospectiva