# 2.3 Entrada y Salida

## Introducción

La entrada y salida (E/S o I/O por sus siglas en inglés) son operaciones fundamentales que permiten a los programas interactuar con el usuario y el entorno. En Python, la entrada se refiere a recibir datos del usuario o de archivos, mientras que la salida consiste en mostrar información en la consola o escribir en archivos.

Este módulo se centra en la entrada y salida estándar por consola.

## Salida de Datos: La Función print()

### Sintaxis Básica

La función `print()` muestra información en la consola.

```python
print(objeto1, objeto2, ..., sep=' ', end='\n', file=sys.stdout, flush=False)
```

### Uso Básico

```python
# Imprimir texto simple
print("Hola Mundo")

# Imprimir números
print(42)
print(3.14159)

# Imprimir variables
nombre = "Ana"
edad = 25
print(nombre)
print(edad)
```

### Imprimir Múltiples Valores

```python
# Varios argumentos separados por comas
print("Nombre:", "Juan", "Edad:", 30)
# Salida: Nombre: Juan Edad: 30

# Variables y literales
nombre = "María"
edad = 28
print("Nombre:", nombre, "Edad:", edad)
# Salida: Nombre: María Edad: 28
```

### Parámetro `sep` (Separador)

Define el separador entre múltiples argumentos (por defecto es un espacio).

```python
# Separador por defecto (espacio)
print("Python", "es", "genial")
# Salida: Python es genial

# Separador personalizado: guión
print("Python", "es", "genial", sep="-")
# Salida: Python-es-genial

# Separador: coma y espacio
print("Manzana", "Pera", "Uva", sep=", ")
# Salida: Manzana, Pera, Uva

# Sin separador
print("A", "B", "C", sep="")
# Salida: ABC

# Salto de línea como separador
print("Primera", "Segunda", "Tercera", sep="\n")
# Salida:
# Primera
# Segunda
# Tercera
```

### Parámetro `end` (Final de Línea)

Define qué se imprime al final (por defecto es un salto de línea `\n`).

```python
# Comportamiento por defecto
print("Primera línea")
print("Segunda línea")
# Salida:
# Primera línea
# Segunda línea

# Sin salto de línea
print("Hola", end=" ")
print("Mundo")
# Salida: Hola Mundo

# Final personalizado
print("Cargando", end="...")
print("Completado")
# Salida: Cargando...Completado

# Imprimir una barra de progreso
for i in range(5):
    print("#", end="")
print()  # Salto de línea final
# Salida: #####
```

### Formateo de Strings

#### 1. F-strings (Python 3.6+) - Recomendado

Las f-strings proporcionan una forma concisa y legible de formatear cadenas.

```python
nombre = "Carlos"
edad = 30
altura = 1.75

# F-string básico
print(f"Me llamo {nombre} y tengo {edad} años")

# Con expresiones
print(f"El año que viene tendré {edad + 1} años")

# Formateo de números
precio = 19.99567
print(f"Precio: ${precio:.2f}")  # 2 decimales
# Salida: Precio: $20.00

# Alineación
print(f"{'Nombre':<10} {'Edad':>5}")
print(f"{nombre:<10} {edad:>5}")
# Salida:
# Nombre          Edad
# Carlos            30

# Números con separador de miles
cantidad = 1234567
print(f"Cantidad: {cantidad:,}")
# Salida: Cantidad: 1,234,567

# Porcentajes
tasa = 0.1567
print(f"Tasa: {tasa:.2%}")
# Salida: Tasa: 15.67%

# Notación científica
numero_grande = 12345678
print(f"Científica: {numero_grande:.2e}")
# Salida: Científica: 1.23e+07
```

#### 2. Método format()

```python
nombre = "Ana"
edad = 25

# Posicional
print("Me llamo {} y tengo {} años".format(nombre, edad))

# Por índice
print("Me llamo {0} y tengo {1} años. {0} es mi nombre".format(nombre, edad))

# Por nombre
print("Me llamo {n} y tengo {e} años".format(n=nombre, e=edad))

# Formateo numérico
precio = 19.99
print("Precio: ${:.2f}".format(precio))
```

#### 3. Operador % (Estilo Antiguo)

```python
nombre = "Juan"
edad = 30

# %s para strings, %d para enteros, %f para flotantes
print("Me llamo %s y tengo %d años" % (nombre, edad))

# Formateo de flotantes
precio = 19.99
print("Precio: $%.2f" % precio)
```

### Formateo Avanzado con F-strings

```python
# Números binarios, octales y hexadecimales
numero = 42
print(f"Decimal: {numero}, Binario: {numero:b}, Octal: {numero:o}, Hex: {numero:x}")
# Salida: Decimal: 42, Binario: 101010, Octal: 52, Hex: 2a

# Ancho de campo
nombre = "Ana"
print(f"|{nombre:10}|")   # Ancho 10, alineado a izquierda
print(f"|{nombre:>10}|")  # Alineado a derecha
print(f"|{nombre:^10}|")  # Centrado
# Salida:
# |Ana       |
# |       Ana|
# |   Ana    |

# Relleno personalizado
print(f"|{nombre:*<10}|")  # Relleno con *
# Salida: |Ana*******|

# Números con signo
positivo = 42
negativo = -42
print(f"{positivo:+d}")   # +42
print(f"{negativo:+d}")   # -42

# Agrupación de dígitos
numero = 1234567890
print(f"{numero:,}")      # 1,234,567,890
print(f"{numero:_}")      # 1_234_567_890
```

### Caracteres Especiales

```python
# Salto de línea
print("Primera línea\nSegunda línea")

# Tabulación
print("Nombre:\tJuan")
print("Edad:\t30")

# Retroceso (backspace)
print("Hola\b\b\bAdios")  # HoAdios

# Retorno de carro
print("Sobrescrito\rNuevo")  # Nuevo

# Barra invertida
print("Ruta: C:\\Users\\Documents")

# Comillas
print("Él dijo: \"Hola\"")
print('Ella respondió: \'Hola\'')

# String raw (ignora caracteres de escape)
print(r"C:\nueva\carpeta")  # C:\nueva\carpeta
```

## Entrada de Datos: La Función input()

### Sintaxis Básica

La función `input()` lee datos del usuario como una cadena de texto.

```python
variable = input(mensaje_opcional)
```

### Uso Básico

```python
# Sin mensaje
nombre = input()
print(f"Hola, {nombre}")

# Con mensaje
nombre = input("¿Cómo te llamas? ")
print(f"Hola, {nombre}")

# Múltiples entradas
nombre = input("Nombre: ")
apellido = input("Apellido: ")
print(f"Nombre completo: {nombre} {apellido}")
```

### Importante: input() Siempre Devuelve String

```python
# La entrada siempre es texto
edad_texto = input("Edad: ")
print(type(edad_texto))  # <class 'str'>

# Intentar sumar causará concatenación, no suma
numero = input("Número: ")  # Usuario ingresa "5"
resultado = numero + numero
print(resultado)  # "55" no 10
```

### Conversión de Tipos

Para trabajar con números, es necesario convertir la entrada.

```python
# Convertir a entero
edad_texto = input("¿Cuántos años tienes? ")
edad = int(edad_texto)
print(f"El próximo año tendrás {edad + 1} años")

# Convertir a flotante
altura_texto = input("¿Cuál es tu altura en metros? ")
altura = float(altura_texto)
print(f"Tu altura es {altura} m")

# Conversión directa (más común)
edad = int(input("Edad: "))
precio = float(input("Precio: "))
```

### Validación de Entrada

#### Método Básico

```python
edad_texto = input("Ingrese su edad: ")

if edad_texto.isdigit():
    edad = int(edad_texto)
    print(f"Edad válida: {edad}")
else:
    print("Error: Debe ingresar un número")
```

#### Manejo de Excepciones

```python
try:
    edad = int(input("Ingrese su edad: "))
    print(f"Edad: {edad}")
except ValueError:
    print("Error: Debe ingresar un número válido")
```

#### Validación con Bucle

```python
while True:
    try:
        edad = int(input("Ingrese su edad: "))
        if 0 < edad < 150:
            break
        else:
            print("Edad fuera de rango")
    except ValueError:
        print("Debe ingresar un número")

print(f"Edad válida: {edad}")
```

### Entrada de Múltiples Valores

#### En Líneas Separadas

```python
nombre = input("Nombre: ")
edad = int(input("Edad: "))
ciudad = input("Ciudad: ")

print(f"{nombre}, {edad} años, vive en {ciudad}")
```

#### En Una Sola Línea

```python
# Entrada: "Juan 30 Madrid"
datos = input("Ingrese nombre, edad y ciudad separados por espacio: ")
nombre, edad, ciudad = datos.split()
edad = int(edad)

print(f"Nombre: {nombre}")
print(f"Edad: {edad}")
print(f"Ciudad: {ciudad}")
```

#### Lista de Números

```python
# Entrada: "10 20 30 40 50"
numeros_texto = input("Ingrese números separados por espacio: ")
numeros = [int(n) for n in numeros_texto.split()]
print(f"Lista de números: {numeros}")
print(f"Suma: {sum(numeros)}")
```

## Ejemplos Prácticos Completos

### Ejemplo 1: Información Personal

```python
print("=== REGISTRO DE USUARIO ===")

# Solicitar información
nombre = input("Nombre completo: ")
edad = int(input("Edad: "))
email = input("Email: ")
ciudad = input("Ciudad: ")

# Mostrar resumen
print("\n" + "="*30)
print("RESUMEN DE DATOS")
print("="*30)
print(f"Nombre: {nombre}")
print(f"Edad: {edad} años")
print(f"Email: {email}")
print(f"Ciudad: {ciudad}")
print("="*30)
```

### Ejemplo 2: Calculadora Simple

```python
print("=== CALCULADORA ===")

# Solicitar números
num1 = float(input("Primer número: "))
num2 = float(input("Segundo número: "))

# Realizar operaciones
suma = num1 + num2
resta = num1 - num2
multiplicacion = num1 * num2
division = num1 / num2 if num2 != 0 else "No definida"

# Mostrar resultados
print(f"\nResultados:")
print(f"{num1} + {num2} = {suma}")
print(f"{num1} - {num2} = {resta}")
print(f"{num1} × {num2} = {multiplicacion}")
print(f"{num1} ÷ {num2} = {division}")
```

### Ejemplo 3: Conversor de Temperatura

```python
print("=== CONVERSOR DE TEMPERATURA ===")
print("1. Celsius a Fahrenheit")
print("2. Fahrenheit a Celsius")

opcion = input("\nSeleccione opción (1/2): ")

if opcion == "1":
    celsius = float(input("Temperatura en Celsius: "))
    fahrenheit = (celsius * 9/5) + 32
    print(f"{celsius}°C = {fahrenheit:.2f}°F")
elif opcion == "2":
    fahrenheit = float(input("Temperatura en Fahrenheit: "))
    celsius = (fahrenheit - 32) * 5/9
    print(f"{fahrenheit}°F = {celsius:.2f}°C")
else:
    print("Opción no válida")
```

### Ejemplo 4: Calculadora de IMC

```python
print("=== CALCULADORA DE IMC ===")

# Solicitar datos
peso = float(input("Ingrese su peso (kg): "))
altura = float(input("Ingrese su altura (m): "))

# Calcular IMC
imc = peso / (altura ** 2)

# Mostrar resultado
print(f"\nSu IMC es: {imc:.2f}")

# Interpretación
if imc < 18.5:
    categoria = "Bajo peso"
elif 18.5 <= imc < 25:
    categoria = "Peso normal"
elif 25 <= imc < 30:
    categoria = "Sobrepeso"
else:
    categoria = "Obesidad"

print(f"Categoría: {categoria}")
```

### Ejemplo 5: Menú Interactivo

```python
print("="*40)
print("SISTEMA DE GESTIÓN")
print("="*40)
print("1. Registrar usuario")
print("2. Ver usuarios")
print("3. Buscar usuario")
print("4. Salir")
print("="*40)

opcion = input("\nSeleccione una opción: ")

if opcion == "1":
    print("\n--- Registrar Usuario ---")
    nombre = input("Nombre: ")
    email = input("Email: ")
    print(f"Usuario {nombre} registrado exitosamente")
elif opcion == "2":
    print("\n--- Lista de Usuarios ---")
    print("No hay usuarios registrados")
elif opcion == "3":
    print("\n--- Buscar Usuario ---")
    busqueda = input("Ingrese nombre: ")
    print(f"Buscando '{busqueda}'...")
elif opcion == "4":
    print("\nSaliendo del sistema...")
else:
    print("\nOpción no válida")
```

## Formateo de Tablas

### Tabla Simple

```python
print(f"{'Producto':<15} {'Precio':>10} {'Stock':>8}")
print("-" * 35)
print(f"{'Laptop':<15} ${1299.99:>9.2f} {5:>8}")
print(f"{'Mouse':<15} ${29.99:>9.2f} {50:>8}")
print(f"{'Teclado':<15} ${79.99:>9.2f} {25:>8}")
```

Salida:
```
Producto              Precio    Stock
-----------------------------------
Laptop             $ 1299.99        5
Mouse              $   29.99       50
Teclado            $   79.99       25
```

### Tabla con Datos Dinámicos

```python
productos = [
    ("Laptop", 1299.99, 5),
    ("Mouse", 29.99, 50),
    ("Teclado", 79.99, 25),
    ("Monitor", 299.99, 15)
]

# Encabezado
print(f"{'Producto':<15} {'Precio':>10} {'Stock':>8}")
print("-" * 35)

# Datos
for producto, precio, stock in productos:
    print(f"{producto:<15} ${precio:>9.2f} {stock:>8}")

# Total
total = sum(precio * stock for _, precio, stock in productos)
print("-" * 35)
print(f"{'TOTAL':<15} ${total:>9.2f}")
```

## Buenas Prácticas

### 1. Mensajes Claros

```python
# MAL
x = input()

# BIEN
nombre = input("Ingrese su nombre: ")
```

### 2. Validación de Datos

```python
# Validar antes de usar
while True:
    try:
        edad = int(input("Edad: "))
        if 0 < edad < 150:
            break
        print("Edad no válida")
    except ValueError:
        print("Debe ingresar un número")
```

### 3. Formateo Consistente

```python
# Usar f-strings para claridad
nombre = "Ana"
edad = 25
print(f"Nombre: {nombre}, Edad: {edad}")
```

### 4. Separar Salidas con Líneas

```python
print("="*40)
print("TÍTULO")
print("="*40)
```

## Errores Comunes

### Error 1: No Convertir input()

```python
# INCORRECTO
edad = input("Edad: ")  # "25" (string)
proximo_año = edad + 1  # TypeError

# CORRECTO
edad = int(input("Edad: "))
proximo_año = edad + 1
```

### Error 2: Formateo Incorrecto

```python
# INCORRECTO
nombre = "Ana"
print("Hola {nombre}")  # Imprime literalmente

# CORRECTO
print(f"Hola {nombre}")  # Usa f-string
```

### Error 3: No Validar Entrada

```python
# INCORRECTO (puede causar error)
numero = int(input("Número: "))  # Si usuario ingresa "abc"

# CORRECTO
try:
    numero = int(input("Número: "))
except ValueError:
    print("Error: ingrese un número válido")
    numero = 0
```

## Resumen

En este módulo ha aprendido:

- **Función print()**: Mostrar información con formateo personalizado
- **Parámetros sep y end**: Control del separador y final de línea
- **F-strings**: Formateo moderno y legible de cadenas
- **Función input()**: Recibir datos del usuario
- **Conversión de tipos**: Transformar strings en números
- **Validación de entrada**: Verificar datos del usuario
- **Formateo de tablas**: Crear salidas organizadas y profesionales

La entrada y salida son fundamentales para crear programas interactivos que se comuniquen efectivamente con el usuario.

---

**Anterior**: [2.2 Operadores](operadores.md) | **Siguiente**: [2.4 Comentarios](comentarios.md)
