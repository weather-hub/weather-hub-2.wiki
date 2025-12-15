
## Herramientas y Versiones Base

Independientemente del método de virtualización elegido, el proyecto depende de las siguientes versiones base para su correcto funcionamiento en sistemas **Ubuntu 22.04 LTS** o superior:

| Componente   | Versión Recomendada | Función                                                       |
| :----------- | :------------------ | :------------------------------------------------------------ |
| **Python** | 3.12+               | Lenguaje de programación principal.                           |
| **MariaDB** | 10.6+               | Base de datos relacional.                                     |
| **Flask** | 3.1.1                 | Framework web (Backend).                                      |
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

Este método ofrece el mayor rendimiento al ejecutarse directamente sobre el hardware del host, pero requiere una configuración más minuciosa de los servicios del sistema.

### 1. Preparación del Sistema

Actualiza los índices del sistema e instala las herramientas necesarias para entornos virtuales Python.

```bash
sudo apt update -y && sudo apt upgrade -y
sudo apt install python3.12-venv -y
```

### 2. Clonado del Repositorio

> **¿Eres estudiante de la asignatura EGC?**
> Recuerda clonar tu *fork* propio derivado del repositorio de la asignatura para realizar las prácticas, en lugar del oficial `weather-hub`.

```bash
# Opción Estudiantes (Recomendada para prácticas)
git clone git@github.com:[TU_USUARIO]/weather-hub-2.git
cd weather-hub-2

# Opción Oficial (Solo referencia)
# git clone https://github.com/weather-hub/weather-hub-2
# cd weather-hub-2
```

### 3. Configuración de la Base de Datos (MariaDB)

**3.1. Instalación del servicio**

Si ya tienes MariaDB instalado (ej. en la VM de la asignatura), salta al paso de configuración.

```bash
sudo apt install mariadb-server -y
sudo systemctl start mariadb
```

**3.2. Configuración de seguridad**

Ejecuta el script de seguridad y responde con los valores recomendados a continuación:

```bash
sudo mysql_secure_installation
```

* **Enter current password for root:** *(Presiona Intro para ninguna)*
* **Switch to unix_socket authentication:** `Y`
* **Change the root password?:** `Y`
    * *New password:* `weatherhubdb_root_password`
    * *Re-enter:* `weatherhubdb_root_password`
* **Remove anonymous users?:** `Y`
* **Disallow root login remotely?:** `Y`
* **Remove test database?:** `Y`
* **Reload privilege tables now?:** `Y`

**3.3. Creación de Bases de Datos y Usuarios**

Accede a la consola de MariaDB (`sudo mysql -u root -p`) usando la contraseña que acabas de definir y ejecuta:

```sql
CREATE DATABASE weatherhubdb;
CREATE DATABASE weatherhubdb_test;
CREATE USER 'weatherhubdb_user'@'localhost' IDENTIFIED BY 'weatherhubdb_password';
GRANT ALL PRIVILEGES ON weatherhubdb.* TO 'weatherhubdb_user'@'localhost';
GRANT ALL PRIVILEGES ON weatherhubdb_test.* TO 'weatherhubdb_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### 4. Configuración del Entorno de la Aplicación

**4.1. Variables de Entorno**

Copia la plantilla base para generar tu archivo de configuración local:

```bash
cp .env.local.example .env
```

> **📝 Personalización de credenciales:**
> 
> El archivo `.env` contiene credenciales por defecto que coinciden con las del paso 3.3:
> - `MARIADB_USER=weatherhub_user`
> - `MARIADB_PASSWORD=weatherhub_pass`
> - `MARIADB_DATABASE=weatherhubdb`
> - `MARIADB_ROOT_PASSWORD=weatherhub_root_password`
>

**4.2. Ignorar módulo Webhook**

El módulo `webhook` solo es necesario en producción/Docker. Para evitar errores en local, lo excluimos de la carga inicial:

```bash
echo "webhook" > .moduleignore
```

### 5. Dependencias Python y Rosemary

Creamos el entorno virtual, actualizamos `pip` e instalamos el proyecto en **modo editable**. Esto último es crucial para que los cambios en la herramienta CLI **Rosemary** se apliquen sin reinstalar.

```bash
python3.12 -m venv venv
source venv/bin/activate

pip install --upgrade pip
pip install -r requirements.txt
pip install -e ./
```

*Verificación: Ejecuta `rosemary` en la terminal para ver la lista de comandos disponibles.*

### 6. Ejecución y Despliegue

Aplica las migraciones, puebla la base de datos con datos de prueba (seeds) y levanta el servidor de desarrollo.

```bash
flask db upgrade
rosemary db:seed
flask run --host=0.0.0.0 --reload --debug
```

* **Acceso:** `http://localhost:5000`
* **--host=0.0.0.0:** Permite acceso desde red externa.
* **--reload:** Reinicia el servidor al detectar cambios en el código.
* **--debug:** Muestra errores detallados en el navegador.

---

## Verificación de la Instalación

Si todo funcionó correctamente, deberías poder:

1. Acceder a `http://localhost:5000` en tu navegador
2. Ver la página principal de Weather Hub
3. Iniciar sesión con las credenciales de los usuarios seed

## Solución de Problemas Comunes

### Error de conexión a la base de datos

Verifica que:
- MariaDB esté ejecutándose: `sudo systemctl status mariadb`
- Las credenciales en `.env` coincidan con las configuradas en MariaDB
- El usuario tenga permisos sobre las bases de datos

### Error al ejecutar migraciones

Si `flask db upgrade` falla:
```bash
# Verifica la conexión a la base de datos
mysql -u weatherhubdb_user -p weatherhubdb
```

### El comando `rosemary` no se encuentra

Asegúrate de:
- Tener el entorno virtual activado: `source venv/bin/activate`
- Haber instalado el proyecto en modo editable: `pip install -e ./`

---


# Método B: Instalación con Docker

Docker permite ejecutar la aplicación en un entorno completamente aislado y consistente, similar al entorno de producción, sin necesidad de instalar dependencias directamente en el sistema.

## Requisitos Previos

- **Docker Engine** 20.10+ y **Docker Compose** 2.0+ instalados
- **4 GB de RAM** mínimo (8 GB recomendado)
- **10 GB de espacio en disco** libre

## 1. Instalación de Docker

Si Docker no está instalado en tu sistema Ubuntu 22.04+, ejecuta:

```bash
# Actualizar el sistema
sudo apt update -y

# Instalar dependencias
sudo apt install -y ca-certificates curl gnupg lsb-release

# Agregar la clave GPG oficial de Docker
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Agregar el repositorio de Docker
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Instalar Docker Engine y Docker Compose
sudo apt update -y
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Agregar tu usuario al grupo docker (para no usar sudo)
sudo usermod -aG docker $USER

# Verificar instalación
docker --version
docker compose version
```

> **⚠️ Importante:** Cierra sesión y vuelve a iniciar sesión para que el cambio de grupo tenga efecto.

## 2. Clonado del Repositorio

```bash
# Opción Estudiantes (Recomendada para prácticas)
git clone git@github.com:[TU_USUARIO]/weather-hub-2.git
cd weather-hub-2

# Opción Oficial (Solo referencia)
# git clone https://github.com/weather-hub/weather-hub-2
# cd weather-hub-2
```

## 3. Configuración del Entorno

### 3.1. Variables de Entorno

Crea el archivo `.env` en la raíz del proyecto con la siguiente configuración:

```bash
# Si existe un archivo de ejemplo, cópialo
cp .env.example .env  # Si existe

# O crea el archivo .env manualmente con estas variables mínimas:
```

**Contenido mínimo del `.env`:**

```env
# Configuración de Flask
FLASK_ENV=development
FLASK_APP_NAME="WeatherHub (dev)"
DOMAIN=localhost:5000

# Configuración de Base de Datos
MARIADB_HOSTNAME=db
MARIADB_PORT=3306
MARIADB_DATABASE=weatherhubdb
MARIADB_TEST_DATABASE=weatherhubdb_test
MARIADB_USER=weatherhub_user
MARIADB_PASSWORD=weatherhub_pass
MARIADB_ROOT_PASSWORD=weatherhub_root_password

# Configuración de Correo (Mailtrap para desarrollo)
MAIL_SERVER=sandbox.smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USE_TLS=True
MAIL_USE_SSL=False
MAIL_USERNAME=tu_username_mailtrap
MAIL_PASSWORD=tu_password_mailtrap
MAIL_DEFAULT_SENDER=no-reply@uvlhub.io
MAIL_SUPPRESS_SEND=False

# Otros
USE_FAKE_ZENODO=true
WORKING_DIR=""
```

> **📝 Nota:** Las credenciales de Mailtrap son opcionales. Si no las tienes, puedes dejar esos campos vacíos o usar un servidor SMTP de prueba.

## 4. Inicio con Docker

### 4.1. Método Rápido (Script Automático)

El proyecto incluye un script que automatiza todo el proceso:

```bash
# Dar permisos de ejecución
chmod +x start-docker.sh

# Ejecutar el script
./start-docker.sh
```

El script automáticamente:
- ✅ Verifica que Docker esté instalado
- ✅ Crea el archivo `.env` si no existe
- ✅ Construye y levanta los contenedores
- ✅ Espera a que los servicios estén listos
- ✅ Muestra información de acceso

### 4.2. Método Manual

```bash
# Construir y levantar los contenedores en segundo plano
docker compose -f docker/docker-compose.dev.yml up --build -d

# Ver los logs en tiempo real
docker compose -f docker/docker-compose.dev.yml logs -f

# Verificar el estado de los contenedores
docker compose -f docker/docker-compose.dev.yml ps
```

## 5. Acceso a la Aplicación

Una vez que los contenedores estén corriendo:

- **🌐 Aplicación web:** http://localhost (puerto 80 vía Nginx)
- **🗄️ MariaDB:** `localhost:3307` (puerto externo, evita conflictos con MariaDB local)

> **⏱️ Tiempo estimado:** 2-5 minutos la primera vez (descarga de imágenes y construcción).

## 6. Comandos Útiles de Docker

```bash
# Ver logs de todos los servicios
docker compose -f docker/docker-compose.dev.yml logs -f

# Ver logs de un servicio específico
docker compose -f docker/docker-compose.dev.yml logs -f web
docker compose -f docker/docker-compose.dev.yml logs -f db

# Ver estado de los contenedores
docker compose -f docker/docker-compose.dev.yml ps

# Detener los contenedores
docker compose -f docker/docker-compose.dev.yml down

# Detener y eliminar volúmenes (resetear base de datos)
docker compose -f docker/docker-compose.dev.yml down -v

# Reiniciar un servicio específico
docker compose -f docker/docker-compose.dev.yml restart web

# Acceder a la terminal del contenedor web
docker compose -f docker/docker-compose.dev.yml exec web bash

# Acceder a la consola de MariaDB
docker compose -f docker/docker-compose.dev.yml exec db mariadb -u weatherhub_user -pweatherhub_pass weatherhubdb
```

## 7. Verificación de la Instalación

1. **Verifica que los contenedores estén corriendo:**
   ```bash
   docker compose -f docker/docker-compose.dev.yml ps
   ```
   Todos deben mostrar `Up` en STATUS.

2. **Accede a http://localhost** en tu navegador.

3. **Verifica los logs** para confirmar que no hay errores:
   ```bash
   docker compose -f docker/docker-compose.dev.yml logs web --tail 50
   ```

## Solución de Problemas Comunes

### Error: Puerto 3306 ya en uso

Si tienes MariaDB corriendo localmente, Docker usa el puerto 3307 automáticamente. No es necesario cambiar nada.

### Error: Puerto 80 ya en uso

Detén el servicio que usa el puerto 80:
```bash
sudo systemctl stop apache2  # Si usas Apache
sudo systemctl stop nginx    # Si tienes Nginx local
```

O modifica el puerto en `docker/docker-compose.dev.yml`:
```yaml
ports:
  - "8080:80"  # Cambia 80 por 8080
```

### Error: "Cannot connect to Docker daemon"

Tu usuario necesita estar en el grupo `docker`:
```bash
sudo usermod -aG docker $USER
# Cierra sesión y vuelve a iniciar sesión
```

### Error: "Access denied for user"

Si la base de datos no se inicializa correctamente, borra los volúmenes y reinicia:
```bash
docker compose -f docker/docker-compose.dev.yml down -v
docker compose -f docker/docker-compose.dev.yml up --build -d
```

### Los contenedores se detienen inmediatamente

Revisa los logs para identificar el error:
```bash
docker compose -f docker/docker-compose.dev.yml logs
```

### La aplicación no responde

Espera unos minutos a que termine la inicialización (migraciones, seeds, etc.). Verifica los logs:
```bash
docker compose -f docker/docker-compose.dev.yml logs web -f
```

## Ventajas de Docker

- ✅ **Entorno consistente** entre todos los desarrolladores
- ✅ **No requiere instalar dependencias** en el sistema
- ✅ **Incluye todos los servicios** (Flask, MariaDB, Nginx)
- ✅ **Fácil de resetear** (eliminar y recrear contenedores)
- ✅ **Similar al entorno de producción**

## Desventajas

- ⚠️ **Mayor consumo de recursos** (RAM, CPU)
- ⚠️ **Más lento al iniciar** que el método nativo
- ⚠️ **Requiere Docker instalado**
- ⚠️ **Curva de aprendizaje inicial**

---

**Desarrollado por Weather-Hub-2** 🌍🌦️



**Desarrollado por Weather-Hub-2** 🌍🌦️