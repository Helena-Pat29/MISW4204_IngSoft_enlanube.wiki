A continuación, se muestra el diagrama de arquitectura cloud implementado en la aplicación, relacionado al despliegue de la aplicación a la nube.

### Diagrama de arquitectura:
![Cloud vpd](https://user-images.githubusercontent.com/111393614/236652323-8aee6c08-d829-4768-a838-4350de1b5bd7.svg)

### Consideraciones:
- Haciendo uso de los grupos de instancias administrados (MIG) se realizó el auto-scaling de la aplicación, la aplicación escalará hasta un máximo de 3 instancias cuando las instancias excedan el 60% del uso de la CPU.
- Se implementó un Load Balancer con el fin de redirigir la carga a cada una de las instancias creada por el MIG.
- Esta implementación permitirá tener alta disponibilidad en la aplicación.