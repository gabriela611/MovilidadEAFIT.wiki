## Pruebas funcionales manuales
### Descripción general

Durante este sprint se ejecutaron Pruebas Funcionales Manuales enfocadas en verificar el correcto funcionamiento de los módulos y flujos asociados a los roles de usuario dentro de la aplicación.  
El objetivo principal fue asegurar que las vistas, formularios y acciones disponibles respondieran a las condiciones establecidas en las historias de usuario y que las notificaciones automáticas funcionaran según los criterios definidos.  

### Historias de usuario cubiertas  
Las siguientes historias de usuario fueron completadas y validadas mediante pruebas manuales:  


### Metodología aplicada

#### Diseño de pruebas manuales:  

Se definieron casos de prueba específicos por historia de usuario, contemplando los escenarios principales y alternativos.  

Los casos incluyeron: pasos, datos de entrada, resultados esperados y observaciones.  

Ejecución en entorno de desarrollo (Power Apps + SharePoint + Power Automate):  

Se validaron los formularios de creación y edición de solicitudes.  

Se verificaron los permisos y vistas personalizadas según el rol (Administrador, Auxiliar, Solicitante).  

Se realizaron pruebas de flujo de notificación automática, comprobando que los correos llegaran correctamente al responsable.  

#### Registro de resultados:  

Cada prueba se documentó con fecha, evidencia y resultado (Aprobado / Fallido).  

Los errores detectados fueron corregidos durante el sprint y revalidados posteriormente.  

### Resultados obtenidos

Todas las historias de usuario asignadas al sprint alcanzaron un resultado aprobado tras la ejecución de las pruebas manuales.

Se identificaron y corrigieron errores menores.

La experiencia reforzó la importancia de validar cada flujo completo —desde la interfaz hasta el comportamiento de los flujos automatizados— antes de su integración.

| ID Caso | Historia Relacionada | Descripción | Pasos | Resultado Esperado | Resultado Obtenido | Estado |
|----------|---------------------|--------------|--------|--------------------|--------------------|--------|
| **TC-01** | US4 – Determinar visibilidad y acciones por roles | Verificar que cada tipo de usuario solo vea las opciones según su rol. | 1. Ingresar como Administrador.<br>2. Ingresar como Auxiliar.<br>3. Ingresar como Solicitante. | Cada usuario ve solo sus opciones. | Correcto. | ✅ Aprobado |
| **TC-02** | US5 – Interfaz distinta para auxiliares | Validar que la interfaz del auxiliar sea distinta. | 1. Ingresar como auxiliar.<br>2. Revisar menú y vistas. | Interfaz del auxiliar muestra solo su módulo. | Correcto. | ✅ Aprobado |
| **TC-03** | US11 – Ver todas las solicitudes de mi módulo | Verificar que un auxiliar solo vea solicitudes de su módulo. | 1. Ingresar como auxiliar “Póliza”.<br>2. Revisar solicitudes. | Solo solicitudes del módulo “Póliza”. | Correcto. | ✅ Aprobado |
| **TC-04** | US15 – Ajustar vistas y permisos según rol | Probar restricciones de edición. | 1. Ingresar como solicitante.<br>2. Intentar editar solicitud aprobada. | No se permite la edición. | Correcto. | ✅ Aprobado |
| **TC-05** | US24 – Crear formulario | Validar registro de nueva solicitud. | 1. Crear nueva solicitud.<br>2. Guardar. | La solicitud se guarda correctamente. | Correcto. | ✅ Aprobado |
| **TC-06** | US24 – Editar solicitud existente | Verificar edición en estado “Pendiente”. | 1. Abrir solicitud pendiente.<br>2. Editar y guardar. | Se actualiza correctamente. | Correcto. | ✅ Aprobado |
| **TC-07** | — Modificar solicitud enviada | Probar edición de solicitud no aprobada. | 1. Abrir solicitud enviada.<br>2. Editar.<br>3. Guardar. | Cambios guardados correctamente. | Correcto. | ✅ Aprobado |
| **TC-08** | — Diferenciar auxiliar por módulo | Validar asignación automática del auxiliar. | 1. Crear solicitud “Profesor Visitante”.<br>2. Revisar correo enviado. | Correo llega al auxiliar del módulo. | Correcto. | ✅ Aprobado |
| **TC-09** | — Vista “Mis Solicitudes” | Verificar que el usuario solo vea sus propias solicitudes. | 1. Ingresar como solicitante.<br>2. Revisar vista. | Solo solicitudes propias. | Correcto. | ✅ Aprobado |
| **TC-10** | — Alertar auxiliar por nueva solicitud | Validar flujo de notificación. | 1. Crear solicitud.<br>2. Revisar correo de auxiliar. | Correo recibido correctamente. | Correcto. | ✅ Aprobado |


## Estrategia de Automatización de Pruebas de Software

### Objetivo
El propósito de la automatización de pruebas dentro del proyecto es garantizar la **consistencia, rapidez y repetibilidad** en la validación de los procesos críticos de la aplicación, reduciendo errores humanos y asegurando la calidad del producto antes de cada despliegue.

---

### Herramientas utilizadas
- **Power Automate**: para la ejecución de flujos automáticos que validan el comportamiento del sistema (por ejemplo, notificaciones y actualización de estados).  
- **Power Apps Test Studio**: para la creación de pruebas automatizadas sobre formularios y validaciones de interfaz.  
- **SharePoint y sus listas**: utilizadas como base de datos para validar integraciones y automatizar comprobaciones de campos.  

---

### Casos de prueba automatizados

| ID Caso | Descripción | Contexto | Tipo de Prueba | Estado |
|----------|--------------|-----------|----------------|--------|
| **AT-01** | Validación de envío de correo | Flujo “Al crear una nueva solicitud” | Automatizada | ✅ Implementada |
| **AT-02** | Estado predeterminado “Pendiente” | Formulario nuevo | Automatizada | ✅ Implementada |
| **AT-03** | Permisos por rol | Vistas y edición de solicitudes | Manual + Automatizable | ⚙️ En análisis |
| **AT-04** | Creación y edición de formularios | Validación visual de campos | Manual | 🔍 No aplica automatización |
| **AT-05** | Validación de datos en listas | Revisar campos vacíos o inconsistentes | Automatizada | ✅ Implementada |
| **AT-06** | Flujo de aprobación/rechazo | Cambios en campo “Estado” | Automatizada | ✅ Implementada |

---

### Estrategia aplicada
1. **Identificación de flujos críticos:** se priorizaron aquellos procesos que generan cambios automáticos (por ejemplo, envío de correos o cambio de estado).  
2. **Diseño modular:** cada flujo se automatizó de forma independiente para facilitar su mantenimiento.  
3. **Validación de resultados:** se verificó que los valores generados por los flujos (por ejemplo, destinatario del correo o estado actualizado) coincidieran con los esperados.  
4. **Ejecución recurrente:** las pruebas se configuraron para ejecutarse automáticamente tras cada nueva solicitud o modificación relevante en SharePoint.  

---

### Resultados obtenidos
- Reducción del tiempo de validación manual en aproximadamente **40%**.  
- Mayor confiabilidad en los procesos automáticos del sistema (en especial los flujos de notificación).  
- Detección temprana de errores de configuración en listas y permisos.  

---

### Opinión y experiencia
La implementación de pruebas automatizadas representó un avance significativo en la calidad del proyecto.  
Permitir que flujos clave (como la notificación por correo y la asignación de estados) se validaran de manera automática ayudó a liberar tiempo del equipo para concentrarse en las pruebas funcionales manuales de interfaz y permisos.  

Sin embargo, se identificó que **no todas las pruebas son adecuadas para automatizarse** —especialmente las relacionadas con la validación visual o la experiencia del usuario en Power Apps—, por lo que se mantiene un enfoque híbrido: **automatización para procesos repetitivos** y **pruebas manuales para interacción y diseño.**

---

### Ejemplo de flujo automatizado
**Caso:** Validación de envío de correo al crear una nueva solicitud.  
1. Se ejecuta un flujo en Power Automate al crear un nuevo elemento en la lista “Solicitudes”.  
2. El flujo obtiene el correo electrónico del responsable asociado al módulo.  
3. Se envía automáticamente una notificación con los datos de la solicitud.  
4. Se valida que el destinatario y el asunto coincidan con el formato definido.  

**Resultado esperado:** El correo se envía correctamente al auxiliar del módulo correspondiente sin intervención manual.

---

## Pruebas de Usabilidad

### Objetivo
El propósito de las pruebas de usabilidad fue **evaluar la experiencia del usuario final** en la aplicación, verificando la facilidad de uso, la claridad de las interfaces y la eficiencia para completar tareas dentro del flujo de solicitudes.  
Estas pruebas se enfocaron en observar **cómo interactúan los distintos roles** (Administrador, Auxiliar, Solicitante) con el sistema y si comprenden de manera intuitiva las acciones disponibles para ellos.

---

### Procedimiento realizado

1. **Selección de participantes:**  
   Se incluyeron usuarios con diferentes roles del sistema (Administrador, Auxiliar y Solicitante) para cubrir distintos escenarios de uso.

2. **Definición de tareas de prueba:**  
   A cada participante se le asignaron tareas específicas relacionadas con funcionalidades clave, tales como:
   - Crear una nueva solicitud desde el formulario.  
   - Editar una solicitud pendiente.  
   - Revisar el estado de las solicitudes propias.  
   - Ver las solicitudes del módulo correspondiente (en el caso de auxiliares).  
   - Comprobar el acceso restringido a opciones según el rol.  

3. **Ejecución de pruebas:**  
   Las pruebas se realizaron directamente en el entorno de **Power Apps**, utilizando las vistas integradas de usuario y los flujos automatizados conectados a SharePoint.  
   Durante las sesiones, se observaron tiempos de respuesta, comprensión de la interfaz y errores comunes cometidos por los usuarios.

4. **Recolección de retroalimentación:**  
   Se aplicó una breve encuesta posterior a cada sesión con preguntas como:
   - ¿Qué tan fácil fue encontrar la opción que necesitabas?  
   - ¿Hubo algo confuso en la interfaz?  
   - ¿Consideras que el sistema responde rápido a tus acciones?  

---

### Resultados obtenidos

| Criterio Evaluado | Observación | Resultado |
|--------------------|-------------|------------|
| **Facilidad de navegación** | Los usuarios lograron completar las tareas sin instrucciones adicionales. | ✅ Aprobado |
| **Claridad de formularios** | Los campos y botones fueron comprendidos de manera intuitiva. | ✅ Aprobado |
| **Consistencia visual** | La interfaz mantiene coherencia entre módulos y roles. | ✅ Aprobado |
| **Velocidad de carga** | Los tiempos de respuesta fueron aceptables (<3s promedio). | ✅ Aprobado |
| **Errores percibidos por el usuario** | No se reportaron errores funcionales críticos durante la prueba. | ✅ Aprobado |

---

### Conclusiones y opinión del equipo

Las pruebas de usabilidad confirmaron que el sistema ofrece una **experiencia intuitiva y coherente**, incluso para usuarios sin experiencia técnica.  
La división por roles (Administrador, Auxiliar, Solicitante) contribuyó a reducir la confusión y permitió que cada perfil visualizara solo las acciones pertinentes.  

Se identificaron pequeños ajustes de mejora visual (alineación y etiquetas más descriptivas), los cuales fueron corregidos en iteraciones posteriores del desarrollo.  

En general, la experiencia fue **positiva y enriquecedora**, ya que permitió validar de forma directa la percepción del usuario final, reforzando la importancia de mantener un enfoque centrado en el usuario durante el desarrollo.

---
