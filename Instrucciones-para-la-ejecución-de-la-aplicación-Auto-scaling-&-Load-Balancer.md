La inicialización del worker esta automatiza en el instance template utilizado para la creación del grupo de instancias. 

Para validar el estado del worker, se ingresa a través del SSH y se corre el comando "docker ps -a". En caso que el contenedor no esté corriendo, se puede correr la imagen del worker utilizando el siguiente comando:

```
docker run -d --name celery --env POSTGRES_USER=postgres --env POSTGRES_PASSWORD=admin --env POSTGRES_HOST=34.29.148.57 --env POSTGRES_DB=sistema_conversion --env REDIS_URL= redis://10.128.0.3:6379/0 --env GOOGLE_APPLICATION_CREDENTIALS=/app/cloud-uniandes-8-90b478e8abe1.json [gcr.io/cloud-uniandes-8/celery:amd64-latest](http://gcr.io/cloud-uniandes-8/celery:amd64-latest) sh -c "python /usr/local/bin/wait_for_db.py && celery -A celery_worker.celery worker --loglevel=info"

```

La configuración de GCP para el instance gruop no permite detenerlo por lo que en operación normal al menos una VM del instance group está encendida. Nota: Para efectos de ahorro de costos vamos a desactivar el Auto-scaling y se pone 0 como número de VMs para conservar la configuración del grupo sin tener máquinas encendidas y ahorrar créditos)

La comunicación con la aplicación se realiza a través del IP Externo del Load Balancing 35.201.67.148 a través del puerto 80.

Nota: El detalle de las configuraciones realizadas para las políticas de Auto-scaling y Load Balancing se incluyen en el documento:

[Politicas de Auto-scaling y balanceador de carga](https://github.com/Helena-Pat29/MISW4204_IngSoft_enlanube/blob/e699933a39c909c7a8b2c319efac87606c7518e9/Resultados%20Testing/ResultadosTestingWeek5/Pol%C3%ADticas%20de%20Autoscaling%20y%20Balanceador%20de%20Carga.pdf)