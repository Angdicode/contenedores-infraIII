# AUTOMATIZACION DE DESPLIEGUE DE CONTENEDORES

**Curso:** Infraestructura III  
**Programa:** Ingeniería Telemática  
**Estudiante:** Angela Camila Quitiaquez Diaz A00395494
**Universidad Icesi**

---

## 📋 Descripción

Actividad práctica de creación y despliegue de contenedores Docker. Se implementaron dos contenedores: una base de datos MariaDB y un servidor web Apache para la materia de infraestructura III.

---

## 📁 Estructura del proyecto

```
apache-icesi/
├── Dockerfile       # Imagen del servidor web Apache
├── index.html       # Página web servida por Apache
└── README.md        # Archivo github
```

---

## 🔧 Instalación de Docker (RHEL/Fedora)

### 1. Agregar el repositorio oficial de Docker

```bash
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
```

### 2. Instalar Docker CE y sus dependencias

```bash
sudo dnf install -y docker-ce docker-ce-cli containerd.io
```

### 3. Iniciar el servicio y habilitarlo en el arranque

```bash
sudo systemctl start docker
sudo systemctl enable docker
sudo systemctl status docker
```

### 4. Agregar el usuario al grupo docker 

```bash
sudo usermod -aG docker $USER
```

### 5. Verificar la instalación

```bash
docker --version
```

---

## 🗄️ Parte 1 — Contenedor MariaDB

### Descargar la imagen

```bash
docker pull mariadb:latest
```

### Crear el contenedor

```bash
docker run -d \
  --name mysql-icesi \
  -e MYSQL_ROOT_PASSWORD=icesi2023 \
  -e MYSQL_DATABASE=Market \
  -e MYSQL_USER=aquitiaquez \
  -e MYSQL_PASSWORD=mysql277 \
  mariadb:latest
```

### Conectarse al contenedor y crear la tabla

```bash
docker exec -it mysql-icesi mariadb -u root -picesi2023
```
### Configuración de la tabla products

```sql
USE Market;

CREATE TABLE products (
  id   INT(12)      NOT NULL,
  name VARCHAR(255),
  code VARCHAR(255),
  PRIMARY KEY (id)
);

### Inserción de los elementos en la base de datos

INSERT INTO products VALUES (1, 'Laptop DELL', 'TECH001');
INSERT INTO products VALUES (2, 'Mouse inalambrico', 'TECH002');
INSERT INTO products VALUES (3, 'Teclado mecanico', 'TECH003');
INSERT INTO products VALUES (4, 'Monitor', 'TECH004');

SELECT * FROM products;
```

### ¿Es persistente por defecto?

> **NO.** Por defecto los datos se pierden al eliminar el contenedor.

### Crear el contenedor con persistencia (volumen)

```bash
docker run -d \
  --name mysql-icesi \
  -e MYSQL_ROOT_PASSWORD=icesi2023 \
  -e MYSQL_DATABASE=Market \
  -e MYSQL_USER=aquitiaquez \
  -e MYSQL_PASSWORD=mysql277 \
  -v mysql-data:/var/lib/mysql \
  mariadb:latest
```

> ✅ El flag `-v mysql-data:/var/lib/mysql` monta un volumen externo. Los datos se conservan aunque el contenedor sea eliminado.

---

## 🌐 Parte 2 — Contenedor Apache

### Dockerfile

```dockerfile
FROM ubuntu/apache2:latest
COPY index.html /var/www/html/
EXPOSE 80
```

### Construir y ejecutar

```bash
# Ir al directorio del proyecto
cd apache-icesi

# Construir la imagen
docker build -t apache-icesi .

# Ejecutar el contenedor mapeando puerto 8080 → 80
docker run -d \
  --name apache-icesi \
  -p 8080:80 \
  apache-icesi

# Verificar respuesta HTTP
curl http://localhost:8080
```

---

## ☁️ Parte 3 — Imagen en DockerHub

### 1. Iniciar sesión en DockerHub

```bash
docker login
```

### 2. Etiquetar la imagen con el formato usuario/nombre:tag

```bash
docker tag apache-icesi angdi24/apache-icesi:v1
```

### 3. Subir la imagen

```bash
docker push angdi24/apache-icesi:v1
```

### Descargar y usar la imagen directamente

```bash
docker pull angdi24/apache-icesi:v1
```

---

## 🛠️ Requisitos

- Sistema operativo RHEL / Fedora
- [Docker CE](https://docs.docker.com/engine/install/) instalado
- Cuenta en [DockerHub](https://hub.docker.com/)

## 📎 Resources
- https://www.youtube.com/watch?v=Q1-gnKUacVo
- https://repositorio.sena.edu.co/bitstream/handle/11404/7325/Immplementacion_de_servicios_con_la_tecnologia.pdf?sequence=1&isAllowed=y
