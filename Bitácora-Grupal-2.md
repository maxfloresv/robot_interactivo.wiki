## 📚 Bitácora S2: 08/11

### 🏠 Previo a la sesión
Se realizó una [lista](https://docs.google.com/document/d/1Bacqa_tF4BXtwIa3GspWNEMf231FoHFa7zg317NV9h0/edit) con palabras clave para los distintos comandos por voz y se incluyeron algunos sinónimos de éstas. Además, se le agregó lo que realiza cada instrucción sólo en el caso de ser necesario.

### 💬 Actividades de la sesión
* Calculamos el tiempo en que el Duckiebot se demoraba en dar una vuelta completa.
* Se agregó la función tiempo:

```py
def tiempo(angulo):
        return 1000 * angulo / ((2 * math.pi)/1.2)
```

La cual fue utilizada para obtener el tiempo que se demora en dar una vuelta con cierto ángulo.
* Se agregaron listas con los sinónimos de cada palabra clave para que si se identifica alguna de estas palabras, se realice la instrucción.
* Luego, las funciones se implementaron de la siguiente forma:

```py
if texto in izquierda:
        self.instrucciones.append(inst_inversa["izquierda"])
    
        msg_rueda = Twist2DStamped()
        msg_rueda.v = self.vel_lineal
    
        t_actual = time()
        t_final = t_actual
    
        while (t_final - t_actual) <= tiempo(math.pi / 4):
            t_final = time()
            msg_rueda.omega = 1
    
        self.pub_control.publish(msg_rueda)
```

Para generalizar las instrucciones, se creó una función `ejecutar_instruccion` y una lista con las propiedades de cada acción.
```py
# Fragmento de la función en robot_interactivo.py
def ejecutar_instruccion(self, texto, instruccion, v_lin, v_ang, t):
        # Maxima diferencia entre strings para considerar la instruccion
        MAX_DIST = 2
        
        distancia = self.levenshtein(texto, instruccion)
        
        if distancia <= MAX_DIST:
            msg_rueda = Twist2DStamped()
            # TBA: self.instrucciones.append(inst_inversa(L[0]))
        
            self.v_lineal = v_lin
            self.v_angular = v_ang
        
            msg_rueda.v = v_lin
            msg_rueda.omega = v_ang
        
            t_actual = time()
        
            # Ejecutar durante t segundos
            while time() - t_actual <= t:
                self.pub_control.publish(msg_rueda)
        
            # Pasados los t segundos, que frene absolutamente
            msg_rueda.v = 0
            msg_rueda.omega = 0
        
            self.pub_control.publish(msg_rueda)
        
            return True
        
        return False
```
La lista de acciones incluye la velocidad lineal, angular y el tiempo de ejecución de cada instrucción.

### 🚧 Dificultades
Algunas dificultades que tuvimos al implementar este código fueron:
* Al recibir una instrucción, la instrucción sólo se ejecutaba por un periodo corto de tiempo. [_Nota_: Ya fue solucionado. Ahora cada instrucción tendrá un tiempo que deberemos definir en la próxima sesión].
* Si el Duckiebot recibía una instrucción con una letra o dos de diferencia con respecto a las palabras clave, el Duckiebot no ejecutaba la instrucción. [_Nota_: También fue solucionado. Se implementó el algoritmo de la distancia de Levenshtein para minimizar el error de lectura de instrucciones].
* El freno de emergencia no funcionaba bien, por lo que al ejecutar una instrucción indefinida, las ruedas no paraban de girar, aun así si parábamos el programa con `Ctrl+C`. Ya fue solucionado.
* La mayoría de los micrófonos utilizados no eran reconocidos en las pruebas de sonido, incluso en los puertos usb funcionales, sin embargo, esto no fue un impedimento en nuestro trabajo pues logramos conseguirnos otro siempre que fue necesario.

### 💻 Posterior a la sesión
* Implementamos la función `levenshtein` la cual calcula la distancia entre dos strings utilizando la distancia de Levenshtein.
* Agregamos la función ` ejecutar_instruccion(self, texto, instruccion, v_lin, v_ang, t)` la cual ejecuta una instruccion que se haya pedido, devolviendo False si NO coincide y True si es la indicada. Aquí se utilizó la función anterior para que la función se ejecute aunque haya un error pequeño en la palabra detectada. 
* Modificamos la función `callback_voz(self, msg)` de forma en que se simplifica la forma de agregar nuevas instrucciones y logra que la instrucción se repita por el tiempo determinado:

```py
def callback_voz(self, msg):
        texto = msg.data
        
        instrucciones = ["avanzar", "retroceder", "izquierda", "derecha", "frenar", "voltear"]
        
        # Propiedades de cada accion 
        # Tiene la forma [vel_lineal, vel_angular, tiempo]
        propiedades = {
            "avanzar": [-1, self.vel_angular, 5],
            "retroceder": [1, self.vel_angular, 5],
            "izquierda": [self.vel_lineal, 1, self.tiempo(math.pi / 4)],
            "derecha": [self.vel_lineal, -1, self.tiempo(math.pi / 4)],
            "frenar": [0, 0, 0],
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
> Se completaron las tareas asignadas en la [planificación](https://docs.google.com/spreadsheets/d/1y9eH0YocdEpIKPlwLMZI3NYAy2QSoQ-naXW7haQ45aI/edit#gid=0) y se avanzó en lo planificado para la semana siguiente. ✅

### ➡️ Observaciones
Dejamos propuesto para la siguiente sesión la implementación de la función volver que deshace el último movimiento y la función baile.