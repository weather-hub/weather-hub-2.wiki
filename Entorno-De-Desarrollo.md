
## Herramientas y Versiones Base

Independientemente del método de virtualización elegido, el proyecto depende de las siguientes versiones base para su correcto funcionamiento en sistemas **Ubuntu 22.04 LTS** o superior:

| Componente   | Versión Recomendada | Función                                                       |
| :----------- | :------------------ | :------------------------------------------------------------ |
| **Python** | 3.12+               | Lenguaje de programación principal.                           |
| **MariaDB** | 10.6+               | Base de datos relacional.                                     |
| **Flask** | 3.x                 | Framework web (Backend).                                      |
| **Rosemary** | Custom CLI          | Herramienta propia de gestión del ciclo de vida del proyecto. |

---

## Script de Instalación Automática (Opcional)

Para agilizar la puesta en marcha, existe un script interactivo que orquesta la instalación y despliegue local de cualquiera de los tres métodos siguientes.

```bash
./weather_hub_manager.sh
````

*Nota: Se recomienda leer los apartados siguientes para comprender en profundidad la arquitectura y los pasos técnicos que el script realiza.*

-----

## Método A: Instalación Manual (Nativa)

## Método B: Instalación con Docker