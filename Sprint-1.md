# Sprint 1

[Plan de negocio](https://github.com/gabriela611/MovilidadEAFIT/wiki/Esquema-del-plan-de-negocio)   

# Desarrollo de código  
Entregable asociado: Un desarrollo funcional mínimo viable (MVP) que contenga las
funcionalidades de la solución planeadas en el Sprint 1 en el repositorio.  
## Desarrollo Sprint1  

### Cumplimiento funcional  

Durante el Sprint 1 se implementaron las siguientes funcionalidades principales:

- **Autenticación de usuarios**, permitiendo el acceso diferenciado según el rol definido en el sistema.
  
- **Registro de solicitudes a través de formularios dinámicos**, que constituyen la base del flujo de movilidad.
  
- **Conexión con SharePoint como repositorio de datos**, sustituyendo el uso de archivos Excel y garantizando mayor seguridad y control de acceso.

Algunas historias de usuario relacionadas con notificaciones, edición y cancelación de solicitudes no fueron incluidas en este entregable y se priorizarán para sprints posteriores.

### Gestión técnica del desarrollo 
 
- El desarrollo se realizó íntegramente en **PowerApps**, que permitió integrar de manera nativa la autenticación institucional y la conexión con SharePoint.
  
- Al finalizar el sprint, los archivos correspondientes a la aplicación fueron exportados y almacenados en el repositorio de GitHub del proyecto como mecanismo de control y respaldo.
  
- No se aplicó una estrategia de ramas en GitHub, ya que el flujo de trabajo se concentró en PowerApps.
  
--- 

# Diseño de casos de Pruebas Funcionales   
## Casos de pruebas (CP)  

### Casos de pruebas  

# Diseño de casos de Pruebas Funcionales

## Casos de pruebas (CP)

Los casos de prueba del Sprint 1 se derivaron directamente de las **historias de usuario** priorizadas en el backlog. 
Aunque no se documentaron formalmente en una herramienta de gestión de pruebas, se validaron manualmente en la aplicación desarrollada en **PowerApps**, asegurando que las funcionalidades implementadas cumplieran con los criterios de aceptación definidos.

### Ejecución de pruebas y errores

- Las pruebas se realizaron manualmente, verificando el comportamiento esperado de cada historia de usuario.
- La evidencia consistió en la ejecución directa en la aplicación y capturas de pantalla.
- No se registraron reportes de errores en GitHub. Los ajustes menores detectados se resolvieron inmediatamente durante el desarrollo en PowerApps.

### Conexión HU – CP – Resultados esperados

Existe trazabilidad entre las **historias de usuario** y los **casos de prueba** ejecutados. 
Esto asegura que cada HU tiene al menos un CP asociado y que los resultados observados corresponden a los requisitos funcionales definidos en el backlog.

# Calidad del Software

## Estándares de nombramiento

El proyecto sigue las [Power Apps Canvas App Coding Standards and Guidelines](https://powerapps.microsoft.com/en-us/blog/powerapps-canvas-app-coding-standards-and-guidelines/), adaptadas al contexto institucional. Esto garantiza **legibilidad, mantenibilidad y consistencia** en el desarrollo.

### Reglas definidas

- **Pantallas (Screens):** PascalCase + sufijo `Screen` 
  Ejemplo: `HomeUserScreen`, `FormProfesorVisitanteScreen`.
  
- **Controles (Controls):** Prefijo según tipo + PascalCase descriptivo
  
  - Botones → `btnAccion` → `btnEnviarSolicitud`, `btnCancelar`.
  - Iconos → `icoAccion` → `icoVolver`, `icoMasOpciones`.
  - Etiquetas → `lblDescripcion` → `lblTituloPrincipal`.
  - Formularios → `frmEntidad` → `frmProfesorVisitante`.
  - DataCards → `dcrCampo` → `dcrCorreo`, `dcrCelular`.
  - Rectángulos → `rectDescripcion` → `rectVerMas`, `rectSalida`.
- **Variables:** camelCase con prefijo según alcance
  
  - Local (`UpdateContext`) → `locVariable`.
  - Global (`Set`) → `gblVariable`.
- **Colecciones:** PascalCase + sufijo `Collection`
  Ejemplo: `SolicitudesCollection`, `UsuariosCollection`.
  
- **Funciones personalizadas:** PascalCase descriptivo 
  Ejemplo: `ValidateUserPermissions()`, `SendNotificationAlert()`.
  

### Estado actual de la aplicación

Se identificaron algunos objetos que aún no cumplen con el estándar y se ajustarán progresivamente:

| Objeto actual | Propuesto |
| --- | --- |
| `Home_User` | `HomeUserScreen` |
| `estado soli` | `EstadoSoliScreen` |
| `Form_Profesor_Visitante` | `FormProfesorVisitanteScreen` |
| `ButtonCanvas1` | `btnEnviarSolicitud` |
| `ButtonCanvas2` | `btnCancelar` |
| `Label2_4` | `lblTituloPrincipal` |
| `Rectangle_Salida` | `rectSalida` |
| `Rectangle_Prof_Vis` | `rectProfVis` |
| `Profesores_Visitantes_Form` | `frmProfesoresVisitantes` |
| `Nombre_DataCard1` | `dcrNombre` |
| `Correo_DataCard1` | `dcrCorreo` |

> El plan de acción consiste en aplicar este estándar en todos los objetos durante los siguientes sprints, asegurando **consistencia completa** en la nomenclatura.

## Análisis estático de código

El equipo no utilizó de manera formal herramientas de análisis estático durante el Sprint 1. 
La validación de calidad se realizó principalmente a través de **pruebas manuales dentro de PowerApps**.

- **Limitaciones:**
  
  - No se configuró App Checker ni otra herramienta automática.
  - Las validaciones se centraron en el correcto funcionamiento de las pantallas y formularios implementados.
- **Plan de mejora:**
  
  - Incorporar el uso de **PowerApps App Checker** en los próximos sprints para reforzar aspectos de rendimiento, accesibilidad y buenas prácticas.
  - Documentar la configuración aplicada y los hallazgos en la Wiki.

---

# Extras
➢ El proyecto aún no cuenta con una estrategia de *branching* en GitHub, dado que el desarrollo se concentró en PowerApps y el repositorio se empleó únicamente como medio de almacenamiento y respaldo de los archivos de la aplicación.

➢ *Tener un pipeline de integración continua que automatice el proceso de
calidad. Conectar dicho pipeline con el repositorio de código, y bloquear la
fusión de un pull request hasta que el pipeline este “green” y tenga un
approval (aprobado) de revisión de pares.*  

➢ La seguridad del sistema se fortaleció mediante la integración con **SharePoint**, que permite control de acceso según credenciales institucionales.