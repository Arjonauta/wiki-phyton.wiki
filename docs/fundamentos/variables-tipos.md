# 2.1 Variables y Tipos de Datos

## Introducción

Las variables son contenedores que almacenan valores en la memoria del ordenador. En Python, las variables son fundamentales para manipular datos y construir programas funcionales. A diferencia de otros lenguajes, Python utiliza tipado dinámico, lo que significa que no es necesario declarar explícitamente el tipo de dato.

## Concepto de Variable

### Definición

Una variable es un nombre simbólico asociado a un valor almacenado en memoria. Permite referenciar y manipular datos durante la ejecución del programa.

### Analogía

Puede pensarse en una variable como una caja etiquetada que contiene un valor. La etiqueta es el nombre de la variable y el contenido es el valor almacenado.

## Declaración y Asignación de Variables

### Sintaxis Básica

En Python, las variables se crean mediante el operador de asignación `=`:

```python
nombre_variable = valor
```

### Ejemplos

```python
# Variables numéricas
edad = 25
precio = 19.99

# Variables de texto
nombre = "Ana"
apellido = 'García'

# Variables booleanas
es_estudiante = True
tiene_licencia = False
```

### Características Importantes

1. **No requiere declaración de tipo**: Python infiere el tipo automáticamente
2. **Asignación directa**: Se crea la variable en el momento de la asignación
3. **Reasignación permitida**: Una variable puede cambiar su valor y tipo

```python
x = 10          # x es un entero
print(x)        # 10

x = "texto"     # ahora x es una cadena
print(x)        # texto
```

## Reglas de Nomenclatura

### Reglas Obligatorias

Las variables en Python deben cumplir las siguientes normas:

1. **Comenzar con letra o guión bajo**: No puede empezar con número
2. **Contener solo caracteres alfanuméricos y guiones bajos**: `a-z`, `A-Z`, `0-9`, `_`
3. **Sensible a mayúsculas**: `nombre`, `Nombre` y `NOMBRE` son variables diferentes
4. **No usar palabras reservadas**: No puede usar palabras clave de Python

```python
# VÁLIDO
nombre = "Juan"
_edad = 30
valor1 = 100
mi_variable = "dato"
MiVariable = "otro dato"

# INVÁLIDO
# 1nombre = "error"      # No puede comenzar con número
# mi-variable = "error"   # No puede contener guiones
# class = "error"         # Palabra reservada
# mi variable = "error"   # No puede contener espacios
```

### Convenciones de Estilo (PEP 8)

Aunque no son obligatorias, se recomienda seguir estas convenciones:

1. **snake_case para variables**: Usar minúsculas con guiones bajos
2. **Nombres descriptivos**: Indicar claramente el propósito
3. **Evitar nombres de una sola letra**: Excepto en iteradores (`i`, `j`, `k`)
4. **MAYÚSCULAS para constantes**: Valores que no cambian

```python
# Recomendado
precio_total = 150.50
numero_estudiantes = 30
TASA_IVA = 0.21

# No recomendado (pero válido)
PrecioTotal = 150.50
n = 30
tasa = 0.21
```

### Palabras Reservadas

Python tiene palabras reservadas que no pueden usarse como nombres de variables:

```python
import keyword
print(keyword.kwlist)
```

Principales palabras reservadas:
```
False, None, True, and, as, assert, async, await, break, class, 
continue, def, del, elif, else, except, finally, for, from, global, 
if, import, in, is, lambda, nonlocal, not, or, pass, raise, return, 
try, while, with, yield
```

## Tipos de Datos Básicos

Python incluye varios tipos de datos fundamentales incorporados.

### 1. Enteros (int)

Números sin parte decimal.

```python
edad = 25
temperatura = -10
poblacion = 1000000
```

**Características:**
- Tamaño ilimitado (solo limitado por la memoria)
- Soporta operaciones aritméticas estándar
- Sin límite superior o inferior

```python
numero_grande = 999999999999999999999999999999
print(numero_grande)  # Funciona sin problemas
```

**Sistemas numéricos:**

```python
# Decimal (base 10)
decimal = 42

# Binario (base 2) - prefijo 0b
binario = 0b101010
print(binario)  # 42

# Octal (base 8) - prefijo 0o
octal = 0o52
print(octal)  # 42

# Hexadecimal (base 16) - prefijo 0x
hexadecimal = 0x2A
print(hexadecimal)  # 42
```

### 2. Números de Punto Flotante (float)

Números con parte decimal.

```python
precio = 19.99
temperatura = -3.5
pi = 3.141592653589793
```

**Características:**
- Precisión limitada (aproximadamente 15-17 dígitos decimales)
- Soporta notación científica

```python
# Notación científica
velocidad_luz = 3e8      # 3 × 10^8 = 300000000.0
masa_electron = 9.1e-31  # 9.1 × 10^-31
```

**Precisión de flotantes:**

```python
# Problema de precisión
resultado = 0.1 + 0.2
print(resultado)  # 0.30000000000000004

# Solución: módulo decimal
from decimal import Decimal
resultado = Decimal('0.1') + Decimal('0.2')
print(resultado)  # 0.3
```

### 3. Cadenas de Texto (str)

Secuencias de caracteres.

```python
nombre = "Juan"
apellido = 'García'
mensaje = """Este es un texto
que ocupa múltiples
líneas"""
```

**Características:**
- Inmutables (no se pueden modificar)
- Pueden usar comillas simples o dobles
- Soportan caracteres Unicode

```python
# Comillas simples y dobles
texto1 = 'Hola'
texto2 = "Mundo"

# Comillas triples para múltiples líneas
parrafo = """
Este es un párrafo
que contiene varias líneas
de texto.
"""

# Caracteres especiales
saludo = "Hola\nmundo"  # \n es salto de línea
ruta = "C:\\Users\\Documents"  # \\ es barra invertida
```

**Operaciones con cadenas:**

```python
# Concatenación
nombre_completo = "Juan" + " " + "García"
print(nombre_completo)  # Juan García

# Repetición
linea = "-" * 20
print(linea)  # --------------------

# Indexación (acceso a caracteres)
palabra = "Python"
print(palabra[0])   # P (primer carácter)
print(palabra[-1])  # n (último carácter)

# Slicing (subcadenas)
print(palabra[0:3])   # Pyt
print(palabra[2:])    # thon
print(palabra[:4])    # Pyth
```

**Métodos de cadenas:**

```python
texto = "Python es Genial"

# Conversión de mayúsculas/minúsculas
print(texto.upper())      # PYTHON ES GENIAL
print(texto.lower())      # python es genial
print(texto.title())      # Python Es Genial

# Búsqueda
print(texto.find("es"))   # 7 (índice donde inicia)
print(texto.count("e"))   # 2 (número de ocurrencias)

# Reemplazo
print(texto.replace("Genial", "Excelente"))  # Python es Excelente

# División
palabras = texto.split()
print(palabras)  # ['Python', 'es', 'Genial']

# Verificaciones
print(texto.startswith("Python"))  # True
print(texto.endswith("Genial"))    # True
print("123".isdigit())             # True
print("abc".isalpha())             # True
```

### 4. Booleanos (bool)

Valores de verdad: `True` o `False`.

```python
es_mayor_edad = True
tiene_descuento = False
```

**Características:**
- Solo dos valores posibles: `True` y `False`
- Se usan en expresiones condicionales
- Resultado de comparaciones

```python
# Comparaciones que devuelven booleanos
edad = 20
es_adulto = edad >= 18
print(es_adulto)  # True

# Operaciones lógicas
tiene_licencia = True
es_mayor_edad = True
puede_conducir = tiene_licencia and es_mayor_edad
print(puede_conducir)  # True
```

**Valores de verdad:**

En Python, muchos valores se evalúan como `True` o `False`:

```python
# Valores que se evalúan como False
bool(0)          # False
bool(0.0)        # False
bool("")         # False (cadena vacía)
bool([])         # False (lista vacía)
bool(None)       # False

# Valores que se evalúan como True
bool(1)          # True
bool(-5)         # True
bool("texto")    # True
bool([1, 2, 3])  # True
```

### 5. Tipo None

Representa la ausencia de valor.

```python
variable_sin_valor = None
```

**Uso común:**

```python
# Inicializar variables
resultado = None

# Valores de retorno por defecto
def funcion_sin_return():
    pass

valor = funcion_sin_return()
print(valor)  # None

# Comparación
if resultado is None:
    print("No hay resultado")
```


## Anotaciones de tipo (Type Hints)

Python permite especificar el tipo de dato esperado usando anotaciones de tipo:

```python
mi_variable: bool = True
```

Esta línea hace lo siguiente:
- **Declara una variable** llamada `mi_variable`
- **Especifica que es de tipo booleano** usando `: bool`
- **Asigna el valor** `True` a la variable

Las anotaciones de tipo son opcionales y no afectan la ejecución, pero proporcionan:
- **Mejor legibilidad del código**
- **Ayuda a los editores** con autocompletado
- **Detección de errores** con herramientas como mypy
- **Documentación implícita** del tipo esperado

```python
# Ejemplos de anotaciones de tipo
nombre: str = "Ana"
edad: int = 25
precio: float = 19.99
activo: bool = True
```

## Conversión de Tipos (Type Casting)

### Conversión Explícita

Convertir un tipo de dato a otro utilizando funciones de conversión.

```python
# Convertir a entero
int("123")       # 123
int(45.7)        # 45 (trunca la parte decimal)
int(True)        # 1
int(False)       # 0

# Convertir a flotante
float("19.99")   # 19.99
float(42)        # 42.0
float(True)      # 1.0

# Convertir a cadena
str(123)         # "123"
str(45.7)        # "45.7"
str(True)        # "True"

# Convertir a booleano
bool(1)          # True
bool(0)          # False
bool("texto")    # True
bool("")         # False
```

**Ejemplos prácticos:**

```python
# Entrada del usuario (siempre es string)
edad_texto = input("Ingrese su edad: ")
edad_numero = int(edad_texto)
print(f"El próximo año tendrá {edad_numero + 1} años")

# Concatenar números con texto
precio = 19.99
mensaje = "El precio es: $" + str(precio)
print(mensaje)

# Mejor con f-strings
mensaje = f"El precio es: ${precio}"
print(mensaje)
```

### Conversión Implícita

Python realiza algunas conversiones automáticamente.

```python
# Operaciones mixtas int/float
resultado = 10 + 5.5  # int + float = float
print(resultado)      # 15.5
print(type(resultado))  # <class 'float'>

# Operaciones con booleanos
suma = True + True    # 1 + 1 = 2
print(suma)          # 2
```

## Función type()

Determina el tipo de dato de una variable.

```python
edad = 25
precio = 19.99
nombre = "Ana"
activo = True

print(type(edad))     # <class 'int'>
print(type(precio))   # <class 'float'>
print(type(nombre))   # <class 'str'>
print(type(activo))   # <class 'bool'>
```

## Asignación Múltiple

Python permite asignar valores a múltiples variables en una sola línea.

### Asignación Paralela

```python
# Asignar valores diferentes
x, y, z = 10, 20, 30
print(x, y, z)  # 10 20 30

# Intercambiar valores
a = 5
b = 10
a, b = b, a
print(a, b)  # 10 5
```

### Asignación del Mismo Valor

```python
# Asignar el mismo valor a múltiples variables
x = y = z = 0
print(x, y, z)  # 0 0 0
```

### Desempaquetado

```python
# Desempaquetar una lista
datos = [1, 2, 3]
a, b, c = datos
print(a, b, c)  # 1 2 3

# Desempaquetar con resto
numeros = [1, 2, 3, 4, 5]
primero, segundo, *resto = numeros
print(primero)  # 1
print(segundo)  # 2
print(resto)    # [3, 4, 5]
```

## Variables Globales y Locales

### Ámbito de Variables

```python
# Variable global
variable_global = "Accesible en todo el programa"

def mi_funcion():
    # Variable local
    variable_local = "Solo accesible en esta función"
    print(variable_global)  # Puede acceder a global
    print(variable_local)

mi_funcion()
print(variable_global)  # Funciona
# print(variable_local)  # Error: no está definida fuera de la función
```

### Palabra Clave global

```python
contador = 0

def incrementar():
    global contador
    contador += 1

incrementar()
incrementar()
print(contador)  # 2
```

## Constantes

Python no tiene constantes verdaderas, pero por convención se usan MAYÚSCULAS.

```python
# Constantes (por convención)
PI = 3.141592653589793
GRAVEDAD = 9.81
VELOCIDAD_LUZ = 299792458  # m/s
TASA_IVA = 0.21

# Uso
radio = 5
area_circulo = PI * radio ** 2
print(f"Área del círculo: {area_circulo}")
```

## Función isinstance()

Verifica si una variable es de un tipo específico.

```python
edad = 25
nombre = "Ana"

print(isinstance(edad, int))     # True
print(isinstance(edad, float))   # False
print(isinstance(nombre, str))   # True

# Verificar múltiples tipos
valor = 10
print(isinstance(valor, (int, float)))  # True
```

## Buenas Prácticas

### 1. Nombres Descriptivos

```python
# MAL
x = 25
y = 30

# BIEN
edad_estudiante = 25
numero_alumnos = 30
```

### 2. Consistencia en Nomenclatura

```python
# Usar snake_case consistentemente
precio_base = 100
tasa_descuento = 0.15
precio_final = precio_base * (1 - tasa_descuento)
```

### 3. Evitar Nombres Ambiguos

```python
# MAL
l = [1, 2, 3]  # Confuso con 1
O = 0          # Confuso con 0

# BIEN
lista_numeros = [1, 2, 3]
resultado_operacion = 0
```

### 4. Inicialización Clara

```python
# Inicializar variables con valores apropiados
contador = 0
suma_total = 0.0
lista_nombres = []
datos = None
```

## Ejercicios Prácticos

### Ejercicio 1: Declaración y Uso de Variables

```python
# Crear variables para información personal
nombre = "María"
apellido = "López"
edad = 28
altura = 1.65  # metros
es_estudiante = True

# Mostrar información
print(f"Nombre: {nombre} {apellido}")
print(f"Edad: {edad} años")
print(f"Altura: {altura} m")
print(f"Estudiante: {es_estudiante}")
```

### Ejercicio 2: Conversión de Tipos

```python
# Solicitar datos al usuario y convertirlos
nombre = input("Ingrese su nombre: ")
edad_str = input("Ingrese su edad: ")
altura_str = input("Ingrese su altura (m): ")

# Convertir tipos
edad = int(edad_str)
altura = float(altura_str)

# Calcular año de nacimiento (aproximado)
año_actual = 2025
año_nacimiento = año_actual - edad

print(f"\n{nombre}, naciste aproximadamente en {año_nacimiento}")
print(f"Tu altura es {altura} metros")
```

### Ejercicio 3: Operaciones con Variables

```python
# Calcular el área y perímetro de un rectángulo
base = float(input("Ingrese la base del rectángulo: "))
altura = float(input("Ingrese la altura del rectángulo: "))

area = base * altura
perimetro = 2 * (base + altura)

print(f"\nResultados:")
print(f"Área: {area} unidades cuadradas")
print(f"Perímetro: {perimetro} unidades")
```

### Ejercicio 4: Intercambio de Variables

```python
# Intercambiar valores de dos variables
a = 10
b = 20

print(f"Antes del intercambio: a={a}, b={b}")

# Intercambiar (método Python)
a, b = b, a

print(f"Después del intercambio: a={a}, b={b}")
```

## Errores Comunes

### Error 1: Variable No Definida

```python
# Error
print(variable_inexistente)  # NameError

# Solución
variable_existente = "valor"
print(variable_existente)
```

### Error 2: Conversión Inválida

```python
# Error
numero = int("abc")  # ValueError

# Solución: validar entrada
texto = "123"
if texto.isdigit():
    numero = int(texto)
else:
    print("No es un número válido")
```

### Error 3: División por Cero

```python
# Error
resultado = 10 / 0  # ZeroDivisionError

# Solución: verificar divisor
divisor = 0
if divisor != 0:
    resultado = 10 / divisor
else:
    print("No se puede dividir por cero")
```

## Resumen

En este módulo ha aprendido:

- **Variables**: Contenedores para almacenar valores
- **Reglas de nomenclatura**: Cómo nombrar variables correctamente
- **Tipos de datos básicos**: int, float, str, bool, None
- **Conversión de tipos**: Explícita e implícita
- **Asignación múltiple**: Técnicas avanzadas de asignación
- **Buenas prácticas**: Convenciones de estilo y nomenclatura

Las variables y tipos de datos son los elementos fundamentales de cualquier programa Python. Dominar estos conceptos es esencial para avanzar en la programación.

---

**Anterior**: [1.4 Editores y IDEs](../introduccion/editores.md) | **Siguiente**: [2.2 Operadores](operadores.md)
