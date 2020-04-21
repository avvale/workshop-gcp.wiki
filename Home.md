Workshop GCP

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

# Creando un servidor de base de datos MySQL
Toca la hora de establecer nuestro componente de persistencia, para este caso hemos seleccionado una MySQL pero disponemos muchas más alternativas tanto SQL como noSQL.

`gcloud sql instances create workshop-server-db --tier=db-f1-micro --region=europe-west2`

En este caso gcloud es el comando de consola que gestiona la mayor parte de recursos de GCP, en este caso lo usaremos para crear nuestro servidor de base de datos bajo los parámetros _sql instances create_ dando el nombre de _workshop-server-db_ a nuestra instancia sobre una máquina tipo _db-f1-micro_ y ubicado en la región _europe-west1_.
Con el siguiente comando crearíamos la base de datos _workshop-db_ en nuestro servidor.

`gcloud sql databases create workshop-db --instance=workshop-server-db --charset=utf8 --collation=utf8_general_ci`

Para finalizar esta parte pasamos a crear nuestro schema de base de datos.

`gcloud sql import sql workshop-server-db ./mysql-schema.sql -d workshop-db --user=root`
