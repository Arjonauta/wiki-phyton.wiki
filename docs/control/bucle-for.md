# 3.3 Bucle for

## Introducción

El bucle `for` en Python itera sobre secuencias (listas, tuplas, strings, rangos, etc.) de manera directa. A diferencia de lenguajes como C o Java donde `for` se basa en un contador, el `for` de Python es más similar al `for-each` de otros lenguajes.

## Sintaxis

```python
for variable in secuencia:
    # Código a ejecutar en cada iteración
    instruccion1
    instruccion2
```

## Iteración sobre Rangos

### Función range()

La función `range()` genera una secuencia de números:

```python
# range(stop) - de 0 a stop-1
for i in range(5):
    print(i)  # 0, 1, 2, 3, 4

# range(start, stop) - de start a stop-1
for i in range(2, 6):
    print(i)  # 2, 3, 4, 5

# range(start, stop, step) - con incremento
for i in range(0, 10, 2):
    print(i)  # 0, 2, 4, 6, 8

# Rango descendente
for i in range(10, 0, -1):
    print(i)  # 10, 9, 8, 7, 6, 5, 4, 3, 2, 1
```

### Ejemplos con range()

```python
# Tabla de multiplicar
numero = 7
for i in range(1, 11):
    print(f"{numero} x {i} = {numero * i}")

# Suma de números pares
suma = 0
for i in range(0, 101, 2):
    suma += i
print(f"Suma de pares del 0 al 100: {suma}")  # 2550
```

## Iteración sobre Listas

```python
frutas = ["manzana", "banana", "naranja", "uva"]

# Iterar sobre elementos
for fruta in frutas:
    print(f"Me gusta la {fruta}")

# Iterar con índice usando enumerate()
for indice, fruta in enumerate(frutas):
    print(f"{indice}: {fruta}")

# Iterar desde un índice específico
for indice, fruta in enumerate(frutas, start=1):
    print(f"{indice}. {fruta}")
```

**Salida:**
```
1. manzana
2. banana
3. naranja
4. uva
```

## Iteración sobre Strings

```python
mensaje = "Python"

# Iterar sobre caracteres
for caracter in mensaje:
    print(caracter)

# Con índice
for i, caracter in enumerate(mensaje):
    print(f"Posición {i}: {caracter}")
```

## Iteración sobre Diccionarios

```python
estudiante = {
    "nombre": "Ana",
    "edad": 20,
    "carrera": "Ingeniería"
}

# Iterar sobre claves
for clave in estudiante:
    print(clave)

# Iterar sobre valores
for valor in estudiante.values():
    print(valor)

# Iterar sobre pares clave-valor
for clave, valor in estudiante.items():
    print(f"{clave}: {valor}")
```

## Iteración sobre Tuplas y Conjuntos

```python
# Tupla
coordenadas = (10, 20, 30)
for coord in coordenadas:
    print(coord)

# Conjunto
numeros = {1, 2, 3, 4, 5}
for num in numeros:
    print(num)  # Orden no garantizado
```

## Bucles for Anidados

```python
# Matriz 3x3
for i in range(3):
    for j in range(3):
        print(f"({i},{j})", end=" ")
    print()
```

**Salida:**
```
(0,0) (0,1) (0,2) 
(1,0) (1,1) (1,2) 
(2,0) (2,1) (2,2) 
```

### Ejemplo: Generación de Patrones

```python
# Triángulo de asteriscos
for i in range(1, 6):
    for j in range(i):
        print("*", end="")
    print()
```

**Salida:**
```
*
**
***
****
*****
```

## Bucle for-else

Similar al `while`, el `for` puede tener una cláusula `else`:

```python
numeros = [1, 2, 3, 4, 5]
buscado = 3

for num in numeros:
    if num == buscado:
        print(f"Encontrado: {num}")
        break
else:
    print(f"{buscado} no está en la lista")
```

### Búsqueda de Número Primo

```python
numero = 17
es_primo = True

for i in range(2, int(numero ** 0.5) + 1):
    if numero % i == 0:
        es_primo = False
        break
else:
    # Solo se ejecuta si no hubo break
    if numero > 1:
        print(f"{numero} es primo")

if not es_primo:
    print(f"{numero} no es primo")
```

## Break y Continue en for

### Break

```python
numeros = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

for num in numeros:
    if num > 5:
        break
    print(num)  # Imprime 1, 2, 3, 4, 5
```

### Continue

```python
for num in range(1, 11):
    if num % 2 == 0:
        continue  # Saltar números pares
    print(num)  # Imprime 1, 3, 5, 7, 9
```

## Iteración Múltiple con zip()

La función `zip()` permite iterar sobre múltiples secuencias simultáneamente:

```python
nombres = ["Ana", "Luis", "María"]
edades = [25, 30, 28]
ciudades = ["Madrid", "Barcelona", "Valencia"]

for nombre, edad, ciudad in zip(nombres, edades, ciudades):
    print(f"{nombre}, {edad} años, {ciudad}")
```

**Salida:**
```
Ana, 25 años, Madrid
Luis, 30 años, Barcelona
María, 28 años, Valencia
```

### Operaciones con Listas Paralelas

```python
lista1 = [1, 2, 3, 4]
lista2 = [10, 20, 30, 40]

# Sumar elementos correspondientes
resultado = []
for a, b in zip(lista1, lista2):
    resultado.append(a + b)

print(resultado)  # [11, 22, 33, 44]
```

## Iteración Inversa con reversed()

```python
numeros = [1, 2, 3, 4, 5]

for num in reversed(numeros):
    print(num)  # 5, 4, 3, 2, 1

# También funciona con strings
for char in reversed("Python"):
    print(char, end="")  # nohtyP
```

## Iteración Ordenada con sorted()

```python
nombres = ["Carlos", "Ana", "Beatriz"]

# Orden alfabético
for nombre in sorted(nombres):
    print(nombre)  # Ana, Beatriz, Carlos

# Orden inverso
for nombre in sorted(nombres, reverse=True):
    print(nombre)  # Carlos, Beatriz, Ana

# Ordenar por longitud
for nombre in sorted(nombres, key=len):
    print(nombre)  # Ana, Carlos, Beatriz
```

## Patrones Comunes

### Patrón 1: Acumulación

```python
numeros = [1, 2, 3, 4, 5]
suma = 0

for num in numeros:
    suma += num

print(f"Suma: {suma}")  # 15
```

### Patrón 2: Filtrado

```python
numeros = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
pares = []

for num in numeros:
    if num % 2 == 0:
        pares.append(num)

print(pares)  # [2, 4, 6, 8, 10]
```

### Patrón 3: Transformación

```python
nombres = ["ana", "luis", "maría"]
nombres_mayusculas = []

for nombre in nombres:
    nombres_mayusculas.append(nombre.upper())

print(nombres_mayusculas)  # ['ANA', 'LUIS', 'MARÍA']
```

### Patrón 4: Búsqueda

```python
estudiantes = ["Ana", "Luis", "María", "Pedro"]
buscado = "María"
posicion = -1

for i, nombre in enumerate(estudiantes):
    if nombre == buscado:
        posicion = i
        break

if posicion != -1:
    print(f"{buscado} encontrado en posición {posicion}")
```

## Comprensión de Listas (Introducción)

Python ofrece una sintaxis compacta para crear listas basadas en bucles `for`:

```python
# Forma tradicional
cuadrados = []
for x in range(10):
    cuadrados.append(x ** 2)

# Comprensión de lista (más idiomática)
cuadrados = [x ** 2 for x in range(10)]
print(cuadrados)  # [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# Con condición
pares = [x for x in range(20) if x % 2 == 0]
print(pares)  # [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]
```

**Nota:** Las comprensiones de listas se tratarán en profundidad en el módulo de conceptos avanzados.

## Comparación: for vs while

```python
# Usando for (más idiomático cuando se conoce el rango)
for i in range(5):
    print(i)

# Equivalente con while
i = 0
while i < 5:
    print(i)
    i += 1
```

**Recomendación:** Use `for` cuando itere sobre una secuencia conocida; use `while` cuando la condición de parada sea dinámica.

## Comparación con Otros Lenguajes

| Característica | Python | C/Java | JavaScript |
|----------------|--------|---------|------------|
| Sintaxis básica | `for x in seq:` | `for (int i=0; i<n; i++)` | `for (let i=0; i<n; i++)` |
| For-each | Nativo | Java: `for (Type x : collection)` | `for (let x of array)` |
| Cláusula else | Soportada | No | No |
| Enumerate | `enumerate()` | No nativo | `entries()` |
| Zip | `zip()` | No nativo | `zip()` (con bibliotecas) |

## Errores Comunes

### Error 1: Modificar Lista Durante Iteración

```python
# ❌ Incorrecto - comportamiento indefinido
numeros = [1, 2, 3, 4, 5]
for num in numeros:
    if num % 2 == 0:
        numeros.remove(num)  # ¡No hacer esto!

# ✅ Correcto - crear nueva lista
numeros = [1, 2, 3, 4, 5]
numeros = [num for num in numeros if num % 2 != 0]

# ✅ Alternativa - iterar sobre copia
numeros = [1, 2, 3, 4, 5]
for num in numeros[:]:  # Copia de la lista
    if num % 2 == 0:
        numeros.remove(num)
```

### Error 2: Usar Variable de Bucle Fuera del Contexto

```python
# La variable persiste después del bucle
for i in range(5):
    pass

print(i)  # 4 (última valor)
```

### Error 3: Olvidar Convertir range() a lista

```python
# ❌ En Python 3, range() no es una lista
# numeros = range(10)
# print(numeros[5])  # Funciona, pero range no es lista

# ✅ Convertir explícitamente si se necesita lista
numeros = list(range(10))
```

## Ejercicios Prácticos

### Ejercicio 1: Estadísticas de Lista

```python
numeros = [23, 45, 12, 67, 34, 89, 15, 56]

# Calcular estadísticas
suma = 0
maximo = numeros[0]
minimo = numeros[0]

for num in numeros:
    suma += num
    if num > maximo:
        maximo = num
    if num < minimo:
        minimo = num

promedio = suma / len(numeros)

print(f"Suma: {suma}")
print(f"Promedio: {promedio:.2f}")
print(f"Máximo: {maximo}")
print(f"Mínimo: {minimo}")
```

### Ejercicio 2: Inversión de String

```python
texto = "Python"
invertido = ""

for caracter in texto:
    invertido = caracter + invertido

print(invertido)  # nohtyP
```

### Ejercicio 3: Contar Vocales

```python
texto = input("Ingrese un texto: ")
vocales = "aeiouAEIOU"
contador = 0

for caracter in texto:
    if caracter in vocales:
        contador += 1

print(f"Número de vocales: {contador}")
```

### Ejercicio 4: Generar Pirámide de Números

```python
filas = 5

for i in range(1, filas + 1):
    # Espacios
    for j in range(filas - i):
        print(" ", end="")
    
    # Números ascendentes
    for j in range(1, i + 1):
        print(j, end="")
    
    # Números descendentes
    for j in range(i - 1, 0, -1):
        print(j, end="")
    
    print()
```

**Salida:**
```
    1
   121
  12321
 1234321
123454321
```

### Ejercicio 5: Búsqueda de Duplicados

```python
numeros = [1, 2, 3, 4, 2, 5, 6, 3, 7]
duplicados = []

for i in range(len(numeros)):
    for j in range(i + 1, len(numeros)):
        if numeros[i] == numeros[j] and numeros[i] not in duplicados:
            duplicados.append(numeros[i])

print(f"Números duplicados: {duplicados}")  # [2, 3]
```

## Resumen

- El bucle `for` en Python itera sobre secuencias directamente
- `range()` genera secuencias numéricas: `range(stop)`, `range(start, stop)`, `range(start, stop, step)`
- `enumerate()` proporciona índice y valor simultáneamente
- `zip()` permite iterar sobre múltiples secuencias
- `reversed()` y `sorted()` modifican el orden de iteración
- La cláusula `else` se ejecuta si el bucle termina sin `break`
- Evite modificar la secuencia durante la iteración

---

**Navegación:**  
[← 3.2 Bucle while](bucle-while.md) | [3.4 Break, Continue y Pass →](break-continue-pass.md)