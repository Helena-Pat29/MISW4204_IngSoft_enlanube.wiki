# Despliegue en la nube GCP
A continuación se describe el procedimiento utilizado para el despliegue en la nube (Google Cloud Platform) de la aplicación de conversión de archivos.

## Requisitos
* Docker instalado en la máquina local
* Cuenta activa en Google Cloud
* Proyecto creado en Google Cloud
* Repositorio de código

## Creación de instancias en GCP
Para realizar el despliegue de la aplicación en GCP es necesario crear 3 instancias en Compute Engine y una adicional de Cloud SQL:

### Compute Engine
**nfs:** Esta instancia se utilizará para almacenar los archivos cargados en la aplicación, así como los archivos comprimidos.

**webserver:** Esta instancia contiene la aplicación en ejecución y será el punto de entrada para las peticiones que se realizarán a través de Postman.

**worker:** Esta instancia tendrá el server de Redis y Celery en ejecución, esto hará el trabajo de broker y realizará la conversión de los archivos de forma asíncrona. 

![imagen](https://user-images.githubusercontent.com/111393614/233888483-52c83754-b186-4c67-ba7c-57e77e6db9da.png)

Para la creación de las instancias basta con navegar al menú `Compute Engine` y seleccionar la opción `Instancias de VM`, dar click en el botón `CREAR INSTANCIA` y llenar los datos necesarios, en la opción asociada al Firewall seleccionar los checkbox relacionados con HTTP y HTTPS y finalizar la creación de las instancias.

![imagen](https://user-images.githubusercontent.com/111393614/233888745-99831dcb-d675-45e8-be31-a1fae0432e11.png)

Por último, navegar a `Red de VPC / Firewall` y agregar una regla para el puerto de redis `6379`

### Cloud SQL
**dbinstancia:** Esta instancia se encarga de la base de datos en Postgres y almacenará la información de las tareas y usuarios que genere la aplicación.

Para la creación de esta instancia navegar al menú `SQL` y seleccionar la opción `CREAR INSTANCIA`, seleccionar el motor de base de datos a utilizar, en este caso PosgerSQL y llenar los datos necesarios, hacer click en el botón de crear.

Una vez creada la instancia navegar a `Conexiones / Herramientas de redes` y en la opción `Redes autorizadas` agregar la IP externa de las instancias correspondientes al `webserver` y `worker`, de esta forma ambas instancias podrán acceder a la base de datos.

## Generación de imágenes de docker
Para realizar el despliegue de la aplicación en las instancias creadas anteriormente es necesario generar las imágenes de docker de manera local y posteriormente subir las imágenes al `Container Registry` en Google Cloud.

Para generar las imágenes se debe correr el siguiente comando en la terminal, cambiando `<INSTANCE>` por la instancia a generar (web, celery):

```
docker build -t gcr.io/cloud-uniandes-8/<INSTANCE>:amd64-latest --platform linux/amd64 .
```

Una vez generadas las imágenes se deben subir al Container registry usando el siguiente comando:

```
docker push gcr.io/cloud-uniandes-8/<INSTANCE>:amd64-latest
```

Si navegamos al menú de Container Registry en GCP, veremos algo como esto:

![imagen](https://user-images.githubusercontent.com/111393614/233892210-40179eb1-a50a-4840-82a1-67695a72b96c.png)

## Despliegue de los componentes en las instancias

Una vez cargadas las imágenes debemos acceder a cada instancia a través de SSH y una vez dentro correr el siguiente comando para descargar la imagen de docker deseada:

Para la instancia `worker`

```
docker pull gcr.io/cloud-uniandes-8/celery:amd64-latest
```

Para la instancia `webserver`

```
docker pull gcr.io/cloud-uniandes-8/web:amd64-latest
```

Por último, se debe crear el contenedor dentro de la instancia a partir de la imagen previamente descargada. En cada uno de los comandos siguientes se deben ajustar las variables de entorno para que correspondan con las IP de de los servicios expuestos.

Para la instancia `worker`

```
docker run -d --name celery --env POSTGRES_USER=postgres --env POSTGRES_PASSWORD=admin --env POSTGRES_HOST=34.72.46.43 --env REDIS_URL=redis://10.128.0.3:6379/0 -v /nfs/uploaded-files:/nfs/uploaded-files -v /nfs/processed-files:/nfs/processed-files gcr.io/cloud-uniandes-8/celery:amd64-latest sh -c “python /usr/local/bin/wait_for_db.py && celery -A celery_worker.celery worker --loglevel=info”
```

Para la instancia `webserver`

```
docker run -d --name web -p 8000:8000 --env POSTGRES_USER=postgres --env POSTGRES_PASSWORD=admin --env POSTGRES_DB=sistema_conversion --env POSTGRES_HOST=34.29.148.57 --env REDIS_URL=redis://10.128.0.3/0 -v /nfs/uploaded-files:/nfs/uploaded-files -v /nfs/processed-files:/nfs/processed-files gcr.io/cloud-uniandes-8/web:amd64-latest sh -c “python /usr/local/bin/wait_for_db.py && gunicorn --bind 0.0.0.0:8000 app:app”
```

Es posible que el contenedor de web presente problemas porque no encuentra la instancia de la base de datos, esto puede ocurrir por una condición de carrera entre ambas instancias. Si esto llega ocurrir, es necesario detener el contenedor de la instancia `webserver` de la siguiente forma:

```
docker stop web
docker remove web
```

Una vez ejecutado el comando se puede volver a subir el contenedor

```
docker run -d --name web -p 8000:8000 --env POSTGRES_USER=postgres --env POSTGRES_PASSWORD=admin --env POSTGRES_DB=sistema_conversion --env POSTGRES_HOST=34.29.148.57 --env REDIS_URL=redis://10.128.0.3/0 -v /nfs/uploaded-files:/nfs/uploaded-files -v /nfs/processed-files:/nfs/processed-files gcr.io/cloud-uniandes-8/web:amd64-latest sh -c “python /usr/local/bin/wait_for_db.py && gunicorn --bind 0.0.0.0:8000 app:app”
```