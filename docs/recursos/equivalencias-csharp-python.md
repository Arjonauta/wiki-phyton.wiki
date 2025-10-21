# Tabla de Equivalencias entre C# y Python para Programadores .NET

Esta tabla muestra ejemplos de sintaxis y conceptos comunes en C# y su equivalente en Python, orientado a programadores con experiencia en .NET que desean aprender Python.

| Concepto                | C#                                              | Python                                   |
|-------------------------|------------------------------------------------|-------------------------------------------|
| Declaración de variable | `int x = 5;`                                    | `x = 5`                                   |
| Cadena de texto         | `string s = "hola";`                           | `s = "hola"`                             |
| Concatenación           | `string s = a + b;`                             | `s = a + b`                               |
| Interpolación           | `$"Hola {nombre}"`                              | `f"Hola {nombre}"`                       |
| Comentario línea        | `// comentario`                                 | `# comentario`                            |
| Comentario bloque       | `/* comentario */`                              | `'''comentario'''` o `"""comentario"""` |
| If                      | `if (x > 0) { ... }`                            | `if x > 0:`                               |
| Else                    | `else { ... }`                                  | `else:`                                   |
| Else if                 | `else if (x < 0) { ... }`                       | `elif x < 0:`                             |
| For                     | `for (int i=0; i<5; i++) { ... }`               | `for i in range(5):`                      |
| While                   | `while (x < 10) { ... }`                        | `while x < 10:`                           |
| Función                 | `int Suma(int a, int b) { return a + b; }`      | `def suma(a, b):\n    return a + b`      |
| Clase                   | `class Persona { ... }`                         | `class Persona:`                          |
| Instanciar objeto       | `var p = new Persona();`                        | `p = Persona()`                           |
| Propiedad/atributo      | `p.Nombre = "Ana";`                            | `p.nombre = "Ana"`                       |
| Lista/Array             | `int[] arr = new int[3];`                       | `arr = [0, 0, 0]`                         |
| Añadir a lista          | `lista.Add(5);`                                 | `lista.append(5)`                         |
| Diccionario             | `var d = new Dictionary<string, int>();`        | `d = {}`                                  |
| Añadir a diccionario    | `d["clave"] = 1;`                               | `d["clave"] = 1`                         |
| Null/Nulo               | `null`                                          | `None`                                    |
| True/False              | `true` / `false`                                | `True` / `False`                          |
| Try/Catch               | `try { ... } catch (Exception e) { ... }`       | `try: `<br>`  ...`<br>`except Exception as e:` |
| Importar módulo         | `using System.Text;`                            | `import sys`                              |
| Salida por consola      | `Console.WriteLine("Hola");`                   | `print("Hola")`                          |

> **Nota:** Python no requiere punto y coma al final de línea ni declaración de tipo de variable.

---

Esta tabla cubre los conceptos básicos. Para más detalles, consulta la documentación oficial de Python y C#.
