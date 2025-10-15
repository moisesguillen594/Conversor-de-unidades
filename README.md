# Conversor de Unidades

Un sencillo **conversor de unidades** hecho con **HTML, CSS y JavaScript**, que permite convertir entre:

- **Grados Celsius ↔ Fahrenheit**
- **Kilómetros ↔ Millas**

Este proyecto puede ejecutarse directamente en el navegador o publicarse fácilmente con **GitHub Pages**.

---

## 🎯 Objetivo

El propósito de este proyecto es practicar conceptos básicos de **JavaScript** como:

- Captura de datos con `input`
- Conversión de texto a número con `parseFloat()`
- Operaciones matemáticas
- Modificación dinámica del DOM usando `innerText`
- Formateo de números con `toFixed(2)`
- Personalización visual mediante estilos CSS

---

## Funcionamiento

1. El usuario introduce un valor numérico en el campo de texto.
2. Selecciona el tipo de conversión deseada desde un menú desplegable.
3. Al presionar el botón **“Convertir”**, el script realiza el cálculo correspondiente:
   - Celsius → Fahrenheit: `(valor * 9/5) + 32`
   - Fahrenheit → Celsius: `(valor - 32) * 5/9`
   - Kilómetros → Millas: `valor * 0.621371`
   - Millas → Kilómetros: `valor / 0.621371`
4. El resultado se muestra con **dos decimales** y en un color distinto para destacarlo.

---

## Ejemplo de uso

| Entrada | Conversión | Resultado |
|----------|-------------|------------|
| `100 °C` | Celsius → Fahrenheit | `212.00 °F` |
| `5 km` | Kilómetros → Millas | `3.11 mi` |

---

## 🖥️ Tecnologías utilizadas

- **HTML5** → estructura del sitio  
- **CSS3** → estilos y diseño responsivo  
- **JavaScript (ES6)** → lógica de conversión y manipulación del DOM  

---

## Cómo ejecutar el proyecto

### Opción 1 — En local
1. Descarga o clona este repositorio:
   ```bash
   git clone https://github.com/tuusuario/conversor-unidades.git
