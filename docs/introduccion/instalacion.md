# 1.2 Instalación y Configuración

## Introducción

Antes de comenzar a programar en Python, es necesario instalar el intérprete de Python y configurar adecuadamente el entorno de desarrollo. Esta sección proporciona instrucciones detalladas para la instalación en los principales sistemas operativos.

## Verificar Instalación Existente

Antes de proceder con la instalación, verifique si Python ya está instalado en su sistema:

### Windows

Abra el símbolo del sistema (cmd) y ejecute:

```bash
python --version
```

o

```bash
python3 --version
```

### macOS y Linux

Abra la terminal y ejecute:

```bash
python3 --version
```

Si aparece la versión de Python (por ejemplo, `Python 3.11.5`), el programa ya está instalado.

## Instalación en Windows

### Método 1: Instalador Oficial (Recomendado)

1. **Descargar el instalador**
   - Visite [python.org/downloads](https://www.python.org/downloads/)
   - Descargue la última versión estable para Windows

2. **Ejecutar el instalador**
   - Haga doble clic en el archivo descargado
   - **IMPORTANTE**: Marque la opción "Add Python to PATH"
   - Seleccione "Install Now" para instalación rápida o "Customize installation" para opciones avanzadas

3. **Verificar la instalación**
   ```bash
   python --version
   pip --version
   ```

### Método 2: Microsoft Store

1. Abra la Microsoft Store
2. Busque "Python"
3. Seleccione la versión más reciente
4. Haga clic en "Obtener" o "Instalar"

!!! tip "Recomendación"
    El instalador oficial ofrece más control sobre la configuración, mientras que Microsoft Store facilita las actualizaciones automáticas.

## Instalación en macOS

### Método 1: Instalador Oficial

1. **Descargar el instalador**
   - Visite [python.org/downloads](https://www.python.org/downloads/)
   - Descargue la última versión para macOS

2. **Ejecutar el instalador**
   - Abra el archivo .pkg descargado
   - Siga las instrucciones del asistente de instalación

3. **Verificar la instalación**
   ```bash
   python3 --version
   pip3 --version
   ```

### Método 2: Homebrew (Recomendado para desarrolladores)

Si tiene Homebrew instalado:

```bash
brew install python3
```

Verificar:

```bash
python3 --version
pip3 --version
```

## Instalación en Linux

### Ubuntu/Debian

Python 3 suele venir preinstalado. Si necesita instalarlo o actualizarlo:

```bash
sudo apt update
sudo apt install python3 python3-pip
```

### Fedora

```bash
sudo dnf install python3 python3-pip
```

### Arch Linux

```bash
sudo pacman -S python python-pip
```

### Verificación

```bash
python3 --version
pip3 --version
```

## Configuración del PATH

El PATH es una variable de entorno que indica al sistema operativo dónde buscar los ejecutables.

### Windows

Si no marcó "Add Python to PATH" durante la instalación:

1. Busque "Variables de entorno" en el menú de inicio
2. Haga clic en "Variables de entorno"
3. En "Variables del sistema", busque "Path"
4. Agregue la ruta de instalación de Python (ejemplo: `C:\Users\TuUsuario\AppData\Local\Programs\Python\Python311`)

### macOS/Linux

Agregue esta línea a `~/.bashrc` o `~/.zshrc`:

```bash
export PATH="/usr/local/bin/python3:$PATH"
```

Recargue la configuración:

```bash
source ~/.bashrc
# o
source ~/.zshrc
```

## pip: Gestor de Paquetes de Python

### ¿Qué es pip?

pip es el gestor de paquetes estándar de Python que permite instalar y gestionar bibliotecas de terceros.

### Verificar pip

```bash
pip --version
# o en algunos sistemas
pip3 --version
```

### Actualizar pip

#### Windows

```bash
python -m pip install --upgrade pip
```

#### macOS/Linux

```bash
python3 -m pip install --upgrade pip
```

### Comandos Básicos de pip

```bash
# Instalar un paquete
pip install nombre_paquete

# Instalar una versión específica
pip install nombre_paquete==1.0.0

# Actualizar un paquete
pip install --upgrade nombre_paquete

# Desinstalar un paquete
pip uninstall nombre_paquete

# Listar paquetes instalados
pip list

# Buscar paquetes
pip search nombre_paquete
```

## Entornos Virtuales

### ¿Qué es un Entorno Virtual?

Un entorno virtual es un espacio aislado que permite tener diferentes versiones de paquetes para distintos proyectos.

### Ventajas de los Entornos Virtuales

- Aislamiento de dependencias entre proyectos
- Evita conflictos de versiones
- Facilita la reproducibilidad del proyecto
- Mantiene limpia la instalación global de Python

### Crear un Entorno Virtual

#### Windows

```bash
# Crear entorno virtual
python -m venv nombre_entorno

# Activar entorno virtual
nombre_entorno\Scripts\activate

# Desactivar
deactivate
```

#### macOS/Linux

```bash
# Crear entorno virtual
python3 -m venv nombre_entorno

# Activar entorno virtual
source nombre_entorno/bin/activate

# Desactivar
deactivate
```

### Ejemplo Práctico

```bash
# Crear un entorno para un proyecto
python -m venv mi_proyecto_env

# Activar el entorno
# Windows: mi_proyecto_env\Scripts\activate
# macOS/Linux: source mi_proyecto_env/bin/activate

# Instalar paquetes en el entorno
pip install requests pandas

# Guardar dependencias
pip freeze > requirements.txt

# Instalar desde requirements.txt
pip install -r requirements.txt
```

## Configuración del Intérprete

### Ejecutar Python en Modo Interactivo

```bash
python
# o
python3
```

Salir del modo interactivo:

```python
exit()
# o presionar Ctrl+D (Linux/macOS) o Ctrl+Z (Windows)
```

### Ejecutar un Script Python

```bash
python nombre_script.py
# o
python3 nombre_script.py
```

## Verificación de la Instalación Completa

Cree un archivo de prueba `test.py` con el siguiente contenido:

```python
import sys

print(f"Python versión: {sys.version}")
print(f"Ruta del ejecutable: {sys.executable}")
print("\n¡Instalación correcta!")
```

Ejecute el script:

```bash
python test.py
```

Si ve la información de versión y el mensaje de confirmación, la instalación es correcta.

## Solución de Problemas Comunes

### Python no se reconoce como comando

**Problema**: El sistema no encuentra el comando `python`.

**Solución**:
- Verifique que Python esté en el PATH
- Intente usar `python3` en lugar de `python`
- Reinicie el terminal o el sistema

### Error de permisos en Linux/macOS

**Problema**: Error de permisos al instalar paquetes.

**Solución**:
- Use entornos virtuales (recomendado)
- O use `--user`: `pip install --user nombre_paquete`

### Múltiples versiones de Python instaladas

**Problema**: Confusión entre versiones.

**Solución**:
- Use comandos específicos: `python3.11`, `pip3.11`
- Configure alias en el shell
- Use entornos virtuales

## Herramientas Adicionales Recomendadas

### pyenv (Gestor de Versiones de Python)

Permite instalar y cambiar entre múltiples versiones de Python:

```bash
# Instalar pyenv (macOS/Linux)
curl https://pyenv.run | bash

# Listar versiones disponibles
pyenv install --list

# Instalar una versión específica
pyenv install 3.11.5

# Establecer versión global
pyenv global 3.11.5
```

### virtualenvwrapper

Extensión de virtualenv que facilita la gestión de entornos virtuales.

## Conclusión

Ha completado la instalación y configuración básica de Python en su sistema. Ahora dispone de:

- Intérprete de Python funcional
- Gestor de paquetes pip
- Conocimientos sobre entornos virtuales
- Herramientas para gestionar dependencias

En la siguiente sección, crearemos y ejecutaremos nuestro primer programa en Python.

---

**Anterior**: [1.1 ¿Qué es Python?](que-es-python.md) | **Siguiente**: [1.3 Tu Primer Programa](primer-programa.md)
