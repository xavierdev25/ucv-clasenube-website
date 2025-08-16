# 🎓 ClaseNube UCV

## 📖 Descripción

**ClaseNube UCV** es una plataforma educativa web desarrollada en PHP que facilita la gestión de cursos universitarios, permitiendo a estudiantes, profesores y administradores interactuar de manera eficiente en un entorno virtual de aprendizaje.

La plataforma ofrece un sistema completo de gestión académica con funcionalidades como registro de usuarios, gestión de cursos, recursos educativos, transmisiones en vivo y un chatbot inteligente para asistencia.

## ✨ Características Principales

### 👥 Roles de Usuario

- **Estudiantes**: Acceso a cursos, recursos educativos, perfil personal
- **Profesores**: Gestión de cursos, transmisiones en vivo, recursos
- **Administradores**: Gestión completa del sistema, usuarios y cursos

### 🎯 Funcionalidades

- 🔐 Sistema de autenticación y autorización
- 📚 Gestión de cursos y materiales educativos
- 🎥 Transmisiones en vivo para clases virtuales
- 🤖 Chatbot inteligente con Dialogflow
- 📊 Reportes y estadísticas
- 👤 Gestión de perfiles de usuario
- 📁 Sistema de archivos y recursos
- 📧 Notificaciones por email (PHPMailer)

## 🛠️ Tecnologías Utilizadas

- **Backend**: PHP 7.4+
- **Base de Datos**: MySQL
- **Frontend**: HTML5, CSS3, JavaScript
- **Framework CSS**: Bootstrap 4
- **Chatbot**: Dialogflow
- **Email**: PHPMailer
- **Servidor**: Apache (XAMPP recomendado)

## 📋 Requisitos Previos

- PHP 7.4 o superior
- MySQL 5.7 o superior
- Apache Web Server
- XAMPP (recomendado para desarrollo local)
- Navegador web moderno

## 🚀 Instalación

### 1. Clonar el Repositorio

```bash
git clone https://github.com/ucv-renacyt/ucv-clasenube.git
cd clasenube-ucv
```

### 2. Configurar el Servidor Web

1. Copia todos los archivos a tu directorio web (ej: `htdocs` en XAMPP)
2. Asegúrate de que Apache y MySQL estén ejecutándose

### 3. Configurar la Base de Datos

1. Crea una nueva base de datos llamada `clasenube_db`
2. Importa el archivo SQL de la base de datos (si existe)
3. Modifica la configuración en `Scripts/Config.php`:
   ```php
   $host = "localhost";
   $user = "tu_usuario";
   $password = "tu_contraseña";
   $database = "clasenube_db";
   ```

### 4. Configurar Permisos

```bash
chmod 755 uploads/
chmod 755 uploads/materiales/
chmod 755 uploads/Documentos/
chmod 755 uploads/videos/
```

### 5. Configurar PHPMailer (Opcional)

Si deseas usar el sistema de emails:

1. Configura las credenciales SMTP en los archivos de PHPMailer
2. Asegúrate de que la extensión `php_openssl` esté habilitada

## 📁 Estructura del Proyecto

```
ClaseNube/
├── html/                    # Archivos principales de la aplicación
│   ├── Admin/              # Panel de administración
│   ├── Profesor/           # Panel de profesores
│   ├── index.php           # Página principal
│   ├── login.html          # Login de estudiantes
│   ├── loginAdmin.html     # Login de administradores
│   └── loginProfe.html     # Login de profesores
├── Scripts/                # Lógica de backend
│   ├── Admin_Scripts/      # Scripts específicos de admin
│   ├── Alumno_Scripts/     # Scripts específicos de estudiantes
│   ├── Script_Profesor/    # Scripts específicos de profesores
│   ├── Config.php          # Configuración de base de datos
│   └── auth.php            # Autenticación
├── Styles/                 # Archivos CSS
├── uploads/                # Archivos subidos por usuarios
│   ├── materiales/         # Materiales educativos
│   ├── Documentos/         # Documentos
│   └── videos/             # Videos
├── PHPMailer/              # Librería para envío de emails
├── Icon/                   # Iconos y recursos gráficos
└── .gitignore             # Archivos ignorados por Git
```

## 🎮 Uso

### Acceso al Sistema

1. Abre tu navegador y ve a `http://localhost/clasenube-ucv/html/`
2. Selecciona el tipo de usuario:
   - **Estudiantes**: `login.html`
   - **Profesores**: `loginProfe.html`
   - **Administradores**: `loginAdmin.html`

### Funcionalidades por Rol

#### 👨‍🎓 Estudiantes

- Ver cursos asignados
- Acceder a recursos educativos
- Gestionar perfil personal
- Interactuar con el chatbot

#### 👨‍🏫 Profesores

- Crear y gestionar cursos
- Subir recursos educativos
- Realizar transmisiones en vivo
- Ver reportes de estudiantes

#### 👨‍💼 Administradores

- Gestionar usuarios (estudiantes y profesores)
- Crear y asignar cursos
- Gestionar recursos del sistema
- Ver reportes generales

## 🔧 Configuración del Chatbot

El proyecto incluye un chatbot integrado con Dialogflow:

- Agent ID: `7526d9c7-1a5a-45b8-aa9c-f8208e3b4ff7`
- Idioma: Español
- Configurado en `html/index.php`

## 📝 Notas de Desarrollo

- El proyecto utiliza sesiones PHP para la autenticación
- Los archivos de configuración sensibles están en `.gitignore`
- Se recomienda usar HTTPS en producción
- Los archivos de uploads están protegidos contra acceso directo

---
