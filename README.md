# 🧠 EduLAMP

## 📌 Descripción

**EduLAMP** es un proyecto cliente-servidor basado en la pila **LAMP (Linux, Apache, MySQL, PHP)**.  
Su objetivo es crear una plataforma web educativa donde los alumnos de un centro puedan iniciar sesión, acceder a materiales de sus asignaturas y consultar sus calificaciones.  
El sistema está inspirado en **Moodle**, pero adaptado al centro y gestionado localmente.

## 🎯 Objetivo del proyecto

Implementar y configurar un entorno **LAMP** funcional en un servidor Ubuntu para alojar una aplicación web educativa personalizada.  
El proyecto busca ofrecer:
- Acceso seguro mediante usuario y contraseña.  
- Recursos y materiales organizados por asignatura.  
- Visualización de calificaciones individuales.  
- Panel de administración para profesores y mantenimiento.

## 🧱 Estructura del proyecto

### 🖥️ Entorno

| Elemento | Descripción |
|-----------|-------------|
| **Servidor (Ubuntu Server)** | Ejecuta Apache, MySQL, PHP, DNS y DHCP. IP: `10.16.5.10` |
| **Cliente (Ubuntu Desktop)** | Accede a la web desde el navegador. IP: `10.16.5.20` |
| **Dominio local** | `edulamp.org` |
| **Modo de red** | NAT |

### 🗂️ Directorios principales

/var/www/proyecto/
│
├── public/ # Archivos visibles por el navegador
│ ├── index.php # Página principal (login)
│ ├── dashboard.php # Panel de usuario
│ ├── css/ # Estilos
│ ├── js/ # Scripts
│ └── img/ # Imágenes
│
├── config/ # Configuración
│ └── db.php # Conexión a base de datos
│
└── sql/
└── edulamp_db.sql # Script SQL de la base de datos

## 🧩 Modelo de base de datos

Tablas principales:
- `usuarios` → datos de login y roles  
- `alumnos` → información académica  
- `profesores` → docentes y departamentos  
- `asignaturas` → materias del curso  
- `recursos` → materiales de clase  
- `calificaciones` → notas y evaluaciones  

> Diseño realizado en **MySQL Workbench**.

## 🧰 Tecnologías utilizadas

- **VirtualBox**
- **Ubuntu Server / Desktop**
- **Apache2**
- **MySQL / phpMyAdmin / Workbench**
- **PHP 8.x**
- **HTML5 / CSS3 / JavaScript**
- **bind9 / isc-dhcp-server**
- **Visual Studio Code**

## 🚀 Instalación básica

### 1️⃣ Instalación de LAMP

sudo apt update && sudo apt upgrade -y
sudo apt install apache2 mysql-server php libapache2-mod-php php-mysql -y

### 2️⃣ Configurar Apache

sudo mkdir -p /var/www/proyecto
sudo chown -R $USER:www-data /var/www/proyecto

Archivo del sitio (/etc/apache2/sites-available/edulamp.conf):

<VirtualHost *:80>
    ServerName edulamp.org
    DocumentRoot /var/www/proyecto/public
    <Directory /var/www/proyecto/public>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>

### 3️⃣ Base de datos

CREATE DATABASE edulamp_db;
CREATE USER 'edulamp_user'@'%' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON edulamp_db.* TO 'edulamp_user'@'%';
FLUSH PRIVILEGES;

## 🔒 Seguridad

Acceso HTTPS con certificado SSL (autofirmado).

Contraseñas encriptadas con password_hash().

Usuario MySQL con privilegios limitados.

Backups regulares y aislamiento por NAT.

## 🧭 Fases del proyecto

Planificación e investigación.

Análisis y diseño (ER y estructura).

Implementación en Ubuntu Server.

Pruebas funcionales desde cliente.

Despliegue y mantenimiento.

## 📚 Módulos del ciclo formativo

Servicios en Red

Redes

Aplicaciones Web

Lenguaje de Marcas

Sistemas Operativos

Bases de Datos

## 👨‍💻 Autor

Proyecto: EduLAMP
Desarrollado por: Miguel Castro Arias
Año: 2025-2026

## Enlaces:
- https://edulamp.atlassian.net/jira/core/projects/ED/board?filter=&groupBy=status&atlOrigin=eyJpIjoiZTJkNmVkYjAwYzE2NGEyNjk0YjhmOTA4NmEyOGNlY2MiLCJwIjoiaiJ9
