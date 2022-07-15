# Despliegue
Para el despliegue se utiliza la herramienta ops segun lo detallado en [repositorio  deploy](https://github.com/ong-bitcoin-argentina/DIDI-SSI-Deploy-issuer), solamente se ha modificado el archivo docker-compose, para agregar dos contenedores con las siguientes imagenes:  
```
didicoopsol/issuer-backend
didicoopsol/issuer-frontend
```

Es necesario incluir en el archivo .env las variables de entorno son requeridas por los contenedores. Ver [.env.example]().

Tambien merece la pena destacar que se decide desplegar DIDI Issuer Frontend para facilitar algunas tareas de mantenimiento, aunque no es necesario para funcionamiento normal.
Por lo que una vez realizadas estas tareas (por ejemplo la creación de registros de delegación), el contenedor puede detenerse para que no consuma recursos.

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
