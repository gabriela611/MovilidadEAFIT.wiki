# 1. Generalidades del proyecto

## Descripción del problema y su solución software  

En la Escuela y el campus EAFIT se cuenta con un subregistro de la movilidad interna debido a la falta de gestión y recolección efectiva de información, lo que lleva a pérdida de datos, procesos adicionales de búsqueda de información y trabajo extra que complica el trabajo de los gestores de movilidad.
Para la solución de esta problemática se propone el desarrollo de un software que permita la recopilación de distintas fuentes de información y automatice procesos tediosos y repetitivos, para permitir una mejora en la experiencia de usuario y entregar respuesta oportuna y verídica al ministerio de educación.

## Personas y roles del proyecto

| Nombre                | Correo                  | Rol               |
| ----------------------| ------------------------|-------------------|
| Gabriela Sanabria     | gsanabriag@eafit.edu.co |                   |
| Gabriela Martínez     | glmartinem@eafit.edu.co |                   |
| Jaider España         | jespanap@eafit.edu.co   |                   |
| Samuel Aristizabal    | saristizaa@eafit.edu.co |                   |


## Público objetivo y contexto  

Los principales usuarios que esperamos tener se separan en 3 distintos roles al interior del sistema: Usuario, Auxiliar y Administrador.

* En la categoría de **Usuario** se encuentran estudiantes, profesores, visitantes y administrativos de la universidad principalmente.
* En cuanto al rol de **Auxiliar** se compone de las personas gestoras de las salidas, capaces de modificar valores específicos, aceptar o rechazar estas solicitudes de salidas, y generar reportes con la información recopilada.
* Finalmente se encuentra el rol del **Administrador**, quien posee la capacidad de manejar todos los otros roles (edición, creación, eliminación, entre otros) y generar reportes de cada módulo (Salida de campo, Salidas empresariales, entre otras) como de todas en conjunto.

### Diagrama de Contexto

![diagarma](https://github.com/user-attachments/assets/752d6d87-8d05-4fa0-bde2-215ee2959166)


## Descripción del proceso de interacción  

### Diagramas de flujo por tipo de usuario

***Diagrama Administrador***

![flujoAdmin](https://github.com/user-attachments/assets/c6d077ef-13b4-4bee-af00-1c71de4c7e3a)

***Diagrama Auxiliar***

![flujoAsistente](https://github.com/user-attachments/assets/b2ec9a6e-172b-49c3-a583-56cfa505da4a)

***Diagrama Usuario***

![flujoUser](https://github.com/user-attachments/assets/e81a3c60-6db5-4fd7-8eac-ede79373d264)


###  Glosario de términos  
Identifique e incluya una definición de los conceptos, términos o expresiones particulares al problema.

* **Movilidad:** Se refiere a aquella persona que ingrese o se retire del campus universitario y que no pertenezca a esta misma, independiente del motivo de visita.
* **Salida de Campo:** Salida que realizan los estudiantes con un fin educativo a espacios como municipios, espacios urbanos o rurales.
* **Salida Empresarial:** Salida que realizan los estudiantes con un fin educativo a espacios empresariales o industriales.

---

#  2. Determinación de necesidades  

##  Requisitos Funcionales  

Para el desarrollo de la Elicitación de Requerimientos hicimos uso de los métodos de entrevistas semiestructuradas, análisis de documentos actuales y validación colaborativa. Estos los hicimos a través de reuniones presenciales y virtuales en las cuales tuvimos charlas con el cliente que permitieran la identificación de las principales funcionalidades necesarias para el proyecto.   

| Actividad | Técnica Aplicada | Fecha | Participantes |
| --- | --- | --- | --- |
| Primera Reunión | Entrevista Semiestructurada | [24/07/2025] | Lina, Kelly, equipo |
| Segunda Reunión | Revisión presencial de la problemática y análisis de documentos | [31/07/2025] | Lina, Kelly, equipo |
| Tercera Reunión | Validación Colaborativa y entrevista semiestructurada | [05/08/2025] | Lina, Kelly, equipo |

### Evidencias:

Reunión 1:

![reu1](https://github.com/user-attachments/assets/d7bf9f21-8480-4725-85ca-366eaaa1f6d8)

[Link a la grabación](https://teams.microsoft.com/l/meetingrecap?driveId=b%21n2_F_4lZaUmuY9C4RkZ-dIARhFbuXKhArJHAoxY8On51xmUH5517RrqH0m2zdimn&driveItemId=01GIIJAU2W255RGDBRINGY7RAT2AZZAR5C&sitePath=https%3A%2F%2Feafit-my.sharepoint.com%2F%3Av%3A%2Fg%2Fpersonal%2Fkaduquem_eafit_edu_co%2FEVbXexMMMUNNj8QT0DOQR6IBffZI2sFNDmG9pEKRbtdYlg&fileUrl=https%3A%2F%2Feafit-my.sharepoint.com%2Fpersonal%2Fkaduquem_eafit_edu_co%2FDocuments%2FGrabaciones%2FReporte%2520movilidad-20250724_103241-Grabaci%25C3%25B3n%2520de%2520la%2520reuni%25C3%25B3n.mp4%3Fweb%3D1&iCalUid=040000008200E00074C5B7101A82E0080000000010898849CEF7DB0100000000000000001000000093C4692AE0ABB5498DA657055F8D27B8&threadId=19%3Ameeting_NTcwMTVlOTMtZjA4Yy00ODE1LTk5ZDAtN2VjNjM4MWU3MDVi%40thread.v2&organizerId=89d6e2bc-2001-4bd1-b241-1c4c3d24d6b8&tenantId=99f7b55e-9cbe-467b-8143-919782918afb&callId=f0d9c98c-0d05-4cab-b007-4a7e5be7bdcb&threadType=Meeting&meetingType=Scheduled&subType=RecapSharingLink_RecapCore)


Reunión 2:

![evidenciaReu2-1](https://github.com/user-attachments/assets/91005270-d3c0-4c65-b0bb-bdebca91576b)


![evidenciaReu2-2](https://github.com/user-attachments/assets/d22f4334-2193-4c9b-9bf9-99ffb3839dc6)


Reunión 3:

![pupupu3](https://github.com/user-attachments/assets/1ec499ac-08c2-4094-bd7c-9af84e09f49b)


**Los principales requisitos funcionales que identificamos fueron:**

1. Notificaciones automáticas al auxiliar o encargado del diligenciamiento de una solicitud o en caso de cambios relevantes en una solicitud ya realizada.
2. Gestión de roles y vistas diferenciadas, donde cada rol cuenta con vistas específicas y funcionalidades acordes a su nivel de permiso.
3. Categorías y estados de solicitudes, contando con múltiples categorías en una sola solicitud y estados definidos de "En espera", "Aceptado", "Cancelado", entre otros.
4. Formularios inteligentes y precargados, que posean autocompletado de campos de la base de datos de la base institucional.
5. Restricciones de edición por permisos, haciendo que ciertos campos sean solo editables por usuarios con permisos superiores (Ejemplo: costos en salidas de viaje).
6. Privacidad de la información, haciendo que los usuarios vean únicamente su información personal y la de usuarios de rango inferior. Solo los auxiliares y administradores puedes acceder a los reportes.
7. Reportes dinámicos y exportación, permitiendo reportes en el rango de un semestre (parcial o completo), y exportación en formato Excel.
8. Multigestión de módulos, permitiendo varios gestores asignados a uno o más de estos.


## Exploración de antecedentes 

1. **Plataforma EPIK (vista estudiante):** Esta plataforma cuenta con una vista clara y fácil de entender de cada módulo con el que puede interactuar el estudiante, importante para la generación de solicitudes.
La aplicación de Epik está principalmente orientada a procesos académicos y administrativos, mientras que la otra está hecha para procesos de movilidad.

*URL:* [Epik](https://servicios.eafit.edu.co/psc/EACS92PD/EMPLOYEE/SA/c/NUI_FRAMEWORK.PT_LANDINGPAGE.GBL) (Para ingresar es necesario contar con una cuenta educativa)

![epico](https://github.com/user-attachments/assets/a0ab9f1d-89ee-4f8a-b8f9-cea1cbb4c8c8)

2. **Página Principal EAFIT:** Esta página cuenta con un fácil acceso a funciones de calidad de vida para ciertos usuarios como lo son el menú de accesibilidad o idioma, aparte de contar con métodos de búsqueda relacionados a la institución. Se diferencia debido a su acceso para el público general a diferencia del otro especializado para la movilidad de la comunidad eafitense.

*URL:* [Página Principal Eafit](https://www.eafit.edu.co/#4257225834-2344630042)

![Eafi](https://github.com/user-attachments/assets/8902a58e-9a88-4d4e-9b0f-1c075933dee6)

3. **PowerApps Aplicaciones:** Esta página cuenta con un menú que muestra las aplicaciones desarrolladas de forma clara y concisa. A diferencia de esta, la otra aplicación busca contar con un menú de este estilo que permita la visibilidad e interacción de aplicativos de salida, no con aplicaciones desarrolladas.

*URL:* [PowerApps](https://make.powerapps.com/environments/Default-99f7b55e-9cbe-467b-8143-919782918afb/apps) (es necesario contar con una cuenta de Microsoft para acceder).

![popowerapps](https://github.com/user-attachments/assets/639eca10-bfc3-4d31-ae5d-14c8d683bfdd)

---

#  3. User Story Mapping y Backlog del Producto  

##  Story Mapping  

![mamapa](https://github.com/user-attachments/assets/4fb740fb-c0fa-464c-8038-9ec576a49b1e)


Pueden ver el tablero de Miro con más detalle [aquí](https://miro.com/welcomeonboard/VndhdVV1Y2VYbjNiNkJQelliaHFhL1RhenRhTHcwQkcrM3E1eCthZFNuSkhGK2dabHk4cUlSQUR6bUR4amJELzBYaFRlcVE2T2g0MkZTdStWKzBocjFmRmV2ckJ4aHJrc3FSZEIvSFI1OEFxNlVUR3RFV2pqQzZCbjZZWlo1VjV3VHhHVHd5UWtSM1BidUtUYmxycDRnPT0hdjE=?share_link_id=485786913091).

##  Backlog  

![bacologo](https://github.com/user-attachments/assets/9e9e28d3-f319-47b8-b4ec-81242c65e850)

Link del [backlog](https://github.com/users/gabriela611/projects/3).

##  Sprint 1 Planning  

Para el sprint 1 se espera contar con un MVP funcional que permita a los usuarios crear solicitudes de salida, gestionarlas y notificar los cambios más importantes a los actores involucrados.

| ID                    | Historia de Usuario     | Responsable       |
| ----------------------| ------------------------|-------------------|
|H3| Como usuario, quiero poder seleccionar múltiples categorías en una sola solicitud, para describir mejor el motivo de mi salida.| Gabriela Martínez |
| H6| Como gestor, quiero cambiar el estado de una solicitud (en espera, aceptado, cancelado), para organizar su proceso de aprobación.| Jaider España |
| H7| Como auxiliar, quiero recibir una alerta cada vez que un usuario envíe una solicitud, para actuar de forma oportuna.| Samuel Aristizabal |
| H8| Como usuario, quiero que algunos campos como se completen automáticamente, para ahorrar tiempo y evitar errores. |Gabriela Sanabria |
| H9|Como usuario, quiero tener la opción de modificar una solicitud ya enviada, en caso de que necesite corregir algo.| Gabriela Martínez|
| H16| Como usuario, quiero poder cancelar una solicitud de salida antes de que sea aprobada, para evitar que la procesen por error.| Jaider España|
| H18| Como usuario, quiero recibir una notificación cuando mi solicitud haya sido aprobada o rechazada, para saber el estado de mi solicitud.| Samuel Aristizabal |

Más a detalle, se especificarán la lista de tareas a cumplir, criterios de aceptación, estimación de esfuerzo y responsable de cada una.

**Historia H3**
* Tareas:
  - Diseñar el campo de selección múltiple en el formulario.
  - Actualizar modelo de datos para permitir múltiples categorías.
  - Validar entrada y guardar en la base de datos.
* Criterios de Aceptación:
  - El usuario puede seleccionar más de una categoría
  - Las categorías quedan asociadas correctamente a la solicitud.
  - Se refleja en la visualización de detalles de la solicitud.
* Esfuerzo Estimado: 3 Puntos.
* Responsable: Gabriela Martínez.

**Historia H6**
* Tareas:
  - Crear selector de estado en la vista del Auxiliar.
  - Implementar lógica de cambio de estado en backend.
  - Validar cambios según el rol del usuario.
* Criterios de Aceptación:
  - El Auxiliar puede cambiar el estado entre: en espera, aceptado, cancelado.
  - El cambio es persistente y visible por el usuario.
  - No se permite cambiar estado si el usuario no tiene permiso.
* Esfuerzo Estimado: 5 Puntos.
* Responsable: Jaider España.

**Historia H7**
* Tareas:
  - Implementar aviso o evento al enviar una solicitud.
  - Definir el método de alerta (Correo, mensaje interno, notificación del sistema).
  - Asociar la notificación al Auxiliar responsable del módulo.
* Criterios de Aceptación:
  - El Auxiliar recibe una notificación inmediata cuando un usuario envía una solicitud.
  - Se indica correctamente el nombre del usuario y módulo de la solicitud.
* Esfuerzo Estimado: 3 Puntos.
* Responsable: Samuel Aristizábal.

**Historia H8**
* Tareas:
  - Conectar con la base de datos institucional.
  - Configurar autocompletado en campos como: correo, jefe directo, dependencia.
  - Validar funcionamiento en distintos roles.
* Criterios de Aceptación:
  - Los campos se rellenan automáticamente según el usuario logueado.
  - El usuario puede editar los campos de ser necesario.
* Esfuerzo Estimado: 5 Puntos.
* Responsable: Gabriela Sanabria.

**Historia H9**
* Tareas:
  - Crear vista de edición de solicitud.
  - Validar que solo se pueda editar si aún no ha sido aprobada.
  - Implementar lógica de actualización de campos.
* Criterios de Aceptación:
  - El usuario puede editar una solicitud que está en espera.
  - Los cambios se guardan correctamente.
  - Se registra en el historial de la solicitud.
* Esfuerzo Estimado: 3 Puntos.
* Responsable: Gabriela Martínez.

**Historia H16**
* Tareas:
  - Agregar botón de "Cancelar solicitud" en la vista de solicitudes enviadas.
  - Validar que solo esté habilitado si la solicitud está en estado "En espera".
  - Implementar lógica de cancelación en backend (cambiar estado a "Cancelado").
  - Notificar al Auxiliar encargado de la cancelación de la solicitud.
* Criterios de Aceptación:
  - El botón de cancelar aparece solo cuando la solicitud está "En espera".
  - Al cancelar, el estado cambia correctamente y se guarda en la base de datos.
  - El Auxiliar es notificado de la cancelación.
  - El usuario no puede modificar ni volver a activar la solicitud cancelada.
* Esfuerzo Estimado: 3 Puntos.
* Responsable: Samuel Aristizabal.

**Historia H18**
* Tareas:
  - Detectar cambio de estado en la solicitud.
  - Enviar notificación al usuario involucrado.
  - Mostrar mensaje con el nuevo estado y observaciones si las hay.
* Criterios de Aceptación:
  - El usuario recibe una notificación clara al cambiar el estado de su solicitud.
  - Se indica el estado final (Aprobado o Rechazado).
* Esfuerzo Estimado: 3 Puntos.
* Responsable: Jaider España.

---

#  4. Diseño de la Arquitectura    
##  Alcance  
El MVP (Producto Mínimo Viable) del sistema de movilidad de EAFIT permitirá a los usuarios:
* Registrarse y autenticarse en la plataforma.
* Crear solicitudes de salida del campus con múltiples categorías.
* Editar o cancelar solicitudes en estado "en espera".
* A los auxiliares:
  - Revisar, aceptar o rechazar solicitudes.
  - Recibir notificaciones de nuevas solicitudes.
  - Generar reportes.
* A los administradores:
  - Gestionar roles y permisos.
  - Generar reportes consolidados.
  - Gestionar módulos y usuarios.

Este MVP se enfocará en la interacción básicas entre usuarios, auxiliares y administradores, y asegurar la integridad de datos, la trazabilidad y una experiencia amigable.

##  Dimensiones del sistema y Requisitos no funcionales  
 
Para el sistema se esperan en mayor o menor medida estos valores:
Tiempo de espera: Un tiempo máximo de respuesta de 5 segundos.
Cantidad de usuarios: Se espera alrededor de 20 solicitudes diarias con una alta variabilidad que depende de eventos o sucesos al interior o exterior del campus.
Peticiones por segundo: En cuanto a las solicitudes de la página, un formulario estándar tiene una duración de 5 minutos por usuario, aunque se espera una baja cantidad de solicitudes por minuto.

En cuanto a los requisitos no funcionales, se consideran los siguientes:
* Seguridad:
  - Ningún usuario puede sobrepasar las limitaciones de su rol.
  - Ingreso único de personas ingresadas en la Escuela.
  - Filtros de seguridad (verificación de cuentas, entre otros).
  - El ingreso a la plataforma será solo por usuarios activos pertenecientes a la universidad.
  - Lógica de protección ante intentos de accesos no autorizados a la base de datos.
* Accesibilidad:
  - Contar con la opción de cambio de idiomas (Al menos español e inglés).


##  Modelado del dominio  

Las entidades que compondrán nuestro sistema se relacionarán de la siguiente manera:

![DiagramaClases](https://github.com/user-attachments/assets/ee4367c8-55d7-42a2-a235-029a20a1d87d)


##  Descripción de los componentes  
Enumerar y describir los componentes y subsistemas de la arquitectura del proyecto. Especificar las tecnologías que se van a utilizar para implementar dicho componente.  
Un componente es una parte modular, que desempeña una función específica dentro de un sistema y puede interactuar con otros componentes a través de interfaces.  

El desarrollo de la solución se basa en Excel (donde están alojados los datos de movilidad) y PowerApps (por requerimiento exclusivo y porque ha funcionado bien para otras apps en la universidad). 

En cuanto a arquitectura, lo más cercano sería un modelo MVC simplificado:
- Vista: Las pantallas/interfaz en PowerApps (no Power Automate)
- Modelo: Los datos en Excel
- Controlador: Las fórmulas y lógica dentro de PowerApps

Se hace necesario en nuestro proyecto la automatización de procesos para el manejo de un alto volumen de datos. Para esto nuestra solución sería:
1. Mantener Excel como fuente de datos (ya está implementado).
2. Usar PowerApps para la interfaz y lógica básica.
3. Implementar Power Automate para:
   - Manejar los registros masivos
   - Automatizar procesos repetitivos
   - Evitar cuellos de botella por el alto flujo de datos

##  Diagrama de componentes del sistema  

Los componentes de nuestro sistema se dividen de la siguiente manera:

![Diagrama de componentes](https://github.com/user-attachments/assets/af3b7269-4e8f-4d4a-8b44-3db113dc7bc4)


---

#  5. Diseño de Interfaces  
## Prototipo  
[Prototipo dinámico](https://www.figma.com/proto/tgte524iFfvUGdqKa3wgoT/Untitled?node-id=19-210&p=f&t=PgHL7ATmTUsoq7hW-1&scaling=contain&content-scaling=fixed&page-id=19%3A208) realizado en Figma, aprobado por el Product Owner. 

##  Prueba de prototipo  
Incluir una sesión con casos de pruebas iniciales para la aplicación, indicar si el usuario ha aceptado el diseño y el desarrollo.  

