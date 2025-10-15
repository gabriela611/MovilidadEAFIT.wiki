# Sprint 2  
[Business Plan](https://github.com/gabriela611/MovilidadEAFIT/wiki/Esquema-del-plan-de-negocio)  

## Desarrollo de código Sprint 2  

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

El proyecto definió una estrategia de validación que garantice la calidad y correcto funcionamiento de las funcionalidades entregadas.  
Para este sprint se planteó el siguiente esquema de cobertura:  

| **Funcionalidad** | **Tipo de prueba** | **Justificación** |
| --- | --- | --- |
| Generación de reporte en CSV | Escenario / Integración | Validar que los datos exportados desde PowerApps se correspondan con los almacenados en SharePoint. |
| Validación de campos antes de exportar | Unitaria | Comprobar que solo se exporten registros válidos y evitar errores de formato. |

Todas las funcionalidades entregadas están cubiertas al menos por una prueba manual documentada.  
Las pruebas automáticas formales (E2E o integración automatizada) serán implementadas progresivamente conforme avance la estructura técnica del proyecto.  

### Plan de mejora  
- Incorporar flujos de prueba automatizados con **Power Automate** o herramientas externas.  
- Ejecutar validaciones en cada actualización de la aplicación.  
- Mantener registro de resultados y *coverage* del código en el repositorio.  

---

# Protocolo de pruebas de usabilidad  

De acuerdo con la planificación del proyecto, en este sprint solo se **diseña** el protocolo; la **ejecución** de las pruebas se realizará durante el **Sprint 3**.  

## Protocolo  

| **Aspecto** | **Preguntas guía** |
| --- | --- |
| **Tareas** | • ¿Las tareas están redactadas de forma comprensible?<br>• ¿Representan objetivos reales del usuario final? |
| **Hipótesis y preguntas** | • ¿Las hipótesis se formulan con base en supuestos previos del diseño?<br>• ¿Las preguntas de investigación están alineadas con las tareas?<br>• ¿Los criterios de evaluación son medibles (p. ej. tiempo, tasa de éxito, errores, satisfacción)? |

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
