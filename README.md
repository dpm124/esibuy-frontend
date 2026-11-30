# 🛍️ esiBuy Frontend · Aplicación Web SPA

[![Angular](https://img.shields.io/badge/Angular-18%2B-DD0031.svg)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue.svg)](https://www.typescriptlang.org/)
[![Hosting](https://img.shields.io/badge/Hosting-Firebase%20Hosting-FFA611.svg)](https://firebase.google.com/)
[![Quality](https://img.shields.io/badge/Quality-SonarQube-4E9BCD.svg)](https://www.sonarqube.org/)

Aplicación web Single Page Application (SPA) para la plataforma de comercio electrónico **esiBuy**, desarrollada bajo metodología ágil **Scrum** en la **Escuela Superior de Informática (UCLM)**.

---

## 🏛️ Contexto Académico y Metodología

Este proyecto integra de forma práctica las competencias de 4 asignaturas oficiales del Grado en Ingeniería Informática (UCLM - ESI):

* 🛡️ **Seguridad del Software:** Protección contra inyección XSS, manejo seguro de sesiones mediante cookies HttpOnly, formularios con validaciones reactivas estrictas y soporte de autenticación en dos factores (2FA).
* 📊 **Calidad de Sistemas:** Análisis estático de código con **SonarQube** (`sonar-project.properties`), resolución sistemática de *code smells*, fallos de accesibilidad y suite de pruebas unitarias.
* 🎯 **Gestión de Proyectos:** Trabajo ágil en **Scrum** organizado en 3 Sprints, historias de usuario (HDUs), estimación en *Story Points* y ceremonias de equipo.
* ⚙️ **Procesos Software:** Despliegue continuo configurado para **Firebase Hosting** (`firebase.json`) y control de versiones por ramas de funcionalidad.

### Dinámica de Sprints y Ecosistema de Repositorios

* **Sprints 1 y 2 (Desarrollo inicial en equipo):**
  * 🖥️ **Frontend:** [dpm124/esibuy-frontend](https://github.com/dpm124/esibuy-frontend) *(este repositorio)*.
  * ⚙️ **Backend:** [dpm124/esibuy-backend](https://github.com/dpm124/esibuy-backend) (Spring Boot + MongoDB + Azure Pipelines).
* **Sprint 3 (Mantenimiento de Software Heredado):**
  * 🔄 **Mantenimiento y Auditoría:** [dpm124/esibuy-legacy-maintenance](https://github.com/dpm124/esibuy-legacy-maintenance) (Traspaso de base de código entre equipos de desarrollo para simular un escenario corporativo de mantenimiento preventivo, correctivo y evolutivo).

---

## 👥 Equipo de Desarrollo (Sprints 1 y 2)

* Diego Palomino Moreno ([@dpm124](https://github.com/dpm124))
* Alberto Rosa Ramírez ([@Berto845](https://github.com/Berto845))
* Vanesa García López ([@vanesaagl04](https://github.com/vanesaagl04))
* Inés de la Granja ([@iinees8](https://github.com/iinees8))
* Jorge Rodríguez Turrillo ([@jorgeRT00](https://github.com/jorgeRT00))
* Gonzalo López ([@ByGurixD095](https://github.com/ByGurixD095))

---

## 🚀 Funcionalidades Principales

* **Experiencia de Usuario en Comercio Electrónico:**
  * Catálogo de productos interactivo con filtros por categoría, ordenación y buscador reactivo.
  * Vista de detalle de producto con galería de imágenes servidas desde CDN (Cloudinary).
  * Carrito de la compra dinámico con actualización en tiempo real de unidades y subtotales.
  * Gestión de listas de deseos (*wishlists*) y productos favoritos.
  * Sistema de valoración y reseñas con puntuaciones numéricas.
* **Autenticación y Perfil:**
  * Flujo completo de registro, inicio de sesión y recuperación de contraseña.
  * Pantalla de verificación de segundo factor (2FA).
  * Panel de gestión de perfil, direcciones y métodos de pago.
* **Panel de Administración:**
  * Moderación de artículos, gestión de categorías y administración de usuarios.

---

## 🛠️ Stack Tecnológico

* **Framework:** Angular (Componentes reactivos y servicios modulares)
* **Lenguaje:** TypeScript
* **Estilos:** CSS3 responsive adaptable a escritorio y dispositivos móviles
* **Alojamiento:** Firebase Hosting (`firebase.json`, `.firebaserc`)
* **Calidad de Código:** SonarQube Scanner

---

## ⚙️ Puesta en Marcha en Local

### Prerrequisitos

* Node.js (v18 o superior)
* npm (v9 o superior)

### Instalación y Ejecución

```bash
# 1. Instalar dependencias del proyecto
npm install

# 2. Iniciar servidor de desarrollo en local (puerto 4200)
npm start
```

La aplicación estará accesible en `http://localhost:4200/`.

### Ejecutar Pruebas Unitarias

```bash
npm test
```
