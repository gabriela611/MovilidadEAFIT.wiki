# 1. Generalidades del proyecto

###  Descripción del problema y su solución software  

En la Escuela y el campus EAFIT se cuenta con un subregistro de la movilidad interna debido a la falta de gestión y recolección efectiva de información, lo que lleva a pérdida de datos, procesos adicionales de búsqueda de información y trabajo extra que complica el trabajo de los gestores de movilidad.
Para la solución de esta problemática se propone el desarrollo de un software que permita la recopilación de distintas fuentes de información y automatice procesos tediosos y repetitivos, para permitir una mejora en la experiencia de usuario y entregar respuesta oportuna y verídica al ministerio de educación.

###  Personas y roles del proyecto

| Nombre                | Correo                  | Rol               |
| ----------------------| ------------------------|-------------------|
| Gabriela Sanabria     | gsanabriag@eafit.edu.co |                   |
| Gabriela Martínez     | glmartinem@eafit.edu.co |                   |
| Jaider España         | jespanap@eafit.edu.co   |                   |
| Samuel Aristizabal    | saristizaa@eafit.edu.co |                   |


###  Público objetivo y contexto  
Listar y describir el tipo de personas que van a interactuar con el sistema que se va a desarrollar y describirlos. Así como los sistemas de software y hardware que van a interactuar con dicho sistema.  
RECOMENDACIÓN: Elaborar un diagrama de contexto.
Los principales usuarios que esperamos tener se separan en 3 distintos roles al interior del sistema: Usuario, Auxiliar y Administrador.
En la categoría de Usuario se encuentran estudiantes, profesores, visitantes y administrativos de la universidad principalmente.
En cuanto al rol de Auxiliar se compone de las personas gestoras de las salidas, capaces de modificar valores específicos, aceptar o rechazar estas solicitudes de salidas, y generar reportes con la información recopilada.
Finalmente se encuentra el rol del Administrador, quien posee la capacidad de manejar todos los otros roles (edición, creación, eliminación, entre otros) y generar reportes de cada módulo (Salida de campo, Salidas empresariales, entre otras) como de todas en conjunto.

DIAGRAMA DE CONTEXTO

![diagarma](https://github.com/user-attachments/assets/752d6d87-8d05-4fa0-bde2-215ee2959166)


###  Descripción del proceso de interacción  
Una descripción textual o a través de un diagrama de flujo que demuestra cómo CADA TIPO DE USUARIO interactúa con el sistema.  

DIAGRAMAS DE FLUJO POR TIPO DE USUARIO

Diagrama Administrador

![flujoAdmin](https://github.com/user-attachments/assets/c6d077ef-13b4-4bee-af00-1c71de4c7e3a)

Diagrama Auxiliar

![flujoAsistente](https://github.com/user-attachments/assets/b2ec9a6e-172b-49c3-a583-56cfa505da4a)

Diagrama Usuario

![flujoUser](https://github.com/user-attachments/assets/e81a3c60-6db5-4fd7-8eac-ede79373d264)


###  Glosario de términos  
Identifique e incluya una definición de los conceptos, términos o expresiones particulares al problema.

* **Movilidad:** Se refiere a aquella persona que ingrese o se retire del campus universitario y que no pertenezca a esta misma, independiente del motivo de visita.
* **Salida de Campo:** Salida que realizan los estudiantes con un fin educativo a espacios como municipios, espacios urbanos o rurales.
* **Salida Empresarial:** Salida que realizan los estudiantes con un fin educativo a espacios empresariales o industriales.


##  2. Determinación de necesidades  
###  Requisitos Funcionales  
Utilizar técnicas para la Elicitación de Requerimientos, para determinar los principales requisitos funcionales.  
Se debe documentar todo el proceso: técnicas usadas, quienes participaron, cuando se realizó; se debe adjuntar evidencias.

Para el desarrollo de la Elicitación de Requerimientos hicimos uso de los métodos de entrevistas semiestructuradas, análisis de documentos actuales y validación colaborativa. Estos los hicimos a través de reuniones presenciales y virtuales en las cuales tuvimos charlas con el cliente que permitieran la identificación de las principales funcionalidades necesarias para el proyecto.   

| Actividad | Técnica Aplicada | Fecha | Participantes |
| --- | --- | --- | --- |
| Primera Reunión | Entrevista Semiestructurada | [24/07/2025] | Lina, Kelly, equipo |
| Segunda Reunión | Revisión presencial de la problematica y análisis de documentos | [31/07/2025] | Lina, Kelly, equipo |
| Tercera Reunión | Validación Colaborativa y entrevista semiestructurada | [05/08/2025] | Lina, Kelly, equipo |

Evidencias:


Los principales requisitos funcionales que identificamos fueron:
1. Notificaciones automáticas al auxiliar o encargado del diligenciamiento de una solicitud o en caso de cambios relevantes en una solicitud ya realizada.
2. Gestión de roles y vistas diferenciadas, donde cada rol cuenta con vistas específicas y funcionalidades acordes a su nivel de permiso.
3. Categorías y estados de solicitudes, contando con múltiples categorías en una sola solicitud y estados definidos de "En espera", "Aceptado", "Cancelado", entre otros.
4. Formularios inteligentes y precargados, que posean autocompletado de campos de la base de datos de la base institucional.
5. Restricciones de edición por permisos, haciendo que ciertos campos sean solo editables por usuarios con permisos superiores (Ejemplo: costos en salidas de viaje).
6. Privacidad de la información, haciendo que los usuarios vean únicamente su información personal y la de usuarios de rango inferior. Solo los auxiliares y administradores puedes acceder a los reportes.
7. Reportes dinámicos y exportación, permitiendo reportes en el rango de un semestre (parcial o completo), y exportación en formato Excel.
8. Multigestión de módulos, permitiendo varios gestores asignados a uno o más de estos.


### Exploración de antecedentes  
Identifique por lo menos 3 aplicaciones que tengan funcionalidades similares a las que se tiene planeado implementar en el proyecto.  
Por cada aplicación identificada, indique URL de acceso, agregue pantallas de la aplicación y también una breve descripción del factor que diferencia a esta aplicación versus la que se está construyendo.

* **Plataforma EPIK (vista estudiante):** Esta plataforma cuenta con una vista clara y fácil de entender de cada módulo con el que puede interactuar el estudiante, importante para la generación de solicitudes.
La aplicación de epik está principalmente orientada a procesos académicos y administrativos, mientras que la otra está hecha para procesos de movilidad.
URL: https://servicios.eafit.edu.co/psc/EACS92PD/EMPLOYEE/SA/c/NUI_FRAMEWORK.PT_LANDINGPAGE.GBL (Para ingresar es necesario contar con una cuenta educativa)
![epico](https://github.com/user-attachments/assets/a0ab9f1d-89ee-4f8a-b8f9-cea1cbb4c8c8)

* **Página Principal Eafit:** Esta página cuenta con un fácil acceso a funciones de calidad de vida para ciertos usuarios como lo son el menú de accesibilidad o idioma, aparte de contar con métodos de búsqueda relacionados a la institución. Se diferencia debido a su acceso para el público general a diferencia del otro especializado para la movilidad de la comunidad eafitense.
URL: https://www.eafit.edu.co/#4257225834-2344630042
![Eafi](https://github.com/user-attachments/assets/8902a58e-9a88-4d4e-9b0f-1c075933dee6)

* **PowerApps Aplicaciones:** Esta página cuenta con un menú que muestra las aplicaciones desarrolladas de forma clara y concisa. A diferencia de esta, la otra aplicación busca contar con un menú de este estilo que permita la visibilidad e interacción de aplicativos de salida, no con aplicaciones desarrolladas.
URL: https://make.powerapps.com/environments/Default-99f7b55e-9cbe-467b-8143-919782918afb/apps (es necesario contar con una cuenta de Microsoft para acceder).
![popowerapps](https://github.com/user-attachments/assets/639eca10-bfc3-4d31-ae5d-14c8d683bfdd)



##  3. User Story Mapping y Backlog del Producto  
###  Story Mapping  
Realice el Story Mapping del sistema que se va a desarrollar. Se puede realizar en páginas externas como Canva o Miro.  

###  Backlog  
Diligenciar el Backlog del producto en la plataforma de gestión de proyectos, y agregar un link en la wiki. Deben ser al menos 20 historias de usuario, reunidas en épicas.  

###  Sprint 1 Planning  
Detalle las historias de usuario asignadas para el Sprint 1. Cada historia debe de incluir:  
• Lista de tareas que se deben de cumplir  
• Criterios de aceptación  
• Estimación de esfuerzo  
• Responsable  


##  4. Diseño de la Arquitectura    
###  Alcance  
Se refiere al alcance que tendrá el MVP a desarrollar con respecto a la solución completa planteada.  

###  Dimensiones del sistema y Requisitos no funcionales  
Descripción de tiempos esperados en el sistema, cantidad de usuarios que lo usaran, peticiones a recibir por segundo, y otras dimensiones y medidas que den claridad sobre el tamaño de los escenarios donde será usado el sistema.  
Adicionar cualesquiera otros requisitos no funcionales a tener en cuenta, como seguridad, accesibilidad, usabilidad, etc.  

###  Modelado del dominio  
Enumerar y describir las principales entidades que componen el dominio del negocio y la solución planteada.  
Incluir algún diagrama que muestre cómo se relacionan estas entidades. Por ejemplo: diagrama de clases, diagrama entidad relación, diagrama de contextos acotados, etc.  

###  Descripción de los componentes  
Enumerar y describir los componentes y subsistemas de la arquitectura del proyecto. Especificar las tecnologías que se van a utilizar para implementar dicho componente.  
Un componente es una parte modular, que desempeña una función específica dentro de un sistema y puede interactuar con otros componentes a través de interfaces.  

###  Diagrama de componentes del sistema  
Diagrama que muestre la solución arquitectónica del sistema.  

Justifique el diseño propuesto, acorde al tipo de aplicación y los requisitos no funcionales prioritarios  

##  5. Diseño de Interfaces  
### Prototipo  
Presentar un prototipo dinámico (tipo mockup-interactivo) que permita las primeras pruebas de aceptación por parte del usuario.  

###  Prueba de prototipo  
Incluir una sesión con casos de pruebas iniciales para la aplicación, indicar si el usuario ha aceptado el diseño y el desarrollo.  

