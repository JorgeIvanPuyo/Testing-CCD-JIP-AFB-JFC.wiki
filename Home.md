### Welcome to the Testing-CCD-JIP-AFB-JFC wiki! Testing Ghost Kraken Cypress

## Conformación equipo

| Apellido      | Nombres          | Email uniandes             | Usuario github | 
| ------------- | ---------------- | -------------------------- | -------------- |  
| Delgado       | Cristhian Camilo | cc.delgado@uniandes.edu.co | cristhiandp    |
| Puyo          | Jorge Iván       | ji.puyo@uniandes.edu.co    | JorgeIvanPuyo  |    
| Becerra       | Adrian Francisco | a.becerraa@uniandes.edu.co | elle184        | 
| Juan          |    Copete        | jf.copete@uniandes.edu.co  | jfcopete       |

## Listado de Escenarios

| Escenario  | Descripción                                                                            | Responsable Cypress  |  Responsable Kraken |
| --- | ---------------------------------------------                                                 | -------------------- | ------------------- |
|  1  | Login, navegar, crear y validar un nuevo post                                                 | cristhiandp          |  JorgeIvanPuyo      |
|  2  | Login, navegar, crear y validar un nuevo post (dando click en icono new Post)                 | cristhiandp          |  JorgeIvanPuyo      |
|  3  | Login, navegar, proceso de crear un nuevo post incompleto, el post se debe guardar como draft | cristhiandp          |  JorgeIvanPuyo      |
|  4  | Login, navegar, proceso de editar un post y guardarlo como draft                              | cristhiandp          |  JorgeIvanPuyo      |
|  5  | Login, navegar, proceso de editar un post y publicarlo                                        | cristhiandp          |  JorgeIvanPuyo      |
|  6  | Dar de baja una publicación                                                                   | cristhiandp          |  elle184            |
|  7  | Verificar que una publicación no se puede actualizar                                          | cristhiandp          |  elle184            |
|  8  | Verificar que se puede actualizar la información de una publicación                           | cristhiandp          |  elle184            |
|  9  | Login, navegar a editar un post, cambiar el titulo y la descripción, volver al listado de posts sin haber guardado cambios, una ventana emergente aparece informando que no se han guardado cambios, hacer click sobre la opción de dejar la edición "Leave", volver al listado de post y validar que el post no haya sido modificado  | cristhiandp          |  elle184            |
|  10 | Login, navegar a editar un post, abrir las configuraciones del post, click sobre borrar, en la ventana emergente seleccionar permanecer "Stay" y validar que el post no haya sido borrado en el listado de posts | cristhiandp          |  elle184            |
|  11 | Borrado de un Post Publicado                                                                  | jfcopete             |  JorgeIvanPuyo      |
|  12 | Borrado de un Post Draft                                                                      | jfcopete             |  JorgeIvanPuyo      |
|  13 | Cancelación en proceso de borrado de post Draft                                               | jfcopete             |  JorgeIvanPuyo      |
|  14 | Cancelación en proceso de borrado de post Publicado                                           | jfcopete             |  JorgeIvanPuyo      |
|  15 | Creación de un nuevo member                                                                   | jfcopete             |  JorgeIvanPuyo      |
|  16 | Validacion de email al crear nuevo member                                                     | jfcopete             |  elle184            |
|  17 | Creación de nuevo member despues de haber fallado al ingresar email y corregido informacion.  | jfcopete             |  elle184            |
|  18 | Interrupción en la creación de un nuevo member                                                | jfcopete             |  elle184            |
|  19 | Creación un nuevo tag                                                                         | jfcopete             |  elle184            |
|  20 | Agregar un tag a un post                                                                      | jfcopete             |  elle184            |
|  21 | Agregar un  miembro con email de nombre                                                       | jfcopete             |                     |
|  22 | Agregar un  miembro con URL de nombre                                                         | jfcopete             |                     |
|  23 | Agregar un tag con email de nombre                                                            | jfcopete             |                     |
|  24 | Agregar un tag con URL de nombre                                                              | jfcopete             |                     |
|  25 | Agregar un tag (URL) a un post                                                                | jfcopete             |                     |
## Listado de Funcionalidades puestas a prueba en los escenarios

| Funcionalidad  | Descripción                                                                            | 
| ---            | ---------------------------------------------                                          |
| 1              | Login                                                                                  |
| 2              | Publicar un nuevo post                                                                 |
| 3              | Editar un post existente                                                               |
| 4              | Hacer Unpublish (dar de baja) a un post publicado                                      |
| 5              | Guardar un post como Draft (borrador)                                                  |
| 6              | Crear un nuevo member                                                                  |
| 7              | Crear un nuevo tag                                                                  |



