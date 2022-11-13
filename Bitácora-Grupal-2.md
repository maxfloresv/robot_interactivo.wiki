## 📚 Bitácora S2: 08/11

### 🏠 Previo a la sesión
Se realizó una [lista](https://docs.google.com/document/d/1Bacqa_tF4BXtwIa3GspWNEMf231FoHFa7zg317NV9h0/edit) con palabras calve para los distintos comandos por voz y se incluyeron algunos sinónimos de éstas. Además, se le agregó lo que realiza cada instrucción sólo en el caso de ser necesario.

### 💬 Actividades de la sesión
Se agregó la función tiempo:
```py
def tiempo(angulo):
			return 1000 * angulo / ((2 * math.pi)/1.2)
```

> Se completaron las tareas asignadas en la planificación y se avanzó en lo planificado para la semana siguiente. ✅

### 🚧 Dificultades
Algunas dificultades que tuvimos al implementar este código fueron:
* Al recibir una instrucción, la instrucción sólo se ejecutaba por un periodo corto de tiempo.
* Si el duckiebot recibía una instrucción con una letra o dos de diferencia con respecto a las palabras clave, el duckiebot no ejecutaba la instrucción.

### ➡️ Observaciones