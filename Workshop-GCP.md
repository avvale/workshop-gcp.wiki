# Introducción

Bienvenido a nuestro workshop, de una forma fácil e intuitiva vamos a llevaros de la mano para desplegar vuestra primera aplicación en GCP.


# Objetivos
* 



# Creando un Cloud Storage bucket
Vamos a proceder a crear un bucket, lo podríamos definir como un contenedor de objetos, esto nos servirá para alojar cualquier tipo de objeto binario y poder consumirlo, imágenes, ficheros, etc. Para hacernos una idea del tipo de objetos, **puede llegar a almacenar hasta 5TB por objeto**.

`gsutil mb gs://$DEVSHELL_PROJECT_ID-media`

Estamos usando la utilidad de consola de gsutil, encargada de la gestión de Cloud Storage, con el argumento _mp_ (make bucket) y a continuación la ubicación donde crearemos nuestro bucket. Usamos la variable de entorno exportada anteriormente para nombrar a nuestro bucket, como su nombre debe de ser único a nivel global, usando el project ID como prefijo nos aseguramos de su singularidad.

Para manjar de forma fácil nuestro bucket vamos a exportar su identificador a la variable _GCLOUD_BUCKET_ así estará disponible para nuestros comandos.

`export GCLOUD_BUCKET=$DEVSHELL_PROJECT_ID-media`
