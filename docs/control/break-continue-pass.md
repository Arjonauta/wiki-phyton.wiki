# 3.4 Break, Continue y Pass

## Introducción

Python proporciona tres sentencias de control de flujo que modifican el comportamiento de los bucles y estructuras de código: `break`, `continue` y `pass`. Estas sentencias permiten un control más preciso sobre la ejecución del programa.

## Sentencia break

La sentencia `break` termina inmediatamente el bucle más interno que la contiene, saltando al código que sigue al bucle.

### Sintaxis

```python
while condicion:
    if condicion_de_salida:
        break
    # Código del bucle

for elemento in secuencia:
    if condicion_de_salida:
        break
    # Código del bucle
```

### Ejemplos con break

#### Ejemplo 1: Búsqueda en Lista

```python
numeros = [10, 20, 30, 40, 50]
buscado = 30

for num in numeros:
    if num == buscado:
        print(f"Número {buscado} encontrado")
        break
    print(f"Revisando {num}...")
else:
    print(f"Número {buscado} no encontrado")
```

**Salida:**
```
Revisando 10...
Revisando 20...
Número 30 encontrado
```

#### Ejemplo 2: Validación con Límite de Intentos

```python
max_intentos = 3
intentos = 0

while True:
    password = input("Ingrese contraseña: ")
    intentos += 1
    
    if password == "secreto":
        print("Acceso concedido")
        break
    
    if intentos >= max_intentos:
        print("Cuenta bloqueada")
        break
    
    print(f"Contraseña incorrecta. Intentos restantes: {max_intentos - intentos}")
```

#### Ejemplo 3: Procesamiento hasta Condición

```python
suma = 0

for num in range(1, 101):
    suma += num
    if suma > 1000:
        print(f"Suma superó 1000 en el número {num}")
        break

print(f"Suma final: {suma}")
```

### break en Bucles Anidados

**Importante:** `break` solo termina el bucle más interno:

```python
for i in range(3):
    print(f"Bucle externo: {i}")
    for j in range(3):
        print(f"  Bucle interno: {j}")
        if j == 1:
            break  # Solo sale del bucle interno
    print("  Fin del bucle interno")
```

**Salida:**
```
Bucle externo: 0
  Bucle interno: 0
  Bucle interno: 1
  Fin del bucle interno
Bucle externo: 1
  Bucle interno: 0
  Bucle interno: 1
  Fin del bucle interno
Bucle externo: 2
  Bucle interno: 0
  Bucle interno: 1
  Fin del bucle interno
```

#### Salir de Bucles Anidados con Flag

```python
encontrado = False

for i in range(5):
    for j in range(5):
        if i * j == 12:
            print(f"Encontrado: {i} * {j} = 12")
            encontrado = True
            break
    if encontrado:
        break
```

## Sentencia continue

La sentencia `continue` salta el resto del código en la iteración actual y pasa a la siguiente iteración del bucle.

### Sintaxis

```python
while condicion:
    if condicion_saltar:
        continue
    # Código que se ejecuta si no hay continue

for elemento in secuencia:
    if condicion_saltar:
        continue
    # Código que se ejecuta si no hay continue
```

### Ejemplos con continue

#### Ejemplo 1: Filtrar Números Pares

```python
for num in range(1, 11):
    if num % 2 == 0:
        continue  # Saltar números pares
    print(f"Número impar: {num}")
```

**Salida:**
```
Número impar: 1
Número impar: 3
Número impar: 5
Número impar: 7
Número impar: 9
```

#### Ejemplo 2: Procesar Solo Elementos Válidos

```python
numeros = [10, 0, 5, -3, 0, 8, 0, 12]

for num in numeros:
    if num == 0:
        continue  # Saltar ceros
    print(f"100 / {num} = {100/num:.2f}")
```

#### Ejemplo 3: Validación de Entrada

```python
while True:
    nombre = input("Ingrese nombre (o 'salir' para terminar): ")
    
    if nombre.lower() == "salir":
        break
    
    if not nombre.strip():  # Si está vacío
        print("Nombre no puede estar vacío")
        continue
    
    if not nombre.isalpha():  # Si contiene números
        print("Nombre solo debe contener letras")
        continue
    
    print(f"Nombre registrado: {nombre}")
```

### continue en Bucles Anidados

Al igual que `break`, `continue` solo afecta al bucle más interno:

```python
for i in range(3):
    print(f"i = {i}")
    for j in range(3):
        if j == 1:
            continue  # Solo afecta al bucle interno
        print(f"  j = {j}")
```

**Salida:**
```
i = 0
  j = 0
  j = 2
i = 1
  j = 0
  j = 2
i = 2
  j = 0
  j = 2
```

## Sentencia pass

La sentencia `pass` es una operación nula; no hace nada cuando se ejecuta. Se utiliza como marcador de posición donde se requiere sintácticamente una sentencia pero no se necesita ninguna acción.

### Usos de pass

#### Uso 1: Funciones o Clases Vacías (Placeholder)

```python
def funcion_futura():
    pass  # Implementar después

class ClaseFutura:
    pass  # Implementar después

# El código compila sin errores
```

#### Uso 2: Bloques Condicionales Vacíos

```python
for num in range(10):
    if num % 2 == 0:
        pass  # No hacer nada con pares (por ahora)
    else:
        print(f"Impar: {num}")
```

#### Uso 3: Manejo de Excepciones Silencioso

```python
try:
    resultado = int(input("Ingrese un número: "))
except ValueError:
    pass  # Ignorar error silenciosamente
```

**Nota:** Ignorar excepciones con `pass` generalmente no es recomendable; se muestra solo con fines demostrativos.

### pass vs continue

```python
# Con pass - el print se ejecuta siempre
print("Con pass:")
for i in range(5):
    if i == 2:
        pass
    print(i)

print("\nCon continue:")
# Con continue - el print se salta cuando i == 2
for i in range(5):
    if i == 2:
        continue
    print(i)
```

**Salida:**
```
Con pass:
0
1
2
3
4

Con continue:
0
1
3
4
```

## Comparación: break vs continue vs pass

| Sentencia | Efecto | Uso Principal |
|-----------|--------|---------------|
| `break` | Termina el bucle completamente | Salir cuando se encuentra lo buscado |
| `continue` | Salta a la siguiente iteración | Omitir elementos que no cumplen condición |
| `pass` | No hace nada | Placeholder para código futuro |

### Ejemplo Comparativo

```python
numeros = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# Con break - procesa hasta encontrar 5
print("Con break:")
for num in numeros:
    if num == 5:
        break
    print(num, end=" ")  # Imprime: 1 2 3 4

print("\n\nCon continue:")
# Con continue - salta el 5
for num in numeros:
    if num == 5:
        continue
    print(num, end=" ")  # Imprime: 1 2 3 4 6 7 8 9 10

print("\n\nCon pass:")
# Con pass - procesa todo
for num in numeros:
    if num == 5:
        pass  # No hace nada especial
    print(num, end=" ")  # Imprime: 1 2 3 4 5 6 7 8 9 10
```

## Patrones Avanzados

### Patrón 1: Procesamiento por Lotes con break

```python
datos = list(range(1, 51))
tamano_lote = 10
procesados = 0

for i, dato in enumerate(datos, 1):
    print(f"Procesando {dato}")
    procesados += 1
    
    if procesados % tamano_lote == 0:
        respuesta = input("\n¿Continuar? (s/n): ")
        if respuesta.lower() != 's':
            print(f"Proceso detenido. Procesados: {procesados}")
            break
```

### Patrón 2: Validación con continue

```python
estudiantes = [
    {"nombre": "Ana", "edad": 20, "activo": True},
    {"nombre": "Luis", "edad": 17, "activo": True},
    {"nombre": "María", "edad": 22, "activo": False},
    {"nombre": "Pedro", "edad": 19, "activo": True},
]

print("Estudiantes adultos activos:")
for estudiante in estudiantes:
    if not estudiante["activo"]:
        continue  # Saltar inactivos
    
    if estudiante["edad"] < 18:
        continue  # Saltar menores
    
    print(f"- {estudiante['nombre']}")
```

### Patrón 3: Estructura de Menú

```python
while True:
    print("\n--- Menú ---")
    print("1. Opción 1")
    print("2. Opción 2")
    print("3. Opción 3")
    print("0. Salir")
    
    opcion = input("\nSeleccione: ")
    
    if opcion == "0":
        print("Saliendo...")
        break
    
    if opcion not in ["1", "2", "3"]:
        print("Opción inválida")
        continue
    
    if opcion == "1":
        print("Ejecutando opción 1...")
    elif opcion == "2":
        print("Ejecutando opción 2...")
    elif opcion == "3":
        print("Ejecutando opción 3...")
```

## Casos de Uso Prácticos

### Caso 1: Búsqueda con Múltiples Criterios

```python
productos = [
    {"nombre": "Laptop", "precio": 1000, "stock": 5},
    {"nombre": "Mouse", "precio": 20, "stock": 0},
    {"nombre": "Teclado", "precio": 50, "stock": 10},
    {"nombre": "Monitor", "precio": 300, "stock": 3},
]

print("Productos disponibles con precio < 500:")
for producto in productos:
    if producto["stock"] == 0:
        continue  # Saltar sin stock
    
    if producto["precio"] >= 500:
        continue  # Saltar caros
    
    print(f"- {producto['nombre']}: ${producto['precio']} ({producto['stock']} unidades)")
```

### Caso 2: Procesamiento de Archivo con Errores

```python
lineas = [
    "100",
    "200",
    "abc",  # Error
    "300",
    "",     # Vacío
    "400",
]

suma = 0
errores = 0

for i, linea in enumerate(lineas, 1):
    if not linea.strip():
        continue  # Saltar líneas vacías
    
    try:
        numero = int(linea)
        suma += numero
    except ValueError:
        print(f"Error en línea {i}: '{linea}' no es un número")
        errores += 1
        continue

print(f"\nSuma total: {suma}")
print(f"Errores encontrados: {errores}")
```

### Caso 3: Juego con Múltiples Salidas

```python
import random

numero_secreto = random.randint(1, 100)
intentos = 0
max_intentos = 10

print("Adivina el número entre 1 y 100")

while True:
    try:
        intento = int(input(f"\nIntento {intentos + 1}/{max_intentos}: "))
    except ValueError:
        print("Por favor ingrese un número válido")
        continue  # No contar como intento
    
    intentos += 1
    
    if intento == numero_secreto:
        print(f"¡Correcto! Lo adivinaste en {intentos} intentos")
        break
    elif intento < numero_secreto:
        print("Muy bajo")
    else:
        print("Muy alto")
    
    if intentos >= max_intentos:
        print(f"\nAgotaste los intentos. El número era {numero_secreto}")
        break
```

## Errores Comunes

### Error 1: break/continue Fuera de Bucle

```python
# ❌ SyntaxError
# if condicion:
#     break  # break solo dentro de bucles

# ✅ Correcto
for i in range(10):
    if i == 5:
        break
```

### Error 2: Uso Innecesario de pass

```python
# ❌ pass innecesario
for i in range(10):
    if i % 2 == 0:
        pass
    else:
        print(i)

# ✅ Mejor sin pass
for i in range(10):
    if i % 2 != 0:
        print(i)
```

### Error 3: continue sin Actualizar Variable de Control en while

```python
# ❌ Bucle infinito
# i = 0
# while i < 10:
#     if i % 2 == 0:
#         continue  # i nunca se incrementa
#     print(i)
#     i += 1

# ✅ Correcto
i = 0
while i < 10:
    i += 1  # Incrementar antes de continue
    if i % 2 == 0:
        continue
    print(i)
```

## Ejercicios Prácticos

### Ejercicio 1: Validador de Contraseña

```python
while True:
    password = input("Ingrese contraseña (mínimo 8 caracteres, 'q' para salir): ")
    
    if password.lower() == 'q':
        print("Saliendo...")
        break
    
    if len(password) < 8:
        print("Contraseña muy corta")
        continue
    
    if not any(c.isupper() for c in password):
        print("Debe contener al menos una mayúscula")
        continue
    
    if not any(c.isdigit() for c in password):
        print("Debe contener al menos un número")
        continue
    
    print("Contraseña válida")
    break
```

### Ejercicio 2: Procesador de Números

```python
numeros = [15, -3, 0, 7, -8, 12, 0, 5, -2]

print("Procesando números positivos:")
for num in numeros:
    if num == 0:
        print("  [Cero encontrado, saltando]")
        continue
    
    if num < 0:
        print(f"  [Número negativo {num}, terminando]")
        break
    
    print(f"  Procesando: {num} -> Cuadrado: {num**2}")
```

### Ejercicio 3: Búsqueda en Matriz

```python
matriz = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

buscado = 5
encontrado = False

for i, fila in enumerate(matriz):
    for j, valor in enumerate(fila):
        if valor == buscado:
            print(f"Encontrado {buscado} en posición ({i}, {j})")
            encontrado = True
            break
    if encontrado:
        break
else:
    print(f"{buscado} no encontrado en la matriz")
```

## Resumen

- **`break`**: Termina el bucle inmediatamente y salta al código posterior
- **`continue`**: Salta el resto de la iteración actual y continúa con la siguiente
- **`pass`**: No hace nada; se usa como placeholder sintáctico
- `break` y `continue` solo afectan al bucle más interno en bucles anidados
- Usar flags booleanos para salir de bucles anidados
- `pass` es útil durante el desarrollo para definir estructuras sin implementar

---

**Navegación:**  
[← 3.3 Bucle for](bucle-for.md) | [4.1 Listas →](../estructuras/listas.md)