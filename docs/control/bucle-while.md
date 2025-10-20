# 3.2 Bucle while

El bucle `while` es una estructura de control que permite ejecutar repetidamente un bloque de código mientras se cumpla una condición específica. Es fundamental cuando no se conoce de antemano el número exacto de iteraciones necesarias.

## Sintaxis Básica del Bucle while

La estructura básica de un bucle `while` es:

```python
while condicion:
    # Bloque de código a repetir
    # Este bloque se ejecuta mientras la condición sea True
```

### Ejemplo simple

```python
contador = 1

while contador <= 5:
    print(f"Iteración número {contador}")
    contador += 1

print("Bucle terminado")
```

**Salida:**
```
Iteración número 1
Iteración número 2
Iteración número 3
Iteración número 4
Iteración número 5
Bucle terminado
```

## Componentes Esenciales de un Bucle while

Para que un bucle `while` funcione correctamente, debe tener:

1. **Inicialización**: Establecer el valor inicial de la variable de control
2. **Condición**: Expresión booleana que se evalúa antes de cada iteración
3. **Actualización**: Modificación de la variable de control dentro del bucle

```python
# 1. Inicialización
numero = 1

# 2. Condición
while numero <= 10:
    print(numero)
    # 3. Actualización
    numero += 1
```

## Ejemplos Prácticos

### Suma de números

```python
suma = 0
numero = 1

while numero <= 100:
    suma += numero
    numero += 1

print(f"La suma de los números del 1 al 100 es: {suma}")
```

### Validación de entrada

```python
contraseña_correcta = "python123"
intentos = 0
max_intentos = 3

while intentos < max_intentos:
    contraseña = input("Ingrese la contraseña: ")
    
    if contraseña == contraseña_correcta:
        print("Acceso concedido")
        break
    else:
        intentos += 1
        intentos_restantes = max_intentos - intentos
        if intentos_restantes > 0:
            print(f"Contraseña incorrecta. Te quedan {intentos_restantes} intentos")
        else:
            print("Acceso denegado. Has agotado tus intentos")
```

### Menú interactivo

```python
opcion = ""

while opcion != "4":
    print("\n=== MENÚ PRINCIPAL ===")
    print("1. Ver información")
    print("2. Realizar cálculo")
    print("3. Configuración")
    print("4. Salir")
    
    opcion = input("Seleccione una opción: ")
    
    if opcion == "1":
        print("Mostrando información...")
    elif opcion == "2":
        print("Realizando cálculo...")
    elif opcion == "3":
        print("Abriendo configuración...")
    elif opcion == "4":
        print("Saliendo del programa...")
    else:
        print("Opción no válida")
```

## Bucles while con Condiciones Complejas

Las condiciones pueden incluir operadores lógicos:

```python
saldo = 1000
compras_realizadas = 0

while saldo > 0 and compras_realizadas < 5:
    print(f"Saldo actual: ${saldo}")
    precio = float(input("Ingrese el precio del producto (0 para salir): "))
    
    if precio == 0:
        break
    
    if precio <= saldo:
        saldo -= precio
        compras_realizadas += 1
        print(f"Compra realizada. Saldo restante: ${saldo}")
    else:
        print("Saldo insuficiente")

print(f"Total de compras: {compras_realizadas}")
print(f"Saldo final: ${saldo}")
```

## Bucles Infinitos

Un bucle infinito ocurre cuando la condición siempre es `True`:

### Bucle infinito intencional

```python
while True:
    comando = input("Ingrese un comando ('salir' para terminar): ")
    
    if comando == "salir":
        print("Terminando programa...")
        break
    
    print(f"Ejecutando: {comando}")
```

### Bucle infinito por error (evitar)

```python
# ERROR: La condición nunca se vuelve False
contador = 1
while contador <= 10:
    print(contador)
    # Falta: contador += 1
```

**Nota**: Para detener un bucle infinito, presione `Ctrl+C` en la terminal.

## Control de Flujo en Bucles while

### Sentencia break

Termina el bucle inmediatamente:

```python
numero = 1

while numero <= 100:
    if numero % 13 == 0:
        print(f"Primer múltiplo de 13 encontrado: {numero}")
        break
    numero += 1
```

### Sentencia continue

Salta a la siguiente iteración:

```python
numero = 0

while numero < 10:
    numero += 1
    
    if numero % 2 == 0:
        continue  # Salta los números pares
    
    print(f"Número impar: {numero}")
```

### Uso combinado de break y continue

```python
intentos = 0

while True:
    intentos += 1
    
    if intentos > 5:
        print("Demasiados intentos")
        break
    
    entrada = input("Ingrese un número positivo: ")
    
    if not entrada.isdigit():
        print("Error: debe ingresar un número")
        continue
    
    numero = int(entrada)
    
    if numero <= 0:
        print("El número debe ser positivo")
        continue
    
    print(f"Número válido: {numero}")
    print(f"Su cuadrado es: {numero ** 2}")
    break
```

## Cláusula else en Bucles while

El bloque `else` se ejecuta cuando el bucle termina normalmente (no por `break`):

```python
numero = int(input("Ingrese un número: "))
divisor = 2

while divisor < numero:
    if numero % divisor == 0:
        print(f"{numero} no es primo (divisible por {divisor})")
        break
    divisor += 1
else:
    print(f"{numero} es un número primo")
```

## Bucles while Anidados

Un bucle `while` puede contener otro bucle `while`:

```python
i = 1
while i <= 5:
    j = 1
    while j <= i:
        print("*", end="")
        j += 1
    print()  # Nueva línea
    i += 1
```

**Salida:**
```
*
**
***
****
*****
```

### Ejemplo: Tabla de multiplicar

```python
fila = 1

while fila <= 10:
    columna = 1
    while columna <= 10:
        resultado = fila * columna
        print(f"{resultado:4}", end="")
        columna += 1
    print()  # Nueva línea después de cada fila
    fila += 1
```

## Patrones Comunes con while

### 1. Contador descendente

```python
cuenta_regresiva = 10

while cuenta_regresiva > 0:
    print(cuenta_regresiva)
    cuenta_regresiva -= 1

print("¡Despegue!")
```

### 2. Acumulador

```python
suma = 0
numero = 1

while numero <= 50:
    if numero % 2 == 0:
        suma += numero
    numero += 1

print(f"Suma de números pares del 1 al 50: {suma}")
```

### 3. Búsqueda

```python
numeros = [15, 23, 8, 42, 16, 31, 4]
objetivo = 42
indice = 0
encontrado = False

while indice < len(numeros) and not encontrado:
    if numeros[indice] == objetivo:
        print(f"Número {objetivo} encontrado en posición {indice}")
        encontrado = True
    indice += 1

if not encontrado:
    print(f"Número {objetivo} no encontrado")
```

### 4. Procesamiento hasta bandera

```python
suma = 0
cantidad = 0

while True:
    entrada = input("Ingrese un número (o 'fin' para terminar): ")
    
    if entrada.lower() == 'fin':
        break
    
    try:
        numero = float(entrada)
        suma += numero
        cantidad += 1
    except ValueError:
        print("Error: ingrese un número válido")

if cantidad > 0:
    promedio = suma / cantidad
    print(f"Promedio: {promedio:.2f}")
else:
    print("No se ingresaron números")
```

## Comparación: while vs for

| Aspecto | while | for |
|---------|-------|-----|
| Uso típico | Cuando no se conoce el número de iteraciones | Cuando se conoce el número de iteraciones |
| Condición | Debe mantenerse explícitamente | Se maneja automáticamente |
| Riesgo de bucle infinito | Mayor | Menor |
| Legibilidad | Puede ser menos clara | Generalmente más clara |

### Ejemplo equivalente

```python
# Usando while
i = 0
while i < 5:
    print(i)
    i += 1

# Usando for (más apropiado en este caso)
for i in range(5):
    print(i)
```

## Buenas Prácticas

### 1. Asegurar que la condición eventualmente sea False

```python
# Bien
contador = 0
while contador < 10:
    print(contador)
    contador += 1  # Asegura que el bucle termine
```

### 2. Inicializar variables antes del bucle

```python
# Bien
suma = 0
i = 1
while i <= 5:
    suma += i
    i += 1
```

### 3. Usar nombres de variables descriptivos

```python
# Menos claro
x = 0
while x < 100:
    x += 1

# Más claro
intentos_restantes = 100
while intentos_restantes > 0:
    # código
    intentos_restantes -= 1
```

### 4. Considerar usar for cuando sea apropiado

```python
# Menos apropiado
i = 0
while i < len(lista):
    print(lista[i])
    i += 1

# Más apropiado
for elemento in lista:
    print(elemento)
```

## Errores Comunes

### 1. Olvidar actualizar la variable de control

```python
# Error: bucle infinito
contador = 1
while contador <= 5:
    print(contador)
    # Falta: contador += 1
```

### 2. Condición que nunca se cumple

```python
# Error: el bucle nunca se ejecuta
contador = 10
while contador < 5:
    print(contador)
    contador += 1
```

### 3. Modificar la colección mientras se itera

```python
# Problemático
lista = [1, 2, 3, 4, 5]
i = 0
while i < len(lista):
    if lista[i] % 2 == 0:
        lista.remove(lista[i])  # Modifica la lista
    i += 1
```

## Ejercicios Prácticos

### Ejercicio 1: Juego de adivinanza

```python
import random

numero_secreto = random.randint(1, 100)
intentos = 0
adivinado = False

print("=== JUEGO DE ADIVINANZA ===")
print("Adivina el número entre 1 y 100")

while not adivinado:
    try:
        intento = int(input("\nIngresa tu intento: "))
        intentos += 1
        
        if intento < numero_secreto:
            print("El número es mayor")
        elif intento > numero_secreto:
            print("El número es menor")
        else:
            print(f"¡Correcto! Lo adivinaste en {intentos} intentos")
            adivinado = True
    except ValueError:
        print("Por favor, ingresa un número válido")
```

### Ejercicio 2: Calculadora de factorial

```python
numero = int(input("Ingrese un número para calcular su factorial: "))

if numero < 0:
    print("El factorial no está definido para números negativos")
else:
    factorial = 1
    contador = 1
    
    while contador <= numero:
        factorial *= contador
        contador += 1
    
    print(f"El factorial de {numero} es: {factorial}")
```

### Ejercicio 3: Secuencia de Fibonacci

```python
n = int(input("¿Cuántos términos de Fibonacci desea ver?: "))

a, b = 0, 1
contador = 0

print("Secuencia de Fibonacci:")
while contador < n:
    print(a, end=" ")
    a, b = b, a + b
    contador += 1
print()
```

### Ejercicio 4: Sistema de cajero automático

```python
saldo = 1000.00
pin_correcto = "1234"
intentos_pin = 0
max_intentos = 3

print("=== CAJERO AUTOMÁTICO ===")

while intentos_pin < max_intentos:
    pin = input("Ingrese su PIN: ")
    
    if pin == pin_correcto:
        print("PIN correcto")
        
        while True:
            print(f"\nSaldo actual: ${saldo:.2f}")
            print("1. Retirar")
            print("2. Depositar")
            print("3. Consultar saldo")
            print("4. Salir")
            
            opcion = input("Seleccione una opción: ")
            
            if opcion == "1":
                monto = float(input("Monto a retirar: $"))
                if monto > saldo:
                    print("Saldo insuficiente")
                elif monto <= 0:
                    print("Monto inválido")
                else:
                    saldo -= monto
                    print(f"Retiro exitoso. Nuevo saldo: ${saldo:.2f}")
            
            elif opcion == "2":
                monto = float(input("Monto a depositar: $"))
                if monto <= 0:
                    print("Monto inválido")
                else:
                    saldo += monto
                    print(f"Depósito exitoso. Nuevo saldo: ${saldo:.2f}")
            
            elif opcion == "3":
                print(f"Su saldo es: ${saldo:.2f}")
            
            elif opcion == "4":
                print("Gracias por usar nuestro servicio")
                break
            
            else:
                print("Opción no válida")
        break
    else:
        intentos_pin += 1
        if intentos_pin < max_intentos:
            print(f"PIN incorrecto. Intentos restantes: {max_intentos - intentos_pin}")
        else:
            print("Tarjeta bloqueada por seguridad")
```

## Resumen

El bucle `while` es una herramienta poderosa para:

- Repetir código mientras una condición sea verdadera
- Implementar validaciones de entrada
- Crear menús interactivos
- Procesar datos hasta encontrar un valor específico
- Implementar algoritmos que requieren iteración condicional

**Puntos clave:**
- Siempre asegurar que la condición eventualmente sea `False`
- Usar `break` para salir prematuramente del bucle
- Usar `continue` para saltar a la siguiente iteración
- El bloque `else` se ejecuta si el bucle termina normalmente
- Considerar `for` cuando se conozca el número de iteraciones

---

[⬅️ Anterior: Condicionales](condicionales.md) | [Inicio](../index.md) | [Siguiente: Bucle for ➡️](bucle-for.md)