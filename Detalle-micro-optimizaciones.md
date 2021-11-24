# Detalle micro-optimizaciones

* Para esta entrega se aplicó el uso de corrutinas en todos los componentes internos de la aplicación tanto a nivel de networkadapter, repository y view models.
* También se aplicaron estructuras para el manejo de caché en el archivo CachéManager en la carpeta network.
* De igual forma se utilizaron estrategias de recuperación de datos y caché en todas las funcionalidades. Cabe recalcar que se está utilizando Cache falling back to network, pero al momento de realizar una modificación a la data, para que los cambios se puedan ver reflejados en la aplicación, se obliga a refrescar la caché. Esto solo en los métodos que realizan post.
* También se utilizaron estructuras de tipo HashMap para mejorar el rendimiento del acceso a datos.

# Buenas prácticas 
* mejorar consumo de memoria
* evitar ANRs
* mejorar accesibilidad