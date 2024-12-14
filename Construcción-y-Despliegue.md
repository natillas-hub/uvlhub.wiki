Es posible lanzar el proyecto en local construyendo con docker y vagrant igual que se ha visto en las prácticas.

El proyecto se despliegue en render mediante un workflow que se activa con las pull requests a main o la creación de releases (tags), siendo accesible en la siguiente URL: [https://natillashub.onrender.com](https://natillashub.onrender.com/)

Además al crearse una tag también se sube la imagen docker del proyecto a DockerHub mediante un workflow, la imagen se puede obtener haciendo docker pull a: alevarmun1us/natillas-hub:latest
