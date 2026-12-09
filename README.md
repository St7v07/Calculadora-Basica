# 🧮 Calculadora Básica Web

Calculadora web interactiva desarrollada con **HTML5, CSS3 y JavaScript** puro, diseñada con una interfaz oscura y acentos neón. Permite realizar operaciones aritméticas fundamentales tanto con el ratón como desde el teclado físico.

🔗 **Demo en vivo:** [https://st7v07.github.io/calculadora-basica/](https://st7v07.github.io/calculadora-basica/)

---

## ✨ Características

- **Operaciones básicas:** Suma (`+`), resta (`-`), multiplicación (`×`) y división (`÷`).
- **Control de errores:** Validación automática para evitar divisiones entre cero y errores de punto flotante en decimales.
- **Soporte para teclado:**
  - `0-9` y `.` para ingresar valores.
  - `+`, `-`, `*`, `/` para seleccionar operaciones.
  - `Enter` o `=` para calcular el resultado.
  - `Backspace` para borrar el último dígito (`DEL`).
  - `Escape` para limpiar toda la pantalla (`C`).
- **Diseño responsivo:** Interfaz adaptable a pantallas de escritorio y dispositivos móviles.

---

## 🛠️ Tecnologías utilizadas

- **HTML5:** Estructura semántica de la calculadora.
- **CSS3:** Diseño con CSS Grid, Flexbox y paleta de colores oscura con detalles en púrpura neón.
- **JavaScript (ES6+):** Lógica de cálculo, manipulación del DOM y eventos de teclado.

---

## 📂 Estructura del proyecto

```text
calculadora-basica/
├── index.html      # Estructura principal
├── styles.css      # Estilos y diseño responsivo
├── script.js       # Lógica de operaciones y eventos
└── README.md       # Documentación del proyecto
