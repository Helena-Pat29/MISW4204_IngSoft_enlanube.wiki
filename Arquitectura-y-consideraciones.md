A continuación, se muestra el diagrama de arquitectura cloud implementado en la aplicación, relacionado al despliegue de la aplicación a la nube.

### Diagrama de arquitectura:
![ArquitecturaNube](https://user-images.githubusercontent.com/22594624/234030394-97d55f90-7446-4c9f-944e-df4532a39d97.png)

### Consideraciones:
- Las imágenes de docker utilizadas y subidas al Container Registry son estables y reflejan el contenido actual del desarrollo de la aplicación.
- Las instancias creadas corresponden a las imágenes de docker y hacen referencia a la lógica de la aplicación en cuanto a su usabilidad y características. Las instancias son relacionadas a la implementación de la aplicación que se usó de forma local, por lo que cada parte de la arquitectura corresponde a su diseño inicial.
- Las reglas de firewall permiten la comunicación entre cada una de las instancias.
- Los servicios adicionales como Redis permite el funcionamiento correcto para el procesamiento de los archivos.
- La base de datos CloudSQL está conectada con el servicio de pruebas alojado en AWS y permite conocer su funcionamiento gracias al monitoreo del desempeño.
- Los archivos son almacenados en la instancia y son clasificados según su estado, cargados y procesados.