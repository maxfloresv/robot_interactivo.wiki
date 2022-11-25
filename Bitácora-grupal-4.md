## 📚 Bitácora S4: 22/11

### 💬 Actividades de la sesión
Esta semana buscamos el módulo para la traducción de texto a voz e implementamos esto creando un nodo de ROS para que el Duckiebot envíe un mensaje de voz. Para esto, importamos la librería:
* **pyttsx3** (Text-to-speech): Hace que el Duckiebot pueda emitir frases.
 
Probamos el funcionamiento del código con un parlante conectado al Duckiebot el cual respondía un texto ingresado y bailaba al recibir la instrucción "bailar".

También, compramos un parlante para darle uso en el proyecto (en el apartado de Text-To-Speech).

> Las tareas asignadas en la [planificación](https://docs.google.com/spreadsheets/d/1y9eH0YocdEpIKPlwLMZI3NYAy2QSoQ-naXW7haQ45aI/edit#gid=0) para esta semana fueron completadas. ✅

### 🚧 Dificultades
Dedicamos una gran cantidad de tiempo en la función `frenar`, la cual queríamos que implementara el frenado del Duckiebot al recibir por voz la instrucción frenar. Luego, nos dimos cuenta que no se podía implementar ya que en ROS no se pueden publicar más de dos mensajes al mismo tiempo y éstos se interpretan secuencialmente, lo que resulta en que no se puede detener la instrucción anterior para ser interrumpida con otra. Debido a lo anterior, en el archivo `duckiebot.py` eliminamos los avances que habíamos hecho en esta función.

### ➡️ Observaciones
Debido a que ciertas funciones no se pueden implementar, planeamos terminar con el proyecto agregando distintas canciones al realizar la función de baile y otras respuestas, tal como se ve en la carta Gantt. 

El repositorio grupal, junto con el código que se vaya desarrollando en las sesiones, se podrá encontrar en el siguiente link [(click acá)](https://github.com/maxfloresv/duckietown_grupal).