# Introducción

Bienvenido a nuestro workshop, de una forma fácil e intuitiva vamos a llevaros de la mano para desplegar vuestra primera aplicación en GCP.


# Objetivos
* 



# Creando un Cloud Storage bucket
Vamos a proceder a crear un bucket, lo podríamos definir como un contenedor de objetos, esto nos servirá para alojar cualquier tipo de objeto binario y poder consumirlo, imágenes, ficheros, etc. Para hacernos una idea del tipo de objetos, **puede llegar a almacenar hasta 5TB por objeto**.

`gsutil mb gs://$DEVSHELL_PROJECT_ID-media`