# 3.1 Condicionales (if, elif, else)

Las estructuras condicionales permiten que un programa tome decisiones y ejecute diferentes bloques de código según se cumplan o no determinadas condiciones. Son fundamentales para crear programas que respondan de manera inteligente a diferentes situaciones.

## Introducción a las Estructuras Condicionales

Una estructura condicional evalúa una expresión booleana (que resulta en `True` o `False`) y ejecuta un bloque de código específico basándose en el resultado de esa evaluación.

### Estructura básica de if

La forma más simple de una estructura condicional es la sentencia `if`:

```python
edad = 18

if edad >= 18:
    print("Eres mayor de edad")
    print("Puedes votar")
```

**Características importantes:**
- La condición debe ir seguida de dos puntos (`:`)
- El bloque de código a ejecutar debe estar indentado (generalmente 4 espacios)
- Si la condición es `True`, se ejecuta el bloque indentado
- Si la condición es `False`, el bloque se omite

## La Sentencia if-else

La estructura `if-else` permite definir un camino alternativo cuando la condición no se cumple:

```python
temperatura = 15

if temperatura > 20:
    print("Hace calor")
else:
    print("Hace frío")
```

### Ejemplo práctico: Validación de edad

```python
edad = int(input("Ingrese su edad: "))

if edad >= 18:
    print("Acceso permitido")
    print("Bienvenido al sistema")
else:
    print("Acceso denegado")
    print("Debe ser mayor de edad")
```

## La Sentencia elif

Cuando necesitamos evaluar múltiples condiciones, utilizamos `elif` (abreviatura de "else if"):

```python
nota = 85

if nota >= 90:
    print("Calificación: A")
elif nota >= 80:
    print("Calificación: B")
elif nota >= 70:
    print("Calificación: C")
elif nota >= 60:
    print("Calificación: D")
else:
    print("Calificación: F")
```

**Importante:** Python evalúa las condiciones en orden secuencial y ejecuta el primer bloque cuya condición sea verdadera, omitiendo el resto.

### Ejemplo práctico: Clasificación de IMC

```python
peso = float(input("Ingrese su peso en kg: "))
altura = float(input("Ingrese su altura en metros: "))

imc = peso / (altura ** 2)

if imc < 18.5:
    categoria = "Bajo peso"
elif imc < 25:
    categoria = "Peso normal"
elif imc < 30:
    categoria = "Sobrepeso"
else:
    categoria = "Obesidad"

print(f"Su IMC es: {imc:.2f}")
print(f"Categoría: {categoria}")
```

## Condiciones Anidadas

Es posible colocar una estructura condicional dentro de otra:

```python
edad = 25
tiene_licencia = True

if edad >= 18:
    if tiene_licencia:
        print("Puede conducir")
    else:
        print("Necesita obtener una licencia")
else:
    print("Debe ser mayor de edad para conducir")
```

### Ejemplo práctico: Sistema de descuentos

```python
precio = 1000
es_estudiante = True
es_miembro = False

if es_estudiante:
    if es_miembro:
        descuento = 0.30  # 30% de descuento
        print("Descuento de estudiante + miembro: 30%")
    else:
        descuento = 0.15  # 15% de descuento
        print("Descuento de estudiante: 15%")
else:
    if es_miembro:
        descuento = 0.10  # 10% de descuento
        print("Descuento de miembro: 10%")
    else:
        descuento = 0  # Sin descuento
        print("Sin descuento")

precio_final = precio * (1 - descuento)
print(f"Precio final: ${precio_final:.2f}")
```

## Operadores Lógicos en Condiciones

Las condiciones pueden combinarse usando operadores lógicos:

### Operador AND

Ambas condiciones deben ser verdaderas:

```python
edad = 25
tiene_experiencia = True

if edad >= 21 and tiene_experiencia:
    print("Califica para el puesto")
else:
    print("No cumple los requisitos")
```

### Operador OR

Al menos una condición debe ser verdadera:

```python
dia = "sábado"

if dia == "sábado" or dia == "domingo":
    print("Es fin de semana")
else:
    print("Es día laboral")
```

### Operador NOT

Invierte el valor de verdad:

```python
esta_lloviendo = False

if not esta_lloviendo:
    print("Puedes salir sin paraguas")
else:
    print("Lleva paraguas")
```

### Combinación de operadores

```python
edad = 30
salario = 35000
tiene_ahorros = True

if (edad >= 25 and salario >= 30000) or tiene_ahorros:
    print("Califica para el préstamo")
else:
    print("No califica para el préstamo")
```

## Expresiones Condicionales (Operador Ternario)

Python permite escribir condiciones simples en una sola línea:

```python
edad = 20
mensaje = "Mayor de edad" if edad >= 18 else "Menor de edad"
print(mensaje)
```

**Sintaxis general:**
```python
valor_si_verdadero if condicion else valor_si_falso
```

### Ejemplos prácticos

```python
# Determinar el mayor de dos números
a, b = 15, 20
mayor = a if a > b else b
print(f"El mayor es: {mayor}")

# Determinar paridad
numero = 7
tipo = "par" if numero % 2 == 0 else "impar"
print(f"El número es {tipo}")

# Asignar categoría
temperatura = 28
estado = "calor" if temperatura > 25 else "frío"
print(f"Hace {estado}")
```

## Valores de Verdad en Python

Python considera algunos valores como falsos en contextos booleanos:

```python
# Valores que se evalúan como False
if not 0:
    print("0 es False")

if not "":
    print("Cadena vacía es False")

if not []:
    print("Lista vacía es False")

if not None:
    print("None es False")

# Valores que se evalúan como True
if 42:
    print("Cualquier número distinto de 0 es True")

if "texto":
    print("Cualquier cadena no vacía es True")

if [1, 2, 3]:
    print("Cualquier lista no vacía es True")
```

### Ejemplo práctico: Validación de entrada

```python
nombre = input("Ingrese su nombre: ")

if nombre:  # Verifica que no esté vacío
    print(f"Bienvenido, {nombre}")
else:
    print("Error: Debe ingresar un nombre")
```

## Comparación con None

Para verificar si una variable es `None`, se recomienda usar `is` o `is not`:

```python
valor = None

# Forma correcta
if valor is None:
    print("El valor es None")

# También válido
if valor is not None:
    print("El valor no es None")
```

## Buenas Prácticas

### 1. Evitar condiciones redundantes

```python
# Mal
if condicion == True:
    # código

# Bien
if condicion:
    # código
```

### 2. Usar paréntesis para claridad en expresiones complejas

```python
# Menos claro
if edad >= 18 and tiene_licencia or es_supervisor:
    # código

# Más claro
if (edad >= 18 and tiene_licencia) or es_supervisor:
    # código
```

### 3. Mantener las condiciones simples y legibles

```python
# Menos legible
if not (edad < 18 or not tiene_permiso):
    # código

# Más legible
es_adulto = edad >= 18
if es_adulto and tiene_permiso:
    # código
```

### 4. Ordenar las condiciones de más específica a más general

```python
# Bien ordenado
if edad < 13:
    categoria = "Niño"
elif edad < 18:
    categoria = "Adolescente"
elif edad < 65:
    categoria = "Adulto"
else:
    categoria = "Adulto mayor"
```

## Errores Comunes

### 1. Olvidar los dos puntos

```python
# Error
if edad >= 18
    print("Mayor de edad")

# Correcto
if edad >= 18:
    print("Mayor de edad")
```

### 2. Indentación incorrecta

```python
# Error
if edad >= 18:
print("Mayor de edad")

# Correcto
if edad >= 18:
    print("Mayor de edad")
```

### 3. Usar asignación en lugar de comparación

```python
# Error (asigna en lugar de comparar)
if edad = 18:
    print("Tiene 18 años")

# Correcto
if edad == 18:
    print("Tiene 18 años")
```

### 4. Comparar valores flotantes directamente

```python
# Problemático
if 0.1 + 0.2 == 0.3:
    print("Iguales")

# Mejor
diferencia = abs((0.1 + 0.2) - 0.3)
if diferencia < 0.0001:
    print("Prácticamente iguales")
```

## Ejercicios Prácticos

### Ejercicio 1: Calculadora de propinas

```python
total_cuenta = float(input("Ingrese el total de la cuenta: $"))
calidad_servicio = input("Calidad del servicio (excelente/bueno/regular): ").lower()

if calidad_servicio == "excelente":
    porcentaje_propina = 0.20
elif calidad_servicio == "bueno":
    porcentaje_propina = 0.15
elif calidad_servicio == "regular":
    porcentaje_propina = 0.10
else:
    print("Opción no válida")
    porcentaje_propina = 0

propina = total_cuenta * porcentaje_propina
total = total_cuenta + propina

print(f"Propina: ${propina:.2f}")
print(f"Total a pagar: ${total:.2f}")
```

### Ejercicio 2: Verificador de año bisiesto

```python
año = int(input("Ingrese un año: "))

if año % 4 == 0:
    if año % 100 == 0:
        if año % 400 == 0:
            es_bisiesto = True
        else:
            es_bisiesto = False
    else:
        es_bisiesto = True
else:
    es_bisiesto = False

if es_bisiesto:
    print(f"{año} es un año bisiesto")
else:
    print(f"{año} no es un año bisiesto")
```

### Ejercicio 3: Sistema de calificación con validación

```python
try:
    nota = float(input("Ingrese la nota (0-100): "))
    
    if nota < 0 or nota > 100:
        print("Error: La nota debe estar entre 0 y 100")
    else:
        if nota >= 90:
            calificacion = "A - Excelente"
        elif nota >= 80:
            calificacion = "B - Muy bueno"
        elif nota >= 70:
            calificacion = "C - Bueno"
        elif nota >= 60:
            calificacion = "D - Suficiente"
        else:
            calificacion = "F - Insuficiente"
        
        print(f"Nota: {nota}")
        print(f"Calificación: {calificacion}")
        
        if nota >= 60:
            print("Estado: APROBADO")
        else:
            print("Estado: REPROBADO")
            
except ValueError:
    print("Error: Debe ingresar un número válido")
```

### Ejercicio 4: Calculadora de tarifas de estacionamiento

```python
horas = int(input("Ingrese las horas de estacionamiento: "))
es_fin_de_semana = input("¿Es fin de semana? (si/no): ").lower() == "si"

if horas <= 0:
    tarifa = 0
elif horas <= 2:
    tarifa = 5 * horas
elif horas <= 5:
    tarifa = 10 + (4 * (horas - 2))
else:
    tarifa = 22 + (3 * (horas - 5))

if es_fin_de_semana:
    tarifa *= 0.80  # 20% de descuento

print(f"Tiempo: {horas} hora(s)")
print(f"Tarifa a pagar: ${tarifa:.2f}")
```

## Resumen

Las estructuras condicionales son esenciales para crear programas que tomen decisiones basadas en diferentes condiciones:

- **if**: Ejecuta un bloque si la condición es verdadera
- **else**: Proporciona un camino alternativo
- **elif**: Permite evaluar múltiples condiciones en secuencia
- **Condiciones anidadas**: Permiten decisiones más complejas
- **Operadores lógicos**: Combinan múltiples condiciones (`and`, `or`, `not`)
- **Operador ternario**: Forma compacta para asignaciones condicionales simples

---

[⬅️ Anterior: Comentarios](../fundamentos/comentarios.md) | [Inicio](../index.md) | [Siguiente: Bucle while ➡️](bucle-while.md)