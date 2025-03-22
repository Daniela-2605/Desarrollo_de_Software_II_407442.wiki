**ASR QUE IMPACTEN LA ARQUITECTURA DE LA SOLUCIÓN**

| **Requisito**                          | **Descripción**                                                  | **Impacto en la arquitectura**                                      |
|-----------------------------------------|------------------------------------------------------------------|----------------------------------------------------------------------|
| **Almacenamiento de datos**             | Guardar la lista de estudiantes de manera persistente o en memoria. | Uso de base de datos (SQLite, MongoDB, Firebase) o almacenamiento en memoria. |
| **Búsqueda eficiente de estudiantes**   | Permitir buscar estudiantes por nombre o edad.                    | Uso de estructuras de datos eficientes (listas, diccionarios, índices). |
| **Ordenamiento de estudiantes**         | Ordenar estudiantes por nombre o edad.                            | Implementación de algoritmos de ordenamiento eficientes.             |
| **Interfaz de usuario**                 | Permitir agregar, buscar y ordenar estudiantes mediante una UI.   | Implementación de una app web (React, Vue) o de escritorio (JavaFX, Tkinter). |
| **Escalabilidad y rendimiento**         | Manejo eficiente de un gran volumen de estudiantes.               | Elección de base de datos adecuada, uso de caching en memoria.       |
| **Seguridad y acceso a datos**          | Restringir el acceso a los datos solo a usuarios autorizados.     | Implementación de autenticación, uso de HTTPS, restricción de acceso. |
| **Mantenibilidad y modularidad**        | Permitir futuras mejoras y mantenimiento sencillo.                | Uso de principios SOLID, patrones como MVC y documentación clara.    |
