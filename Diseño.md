
Se partirá desde la solución desarrollada por [DiDi](https://didi.org.ar) considerando su cumplimiento a los principios de Identidad auto-soberana, su estado de madurez y [documentación](https://docs.didi.org.ar), así como los resultados de pre-evaluaciones con la [comunidad](https://proyectodidi.medium.com/identidad-digital-y-tecnolog%C3%ADas-descentralizadas-en-el-5to-encuentro-mundial-del-gran-chaco-fcedf3977ef5) y pre-evaluaciones en proyectos de [aplicación de la solución al sector rural](https://proyectodidi.medium.com/identidad-digital-resiliencia-clim%C3%A1tica-y-acceso-al-cr%C3%A9dito-proyecto-de-inclusi%C3%B3n-financiera-de-6c28cbf79ac).

## Arquitectura

En base a las necesidades detectadas en la etapa de análisis, se decidió elegir una arquitectura para el emisor, compuesta de la siguiente manera:

![](./images/arquitectura-didi-coopsol.drawio.png) 


Los componentes en amarillo son componentes propios de Coopsol, mientras que los verdes son propios del proyecto aidi.

### Coopsol-Frontend  ([Repositorio](https://github.com/ong-bitcoin-argentina/ACDI-coopsol-issuer-frontend))
Su responsabilidad es permitir la administración de credenciales, modelos de credenciales y productores a través de una interfaz gráfica amigable y sencilla. 
Se decide construir este componente en lugar del proporcionado por didi, con el objectivo de lograr una adaptación a las necesidades particulares de Coopsol. 
Utiliza los servicios proporcionados por coopsol-backend y didi-issuer-backend. 


### Coopsol-Backend  ([Repositorio](https://github.com/ong-bitcoin-argentina/ACDI-coopsol-issuer-backend))
Las responsabilidades de este componente son las siguientes:

* Implementación de la lógica de negocio y almacenamiento de los datos necesarios para la emisión de credenciales.
* Registro de productores.
* Procesamiento de archivos para soportar los puntos anteriores.
* Especificación de ciertas reglas de emisión/revocación automatizada de credenciales.

Para cumplir con estas responsabilidades utiliza los servicios expuestos por didi-issuer-backend.

