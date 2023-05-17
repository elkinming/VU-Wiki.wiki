# Vista Funcional
Describe los componentes internos del sistema y la interacción de dichos componentes entre ellos.

![Modelos Arquitectura-Funcional 1 0 0](https://github.com/elkinming/VU-Wiki/assets/48721616/01724500-8d2a-48c2-98ad-08b113e157cd)

* **Componente de Controller Monolith**. Este es el componente que contiene los elementos de lógica para la lectura de las invitaciones, la apertura de las puertas, la toma de las imágenes y la conexión con el servidor central de VU.
* **Componente de API Gateway**. Es el componente que expone la interfaz de comunicación para que los usuarios externos y los controladores de las puertas se puedan comunicar con los servidores centrales . Su función es servir como punto de única entrada a la infraestructura del sistema brindando seguridad.
* **Componente de Frontend Monolith**. Este es el componente que aloja la aplicación web con la que los usuarios podrán interactuar
* **Componente de Backend Monolith**. Este es el componente que aloja los servicios core necesarios para el funcionamiento del proyecto. Internamente cuenta con los módulos de: gestión de usuarios, gestión de grupos, gestión de controladores, gestión de proyectos, gestión de imágenes, gestión de invitaciones y gestión de reportes
* **Componente de DB VM System**. Este es el componente de base de datos. Es el que se encargará de administrar la base de datos.
* **Componente de Bucket S3 de Imágenes**. Este componente representa el storage donde se almacenarán las imagenes registradas de los visitantes.