# 1.3 Tu Primer Programa

## Introducción

En esta sección crearemos y ejecutaremos nuestro primer programa en Python. Aprenderemos a escribir código básico, ejecutarlo y comprender su funcionamiento.

## El Tradicional "Hola Mundo"

### ¿Qué es "Hola Mundo"?

"Hola Mundo" es el programa más simple que se puede escribir en cualquier lenguaje de programación. Su propósito es verificar que el entorno de desarrollo funciona correctamente y familiarizarse con la sintaxis básica.

### Creando el Programa

1. **Abrir un editor de texto**
   - Puede usar el Bloc de notas (Windows), TextEdit (macOS) o cualquier editor de código
   
2. **Escribir el código**

```python
print("Hola Mundo")
```

3. **Guardar el archivo**
   - Nombre: `hola_mundo.py`
   - Extensión: `.py` (importante para identificar archivos Python)

4. **Ejecutar el programa**

**Windows:**
```bash
python hola_mundo.py
```

**macOS/Linux:**
```bash
python3 hola_mundo.py
```

### Salida Esperada

```
Hola Mundo
```

## Análisis del Código

### La Función print()

`print()` es una función incorporada en Python que muestra información en la consola.

```python
print("Hola Mundo")
```

- `print`: nombre de la función
- `()`: paréntesis que contienen los argumentos
- `"Hola Mundo"`: cadena de texto (string) que queremos mostrar
- Las comillas indican que es texto literal

### Variaciones del Programa

#### Múltiples Mensajes

```python
print("Hola Mundo")
print("Bienvenido a Python")
print("Este es mi primer programa")
```

Salida:
```
Hola Mundo
Bienvenido a Python
Este es mi primer programa
```

#### Concatenación de Texto

```python
print("Hola" + " " + "Mundo")
```

Salida:
```
Hola Mundo
```

#### Usando Separadores

```python
print("Hola", "Mundo")
print("Python", "es", "genial")
```

Salida:
```
Hola Mundo
Python es genial
```

#### Cambiar el Separador

```python
print("Hola", "Mundo", sep="-")
print("Python", "es", "genial", sep=" | ")
```

Salida:
```
Hola-Mundo
Python | es | genial
```

#### Controlar el Final de Línea

```python
print("Hola", end=" ")
print("Mundo")
```

Salida:
```
Hola Mundo
```

## Modo Interactivo vs Scripts

### Modo Interactivo

El intérprete de Python puede ejecutarse en modo interactivo:

```bash
python
```

Permite ejecutar código línea por línea:

```python
>>> print("Hola Mundo")
Hola Mundo
>>> 2 + 2
4
>>> nombre = "Python"
>>> print(nombre)
Python
```

Ventajas:
- Pruebas rápidas de código
- Experimentación inmediata
- Calculadora avanzada

Desventajas:
- No guarda el código
- No es práctico para programas complejos

### Scripts (Archivos .py)

Los scripts permiten guardar y reutilizar código:

```python
# mi_script.py
print("Este código se guarda en un archivo")
resultado = 10 + 20
print(f"El resultado es: {resultado}")
```

Ventajas:
- Código reutilizable
- Fácil de modificar y mantener
- Compartible con otros

## Programa Más Elaborado

### Programa con Variables

```python
# primer_programa_completo.py

# Definir variables
nombre = "Juan"
edad = 25

# Mostrar información
print("=== Mi Primer Programa ===")
print(f"Nombre: {nombre}")
print(f"Edad: {edad} años")
print("=" * 26)
```

Salida:
```
=== Mi Primer Programa ===
Nombre: Juan
Edad: 25 años
==========================
```

### Programa con Entrada del Usuario

```python
# saludo_personalizado.py

# Solicitar información al usuario
nombre = input("¿Cómo te llamas? ")
edad = input("¿Cuántos años tienes? ")

# Mostrar saludo personalizado
print(f"\n¡Hola {nombre}!")
print(f"Tienes {edad} años.")
print("Bienvenido a Python.")
```

Ejecución:
```
¿Cómo te llamas? María
¿Cuántos años tienes? 30

¡Hola María!
Tienes 30 años.
Bienvenido a Python.
```

### Programa con Operaciones Básicas

```python
# calculadora_simple.py

# Solicitar números al usuario
numero1 = float(input("Ingrese el primer número: "))
numero2 = float(input("Ingrese el segundo número: "))

# Realizar operaciones
suma = numero1 + numero2
resta = numero1 - numero2
multiplicacion = numero1 * numero2
division = numero1 / numero2

# Mostrar resultados
print(f"\nResultados:")
print(f"{numero1} + {numero2} = {suma}")
print(f"{numero1} - {numero2} = {resta}")
print(f"{numero1} × {numero2} = {multiplicacion}")
print(f"{numero1} ÷ {numero2} = {division}")
```

## Comentarios en el Código

Los comentarios son texto que el intérprete ignora, utilizados para documentar el código:

### Comentarios de Una Línea

```python
# Este es un comentario de una línea
print("Hola Mundo")  # Comentario al final de la línea
```

### Comentarios de Múltiples Líneas

```python
"""
Este es un comentario
de múltiples líneas.
Se usa para documentación extensa.
"""

print("Hola Mundo")
```

### Buenas Prácticas con Comentarios

```python
# BIEN: Comentario claro y útil
# Calcular el precio total con IVA incluido
precio_total = precio_base * 1.21

# MAL: Comentario obvio
x = 5  # asignar 5 a x

# BIEN: Explicar el "por qué", no el "qué"
# Usamos 1.21 porque el IVA en España es del 21%
precio_con_iva = precio * 1.21
```

## Formato de Strings

### Método f-strings (Recomendado)

```python
nombre = "Ana"
edad = 28

print(f"Me llamo {nombre} y tengo {edad} años")
```

### Método format()

```python
nombre = "Ana"
edad = 28

print("Me llamo {} y tengo {} años".format(nombre, edad))
```

### Concatenación (Método Antiguo)

```python
nombre = "Ana"
edad = 28

print("Me llamo " + nombre + " y tengo " + str(edad) + " años")
```

## Caracteres Especiales

### Salto de Línea

```python
print("Primera línea\nSegunda línea")
```

Salida:
```
Primera línea
Segunda línea
```

### Tabulación

```python
print("Nombre:\tJuan")
print("Edad:\t25")
```

Salida:
```
Nombre:	Juan
Edad:	25
```

### Barra Invertida

```python
print("Ruta de archivo: C:\\Users\\Documents")
```

Salida:
```
Ruta de archivo: C:\Users\Documents
```

## Ejercicios Prácticos

### Ejercicio 1: Presentación Personal

Cree un programa que muestre su información personal:

```python
nombre = "Tu nombre"
apellido = "Tu apellido"
edad = 0
ciudad = "Tu ciudad"

print("=== INFORMACIÓN PERSONAL ===")
print(f"Nombre completo: {nombre} {apellido}")
print(f"Edad: {edad} años")
print(f"Ciudad: {ciudad}")
```

### Ejercicio 2: Calculadora de Área

Cree un programa que calcule el área de un rectángulo:

```python
# Solicitar dimensiones
base = float(input("Ingrese la base del rectángulo: "))
altura = float(input("Ingrese la altura del rectángulo: "))

# Calcular área
area = base * altura

# Mostrar resultado
print(f"\nEl área del rectángulo es: {area} unidades cuadradas")
```

### Ejercicio 3: Conversión de Temperatura

Cree un programa que convierta grados Celsius a Fahrenheit:

```python
# Solicitar temperatura en Celsius
celsius = float(input("Ingrese la temperatura en Celsius: "))

# Convertir a Fahrenheit
fahrenheit = (celsius * 9/5) + 32

# Mostrar resultado
print(f"{celsius}°C equivalen a {fahrenheit}°F")
```

## Errores Comunes y Soluciones

### Error 1: Olvidar las Comillas

```python
# INCORRECTO
print(Hola Mundo)  # NameError

# CORRECTO
print("Hola Mundo")
```

### Error 2: Paréntesis Mal Balanceados

```python
# INCORRECTO
print("Hola Mundo"  # SyntaxError

# CORRECTO
print("Hola Mundo")
```

### Error 3: Indentación Incorrecta

```python
# INCORRECTO
print("Hola")
  print("Mundo")  # IndentationError

# CORRECTO
print("Hola")
print("Mundo")
```

### Error 4: Mezclar Tipos de Datos

```python
# INCORRECTO
edad = 25
print("Tengo " + edad + " años")  # TypeError

# CORRECTO
edad = 25
print(f"Tengo {edad} años")
# o
print("Tengo " + str(edad) + " años")
```

## Buenas Prácticas

1. **Nombres de archivos descriptivos**: `calculadora.py` en lugar de `prog1.py`
2. **Usar comentarios apropiados**: Explicar secciones complejas
3. **Espaciado consistente**: Facilita la lectura
4. **Nombres de variables claros**: `precio_total` en lugar de `pt`
5. **Guardar archivos con codificación UTF-8**: Para soportar caracteres especiales

## Conclusión

Ha aprendido a:

- Crear y ejecutar su primer programa en Python
- Usar la función `print()` con diferentes opciones
- Trabajar en modo interactivo y con scripts
- Solicitar entrada del usuario con `input()`
- Realizar operaciones básicas
- Formatear strings de diferentes maneras
- Identificar y corregir errores comunes

Estos son los fundamentos sobre los cuales construirá programas más complejos en los próximos módulos.

---

**Anterior**: [1.2 Instalación y Configuración](instalacion.md) | **Siguiente**: [1.4 Editores y IDEs](editores.md)
