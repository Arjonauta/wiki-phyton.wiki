# 2.4 Comentarios

## Introducción

Los comentarios son líneas de texto en el código fuente que el intérprete de Python ignora durante la ejecución. Su propósito principal es documentar el código, explicar su funcionamiento y facilitar su comprensión tanto para otros programadores como para uno mismo en el futuro.

## Importancia de los Comentarios

### ¿Por Qué Usar Comentarios?

1. **Documentación**: Explican qué hace el código y por qué
2. **Mantenibilidad**: Facilitan modificaciones futuras
3. **Colaboración**: Ayudan a otros desarrolladores a entender el código
4. **Depuración**: Permiten desactivar temporalmente bloques de código
5. **Claridad**: Aclaran secciones complejas o algoritmos no obvios

### Código Autoexplicativo vs. Comentarios

```python
# MAL: Comentario obvio
x = x + 1  # incrementar x en 1

# BIEN: Código claro sin necesidad de comentario
contador_visitantes += 1

# BIEN: Comentario que explica el "por qué"
# Agregamos 1 día extra para compensar el procesamiento
dias_entrega = dias_habiles + 1
```

## Tipos de Comentarios

### 1. Comentarios de Una Línea

Se crean usando el símbolo `#`. Todo lo que sigue después del `#` en esa línea es ignorado.

```python
# Este es un comentario de una línea
print("Hola Mundo")

# Los comentarios pueden explicar el código
nombre = "Juan"  # También pueden ir al final de la línea

# Se pueden usar múltiples comentarios
# cada uno en su propia línea
# para explicaciones más extensas
resultado = 10 + 20
```

### 2. Comentarios de Múltiples Líneas

Python no tiene una sintaxis específica para comentarios de múltiples líneas, pero se pueden usar:

#### Opción A: Múltiples `#`

```python
# Este es un comentario
# que abarca múltiples líneas.
# Cada línea comienza con #
# para indicar que es un comentario.
print("Hola")
```

#### Opción B: Strings Multilínea (Docstrings)

```python
"""
Este es un string multilínea.
Aunque técnicamente no es un comentario,
se usa comúnmente con este propósito.
"""
print("Hola")

'''
También se pueden usar
comillas simples triples.
'''
print("Mundo")
```

!!! warning "Importante"
    Los strings multilínea (`"""..."""`) no son técnicamente comentarios, sino strings que no están asignados a ninguna variable. Se ejecutan pero no producen salida. Los comentarios verdaderos usan `#`.

## Docstrings (Cadenas de Documentación)

### ¿Qué son los Docstrings?

Los docstrings son strings especiales que documentan módulos, clases, funciones y métodos. Se colocan inmediatamente después de la definición.

### Docstrings de Función

```python
def calcular_area_rectangulo(base, altura):
    """
    Calcula el área de un rectángulo.
    
    Parámetros:
        base (float): La base del rectángulo
        altura (float): La altura del rectángulo
    
    Retorna:
        float: El área del rectángulo (base * altura)
    """
    return base * altura

# Acceder al docstring
print(calcular_area_rectangulo.__doc__)
```

### Docstrings de Clase

```python
class Persona:
    """
    Representa a una persona con nombre y edad.
    
    Atributos:
        nombre (str): El nombre de la persona
        edad (int): La edad de la persona en años
    """
    
    def __init__(self, nombre, edad):
        """
        Inicializa una nueva instancia de Persona.
        
        Parámetros:
            nombre (str): El nombre de la persona
            edad (int): La edad de la persona
        """
        self.nombre = nombre
        self.edad = edad
```

### Docstrings de Módulo

```python
"""
módulo_matematicas.py

Este módulo contiene funciones matemáticas útiles
para cálculos geométricos y estadísticos.

Autor: Juan Pérez
Fecha: 2025-01-15
Versión: 1.0
"""

def calcular_promedio(numeros):
    """Calcula el promedio de una lista de números."""
    return sum(numeros) / len(numeros)
```

### Formatos de Docstrings

#### Estilo Google

```python
def funcion_ejemplo(param1, param2):
    """
    Resumen breve de la función.
    
    Descripción más detallada de lo que hace la función,
    si es necesario.
    
    Args:
        param1 (int): Descripción del primer parámetro.
        param2 (str): Descripción del segundo parámetro.
    
    Returns:
        bool: Descripción del valor de retorno.
    
    Raises:
        ValueError: Si param1 es negativo.
    
    Example:
        >>> funcion_ejemplo(5, "test")
        True
    """
    pass
```

#### Estilo NumPy

```python
def funcion_ejemplo(param1, param2):
    """
    Resumen breve de la función.
    
    Descripción más detallada.
    
    Parameters
    ----------
    param1 : int
        Descripción del primer parámetro.
    param2 : str
        Descripción del segundo parámetro.
    
    Returns
    -------
    bool
        Descripción del valor de retorno.
    
    Examples
    --------
    >>> funcion_ejemplo(5, "test")
    True
    """
    pass
```

#### Estilo reStructuredText (Sphinx)

```python
def funcion_ejemplo(param1, param2):
    """
    Resumen breve de la función.
    
    :param param1: Descripción del primer parámetro
    :type param1: int
    :param param2: Descripción del segundo parámetro
    :type param2: str
    :return: Descripción del valor de retorno
    :rtype: bool
    :raises ValueError: Si param1 es negativo
    """
    pass
```

## Mejores Prácticas

### 1. Comentar el "Por Qué", No el "Qué"

```python
# MAL: Explica lo obvio
x = x + 1  # suma 1 a x

# BIEN: Explica el propósito
# Incrementar el contador para incluir el registro actual
x = x + 1

# MAL: Redundante
# Crear una lista de números
numeros = [1, 2, 3, 4, 5]

# BIEN: Explica el contexto
# IDs de productos descontinuados para excluir del reporte
ids_excluidos = [1, 2, 3, 4, 5]
```

### 2. Mantener Comentarios Actualizados

```python
# MAL: Comentario desactualizado
# Calcular el precio sin IVA
precio_total = precio_base * 1.21  # Ahora incluye IVA

# BIEN: Comentario correcto
# Calcular el precio con IVA incluido (21%)
precio_total = precio_base * 1.21
```

### 3. Usar Comentarios para Secciones

```python
# ============================================
# CONFIGURACIÓN INICIAL
# ============================================
import os
import sys
from datetime import datetime

# ============================================
# CONSTANTES
# ============================================
PI = 3.141592653589793
GRAVEDAD = 9.81

# ============================================
# FUNCIONES AUXILIARES
# ============================================
def calcular_area():
    pass

# ============================================
# PROGRAMA PRINCIPAL
# ============================================
if __name__ == "__main__":
    print("Iniciando programa...")
```

### 4. Comentarios TODO y FIXME

```python
# TODO: Implementar validación de email
def registrar_usuario(nombre, email):
    pass

# FIXME: Este método falla cuando la lista está vacía
def calcular_promedio(numeros):
    return sum(numeros) / len(numeros)

# HACK: Solución temporal hasta refactorizar el módulo de autenticación
usuario = obtener_usuario_admin()

# NOTE: Este algoritmo asume que los datos están ordenados
def busqueda_binaria(lista, objetivo):
    pass

# WARNING: Esta función modificará la lista original
def ordenar_in_place(lista):
    pass
```

### 5. Comentarios para Algoritmos Complejos

```python
def quicksort(arr):
    """
    Implementa el algoritmo QuickSort para ordenar una lista.
    
    Complejidad temporal: O(n log n) en promedio, O(n²) en el peor caso
    Complejidad espacial: O(log n) por la recursión
    """
    # Caso base: lista vacía o con un solo elemento
    if len(arr) <= 1:
        return arr
    
    # Seleccionar el pivote (elemento del medio)
    pivote = arr[len(arr) // 2]
    
    # Dividir en tres sublistas:
    # - Menores que el pivote
    # - Iguales al pivote
    # - Mayores que el pivote
    menores = [x for x in arr if x < pivote]
    iguales = [x for x in arr if x == pivote]
    mayores = [x for x in arr if x > pivote]
    
    # Recursivamente ordenar las sublistas y combinar
    return quicksort(menores) + iguales + quicksort(mayores)
```

### 6. Comentarios de Cabecera de Archivo

```python
"""
Nombre del archivo: sistema_ventas.py
Descripción: Sistema de gestión de ventas para pequeños comercios
Autor: María García
Email: maria.garcia@empresa.com
Fecha de creación: 2025-01-15
Última modificación: 2025-01-20
Versión: 2.1.0
Licencia: MIT

Dependencias:
    - pandas >= 1.3.0
    - numpy >= 1.21.0

Uso:
    python sistema_ventas.py --modo produccion
"""

import pandas as pd
import numpy as np
```

### 7. Longitud de Línea en Comentarios

Según PEP 8, los comentarios deben limitarse a 72 caracteres por línea.

```python
# MAL: Línea muy larga
# Este es un comentario extremadamente largo que excede el límite recomendado de 72 caracteres y dificulta la lectura del código

# BIEN: Dividido en múltiples líneas
# Este es un comentario que ha sido dividido apropiadamente
# en múltiples líneas para mantener una longitud manejable
# y facilitar la lectura del código
```

## Cuándo NO Usar Comentarios

### 1. Código Autoexplicativo

```python
# MAL: Comentario innecesario
# Obtener el nombre del usuario
nombre_usuario = obtener_nombre_usuario()

# BIEN: El código es claro por sí mismo
nombre_usuario = obtener_nombre_usuario()
```

### 2. Comentarios Obvios

```python
# MAL: Totalmente obvio
i = 0  # establecer i en 0
i = i + 1  # incrementar i

# BIEN: Sin comentarios innecesarios
i = 0
i += 1
```

### 3. Código Comentado (Versioning)

```python
# MAL: Código antiguo comentado
def calcular_total(precio, cantidad):
    # return precio * cantidad  # Versión antigua
    # return precio * cantidad * 0.9  # Con descuento del 10%
    return precio * cantidad * 1.21  # Con IVA

# BIEN: Usar control de versiones (Git)
def calcular_total(precio, cantidad):
    """Calcula el total con IVA incluido."""
    return precio * cantidad * 1.21
```

## Desactivar Código Temporalmente

### Comentar Bloques de Código

```python
# Código activo
print("Inicio del programa")

# # Bloque temporalmente desactivado
# print("Debug: valor de x =", x)
# print("Debug: valor de y =", y)

print("Continuación del programa")
```

### Usando Docstrings para Bloques Grandes

```python
print("Código activo")

"""
# Bloque grande temporalmente desactivado
for i in range(100):
    print(i)
    resultado = calcular_algo(i)
    guardar_resultado(resultado)
"""

print("Más código activo")
```

## Comentarios en Diferentes Contextos

### Comentarios en Expresiones Regulares

```python
import re

# Patrón regex para validar email (puede ser complejo)
# Formato: usuario@dominio.extension
# - Usuario: letras, números, puntos, guiones
# - Dominio: letras, números, guiones
# - Extensión: 2-6 letras
patron_email = r'^[a-zA-Z0-9._-]+@[a-zA-Z0-9-]+\.[a-zA-Z]{2,6}$'
```

### Comentarios en SQL Embebido

```python
# Consulta para obtener usuarios activos de los últimos 30 días
query = """
    SELECT u.id, u.nombre, u.email
    FROM usuarios u
    WHERE u.ultimo_acceso > DATE_SUB(NOW(), INTERVAL 30 DAY)
      AND u.estado = 'activo'
    ORDER BY u.ultimo_acceso DESC
    LIMIT 100
"""
```

### Comentarios en Configuraciones

```python
# Configuración de la base de datos
CONFIG = {
    'host': 'localhost',        # Servidor local en desarrollo
    'puerto': 5432,             # Puerto estándar de PostgreSQL
    'usuario': 'admin',         # Usuario administrador
    'max_conexiones': 10,       # Límite del pool de conexiones
    'timeout': 30,              # Timeout en segundos
    'ssl_requerido': False      # SSL solo en producción
}
```

## Herramientas de Documentación

### Generación Automática con Sphinx

```python
def calcular_factorial(n):
    """
    Calcula el factorial de un número.
    
    El factorial de n (n!) es el producto de todos los enteros
    positivos menores o iguales a n.
    
    :param n: Número entero no negativo
    :type n: int
    :return: Factorial de n
    :rtype: int
    :raises ValueError: Si n es negativo
    
    >>> calcular_factorial(5)
    120
    >>> calcular_factorial(0)
    1
    """
    if n < 0:
        raise ValueError("n debe ser no negativo")
    if n == 0:
        return 1
    return n * calcular_factorial(n - 1)
```

### help() y Docstrings

```python
def saludar(nombre):
    """
    Imprime un saludo personalizado.
    
    Args:
        nombre (str): El nombre de la persona a saludar
    """
    print(f"Hola, {nombre}!")

# Ver la documentación
help(saludar)

# O acceder al docstring directamente
print(saludar.__doc__)
```

## Ejercicios Prácticos

### Ejercicio 1: Documentar Función

Agregue comentarios apropiados a esta función:

```python
def es_primo(numero):
    """
    Determina si un número es primo.
    
    Un número primo es un entero mayor que 1 que solo es
    divisible por 1 y por sí mismo.
    
    Args:
        numero (int): El número a verificar
    
    Returns:
        bool: True si es primo, False en caso contrario
    
    Example:
        >>> es_primo(7)
        True
        >>> es_primo(4)
        False
    """
    # Los números menores o iguales a 1 no son primos
    if numero <= 1:
        return False
    
    # 2 es el único número primo par
    if numero == 2:
        return True
    
    # Los números pares mayores que 2 no son primos
    if numero % 2 == 0:
        return False
    
    # Verificar divisibilidad desde 3 hasta la raíz cuadrada
    # Solo necesitamos verificar números impares
    for i in range(3, int(numero ** 0.5) + 1, 2):
        if numero % i == 0:
            return False
    
    return True
```

### Ejercicio 2: Mejorar Comentarios

Mejore los comentarios de este código:

```python
# ANTES
def c(l):
    # sumar
    s = 0
    # loop
    for n in l:
        s = s + n
    # return
    return s / len(l)

# DESPUÉS
def calcular_promedio(numeros):
    """
    Calcula el promedio aritmético de una lista de números.
    
    Args:
        numeros (list): Lista de números (int o float)
    
    Returns:
        float: El promedio de los números
    
    Raises:
        ZeroDivisionError: Si la lista está vacía
    """
    # Inicializar el acumulador de suma
    suma_total = 0
    
    # Sumar todos los números de la lista
    for numero in numeros:
        suma_total += numero
    
    # Calcular y retornar el promedio
    return suma_total / len(numeros)
```

## Resumen

En este módulo ha aprendido:

- **Tipos de comentarios**: Una línea (`#`) y múltiples líneas
- **Docstrings**: Documentación formal de funciones, clases y módulos
- **Mejores prácticas**: Cuándo y cómo comentar efectivamente
- **Qué evitar**: Comentarios obvios, desactualizados o innecesarios
- **Herramientas**: Formatos estándar y generación de documentación
- **Usos especiales**: TODO, FIXME, comentarios de sección

Los comentarios bien escritos son esenciales para crear código mantenible y profesional. Recuerde: el mejor código es aquel que se explica por sí mismo, y los comentarios deben complementar, no duplicar, lo que el código ya comunica.

---

**Anterior**: [2.3 Entrada y Salida](entrada-salida.md) | **Siguiente**: [Módulo 3 - Estructuras de Control](../control/condicionales.md)
