# Análisis

Documentación sobre el análisis de la solución de *Identidad Digital*.

> Ver implementación de [Semillas](https://docs.didi.org.ar/docs/emisores/emisores-plataforma-de-referencia).

## Identidad Digital Autosoberana

La **Identidad Digital Auto-Soberana** es también conocida como *SSI* por sus siglas en inglés (*Self Sovereign Identity*), refiere a un tipo de identidad digital donde la persona es la propietaria de sus datos personales, teniendo el control sobre cómo se comparten y utilizan los mismos. Entendemos que la soberanía sobre nuestra identidad digital implica tener el control y decidir quién puede acceder y ver nuestra información, es decir que esté protegida y no se pueda divulgar sin nuestro consentimiento. Además, que nos sea fácilmente trasladable y que podamos hacer uso de ella cuando lo deseemos. Todos aquellos datos que en el mundo físico se presentan en forma de tarjetas o certificados, se los conoce en este modelo como *credenciales verificables*.

La identidad digital auto-soberana se apoya en la **tecnología blockchain**. En estos modelos, el emisor de las credenciales que conforman la identidad digital deja sobre la blockchain la evidencia criptográfica de esas credenciales, eliminando la necesidad de que la entidad validadora tenga que acudir al emisor para comprobar su veracidad, ya que podrá comprobar su validez directamente contra un registro público y descentralizado como son las redes blockchain.

## Credenciales verificables

Las *Credenciales Verificables* son acreditaciones digitales que certifican de manera segura que una persona es portadora de ciertos atributos que tienen que ver con su identidad. El término "credencial" puede implicar cualquier conjunto de información que alguna autoridad afirma que es verdadera sobre una persona, y que le permite probar a otras (que confían en esa autoridad) estas afirmaciones.

**Características de las credenciales verificables:**

- *Portabilidad y resguardo de la información*: las credenciales se almacenan en la cuenta y el usuario puede verlas y compartirlas desde su celular.
- *Inmutabilidad de la información*: las credenciales no se pueden modificar. 
- *Certificación y validación de la información*: no es necesario volver al emisor de la credencial para verificar su autenticidad.
 
Los componentes que no pueden faltar en una credencial verificable son: el *DID emisor*, el *DID titular* y la *fecha de emisión*. 

**¿Qué es un DID?**

Un *DID* es un identificador descentralizado, es decir un código digital portátil que puede estar asociado a una persona o entidad. El DID es tu identificador digital en la red blockchain.

Tu información es encriptada y se va asociando con el uso de ese DID.

Las presentaciones de las credenciales son diversas. Siempre tienen el DID o identificador de quien emite la credencial y del titular, es decir la persona dueña de la credencial. Dependiendo de los requisitos que el emisor precise y el tipo de credencial, pueden aparecer otros datos como por ejemplo: fecha, emprendimiento, domicilio, entre otros.

## Actores

Los actores que intervienen en el sistema son los siguientes:

![Actores](./images/actores.svg)

El actor emisor cumple un rol fundamental en la solución ya que es quien certifica que un titular cumple con ciertos atributos que un validador requiere para darle acceso a servicios financieros.

A continuación se detallan estos actores:

### Emisor

Entidad responsable de la emisión de las credenciales verificables de las personas titulares.

*Requerimientos básicos*

- La entidad que va a realizar la emisión de las credenciales debe contar con un soporte o referente técnico, ya sea una persona o un equipo. La misma deberá formarse en la tecnología *ai-di* (aplicación y plataforma) y funcionar como nexo con el equipo de DIDI.
- Poseer conectividad y dispositivos apropiados para la carga de información y emisión de credenciales.

*Requisitos deseables*

- Que cuente con información relevante acerca del titular de la identidad
- Ser capaz de atestiguar dicha información, que quedará plasmada en la credencial
- Que posean credibilidad institucional

### Validador

Entidad receptora de la credencial verificable a través de la cual obtiene determinada información acerca de una persona, para poder brindarle sus servicios o determinados beneficios. El validador recibe las credenciales con la información verificada de manera veraz y eficiente, sin necesidad de contactarse con el emisor.

*Requerimientos básicos*

- La entidad validadora debe contar con conexión a Internet para poder recibir y verificar la autenticidad de las credenciales emitidas por quien posee y presenta la credencial (personas usuarias de la app *ai-di*).
- Contar con un canal a través del cual pueda recibir las credenciales (la app ai-di, mail, whatsapp, etc).

## Casos de uso

![Actores](./images/casos-de-uso.svg)

## Emisores y Credenciales

Se tomó como premisa para evaluar y elegir a los actores emisores de credenciales la posibilidad que éstos presenten para: ofrecer información socioeconómica o general de las comunidades y/o productores elegidos para la prueba piloto, certificar o dar constancia sobre la actividad productiva, contar con capacidad técnica para utilizar el sistema *ai-di*, y realizar los procesos de emisión y baja de credenciales.  

Asimismo, se tomaron en cuenta otros factores mencionados por los actores financieros como necesarios para el otorgamiento de créditos, su modo de abordaje y la conveniencia de su certificación a través de emisores de credenciales.

| FACTORES A TENER EN CUENTA | ¿CÓMO SE ABORDA? | EMISORES DE CREDENCIALES |
| ------------- | ------------- | ------------- |
| Grado de participación en una organización intermedia para que esté de respaldo al productor: [] Antigüedad en el rubro/organización. [] Tipo de producción realizada. [] Historial de pagos / crediticio. [] Capacidad y voluntad de pago. [] Ingresos y gastos del grupo familiar. [] Cobro de subsidios o asistencias | Relevamiento de registros de la organización donde conste esta información | Certificación a cargo de organización local (COOPSOL) |
| Formación en prácticas de producción adaptativas o implementación de prácticas o tecnologías para la resiliencia climática. Flujo de fondos del negocio. Estacionalidad del proceso productivo | Estudio del ecosistema del negocio y del productor en particular | Certificación de producción orgánica a cargo de organización local (COOPSOL) |
| Necesidad de cobertura mediante garantías/seguros para cubrir la capacidad de pago futura y el riesgo climático | Convenio con aseguradoras | Certificación a cargo de Varese Seguros |
| Garantizar un nivel de educación financiera para comprender y utilizar correctamente los productos financieros y la app *ai-di* | Cursos de capacitación “SEEDRAIN” | Certificación a cargo de ACDI |
| Uso de aplicaciones para el acceso a asistencia técnica y calendarios productivos |  | Certificación a cargo de Gran Chaco PROADAPT |

### Prototipo de credenciales de los emisores seleccionados

#### COOPSOL

Posee un sistema de trazabilidad de miel y de la cantidad y estado de las colmenas. Dicho sistema permite extraer información de aquellas colmenas que se encuentran con certificación orgánica y los productores que presentan resiliencia climática. Además cuenta con un sistema contable (CONAMI y excel) con información de productores (DNI, evaluación socioeconómica, historial crediticio y de pagos). Tienen papelizado el registro histórico crediticio de los productores.

En función de lo antes dicho, se resume la información con la que cuentan:

**Sistema CONAMI/Excel**

- Copia de DNI del productor
- Evaluación Socio-Económica del Emprendedor: ingresos y egresos del productor en base a la actividad que realiza, y también los ingresos y egresos de su grupo familiar.
- Pago de créditos a Coopsol. A partir de ello se obtiene información de los créditos en curso y de los registros de deuda, en caso de existir. 

**Sistema de trazabilidad de miel y colmenas**

- Cantidad de colmenas y estado de las mismas
- Colmenas bajo sistema orgánica: consistente en una certificación privada que se obtiene luego de visitas anuales por parte de SENASA donde se constata la presencia o indicios de químicos o plásticos en la zona y se realizan verificaciones en planta que validan si la producción es orgánica o no ([@MIELWAYRA](https://www.instagram.com/mielwayra/?hl=en) es el producto orgánico comercializado por COOPSOL proveniente de las producciones apícolas del monte chaqueño).
- Resiliencia climática: el productor es el responsable de la carga de datos en el sistema de trazabilidad de sus reportes de producción, la localización georeferenciada de sus colmenas, la cantidad de colmenas y el manejo de las mismas. 

**Sin registro documentado**

- Aval de palabra de un líder local para el productor que desea obtener un crédito con COOPSOL.

Prototipo de credencial del tipo: *Membresía* y *Producción*

![Credencial COOPSOL](./images/credencial-coopsol.svg)

**Reglas de emisión**

> TODO: Completar con reglas de emisión de credenciales de Coopsol.

**Reglas de revocación**

> TODO: Completar con reglas de revocación de credenciales de Coopsol.

#### Gran Chaco PROADAPT

Prototipo de credencial del tipo: *Membresía*

![Credencial Gran Chaco PROADAPT](./images/credencial-gran-chaco-proadapt.svg)

**Reglas de emisión**

> TODO: Completar con reglas de emisión de credenciales de Gran Chaco PROADAPT.

**Reglas de revocación**

> TODO: Completar con reglas de revocación de credenciales de Gran Chaco PROADAPT.