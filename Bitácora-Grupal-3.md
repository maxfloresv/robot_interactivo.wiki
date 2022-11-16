## 📚 Bitácora S3: 15/11

### 💬 Actividades de la sesión
El enfoque principal de la sesión fue el proceso de creación e implementación de una función que nos permitiera, al toque del botón "A" y "X" del joystick, activar el micrófono y forzar al programa [voice2text.py](https://github.com/maxfloresv/robot_interactivo/blob/main/voice2text.py) a detenerse, respectivamente.

La función que activa el micrófono al toque del botón "A" fue implementada correctamente, mientras que la que forzaba la detención, tras una hora de infructuosos esfuerzos, no pudo serlo.

La motivación de la creación de la función para el botón "A", es evitar que esté cada 3 segundos y de forma indefinida corriendo en el computador el loop del progama [duckiebot.py](https://github.com/maxfloresv/robot_interactivo/blob/main/duckiebot.py), y que de esta forma, que el mismo empiece y termine a nuestra voluntad. 

Mientras que para el botón "X", esta viene por la necesidad de forzar el cierre del programa [voice2text.py](https://github.com/maxfloresv/robot_interactivo/blob/main/voice2text.py), puesto que al "matarlo" con `ctrl+c`, no sucedía nada, y teníamos que aplicar `ctrl+z`, lo cual no es recomendado, y es a raíz de esto que nuestra teoría dice que como el loop de [duckiebot.py](https://github.com/maxfloresv/robot_interactivo/blob/main/duckiebot.py) estaba simpre funcionando, y a la vez, [voice2text.py](https://github.com/maxfloresv/robot_interactivo/blob/main/voice2text.py) siempre escuchando, el programa estaba siempre activo por lo que nos era dificultoso forzar su cierre.

Posteriormente, y utilizando que ahora las instrucciones avanzar y retroceder funcionan correctamente, decidimos avanzar con los virajes, dejando implementado correctamente virar a la izquierda, (para el de la derecha solo debemos replicar el código), y aún no logramos hacer funcionar la acción de frenado.

> Las tareas asignadas en la [planificación](https://docs.google.com/spreadsheets/d/1y9eH0YocdEpIKPlwLMZI3NYAy2QSoQ-naXW7haQ45aI/edit#gid=0) para esta semana serán completadas el viernes, pues como grupo asistiremos al FabLab a ponerlos al día por los inconvenientes vividos.


### 🚧 Dificultades
Para la sesión, existieron dificultades en:
* **Implementación de la función del botón "X"** Tratamos de hacerlo con una variable `global`, de distinitas formas, y con disitntos comando, tales como `sleep()`, `exit()`, entre muchos otros, pero no eran capaces de romper el loop, por lo que en las siguientes clases buscaremos más soluciones.
* **Iniciar el Duckiebot, (nodo de la cámara)** Se repiten los problemas y errores al iniciar el mismo por el nodo de la cámara que no funciona con regularidad, tuvimos que forzar su cierre para poder continuar. [_Nota_: Aprendimos sobre el comando `sudo raspi-config` además de `sudo reboot now` para solucionar este inconviente].
* **Función de frenado remoto** Aún no logramos implementarla de manera efectiva.
* **Demora en procesamiento de instrucciones** Creemos que por la conexión a internet, puesto que la librería `speech_recognition` lo utiliza, hay demoras en el procesamiento de las palabras dichas al Duckiebot, estas demoras son totalmente aleatorias demorando hasta 5 minutos algunas veces, mientras que otras es instantáneo y fluido en tandas de más de 10 instrucciones.

### ➡️ Observaciones
Presentamos nuestro proyecto ante muchos abuelitos, guíados por el profesor Aceituno, y la exposición fue un éxito, mostrando de manera efectiva el manejo remoto y por voz del Duckiebot.
> Para las próximas semanas se implementará la función de frenado y una de baile


# Fragmento de voice2text.py actualizado
```py
	def callback(self, msg):
		buttons = list(msg.buttons)
		
		A = buttons[0]

		# Ejecutar el microfono
		if A == 1:
			with sr.Microphone() as source:
				print("Quack quack...") # que lo diga
				audio = self.r.listen(source, None, 1.5)
				
				try:
					text = self.r.recognize_google(audio, language='es-ES')
					print("Lo quack dijiste fue:", str(text))
					msg = String()
					msg.data = str(text)
					self.pub.publish(msg)
					
				except Exception as e:
					print("No quackche", str(e))
```

# Fragmento de robot_interactivo.py actualizado
```py
	def callback_voz(self, msg):
		texto = msg.data
		
		instrucciones = ["avanzar", "retroceder", "izquierda", "derecha", "frenar", "voltear"]
		
		# Propiedades de cada accion 
		# Tiene la forma [vel_lineal, vel_angular, tiempo]
		propiedades = {
			"avanzar": [-1, self.vel_angular, 15],
			"retroceder": [1, self.vel_angular, 15],
			"izquierda": [self.vel_lineal, 21, self.tiempo(math.pi / 2)],
			"derecha": [self.vel_lineal, -21, self.tiempo(math.pi / 2)],
			"frenar": [self.zero, self.zero, 5],
			"voltear": [self.vel_lineal, 1, self.tiempo(math.pi)]
		}
		
		for inst in instrucciones:
			prop_inst = propiedades[inst]
			
			# Extraemos las velocidades y el tiempo de ejecucion
			v_lin, v_ang, tiempo = prop_inst
			
			# Si la instruccion se ejecuta, paramos (porque era la indicada)
			if self.ejecutar_instruccion(texto, inst, v_lin, v_ang, tiempo):
				return
```

### 💻 Repositorio grupal + código
El repositorio grupal, junto con el código que se vaya desarrollando en las sesiones, se podrá encontrar en el siguiente link [(click acá)](https://github.com/maxfloresv/duckietown_grupal).