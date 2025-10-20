# 1.4 Editores y IDEs

## Introducción

Un entorno de desarrollo adecuado es fundamental para programar de manera eficiente. En esta sección analizaremos las diferentes opciones disponibles para escribir código Python, desde editores de texto simples hasta entornos de desarrollo integrados (IDEs) completos.

## Diferencia entre Editor de Texto e IDE

### Editor de Texto

Un editor de texto es una aplicación ligera diseñada principalmente para escribir y editar código.

**Características:**
- Ligero y rápido
- Resaltado de sintaxis
- Autocompletado básico
- Extensible mediante plugins

**Ventajas:**
- Menor consumo de recursos
- Inicio rápido
- Flexibilidad y personalización

**Desventajas:**
- Requiere configuración adicional
- Funcionalidades limitadas sin extensiones

### IDE (Entorno de Desarrollo Integrado)

Un IDE es una aplicación completa que incluye editor, debugger, herramientas de construcción y más.

**Características:**
- Editor avanzado
- Depurador integrado
- Terminal integrada
- Gestión de proyectos
- Control de versiones
- Refactorización de código

**Ventajas:**
- Todo en una sola aplicación
- Funcionalidades avanzadas listas para usar
- Productividad inmediata

**Desventajas:**
- Mayor consumo de recursos
- Curva de aprendizaje más pronunciada
- Puede ser excesivo para proyectos simples

## Editores de Texto Recomendados

### Visual Studio Code (VS Code)

**Descripción**: Editor de código gratuito desarrollado por Microsoft, extremadamente popular en la comunidad de desarrolladores.

**Características Destacadas:**
- Multiplataforma (Windows, macOS, Linux)
- Extensiones para Python muy completas
- IntelliSense (autocompletado inteligente)
- Depurador integrado
- Terminal integrada
- Control de versiones Git integrado
- Jupyter Notebooks integrados

**Instalación:**

1. Descargar de [code.visualstudio.com](https://code.visualstudio.com/)
2. Ejecutar el instalador
3. Instalar la extensión de Python:
   - Abrir VS Code
   - Ir a Extensiones (Ctrl+Shift+X)
   - Buscar "Python" (Microsoft)
   - Hacer clic en "Instalar"

**Configuración Recomendada:**

Extensiones esenciales:
- Python (Microsoft)
- Pylance (Microsoft)
- Python Indent
- autoDocstring
- GitLens

**Uso Básico:**

```python
# Crear un nuevo archivo: Ctrl+N
# Guardar como .py: Ctrl+S
# Ejecutar: Ctrl+F5 o botón "Run Python File"

print("Hola desde VS Code")
```

**Ventajas:**
- Gratuito y de código abierto
- Muy ligero comparado con IDEs completos
- Gran ecosistema de extensiones
- Actualizaciones frecuentes
- Excelente para múltiples lenguajes

**Desventajas:**
- Requiere configuración inicial
- Puede ser abrumador para principiantes

---

### Sublime Text

**Descripción**: Editor de texto sofisticado para código, HTML y prosa.

**Características Destacadas:**
- Extremadamente rápido
- Interfaz minimalista
- Múltiples cursores
- Paleta de comandos
- Personalización extensa

**Instalación:**

1. Descargar de [sublimetext.com](https://www.sublimetext.com/)
2. Ejecutar el instalador
3. Instalar Package Control para gestionar paquetes

**Configuración para Python:**

Paquetes recomendados:
- Anaconda (autocompletado y linting)
- SublimeLinter
- Python PEP8 Autoformat

**Ventajas:**
- Muy rápido y responsivo
- Interfaz limpia
- Altamente personalizable

**Desventajas:**
- Licencia de pago (aunque se puede usar gratis)
- Menos intuitivo para principiantes

---

### Atom

**Descripción**: Editor de texto de código abierto desarrollado por GitHub.

**Características Destacadas:**
- Totalmente gratuito
- Muy personalizable
- Integración con Git y GitHub
- Paquetes para Python

**Instalación:**

1. Descargar de [atom.io](https://atom.io/)
2. Ejecutar el instalador
3. Instalar paquetes para Python

**Paquetes Recomendados:**
- atom-ide-ui
- ide-python
- autocomplete-python
- linter-flake8

**Ventajas:**
- Completamente gratuito
- Interfaz moderna
- Gran comunidad

**Desventajas:**
- Más lento que VS Code o Sublime
- Alto consumo de memoria

---

### Notepad++ (Solo Windows)

**Descripción**: Editor de texto gratuito y ligero para Windows.

**Características Destacadas:**
- Muy ligero
- Resaltado de sintaxis para múltiples lenguajes
- Gratuito y de código abierto

**Instalación:**

1. Descargar de [notepad-plus-plus.org](https://notepad-plus-plus.org/)
2. Ejecutar el instalador

**Ventajas:**
- Extremadamente ligero
- Inicio instantáneo
- Simple de usar

**Desventajas:**
- Solo Windows
- Funcionalidades básicas
- No tiene soporte avanzado para Python

## IDEs Especializados para Python

### PyCharm

**Descripción**: IDE profesional desarrollado por JetBrains, específicamente diseñado para Python.

**Versiones:**
- **Community Edition**: Gratuita, ideal para aprendizaje
- **Professional Edition**: De pago, con características avanzadas para desarrollo web

**Características Destacadas:**
- Autocompletado inteligente
- Depurador visual potente
- Refactorización avanzada
- Soporte para frameworks (Django, Flask)
- Análisis de código en tiempo real
- Gestión de entornos virtuales
- Jupyter Notebooks integrados (Professional)

**Instalación:**

1. Descargar de [jetbrains.com/pycharm](https://www.jetbrains.com/pycharm/)
2. Ejecutar el instalador
3. Seleccionar Community Edition o Professional
4. Configurar el intérprete de Python

**Crear un Proyecto:**

1. File → New Project
2. Seleccionar ubicación
3. Configurar entorno virtual
4. Crear archivo Python: Right-click → New → Python File

**Ventajas:**
- Herramientas profesionales completas
- Excelente para proyectos grandes
- Depurador muy potente
- Soporte para frameworks web

**Desventajas:**
- Consume bastantes recursos
- Tiempo de inicio más lento
- Puede ser excesivo para scripts simples
- Versión Professional es de pago

---

### Spyder

**Descripción**: IDE científico para Python, similar a MATLAB o RStudio.

**Características Destacadas:**
- Diseñado para ciencia de datos
- Editor con análisis de código
- Explorador de variables
- Consola IPython integrada
- Visor de documentación
- Gráficos integrados

**Instalación:**

Viene incluido con Anaconda, o instalar con:

```bash
pip install spyder
```

**Ventajas:**
- Ideal para científicos e ingenieros
- Interfaz familiar para usuarios de MATLAB
- Excelente para análisis de datos
- Explorador de variables muy útil

**Desventajas:**
- No ideal para desarrollo web
- Interfaz puede parecer anticuada
- Menos flexible que otros IDEs

---

### IDLE

**Descripción**: IDE que viene incluido con Python.

**Características Destacadas:**
- Incluido en la instalación de Python
- Shell interactivo
- Editor básico
- Depurador simple

**Uso:**

```bash
# Iniciar IDLE
python -m idlelib
```

**Ventajas:**
- No requiere instalación adicional
- Muy simple
- Ideal para principiantes absolutos

**Desventajas:**
- Funcionalidades muy limitadas
- Interfaz básica
- No recomendado para proyectos reales

## Entornos Online (Sin Instalación)

### Replit

**URL**: [replit.com](https://replit.com/)

**Características:**
- Entorno completo en el navegador
- Colaboración en tiempo real
- Hosting gratuito
- Múltiples lenguajes

**Ventajas:**
- Sin instalación necesaria
- Accesible desde cualquier dispositivo
- Compartir proyectos fácilmente

**Desventajas:**
- Requiere conexión a Internet
- Limitaciones en recursos
- Menos potente que IDEs locales

---

### Google Colab

**URL**: [colab.research.google.com](https://colab.research.google.com/)

**Características:**
- Jupyter Notebooks en la nube
- GPU gratuita para machine learning
- Integración con Google Drive
- Bibliotecas preinstaladas

**Ventajas:**
- Ideal para ciencia de datos y ML
- Recursos computacionales gratuitos
- Fácil compartir notebooks

**Desventajas:**
- Solo notebooks, no scripts tradicionales
- Sesiones tienen tiempo límite
- Requiere cuenta de Google

---

### Python Anywhere

**URL**: [pythonanywhere.com](https://www.pythonanywhere.com/)

**Características:**
- Hosting de aplicaciones Python
- Consola Python en el navegador
- Plan gratuito disponible

## Jupyter Notebooks

**Descripción**: Aplicación web para crear documentos que contienen código ejecutable, ecuaciones, visualizaciones y texto narrativo.

**Instalación:**

```bash
pip install jupyter
```

**Iniciar Jupyter:**

```bash
jupyter notebook
```

**Características:**
- Ejecución de código por celdas
- Integración de markdown y código
- Visualizaciones inline
- Exportar a múltiples formatos

**Ventajas:**
- Ideal para análisis de datos
- Documentación interactiva
- Excelente para aprendizaje
- Compartir análisis fácilmente

**Desventajas:**
- No ideal para aplicaciones tradicionales
- Control de versiones más complejo
- Puede fomentar malas prácticas de programación

## Recomendaciones Según Nivel y Propósito

### Para Principiantes Absolutos

**Recomendación**: IDLE o Visual Studio Code

- IDLE para experimentación básica
- VS Code con extensión Python para proyectos serios

### Para Estudiantes

**Recomendación**: Visual Studio Code o PyCharm Community

- VS Code: versátil para múltiples lenguajes
- PyCharm Community: enfoque específico en Python

### Para Ciencia de Datos

**Recomendación**: Jupyter Notebooks + VS Code o Spyder

- Jupyter para análisis interactivo
- VS Code con extensión Jupyter
- Spyder si se prefiere interfaz tipo MATLAB

### Para Desarrollo Web

**Recomendación**: PyCharm Professional o VS Code

- PyCharm Professional: soporte completo para Django/Flask
- VS Code con extensiones apropiadas

### Para Desarrollo Profesional

**Recomendación**: PyCharm Professional o VS Code

- PyCharm para proyectos Python exclusivos
- VS Code para proyectos multi-lenguaje

## Configuración Básica Recomendada

### Visual Studio Code

```json
{
    "python.linting.enabled": true,
    "python.linting.pylintEnabled": true,
    "python.formatting.provider": "black",
    "editor.formatOnSave": true,
    "python.analysis.typeCheckingMode": "basic"
}
```

### PyCharm

1. File → Settings (Ctrl+Alt+S)
2. Editor → Code Style → Python
3. Configurar PEP 8
4. Editor → Inspections → Python

## Atajos de Teclado Esenciales

### Visual Studio Code

| Acción | Atajo |
|--------|-------|
| Ejecutar archivo | Ctrl+F5 |
| Ejecutar selección | Shift+Enter |
| Comentar/descomentar | Ctrl+/ |
| Buscar | Ctrl+F |
| Reemplazar | Ctrl+H |
| Terminal | Ctrl+` |

### PyCharm

| Acción | Atajo |
|--------|-------|
| Ejecutar | Shift+F10 |
| Depurar | Shift+F9 |
| Comentar/descomentar | Ctrl+/ |
| Refactorizar | Ctrl+Alt+Shift+T |
| Buscar | Ctrl+F |
| Terminal | Alt+F12 |

## Conclusión

La elección del editor o IDE depende de sus necesidades específicas, nivel de experiencia y tipo de proyectos:

- **Principiantes**: VS Code o IDLE
- **Estudiantes**: VS Code o PyCharm Community
- **Ciencia de Datos**: Jupyter + VS Code o Spyder
- **Desarrollo Profesional**: PyCharm o VS Code

No existe una única opción correcta. Se recomienda probar varios entornos y seleccionar el que mejor se adapte a su flujo de trabajo. Muchos programadores utilizan diferentes herramientas para diferentes tipos de proyectos.

---

**Anterior**: [1.3 Tu Primer Programa](primer-programa.md) | **Siguiente**: [Módulo 2 - Fundamentos Básicos](../fundamentos/variables-tipos.md)
