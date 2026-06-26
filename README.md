# PENSAMIENTO_COMPUTACIONAL_EXAMEN
Aquí encontraras el proceso de creación de paisaje sonoro experimental, su diagrama de flujo y su código.


# PAISAJE SONORO EXPERIMENTAL

Este proyecto es una instalación audiovisual interactiva desarrollada en p5.js.
A través de la interacción del usuario, se genera un paisaje  compuesto por formas visuales y capas sonoras.

Cada acción construye un entorno único y no repetible, donde sonido e imagen funcionan como un sistema conjunto.

# Concepto

El proyecto explora la relación entre acción, sonido y visualidad, entendiendo el paisaje como un sistema en constante construcción.

Cada figura generada representa una huella sonora.
Cada sonido activa una forma visual.
El resultado final es un espacio efímero y mutable que depende de la interacción del usuario.

“Cada paisaje existe solo una vez.”
inicio:
Pantalla inicial
ENTER → Inicia el experimento
Durante la creación:
Teclas 1–9 → Generan figuras geométricas y activan sonidos asociados
Movimiento del mouse → Influye en posición y tamaño de las formas
Pantalla final:
R → Reinicia el sistema

Se utilizan distintas formas geométricas:

círculos
triángulos
cuadrados
líneas
cruces
elipses
figuras compuestas

El sistema visual responde a reglas simples que producen resultados complejos.

Sistema sonoro:

Cada tecla numérica activa un sonido específico, generando capas auditivas en tiempo real.

El sonido base acompaña el estado de creación, funcionando como atmósfera continua.

 # Pensamiento computacional del proyecto

 ![diagrama de flujo](imagenes/diagramadeflujo.png)
 
Este proyecto se estructura a partir de:

1. Descomposición

El sistema se divide en partes claras:

pantalla de inicio
sistema de creación
pantalla final
sistema visual
sistema sonoro

Cada parte cumple una función específica

2. Patrones

teclas numéricas → generan figuras + sonidos
posiciones del mouse → determinan variaciones visuales
repetición de estructuras geométricas con reglas similares

3. Abstracción

Se simplifica la realidad 

una figura se representa como un objeto con (posición, tipo, color, tamaño)
los sonidos se asocian a estos.
el paisaje se entiende como un sistema , no como una imagen fija.

4. Algoritmos

El comportamiento del sistema:

condiciones (if / else) para controlar estados
bucles (for) para generar múltiples elementos
funciones para modular creación de figuras y sonidos
eventos de teclado para interacción

Intención:

este proyecto busca crear un pequeño espacio de esperimentacion y creacion donde el sonido y lo visual, son desconocidos para el usuario. LO que resulta en una experiencia efimera, tanto sonora como visual.

LINK PJ5S - https://editor.p5js.org/murklow/sketches/u7ZzNT4eK 

