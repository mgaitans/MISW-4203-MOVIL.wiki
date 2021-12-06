## _Resultados pruebas de accesibilidad inicial_
### Pruebas de funcionalidad inicial TalkBack
* [Video Funcionalidad Inicial TalkBack](https://drive.google.com/file/d/1Gvg2gWboOcgq7zC-fcfqjlk6e5PqTguM/view?usp=sharing)

### Conclusiones
Se puede evidenciar en el video de TalkBack, para la lectura de pantalla es necesario realizar ajustes:
1. En los encabezados iniciales de la cada lista, especificar el nombre del elemento seleccionado para identificar en que parte de la aplicación se encuentra.
2. Los contentDescription de los elementos, agregar una descripción precisa de los elementos.
3. Falla en el icono de la barra que usa para volver a la pantalla anterior, direcciona siempre al inicio y el sistema no da indicaciones de que elemento es.
4. el el detalle de un álbum seleccionado, no muestra en su totalidad la información, solo muestra la caratula, como imagen, el esto de elementos no se puede evidenciar par a el lector de pantalla. 

***

### Pruebas de "Test de Accesibilidad" 

| Inicio <br/> <img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screen2.png" width="200">  | Despliegue menú  <br/><img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screen3.png" width="200">| Lista Albumes  <br/><img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screen4.png" width="200">  | Detalle Albumes  <br/><img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screen5.png" width="200">  | Crear Album <br/><img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screen6.png" width="200">  | Lista Coleccionistas <img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screen8.png" width="200">  |
|--|--|--|--|--|--|
|No hay sugerencias | No hay sugerencias| No hay sugerencias| No hay sugerencias| [Ver sugerencias](https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/report9.txt) | No hay sugerencias|

| Detalle Coleccionista  <br/><img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screen9.png" width="200">  |Agregar Álbum a Coleccionista <br/><img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screen10.png" width="200">| Lista Artistas(Musicos) <br/> <img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screen1_artistas.png" width="200"> |
|--|--|--| 
|No hay sugerencias |  [Ver sugerencias](https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/report10.txt)| No hay sugerencias| 
### Pruebas analizador estático del código **Lint**
|<img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screen12.png" width="1200px"> |Al expandir la categoría Accessibility, se encuentran incidencias detectadas en su interior, esto para comprender qué problemas de accesibilidad existen en el proyecto y en qué lugares del código y cómo resolverlas. Como lo indica el reporte, existen 7 imágenes sin el atributo contentDescription, las cuales se deben corregir, para mejorar la accesibilidad de la app.|
|--|--| 
<br/> 

## _Resultados pruebas de accesibilidad final_
### Pruebas de funcionalidad final TalkBack
* [Video Funcionalidad Final TalkBack](https://drive.google.com/file/d/1o5O0qGYbuM6t_2tvWVbZb5QrddCkIPyh/view?usp=sharing)

### Pruebas de "Test de Accesibilidad" 

| Inicio <br/> <img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screenfinal1.png" width="200">  | Despliegue menú  <br/><img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screenfinal2.png" width="200">| Lista Albumes  <br/><img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screenfinal3.png" width="200">  | Detalle Albumes  <br/><img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screenfinal4.png" width="200">  | Crear Album <br/><img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screenfinal5.png" width="200">  | Lista Coleccionistas <img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screenfinal9.png" width="200">  |
|--|--|--|--|--|--|
|Accesibilidad sin sugerencias | Accesibilidad sin sugerencias| Accesibilidad sin sugerencias| Accesibilidad sin sugerencias|  Accesibilidad sin sugerencias |Accesibilidad sin sugerencias|

| Detalle Coleccionista  <br/><img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screenfinal6.png" width="200">  |Agregar Álbum a Coleccionista <br/><img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screenfinal7.png" width="200">| Lista Artistas(Musicos) <br/> <img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screenfinal11.png" width="200"> |Detalle Artistas(Musicos) <br/> <img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screenfinal12.png" width="200"> | 
|--|--|--|--|
|Accesibilidad sin sugerencias | Accesibilidad sin sugerencias| Accesibilidad sin sugerencias| Accesibilidad sin sugerencias|  


### Pruebas analizador estático del código final **Lint**
|<img src="https://github.com/mgaitans/MISW-4203-MOVIL/blob/main/recursos/screenfinal.png" width="1500px"> |Al ejecutar la pruebas de Lint, en la imagen se puede observar que se solucionaron todos los errores que se presentaban en cuanto a la categoría de accesibilidad.|
|--|--| 

### Conclusiones
Se ajustaron los contentDescription de los elementos, agregar una descripción a las imágenes de los elementos.
Se ajustaron en el detalle de un álbum seleccionado, no mostraba en su totalidad la información, solo muestra la caratula, como imagen, el resto de elementos no se podía evidenciar par a el lector de pantalla, esto se ajusto..