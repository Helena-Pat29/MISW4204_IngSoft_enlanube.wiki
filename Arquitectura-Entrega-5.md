A continuación, se muestra el diagrama de arquitectura cloud implementado en la aplicación, relacionado al despliegue de la aplicación a la nube.

Diagrama de arquitectura:

![Entrega Nube 8 (4)](https://github.com/Helena-Pat29/MISW4204_IngSoft_enlanube/assets/111322573/705d016c-d515-49fd-a191-31d16d0d7fa9)


## Consideraciones:
* Para la entrega se migró la instancia encargada de exponer los endpoints para la aplicación utilizando el servicio de Cloud Run provisto por GCP, este servicio se comunica con la base de datos que se usó para las entregas anteriores y se encuentra alojada en Cloud SQL.
* Se mantiene la comunicación con el Pub/Sub para la publicación de mensajes desde el servicio.
* Se creó una función haciendo uso de la herramienta Cloud Functions, esta función se dispara cada vez que hay un mensaje nuevo en el Pub/Sub y realiza las funcionalidades de comprimir los archivos y actualizar la base de datos para cambiar el estado de los mismos.
* La configuración predeterminada de Cloud Run puede manejar satisfactoriamente 80 peticiones concurrentes. Valores mayores de peticiones concurrentes presentaran fallas en la respuesta a las peticiones.
