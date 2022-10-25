## 📚 Bitácora S1: 25/10

### 💬 Actividades de la sesión
Lo primero que hicimos fue instalar tanto en el PC como en el Duckiebot (carpeta `/duckietown`) las siguientes librerías:
* **pyttsx3** (Text-to-speech): Hace que el Duckiebot pueda emitir frases.
* **speech_recognition**: Reconoce mediante un micrófono una frase que digamos.

Luego, implementamos el código para que el Duckiebot pudiera leer instrucciones mediante voz. Esto se hizo con los subscribers y publishers de ROS, creando un tópico `/duckiebot/voz/v2t` del cual se hablará más adelante.

> Las tareas asignadas en la [planificación](https://docs.google.com/spreadsheets/d/1y9eH0YocdEpIKPlwLMZI3NYAy2QSoQ-naXW7haQ45aI/edit#gid=0) para esta semana fueron completadas. ✅

### 🚧 Dificultades
Para la sesión, existieron dificultades en:
* **Instalación de librerías.** Al instalar `pyttsx3` nos daba un error que era raro de leer. Lo buscamos y aun así no pudimos solucionarlo, sin embargo, con la ayuda del ED logramos la instalación correctamente.
* **Comunicación de ROS.** Hubo problemas para comunicar el archivo de ROS del PC con el del Duckiebot, pues estaban en nodos globales separados (**pc** y **bot** respectivamente). Afortunadamente, ya se había experimentado este problema anteriormente, por lo que el ED nos pudo ayudar y lo pudimos solucionar.
> La solución consiste en ejecutar el siguiente comando en la consola local (PC): `export ROS_IP=<ip>`, donde `<ip>` se obtiene mediante `ifconfig`, extrayendo la que empiece con `192.168...`.

### ➡️ Observaciones
Tenemos que ahora la estructura del código funcionará de otra manera:
* Un archivo (por ahora) llamado `voice2text.py` que funcionará **solo** en el PC, es decir, en el usuario y servidor `fablab@fablab`.
Este archivo escucha una frase que le digamos, y publica un mensaje tipo `String` al tópico `/duckiebot/voz/v2t` con lo que escuchó.
```py
# Fragmento de voice2text.py

self.r = sr.Recognizer()

def callback(self):
	self.pub.publish("test")
	with sr.Microphone() as source:
		print("Quack quack...")
		audio = self.r.listen(source)
		try:
			text = self.r.recognize_google(audio, language='es-ES')
			print("Lo quack dijiste fue:", str(text))
			msg = String()
			msg.data = str(text)
			self.pub.publish(msg)
		except Exception as e:
			print("No quackche", str(e))
```
> Para las próximas semanas, se implementará otro llamado `voice2voice.py` que pueda hacer que el Duckiebot responda mediante voz.
* Un archivo llamado `robot_interactivo.py` que funcionará **solo** en el Duckiebot, o sea, en `duckiebot@duckiebot` (con previa conexión). Aquí, el Duckiebot lee el mensaje mediante un `Subscriber` del tópico mencionado anteriormente, y ejecuta una instrucción según esté prestablecido (por ahora solo avanza cuando uno dice `avanzar`).
```py
# Fragmento de robot_interactivo.py

def callback_voz(self, msg):
	texto = msg.data
		
	if texto == "avanzar":
		msg_rueda = Twist2DStamped()
		msg_rueda.v = 1
		msg_rueda.omega = 0
			
		self.pub_control.publish(msg_rueda)
```

### 💻 Repositorio grupal + código
El repositorio grupal, junto con el código que se vaya desarrollando en las sesiones, se podrá encontrar en el siguiente link [(click acá)](https://github.com/maxfloresv/duckietown_grupal).