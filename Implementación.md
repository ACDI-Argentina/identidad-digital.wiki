
De acuerdo a lo establecido en el diseño, la implementación de los componentes se lleva a cabo de la siguiente manera:

### Coopsol-Frontend  
Proyecto React desarrollado a partir del front de Semillas, al cual se le realizaron adaptaciones. ([Repositorio](https://github.com/ong-bitcoin-argentina/ACDI-coopsol-issuer-frontend)). Este mismo utiliza tanto los servicios de Didi Issuer Backend, como los de Coopsol-Backend. Para eso hace llamadas a las API REST expuestas por los mismos, y en el caso de Coopsol Backend también realiza una suscripción a eventos. 

### Coopsol-Backend
Disponible en [Coopsol Backend](https://github.com/ong-bitcoin-argentina/ACDI-coopsol-issuer-backend).
Proyecto en node que expone una API Rest construida con Express. 
Para el almacenamiento de datos utiliza una base MongoDB, por cuestiones de simplicidad se decidió utilizar el servicio de [Mongo Atlas](https://www.mongodb.com/cloud/atlas/) el cual proporciona una capa gratuita, que creemos que es suficiente para los datos que se espera almacenar.
Ademas de la API Rest expuesta, consta de un servicio de web sockets que permite realizar notificaciones en tiempo real al frontend. Este servicio de eventos fue implementado con [Socket.io](https://socket.io/). 

 
Internamente el mismo se encuentra estructurado de la siguiente manera:
  
![Coopsol-backend drawio](https://user-images.githubusercontent.com/32737769/186154677-b8ef39f4-4d08-40d4-ae7e-a678ac3608f2.png)


### Modelo de autenticación
Al momento de realizar el login, el backend coopsol, utiliza la ruta /user/login para autenticarse contra el backend del issuer y obtener un token el cual es devuelto al front, lo cual es ilustrado en la siguiente imagen:


![coopsol-login drawio(1)](https://user-images.githubusercontent.com/32737769/186154749-cd814ff1-6c03-496c-9330-00a66ee2eee3.png)

Por el momento el backend coopsol se loguea con credenciales que son propias del proceso (usuario backend-coopsol). Este usuario esta asociado a un rol que tiene
permisos CRUD sobre credenciales y templates. A futuro quizas sea conveniente considerar un modelo en el cual cada usuario tenga su propio registro con sus permisos asociados en el backend de coopsol. Por cuestiones de simplicidad se implemento de la forma antes mencionada.
