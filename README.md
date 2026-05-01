# 🎲 Simulación de Yahtzee con Método de Montecarlo

## 📌 Descripción
Este proyecto consiste en la simulación del juego de Yahtzee para dos jugadores utilizando el método de Montecarlo. El objetivo es analizar el comportamiento probabilístico del juego mediante múltiples ejecuciones.

El sistema permite simular partidas completas donde cada jugador lanza cinco dados hasta tres veces por turno, acumulando puntajes según las combinaciones obtenidas.

---

## 🎯 Objetivo
Aplicar el método de Montecarlo para simular un sistema aleatorio y analizar los resultados obtenidos en el juego Yahtzee.

---

## ⚙️ Tecnologías utilizadas
- Python 3
- Jupyter Notebook / Google Colab
- Librería `random`

---

## 🧠 Metodología
El programa utiliza números aleatorios para simular los lanzamientos de dados, los cuales siguen una distribución uniforme (valores del 1 al 6 con igual probabilidad).

Se implementan funciones para:
- Lanzar los dados
- Evaluar jugadas
- Simular turnos
- Simular partidas completas
- Ejecutar múltiples simulaciones (Montecarlo)

---

## ▶️ Cómo ejecutar el programa

### Opción 1: Google Colab
1. Abrir Google Colab
2. Subir el archivo `.ipynb`
3. Ejecutar todas las celdas

### Opción 2: Jupyter Notebook
1. Tener instalado Jupyter
2. Abrir el archivo `.ipynb`
3. Ejecutar las celdas paso a paso

---

## 📊 Resultados esperados

El programa mostrará cuántas veces gana cada jugador después de múltiples simulaciones.

Ejemplo:
Resultados después de 1000 simulaciones:
Jugador 1 gana: 510
Jugador 2 gana: 490


---

## 📈 Análisis

Los resultados muestran que ambos jugadores tienen probabilidades similares de ganar, lo que confirma que el juego es justo y depende del azar.

A medida que aumentan las simulaciones, los resultados tienden a equilibrarse.

---

## 📚 Conclusiones

- El método de Montecarlo permite analizar sistemas aleatorios de forma efectiva.
- El juego Yahtzee presenta una distribución uniforme en los dados.
- La simulación confirma que no existe ventaja entre jugadores.
- El uso de múltiples ejecuciones mejora la precisión de los resultados.

---

## 👨‍💻 Autor

Duván Oswaldo Ramírez Duarte
