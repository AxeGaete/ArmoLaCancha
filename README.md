# ⚽ ArmoLaCancha

**Plataforma web para organizar partidos de fútbol amateur y conectar jugadores.**

[![Java](https://img.shields.io/badge/Java-25-orange)](https://www.oracle.com/java/)
[![Spring](https://img.shields.io/badge/Spring-6.2.19-green)](https://spring.io/)
[![Hibernate](https://img.shields.io/badge/Hibernate-6.6.54-lightgrey)](https://hibernate.org/)
[![MySQL](https://img.shields.io/badge/MySQL-Compatible-blue)](https://www.mysql.com/)
[![Deploy](https://img.shields.io/badge/Deploy-Render-purple)](https://render.com/)

---

## 🌐 Demo online

**Aplicación:** https://armolacancha.onrender.com

**Código fuente:** https://github.com/AxeGaete/ArmoLaCancha

ArmoLaCancha es una aplicación web diseñada para simplificar la organización de partidos de fútbol amateur. Permite conectar jugadores, crear encuentros, gestionar inscripciones y formar equipos de manera organizada.

El objetivo es centralizar en una misma plataforma las tareas necesarias para organizar un partido, evitando procesos manuales y facilitando la participación de los jugadores.

## ✨ Funcionalidades principales

- Registro e inicio de sesión de usuarios.
- Creación y administración de partidos.
- Búsqueda y filtrado de encuentros disponibles.
- Inscripción y baja de jugadores.
- Gestión de cupos y disponibilidad de canchas.
- Partidos públicos y privados mediante códigos de acceso.
- Organización y balanceo automático de equipos.
- Asignación de capitanes.
- Sistema de amistades e invitaciones.
- Notificaciones para los jugadores.
- Perfiles con historial de partidos.
- Estadísticas individuales y por encuentro.
- Resultados y rankings de jugadores.
- Validaciones de reglas de negocio.

## 🛠️ Tecnologías utilizadas

### Backend
- Java 25
- Spring Framework 6
- Spring MVC
- Hibernate ORM
- Jakarta Servlet API
- Maven

### Frontend
- HTML5
- CSS3
- JavaScript
- Thymeleaf
- Bootstrap 5

### Base de datos
- MySQL
- TiDB Cloud

### Testing y calidad de código
- JUnit
- Mockito
- Hamcrest
- Playwright
- JaCoCo
- PMD
- CPD
- Checkstyle
- ESLint
- Prettier

### Herramientas e infraestructura
- Git y GitHub
- GitHub Actions
- Docker
- Jetty
- Render

## 🏗️ Arquitectura

La aplicación utiliza una arquitectura basada en MVC (Model - View - Controller), con separación de responsabilidades entre las distintas capas.

```text
                 Usuario
                    |
                    v
               Presentación
                    |
                    v
                Controller
                    |
                    v
                 Service
                    |
                    v
               Repository
                    |
                    v
                 Hibernate
                    |
                    v
                Base de datos
```

Esta organización permite mantener separadas la interfaz, la lógica de negocio y la persistencia de datos, facilitando el mantenimiento y la evolución del sistema.

## 🚀 Despliegue

La aplicación se encuentra desplegada en Render y utiliza TiDB Cloud como servicio de base de datos compatible con MySQL.

La configuración de conexión se realiza mediante variables de entorno para evitar exponer credenciales dentro del código fuente.

Variables necesarias:

```env
DB_HOST=
DB_PORT=
DB_NAME=
DB_USER=
DB_PASSWORD=
```

## 💻 Ejecución local

### Requisitos

- Java 25
- Maven 3.9 o superior
- MySQL
- Git

### Clonar el repositorio

```bash
git clone https://github.com/AxeGaete/ArmoLaCancha.git
```

Ingresar al directorio:

```bash
cd ArmoLaCancha
```

Configurar las variables de entorno correspondientes a la base de datos.

### Ejecutar la aplicación

```bash
mvn clean jetty:run
```

Luego ingresar desde el navegador a:

```text
http://localhost:8080/spring
```

## 🧪 Pruebas

Para ejecutar las pruebas automatizadas:

```bash
mvn test
```

Para ejecutar el proceso completo de verificación:

```bash
mvn clean verify
```

---

## 🎯 Objetivo del proyecto

ArmoLaCancha busca ofrecer una solución digital para una problemática cotidiana: organizar partidos de fútbol, encontrar jugadores y formar equipos de manera sencilla.

El desarrollo permitió trabajar con programación orientada a objetos, arquitectura MVC, persistencia de datos, desarrollo frontend y backend, testing, control de versiones y despliegue de aplicaciones en la nube.

---

**ArmoLaCancha — Organizá el partido y salí a jugar. ⚽**
