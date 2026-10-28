

¡Hola! Claro que sí. Vamos a tomar como base tu código Bash para consultar SQL Server y enviar el resultado a Dynatrace, agregando la lógica de negocio que necesitas:

Si la cantidad obtenida por la consulta SQL es igual a 0, se debe generar una alerta visible en Dynatrace, en el panel Problems (Problemas).

La solución tendrá dos partes:
1. Bash: ejecutar la consulta SQL, obtener el valor, enviarlo como métrica a Dynatrace y detectar cuando sea cero.
2. Dynatrace: configurar una regla de detección de problemas que genere una alerta cuando la métrica sea igual a cero.
Importante: enviar una métrica a Dynatrace no genera automáticamente un problema. Para que aparezca en Problems, debemos configurar también la detección de eventos o una regla de alerta.
1. Código Bash completo
El siguiente script mantiene la lógica de tu código original: consulta SQL Server, obtiene el total, envía la métrica al endpoint local de OneAgent y, cuando el total es cero, envía un evento de tipo ERROR_EVENT a Dynatrace.

La API de eventos permite enviar eventos personalizados y asociarlos a una entidad de Dynatrace; para ello utilizaremos un token con permisos de ingestión de eventos. 
Dynatrace Docs+1


Guarda el archivo como monitor_cotizacion_dynatrace.sh.