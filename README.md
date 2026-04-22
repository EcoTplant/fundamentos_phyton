# Fundamentos de Python

# Ejercicios de Operadores Matemáticos en Python

Este repositorio contiene la solución a una serie de ejercicios prácticos sobre **operadores matemáticos** en Python, incluyendo ejemplos de precedencia, uso de paréntesis, operadores aritméticos, de asignación y conversiones. El objetivo es comprender cómo Python evalúa las expresiones y aplicar correctamente las reglas de prioridad.

## Estructura del repositorio
├── seccion1/
│ ├── hola_mundo.py # Primeros prints y sintaxis básica
│ ├── print_argumentos.py # Uso de sep y end en print()
│ └── formato_salida.py # Dibujos con print y repetición de cadenas
├── seccion2/
│ └── lab_cadena.py # Manejo de comillas y caracteres de escape
├── seccion3/
│ ├── comprobacion.py # Código que evalúa 15 expresiones matemáticas
│ └── operadores.md # Explicación paso a paso de cada expresión
└── seccion4/
├── variables.py # Declaración de variables y operaciones básicas
├── operadores.py # Evaluación de un polinomio
└── convertidor.py # Conversión entre millas y kilómetros


### Salida formateada (`seccion1/`)

- **hola_mundo.py**: primeros prints, uso de `;` para múltiples instrucciones y comillas simples.
- **print_argumentos.py**: empleo de `sep="***"` y `end="..."` para personalizar la salida.
- **formato_salida.py**: construcción de figuras con repetición de cadenas (`* 2`) y comentarios sobre errores comunes (comillas, paréntesis, mayúsculas).

### Cadenas (`seccion2/`)

- **lab_cadena.py**: muestra cómo combinar comillas dobles y triples para generar la salida: `"Estoy"""aprendiendo""""""Python"""`

## 🧮 Operadores Matemáticos: Lógica y Precedencia

Python sigue las reglas matemáticas estándar de **prioridad de operadores** (de mayor a menor):

1. **Paréntesis** `( )`
2. **Exponentes** `**`
3. **Multiplicación, división, módulo** `*`, `/`, `//`, `%`
4. **Suma y resta** `+`, `-`

Cuando los operadores tienen la misma prioridad, se evalúan de **izquierda a derecha** (excepto la exponenciación, que es de derecha a izquierda).

### Ejemplo de análisis

Expresión: `5 + 3 * 2`

- Primero se evalúa `3 * 2 = 6`
- Luego `5 + 6 = 11`

> En el archivo `seccion3/operadores.md` se encuentra el desglose completo de las 15 expresiones.

## 📊 Ejecución y salidas esperadas

Al ejecutar `seccion3/comprobacion.py` se obtienen los siguientes resultados:

| Ejercicio | Expresión                | Salida |
|-----------|--------------------------|--------|
| 1         | `5 + 3 * 2`              | 11     |
| 2         | `8 / 2 + 4 * 3`          | 16.0   |
| 3         | `(7 + 3) * 2 - 5`        | 15     |
| 4         | `10 - 4 + 2 * 3`         | 12     |
| 5         | `(10 / 2) * (3 + 2) - 4` | 21.0   |
| 6         | `2 + 3 * (4 - 1)`        | 11     |
| 7         | `5 * 2 ** 3`             | 40     |
| 8         | `6 + 4 / 2 ** 2`         | 7.0    |
| 9         | `10 % 3 + 2 * 5`         | 11     |
| 10        | `(8 + 2) * 3 ** 2`       | 90     |
| 11        | `7 + 2 * (3 + 5) / 4`    | 11.0   |
| 12        | `2 ** 3 * 4 / 2`         | 16.0   |
| 13        | `9 - 6 + 3 ** 2`         | 12     |
| 14        | `(7 - 2) * 5 + 3 ** 2`   | 34     |
| 15        | `4 * 2 ** 3 / 8 + 1`     | 5.0    |

### 🔍 Observaciones

- La división (`/`) siempre devuelve un número **float**.
- El operador `**` tiene mayor prioridad que `*` y `/`.
- Los paréntesis permiten forzar el orden de evaluación.

### Variables y operadores (`seccion4/`)

- **variables.py**: se declaran tres variables (`john`, `mary`, `adam`) y se calcula el total de manzanas. Se muestran sumas, restas, multiplicaciones y divisiones enteras.
- **operadores.py**: se evalúa el polinomio `y = 3x³ - 2x² + 3x - 1` para `x = 1.0`, obteniendo `y = 3.0`.
- **convertidor.py**: convierte millas a kilómetros y viceversa usando el factor `1.61`. Se redondea a dos decimales.

Cómo ejecutar los ejemplos

    Clona el repositorio.

    Asegúrate de tener Python 3 instalado.

    Navega a cada carpeta y ejecuta los scripts:

    EJEMPLO:
    python seccion3/comprobacion.py
    python seccion4/variables.py
    python seccion4/operadores.py
    python seccion4/convertidor.py