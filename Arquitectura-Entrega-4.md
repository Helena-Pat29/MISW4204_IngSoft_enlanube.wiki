A continuación, se muestra el diagrama de arquitectura cloud implementado en la aplicación, relacionado al despliegue de la aplicación a la nube.

Diagrama de arquitectura:

![image](https://github.com/Helena-Pat29/MISW4204_IngSoft_enlanube/assets/111322573/4fa8b75b-7d5e-4f92-a603-672c23a06efb)



## Consideraciones:

* Haciendo uso de los grupos de instancias administrados (MIG) se realizó el auto-scaling del Web Server, el Web Server escalará hasta un máximo de 3 instancias cuando las instancias excedan el 60% del uso de la CPU.  Los nodos para que se despliegan sobre dos zonas de
disponibilidad de GCP.
* Se implementó un Load Balancer con el fin de redirigir la carga a cada una de las instancias creada por el MIG.
* Haciendo uso de los grupos de instancias administrados (MIG) se realizó el auto-scaling del Worker, el Worker escalará hasta un máximo de 3 instancias cuando las instancias excedan el 60% del uso de la CPU.
* Implementación del Servicio de Mensajes Cloud Pub/Sub a través del cual los servidores web y los procesos workers se comunican. Para este componente se realizó la implementación usando pull, por lo cual el worker no se debió configurar un load balancer para el worker.