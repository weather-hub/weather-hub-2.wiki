# Definición e implementación de procesos del proyecto

En el proyecto **Weather-Hub-2** se han definido e implementado de forma explícita los procesos asociados a las distintas áreas clave del desarrollo, alineados con los principios de **Evolución y Gestión de la Configuración** y con el modelo **EGC flow** visto en la asignatura.

---

## Proceso de gestión de código y configuración

El proyecto sigue un modelo de uso de repositorios basado en **EGC flow**, con dos ramas persistentes y claramente diferenciadas:

- **`trunk`**  
  Rama de integración continua y entorno de preproducción. En ella se integran de forma frecuente las distintas partes funcionales de cada *Work Item*, permitiendo una evolución incremental y controlada del sistema.

- **`main`**  
  Rama de producción. Solo recibe cambios cuando un *Work Item* está completamente terminado, validado y listo para su entrega.

El desarrollo se realiza mediante **ramas de feature por tarea**, nunca por persona.  
Las ramas se crean a partir de `trunk` y se eliminan una vez integradas.

Los *merges* internos no se realizan mediante *pull requests*, salvo en casos justificados de integración entre equipos, como la coordinación con **Weather-Hub-1**.

Este modelo garantiza la **trazabilidad**, la **estabilidad del código** y la coherencia con el enfoque de **integración continua**.

---

## Proceso de integración continua y construcción

El proyecto dispone de un **servidor de integración continua** conectado al repositorio, que se ejecuta automáticamente ante cada cambio tanto en `trunk` como en `main`.

El *pipeline* de CI incluye:

- Validación del formato y calidad del código mediante **linting**, **Black** e **isort**.
- Verificación del historial de commits mediante **conventional commits**, asegurando consistencia y trazabilidad semántica de los cambios.
- Ejecución de **tests automáticos** con **pytest** y **Rosemary**, garantizando la correcta integración de las funcionalidades desarrolladas.

Estos procesos permiten detectar errores de forma temprana y asegurar que el código integrado cumple los estándares definidos por el equipo.

---

## Proceso de versionado y gestión de entregas

Las entregas se gestionan mediante **versionado semántico**, asociado a la rama `main`.  
Cada versión estable del sistema se etiqueta con un **tag** y se documenta en un **changelog**, que recoge de forma estructurada los cambios introducidos en cada *release*.

Este proceso proporciona una visión clara de la evolución del proyecto y facilita la identificación de las versiones estables desplegadas.

---

## Proceso de despliegue

El sistema se despliega en tres entornos diferenciados:

- **Entorno local**, para desarrollo y pruebas iniciales.
- **Entorno contenerizado con Docker**, garantizando la reproducibilidad y coherencia del entorno.
- **Entorno remoto en Render**, accesible para validación y evaluación.

Los despliegues están disponibles tanto para `trunk` (preproducción) como para `main` (producción), lo que permite verificar de forma continua el estado del sistema en condiciones reales.

---

## Proceso de gestión de incidencias y trabajo

La gestión del trabajo y de las incidencias se realiza mediante un **tablero Kanban** en **GitHub Projects**, donde los *Work Items* se organizan por estados y se gestionan de forma visual y trazable.

Cada *Work Item* representa una **unidad funcional del proyecto**, pudiendo dividirse en partes más pequeñas que se integran progresivamente en `trunk` hasta su finalización completa.
