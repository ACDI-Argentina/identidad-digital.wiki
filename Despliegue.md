
Para el despliegue se utiliza la herramienta ops segun lo detallado en [repositorio  deploy](https://github.com/ong-bitcoin-argentina/DIDI-SSI-Deploy-issuer), solamente se ha modificado el archivo docker-compose, para agregar dos contenedores con las siguientes imágenes:  
```
didicoopsol/issuer-backend
didicoopsol/issuer-frontend
```
Dentro del docker-compose las secciones correspondientes a los contenedores son las siguientes:

#### Coopsol Issuer Backend
````
  coopsol-backend:
    image: didicoopsol/issuer-backend:${COOPSOL_ISSUER_BACKEND_VERSION}
    restart: unless-stopped
    environment:
      - MONGO_URI=${COOPSOL_MONGO_URI}
      - JWT_SECRET=${COOPSOL_JWT_SECRET}
      - ISSUER_URI=${DIDI_ISSUER_API_URL}
      - DIDI_USER=${COOPSOL_DIDI_USER}
      - DIDI_PASSWORD=${COOPSOL_DIDI_PASSWORD}
    ports:
      - "127.0.0.1:3001:${COOPSOL_BACKEND_PORT}"
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.coopsol-backend.rule=Host(`${COOPSOL_ISSUER_BACKEND_FQDN}`)"
      - "traefik.http.routers.coopsol-backend.entrypoints=web-secure"
      - "traefik.http.routers.coopsol-backend.tls=true"
      - "traefik.http.routers.coopsol-backend.tls.certresolver=le"
````

#### Coopsol Issuer Frontend
````
  coopsol-frontend:
    image: didicoopsol/issuer-frontend:${COOPSOL_ISSUER_FRONTEND_VERSION}
    restart: unless-stopped
    environment:
      - REACT_APP_API_URL=${DIDI_ISSUER_FRONTEND_API_URL}
      - REACT_APP_VERSION=${DIDI_ISSUER_FRONTEND_VERSION}
      - REACT_APP_COOPSOL_BACKEND_URL=${COOPSOL_BACKEND_URL}
      - REACT_APP_ISSUER_BACKEND_URL=${COOPSOL_ISSUER_API_URL}
    depends_on:
      - issuer-backend
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.coopsol-frontend.rule=Host(`${COOPSOL_ISSUER_FRONTEND_FQDN}`)"
      - "traefik.http.routers.coopsol-frontend.entrypoints=web-secure"
      - "traefik.http.routers.coopsol-frontend.tls=true"
      - "traefik.http.routers.coopsol-frontend.tls.certresolver=le"

````



Es necesario incluir en el archivo .env las variables de entorno son requeridas por los contenedores. Ver [.env.example]().

También merece la pena destacar que se decide desplegar DIDI Issuer Frontend para facilitar algunas tareas de mantenimiento, aunque no es necesario para funcionamiento normal.
Por lo que una vez realizadas estas tareas (por ejemplo la creación de registros de delegación), el contenedor puede detenerse para que no consuma recursos.

El despliegue se realiza en una Máquina Virtual (VM) contratado al proveedor [Digital Ocean](https://cloud.digitalocean.com/login).
Los contenedores que se ejecutan dentro de la VM, junto con las dependecias de otros servicios externos, pueden visualizarse en el siguiente diagrama:


![coopsol-didi-deploy drawio](https://user-images.githubusercontent.com/32737769/186159982-c12fbace-f373-481c-852e-9fa06274cc0d.png)

Los componentes de color amarillo son propios de la adaptación para Coopsol. Los que se encuentran en color azul son parte de la solución original del proyecto DIDI.


## Pasos Post Deployment

Además de los pasos especificados en [post deployment](https://docs.didi.org.ar/docs/developers/deployment/post-deployment). Es necesario ejecutar los siguientes pasos para que el emisor de coopsol pueda funcionar correctamente.

1. Creación del usuario admin.  
Desplegar por primera vez el issuer-backend con la variable INSECURE_ENDPOINTS en true. Crear el usuario admin (Copiar codigo del insecure request acá), y volver INSECURE_ENDPOINTS a false, actualizando el env y volviendo a desplegar el contenedor  
```
./ops.sh --deploy alpha issuer-backend
```

2. Creación del usuario para el backend-coopsol.  
   Esto puede realizarse de dos maneras:
   1. Utilizando el issuer frontend. Iniciar sesión con el usuario admin. Registrar desde la pestaña Perfiles un nuevo perfil con permisos sobre los templates y credenciales. Luego de esto crear un usuario y asociarle ese perfil.
   2. Utilizando el script create-coopsol-user.sh [Link]
   Completar las variables que se encuentran al inicio del script y ejecutar el mismo. Como resultado de la ejecución del script se creará el usuario a utilizar por el backend coopsol.  

   En cualquiera de los dos casos anteriores, es necesario copiar las credenciales a las variables de entorno en el archivo .env y volver a realizar un despliegue del modulo backend-coopsol de la siguiente manera:  
   ```
   ./ops.sh --deploy alpha coopsol-backend
   ```

3. Utilizando el usuario admin, crear un registro de delegación.
   Usando las credenciales del usuario admin, se puede ingresar a traves del issuer frontend (https://issuer.$env.coopsol-issuer.com.ar) y desde el apartado configuración crear un nuevo registro de delegación sobre la blockchain que se quiera utilizar. Este registro es luego utilizado al momento de definir los templates.
 
IMPORTANTE: Cuando el backend coopsol se inicie por primera vez no va a contener usuarios, a esto lo podemos resolver utilizando las siguientes variables de entorno.
```
COOPSOL_CREATE_USER=true  
COOPSOL_BACKEND_USER=username  
COOPSOL_BACKEND_PASSWORD=usrpwd  
```


## Ambientes desplegados
### Testing
Actualmente se cuenta con un ambiente de testing desplegado en [https://testing.coopsol-issuer.com.ar](https://testing.coopsol-issuer.com.ar). El mismo es utilizado para desplegar nuevas versiones antes de la promoción de las mismas al ambiente productivo. Las urls de interés del ambiente de testing son las siguientes:  
Coopsol Frontend - https://testing.coopsol-issuer.com.ar/  
Coopsol Backend - https://backend-coopsol.testing.coopsol-issuer.com.ar/  
Didi Issuer Frontend (Desplegado para tareas de mantenimiento) - https://issuer.testing.coopsol-issuer.com.ar/  
Didi Issuer Backend - https://api.issuer.testing.coopsol-issuer.com.ar/  


### Alpha (Producción)
Para el despliegue del ambiente productivo, solamente es necesario utilizar ops para realizar el despligue, especificando un conjunto de valores apropiados en el archivo de configuración. Para más detalles de como utilizar ops, consultar [Deploy Issuer](https://github.com/ong-bitcoin-argentina/DIDI-SSI-Deploy-issuer).  
Las urls del ambiente productivo son las siguientes:  
Coopsol Frontend - https://alpha.coopsol-issuer.com.ar/  
Coopsol Backend - https://backend-coopsol.alpha.coopsol-issuer.com.ar/  
Didi Issuer Frontend (Desplegado para tareas de mantenimiento) - https://issuer.alpha.coopsol-issuer.com.ar/  
Didi Issuer Backend - https://api.alpha.testing.coopsol-issuer.com.ar/  