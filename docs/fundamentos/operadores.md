# 2.2 Operadores

## Introducción

Los operadores son símbolos especiales que realizan operaciones sobre uno o más operandos (valores o variables). Python proporciona diversos tipos de operadores que permiten realizar cálculos matemáticos, comparaciones, operaciones lógicas y manipulación de datos.

## Clasificación de Operadores

Python incluye los siguientes tipos de operadores:

1. Operadores aritméticos
2. Operadores de asignación
3. Operadores de comparación
4. Operadores lógicos
5. Operadores de identidad
6. Operadores de pertenencia
7. Operadores bit a bit

## Operadores Aritméticos

Realizan operaciones matemáticas básicas y avanzadas.

### Tabla de Operadores Aritméticos

| Operador | Nombre | Ejemplo | Resultado |
|----------|--------|---------|-----------|
| `+` | Suma | `5 + 3` | `8` |
| `-` | Resta | `5 - 3` | `2` |
| `*` | Multiplicación | `5 * 3` | `15` |
| `/` | División | `5 / 2` | `2.5` |
| `//` | División entera | `5 // 2` | `2` |
| `%` | Módulo (resto) | `5 % 2` | `1` |
| `**` | Exponenciación | `5 ** 2` | `25` |

### Ejemplos Detallados

#### Suma (+)

```python
# Suma de enteros
resultado = 10 + 5
print(resultado)  # 15

# Suma de flotantes
precio1 = 19.99
precio2 = 25.50
total = precio1 + precio2
print(total)  # 45.49

# Concatenación de cadenas
saludo = "Hola " + "Mundo"
print(saludo)  # Hola Mundo

# Concatenación de listas
lista1 = [1, 2, 3]
lista2 = [4, 5, 6]
lista_completa = lista1 + lista2
print(lista_completa)  # [1, 2, 3, 4, 5, 6]
```

#### Resta (-)

```python
# Resta básica
diferencia = 20 - 8
print(diferencia)  # 12

# Números negativos
temperatura = 5 - 10
print(temperatura)  # -5

# Resta de flotantes
saldo = 100.50 - 35.75
print(saldo)  # 64.75
```

#### Multiplicación (*)

```python
# Multiplicación básica
producto = 6 * 7
print(producto)  # 42

# Multiplicación de flotantes
area = 5.5 * 3.2
print(area)  # 17.6

# Repetición de cadenas
linea = "-" * 20
print(linea)  # --------------------

# Repetición de listas
lista = [1, 2] * 3
print(lista)  # [1, 2, 1, 2, 1, 2]
```

#### División (/)

```python
# División básica (siempre devuelve float)
resultado = 10 / 2
print(resultado)  # 5.0

resultado = 7 / 2
print(resultado)  # 3.5

# División de flotantes
precio_unitario = 100.0 / 4
print(precio_unitario)  # 25.0
```

#### División Entera (//)

```python
# División entera (trunca la parte decimal)
resultado = 7 // 2
print(resultado)  # 3

resultado = 10 // 3
print(resultado)  # 3

# Con números negativos
resultado = -7 // 2
print(resultado)  # -4 (redondea hacia abajo)

# Con flotantes
resultado = 7.5 // 2
print(resultado)  # 3.0
```

#### Módulo (%)

```python
# Resto de la división
resto = 10 % 3
print(resto)  # 1

resto = 15 % 4
print(resto)  # 3

# Verificar si un número es par
numero = 8
if numero % 2 == 0:
    print("Es par")
else:
    print("Es impar")

# Verificar si es divisible
if 15 % 5 == 0:
    print("15 es divisible por 5")
```

#### Exponenciación (**)

```python
# Potencia
cuadrado = 5 ** 2
print(cuadrado)  # 25

cubo = 3 ** 3
print(cubo)  # 27

# Raíz cuadrada (potencia 0.5)
raiz = 16 ** 0.5
print(raiz)  # 4.0

# Raíz cúbica
raiz_cubica = 27 ** (1/3)
print(raiz_cubica)  # 3.0
```

### Precedencia de Operadores Aritméticos

Python sigue el orden matemático estándar (PEMDAS):

1. Paréntesis `()`
2. Exponenciación `**`
3. Multiplicación, División, División entera, Módulo `*`, `/`, `//`, `%`
4. Suma, Resta `+`, `-`

```python
# Sin paréntesis
resultado = 2 + 3 * 4
print(resultado)  # 14 (primero 3*4, luego +2)

# Con paréntesis
resultado = (2 + 3) * 4
print(resultado)  # 20 (primero 2+3, luego *4)

# Ejemplo complejo
resultado = 2 ** 3 + 4 * 5 - 6 / 2
print(resultado)  # 8 + 20 - 3.0 = 25.0
```

## Operadores de Asignación

Asignan valores a variables, opcionalmente realizando una operación.

### Tabla de Operadores de Asignación

| Operador | Equivalente | Ejemplo | Resultado |
|----------|-------------|---------|-----------|
| `=` | - | `x = 5` | `x = 5` |
| `+=` | `x = x + y` | `x += 3` | `x = x + 3` |
| `-=` | `x = x - y` | `x -= 3` | `x = x - 3` |
| `*=` | `x = x * y` | `x *= 3` | `x = x * 3` |
| `/=` | `x = x / y` | `x /= 3` | `x = x / 3` |
| `//=` | `x = x // y` | `x //= 3` | `x = x // 3` |
| `%=` | `x = x % y` | `x %= 3` | `x = x % 3` |
| `**=` | `x = x ** y` | `x **= 3` | `x = x ** 3` |

### Ejemplos

```python
# Asignación simple
x = 10
print(x)  # 10

# Suma y asignación
x = 10
x += 5  # x = x + 5
print(x)  # 15

# Resta y asignación
x = 20
x -= 7  # x = x - 7
print(x)  # 13

# Multiplicación y asignación
x = 5
x *= 3  # x = x * 3
print(x)  # 15

# División y asignación
x = 20
x /= 4  # x = x / 4
print(x)  # 5.0

# División entera y asignación
x = 17
x //= 5  # x = x // 5
print(x)  # 3

# Módulo y asignación
x = 17
x %= 5  # x = x % 5
print(x)  # 2

# Exponenciación y asignación
x = 2
x **= 3  # x = x ** 3
print(x)  # 8
```

### Aplicaciones Prácticas

```python
# Contador
contador = 0
contador += 1  # Incrementar
contador += 1
print(contador)  # 2

# Acumulador de suma
total = 0
total += 10
total += 20
total += 30
print(total)  # 60

# Acumulador de producto
producto = 1
producto *= 2
producto *= 3
producto *= 4
print(producto)  # 24
```

## Operadores de Comparación

Comparan dos valores y devuelven un valor booleano (`True` o `False`).

### Tabla de Operadores de Comparación

| Operador | Nombre | Ejemplo | Resultado |
|----------|--------|---------|-----------|
| `==` | Igual a | `5 == 5` | `True` |
| `!=` | Diferente de | `5 != 3` | `True` |
| `>` | Mayor que | `5 > 3` | `True` |
| `<` | Menor que | `3 < 5` | `True` |
| `>=` | Mayor o igual que | `5 >= 5` | `True` |
| `<=` | Menor o igual que | `3 <= 5` | `True` |

### Ejemplos

```python
# Igual a
print(5 == 5)    # True
print(5 == 3)    # False
print("a" == "a")  # True

# Diferente de
print(5 != 3)    # True
print(5 != 5)    # False

# Mayor que
print(10 > 5)    # True
print(3 > 10)    # False

# Menor que
print(3 < 10)    # True
print(10 < 3)    # False

# Mayor o igual que
print(10 >= 10)  # True
print(10 >= 5)   # True
print(3 >= 10)   # False

# Menor o igual que
print(5 <= 10)   # True
print(10 <= 10)  # True
print(10 <= 5)   # False
```

### Comparación de Cadenas

```python
# Comparación lexicográfica (orden alfabético)
print("a" < "b")      # True
print("abc" < "abd")  # True
print("Python" == "Python")  # True

# Comparación de mayúsculas/minúsculas
print("python" == "Python")  # False

# Comparación case-insensitive
texto1 = "Python"
texto2 = "python"
print(texto1.lower() == texto2.lower())  # True
```

### Encadenamiento de Comparaciones

Python permite encadenar comparaciones de forma natural:

```python
# Encadenamiento
x = 10
print(5 < x < 15)  # True (5 < 10 < 15)
print(1 < x < 5)   # False

# Equivalente a:
print(5 < x and x < 15)  # True

# Múltiples comparaciones
a, b, c = 5, 10, 15
print(a < b < c)   # True
print(a < b == 10) # True
```

## Operadores Lógicos

Combinan expresiones booleanas.

### Tabla de Operadores Lógicos

| Operador | Descripción | Ejemplo | Resultado |
|----------|-------------|---------|-----------|
| `and` | Y lógico (ambos verdaderos) | `True and True` | `True` |
| `or` | O lógico (al menos uno verdadero) | `True or False` | `True` |
| `not` | Negación lógica | `not True` | `False` |

### Operador AND

Devuelve `True` solo si ambas condiciones son verdaderas.

```python
# Tabla de verdad AND
print(True and True)    # True
print(True and False)   # False
print(False and True)   # False
print(False and False)  # False

# Ejemplo práctico
edad = 25
tiene_licencia = True

puede_conducir = edad >= 18 and tiene_licencia
print(puede_conducir)  # True
```

### Operador OR

Devuelve `True` si al menos una condición es verdadera.

```python
# Tabla de verdad OR
print(True or True)     # True
print(True or False)    # True
print(False or True)    # True
print(False or False)   # False

# Ejemplo práctico
es_fin_semana = True
es_feriado = False

puede_descansar = es_fin_semana or es_feriado
print(puede_descansar)  # True
```

### Operador NOT

Invierte el valor booleano.

```python
# Negación
print(not True)   # False
print(not False)  # True

# Ejemplo práctico
esta_lloviendo = False
salir_sin_paraguas = not esta_lloviendo
print(salir_sin_paraguas)  # True
```

### Combinación de Operadores Lógicos

```python
# Expresiones complejas
edad = 25
tiene_licencia = True
tiene_auto = False

puede_viajar = edad >= 18 and tiene_licencia and (tiene_auto or True)
print(puede_viajar)  # True

# Precedencia: not > and > or
resultado = True or False and False
print(resultado)  # True (se evalúa como: True or (False and False))

# Usar paréntesis para claridad
resultado = (True or False) and False
print(resultado)  # False
```

### Cortocircuito (Short-circuit)

Python evalúa operadores lógicos de forma eficiente:

```python
# AND: si el primero es False, no evalúa el segundo
def funcion():
    print("Función ejecutada")
    return True

resultado = False and funcion()  # No imprime nada
print(resultado)  # False

# OR: si el primero es True, no evalúa el segundo
resultado = True or funcion()  # No imprime nada
print(resultado)  # True
```

## Operadores de Identidad

Verifican si dos variables apuntan al mismo objeto en memoria.

### Tabla de Operadores de Identidad

| Operador | Descripción | Ejemplo |
|----------|-------------|---------|
| `is` | Mismo objeto | `x is y` |
| `is not` | Diferente objeto | `x is not y` |

### Ejemplos

```python
# Comparación de identidad
x = [1, 2, 3]
y = [1, 2, 3]
z = x

print(x == y)     # True (mismo contenido)
print(x is y)     # False (diferentes objetos)
print(x is z)     # True (mismo objeto)

# Verificar None
valor = None
print(valor is None)      # True
print(valor is not None)  # False

# Números pequeños (optimización de Python)
a = 10
b = 10
print(a is b)  # True (Python reutiliza objetos pequeños)

# Números grandes
a = 1000
b = 1000
print(a is b)  # False (diferentes objetos)
```

### Diferencia entre `is` y `==`

```python
# == compara valores
# is compara identidad (mismo objeto en memoria)

lista1 = [1, 2, 3]
lista2 = [1, 2, 3]
lista3 = lista1

print(lista1 == lista2)  # True (mismo contenido)
print(lista1 is lista2)  # False (diferentes objetos)
print(lista1 is lista3)  # True (mismo objeto)

# Buena práctica: usar 'is' solo para None
if variable is None:
    print("Variable no tiene valor")
```

## Operadores de Pertenencia

Verifican si un valor está presente en una secuencia.

### Tabla de Operadores de Pertenencia

| Operador | Descripción | Ejemplo |
|----------|-------------|---------|
| `in` | Está presente | `x in secuencia` |
| `not in` | No está presente | `x not in secuencia` |

### Ejemplos con Listas

```python
# Verificar en listas
numeros = [1, 2, 3, 4, 5]

print(3 in numeros)      # True
print(10 in numeros)     # False
print(10 not in numeros) # True

# Uso práctico
frutas = ["manzana", "pera", "uva"]
fruta_buscada = "pera"

if fruta_buscada in frutas:
    print(f"{fruta_buscada} está en la lista")
```

### Ejemplos con Cadenas

```python
# Verificar subcadenas
texto = "Python es genial"

print("Python" in texto)     # True
print("Java" in texto)       # False
print("java" not in texto)   # True

# Verificar caracteres
if "a" in texto:
    print("Contiene la letra 'a'")
```

### Ejemplos con Diccionarios

```python
# Verificar claves en diccionarios
estudiante = {
    "nombre": "Ana",
    "edad": 20,
    "carrera": "Ingeniería"
}

print("nombre" in estudiante)      # True
print("apellido" in estudiante)    # False

# Verificar valores
print("Ana" in estudiante.values())  # True
```

### Ejemplos con Tuplas y Conjuntos

```python
# Tuplas
coordenadas = (10, 20, 30)
print(20 in coordenadas)  # True

# Conjuntos
vocales = {'a', 'e', 'i', 'o', 'u'}
print('a' in vocales)  # True
print('b' in vocales)  # False
```

## Operadores Bit a Bit

Realizan operaciones a nivel de bits (representación binaria).

### Tabla de Operadores Bit a Bit

| Operador | Nombre | Ejemplo | Resultado Binario |
|----------|--------|---------|-------------------|
| `&` | AND | `5 & 3` | `0101 & 0011 = 0001` (1) |
| `\|` | OR | `5 \| 3` | `0101 \| 0011 = 0111` (7) |
| `^` | XOR | `5 ^ 3` | `0101 ^ 0011 = 0110` (6) |
| `~` | NOT | `~5` | `~0101 = 1010` (-6) |
| `<<` | Desplazamiento izquierda | `5 << 1` | `0101 << 1 = 1010` (10) |
| `>>` | Desplazamiento derecha | `5 >> 1` | `0101 >> 1 = 0010` (2) |

### Ejemplos

```python
# AND bit a bit
print(5 & 3)   # 1
print(bin(5))  # 0b101
print(bin(3))  # 0b11
print(bin(1))  # 0b1

# OR bit a bit
print(5 | 3)   # 7

# XOR bit a bit
print(5 ^ 3)   # 6

# NOT bit a bit
print(~5)      # -6

# Desplazamiento a la izquierda (multiplicar por 2)
print(5 << 1)  # 10
print(5 << 2)  # 20

# Desplazamiento a la derecha (dividir por 2)
print(20 >> 1) # 10
print(20 >> 2) # 5
```

!!! note "Nota"
    Los operadores bit a bit se utilizan principalmente en programación de bajo nivel, manipulación de flags y optimizaciones. No son comunes en programación de alto nivel.

## Precedencia de Operadores

La precedencia determina el orden en que se evalúan los operadores.

### Tabla de Precedencia (de mayor a menor)

1. `()` - Paréntesis
2. `**` - Exponenciación
3. `+x`, `-x`, `~x` - Más unario, menos unario, NOT bit a bit
4. `*`, `/`, `//`, `%` - Multiplicación, división, división entera, módulo
5. `+`, `-` - Suma, resta
6. `<<`, `>>` - Desplazamientos bit a bit
7. `&` - AND bit a bit
8. `^` - XOR bit a bit
9. `|` - OR bit a bit
10. `==`, `!=`, `>`, `>=`, `<`, `<=`, `is`, `is not`, `in`, `not in` - Comparaciones
11. `not` - NOT lógico
12. `and` - AND lógico
13. `or` - OR lógico

### Ejemplos de Precedencia

```python
# Precedencia aritmética
resultado = 2 + 3 * 4
print(resultado)  # 14 (primero 3*4, luego +2)

# Precedencia con exponenciación
resultado = 2 ** 3 ** 2
print(resultado)  # 512 (se evalúa de derecha a izquierda: 2**(3**2))

# Precedencia lógica
resultado = True or False and False
print(resultado)  # True (and tiene mayor precedencia)

# Usar paréntesis para claridad
resultado = (True or False) and False
print(resultado)  # False

# Expresión compleja
x = 5
resultado = x > 3 and x < 10 or x == 20
print(resultado)  # True
```

## Ejercicios Prácticos

### Ejercicio 1: Calculadora Básica

```python
# Solicitar dos números
num1 = float(input("Ingrese el primer número: "))
num2 = float(input("Ingrese el segundo número: "))

# Realizar operaciones
suma = num1 + num2
resta = num1 - num2
multiplicacion = num1 * num2
division = num1 / num2 if num2 != 0 else "No definida"
potencia = num1 ** num2

# Mostrar resultados
print(f"\nResultados:")
print(f"{num1} + {num2} = {suma}")
print(f"{num1} - {num2} = {resta}")
print(f"{num1} × {num2} = {multiplicacion}")
print(f"{num1} ÷ {num2} = {division}")
print(f"{num1} ^ {num2} = {potencia}")
```

### Ejercicio 2: Verificar Número Par o Impar

```python
numero = int(input("Ingrese un número: "))

if numero % 2 == 0:
    print(f"{numero} es par")
else:
    print(f"{numero} es impar")
```

### Ejercicio 3: Verificar Rango

```python
edad = int(input("Ingrese su edad: "))

# Verificar si está en rango de edad adulta
if 18 <= edad <= 65:
    print("Edad adulta")
elif edad < 18:
    print("Menor de edad")
else:
    print("Adulto mayor")
```

### Ejercicio 4: Calculadora de Descuento

```python
precio_original = float(input("Ingrese el precio original: "))
porcentaje_descuento = float(input("Ingrese el porcentaje de descuento: "))

# Calcular descuento y precio final
descuento = precio_original * (porcentaje_descuento / 100)
precio_final = precio_original - descuento

print(f"\nPrecio original: ${precio_original:.2f}")
print(f"Descuento ({porcentaje_descuento}%): ${descuento:.2f}")
print(f"Precio final: ${precio_final:.2f}")
```

### Ejercicio 5: Operadores Lógicos

```python
# Verificar acceso a sistema
usuario = input("Usuario: ")
contraseña = input("Contraseña: ")
tiene_permiso = True

# Verificar credenciales
usuario_correcto = usuario == "admin"
contraseña_correcta = contraseña == "1234"

acceso_permitido = usuario_correcto and contraseña_correcta and tiene_permiso

if acceso_permitido:
    print("Acceso concedido")
else:
    print("Acceso denegado")
```

## Errores Comunes

### Error 1: Confundir `=` con `==`

```python
# INCORRECTO - Asignación en lugar de comparación
x = 5
if x = 10:  # SyntaxError
    print("Es 10")

# CORRECTO
if x == 10:
    print("Es 10")
```

### Error 2: División por Cero

```python
# Error
resultado = 10 / 0  # ZeroDivisionError

# Solución
divisor = 0
if divisor != 0:
    resultado = 10 / divisor
else:
    print("No se puede dividir por cero")
    resultado = None
```

### Error 3: Precedencia de Operadores

```python
# Resultado inesperado
resultado = 5 + 3 * 2
print(resultado)  # 11, no 16

# Usar paréntesis para claridad
resultado = (5 + 3) * 2
print(resultado)  # 16
```

### Error 4: Comparación de Tipos Diferentes

```python
# Cuidado con comparaciones
print(5 == "5")  # False (int vs str)

# Convertir si es necesario
numero_str = "5"
numero_int = int(numero_str)
print(numero_int == 5)  # True
```

## Resumen

En este módulo ha aprendido:

- **Operadores aritméticos**: Suma, resta, multiplicación, división, módulo, exponenciación
- **Operadores de asignación**: Asignación simple y compuesta
- **Operadores de comparación**: Igual, diferente, mayor, menor
- **Operadores lógicos**: AND, OR, NOT
- **Operadores de identidad**: `is`, `is not`
- **Operadores de pertenencia**: `in`, `not in`
- **Operadores bit a bit**: Operaciones a nivel binario
- **Precedencia**: Orden de evaluación de operadores

Los operadores son herramientas fundamentales que permiten realizar cálculos, tomar decisiones y manipular datos en sus programas Python.

---

**Anterior**: [2.1 Variables y Tipos de Datos](variables-tipos.md) | **Siguiente**: [2.3 Entrada y Salida](entrada-salida.md)
