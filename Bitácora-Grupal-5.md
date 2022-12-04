## 📚 Bitácora 5: 29/11

### 💬 Actividades de la semana
Esta semana [última capacitación] nos enfocamos en solucionar errores que habían en el proyecto. Algunos de los más importantes son:
* _Eliminación de las instrucciones múltiples._ Como fue mencionado en la bitácora anterior, nos dimos cuenta que ROS solo ejecuta instrucciones secuencialmente (o sea, espera a que termine una para ejecutar otra), entonces tuvimos que eliminar las instrucciones que sí o sí se programaron para ejecutarse con otra en simultáneo (aparte del freno).

También, agregamos complejidad a las funciones actuales:
* _Avanzar y retroceder funcionan con tiempo personalizado._ Cuando el Duckiebot recibe alguna de estas instrucciones, le pregunta al usuario cuántos segundos quiere que se ejecute. Está implementado de tal manera que instrucciones que no sean números no sean leídas, y el Duckiebot no avance ni retroceda hasta que se diga un número entero positivo.

* _Calibración del baile._ Nos dimos cuenta que el Duckiebot avanzaba y/o giraba mucho, entonces calibramos los tiempos de cada instrucción.

* _Dar vuelta a la pista._ Ahora el Duckiebot recibe una nueva instrucción (`pista`) que hace que de una vuelta completa a la pista de Duckietown.

* _Ordenación del código._ Nos dimos el tiempo de ordenar el código, tanto añadiéndole comentarios como publicando el tipo de mensaje correcto. Esto último hace referencia al Publisher del `tiempo`, necesitábamos que enviara un mensaje cualquiera que se recibiera en el PC para activar el programa de voz, y en principio habíamos publicado un `String` vacío, pero nos dimos cuenta que existía el tipo `Empty` que es mucho más limpio en temas de orden.

Y programamos una sesión extra para avanzar en la presentación final:
* _Grabación del funcionamiento del Duckiebot._ Aprovechamos de grabar todas las funciones, mostrando tanto la pantalla como al Duckiebot, incluida la emisión y recepción de audio. La demostración se puede ver en el siguiente video [(click)](https://www.youtube.com/watch?v=MqzFwMS93x0).

### 🦆 Tareas pendientes
Queda pendiente la implementación de música en el Duckiebot. La librería `pyttsx3` no permite la reproducción de MP3, así que pensamos en planificar una sesión para terminar esta tarea. También, lo último es que el Duckiebot pueda decir datos curiosos, decir chistes y/o hacer búsquedas en internet para que tenga las funciones que se pensaron en un principio.

### 💻 Código
El repositorio grupal, junto con el código que se vaya desarrollando en las sesiones, se podrá encontrar en el siguiente link [(click acá)](https://github.com/maxfloresv/duckietown_grupal).