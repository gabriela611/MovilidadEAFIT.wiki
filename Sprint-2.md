# Sprint 2  
[Business Plan](https://github.com/gabriela611/MovilidadEAFIT/wiki/Esquema-del-plan-de-negocio)  

# Desarrollo de código Sprint 2  

### Cumplimiento funcional  
Durante el Sprint 2 se implementó la funcionalidad de **generar reportes en formato CSV**, permitiendo exportar la información almacenada en el sistema para su análisis externo.  

- Las historias de usuario relacionadas con la exportación de datos fueron parcialmente implementadas, alcanzando la generación correcta de archivos CSV.  
- La exportación a Excel permanece pendiente por limitaciones técnicas en PowerApps y se reprogramó para el Sprint 3.  

### Gestión técnica del desarrollo  
- El desarrollo se realizó completamente en **PowerApps**, manteniendo la conexión con **SharePoint** como repositorio de datos.  
- Se utilizó **GitHub** únicamente como medio de respaldo y control de versiones de los archivos exportados de la aplicación.  
- No se aplicó estrategia de *branching* debido a que el flujo de trabajo continúa centralizado dentro de PowerApps.  

---

# Pruebas automáticas de software  

Se definió una estrategia de validación enfocada en garantizar la calidad de las funcionalidades nuevas y la estabilidad de las ya existentes.  
Aunque las pruebas automáticas completas aún no se implementan, se documentaron los escenarios principales y los resultados obtenidos en pruebas manuales.  

## Cobertura de pruebas  

| **Funcionalidad** | **Tipo de prueba** | **Resultado esperado** | 
| --- | --- | --- | 
| Generación de reporte CSV | Escenario / Integración | El archivo CSV debe contener todos los registros válidos sin errores de formato. | 
| Validación de campos antes de exportar | Unitaria | Solo deben exportarse registros completos y válidos. |
| Exportación con lista vacía | Escenario límite | No debe generarse archivo; mostrar mensaje al usuario. | 
| Codificación de caracteres especiales | Unitaria | El CSV debe conservar tildes y caracteres especiales. | 

### Plan de mejora  
- Implementar pruebas automáticas con **Power Automate** o **PowerFx**.  
- Incorporar validaciones automáticas tras cada despliegue en PowerApps.  
- Mantener un registro de *coverage* y resultados en el repositorio de GitHub. 

---

# Protocolo de pruebas de usabilidad  

Durante el Sprint 2 se diseñó el protocolo de pruebas de usabilidad que se ejecutará en el **Sprint 3**.  
Este protocolo busca evaluar la claridad de la interfaz, la facilidad para generar reportes y la comprensión general del flujo de la aplicación.  

## Protocolo  

| **Aspecto** | **Preguntas guía** |
| --- | --- |
| **Tareas** | • ¿Las tareas están redactadas de forma comprensible?<br>• ¿Representan objetivos reales del usuario final? |
| **Hipótesis y preguntas** | • ¿Las hipótesis se formulan con base en supuestos previos del diseño?<br>• ¿Las preguntas de investigación están alineadas con las tareas?<br>• ¿Los criterios de evaluación son medibles (p. ej. tiempo, tasa de éxito, errores, satisfacción)? |
| **Métricas propuestas** | • Tiempo promedio para generar un reporte.<br>• Porcentaje de usuarios que completan la tarea sin ayuda.<br>• Nivel de satisfacción (escala 1–5). |

### Plan de acción  
- Definir los perfiles de usuario que participarán en las pruebas de usabilidad.  
- Redactar las tareas que se asignarán durante la sesión de prueba.  
- Establecer los criterios de evaluación y métricas (por ejemplo, tiempo promedio de ejecución o porcentaje de éxito).  

---

# Conclusiones del Sprint 2  
- Se completó la funcionalidad de **exportar datos en CSV**, cumpliendo parcialmente el objetivo del sprint.  
- Se documentó el **plan de pruebas de usabilidad**, que será ejecutado en el siguiente ciclo.  
- Se propuso la **estrategia inicial de pruebas automáticas**, priorizando la verificación de integridad de los reportes.  
- El backlog se actualizó con las tareas pendientes para Sprint 3, principalmente la exportación a Excel y el fortalecimiento de las pruebas automatizadas.  
