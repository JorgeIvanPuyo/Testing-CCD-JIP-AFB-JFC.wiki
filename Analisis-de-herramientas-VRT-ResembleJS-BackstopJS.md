## ResembleJS

| Pros  |  Contras  |
| ----  |  -------  |
| - Fácil configuración con versiones activas y compatibilidad con las últimas versiones de Node. | - Utiliza la cláusula `.then` por defecto, lo que puede resultar en código anidado o "then hell".  | 
| - Documentación extensa y una comunidad activa que brinda soporte. | - Requiere llamadas adicionales para actualizar el render, ya sea utilizando el selector `get` o creando nuevas instancias con el patrón page-object.  |
| - API sencillo para la selección de elementos. |   |
| - Espera a que se complete el paso anterior antes de ejecutar el siguiente por defecto. |   |
| - Muestra errores de selectores al ejecutar el proyecto, aunque no hasta que se ejecute la línea correspondiente, permitiendo la detección rápida de estos errores. |   |
| - La mayoría de los errores se presentan de manera clara y se puede acceder directamente desde el error a la línea de código específica. |   |

## BackstopJS

| Pros  |  Contras  |
| ----  |  -------  |
| Entrega un informa muy detallado y fácil de interpretar de las pruebas realizadas. |  Dificil configuración inicial, no logramos hacerlo funcionar en ubuntu.  |
| Al usar Guerkin directamente facilita la escritura de los escenarios. |  Muy poca documentación y soporte de comunidad.  |
|  |  Dificil uso de selectores debido a la poca documentación.  |
|  |  En windows, no permite correr varios escenarios de prueba de secuencial.  |