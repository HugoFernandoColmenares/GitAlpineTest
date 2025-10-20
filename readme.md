# 🧩 Instalación de Git en Alpine Linux (Docker)

**Evidencia:** GA7-220501096-AA1-EV04  
**Actividad:** Instalación y configuración de herramienta de versionamiento (Local / Web)  
**Autor:** [hcolmenares](https://github.com/hcolmenares)

---

## 📖 Descripción

Este proyecto contiene una guía paso a paso para instalar y configurar **Git** dentro de un contenedor **Docker** que ejecuta **Alpine Linux**, como parte del componente formativo **Integración continua** del SENA.

La página principal (`index.html`) explica de forma estructurada el proceso de instalación, verificación y configuración básica de Git, integrando estilos con **TailwindCSS**.

---

## 🧱 Estructura del proyecto

```

├── index.html   # Página principal
├── style.css    # Estilos personalizados
└── README.md    # Información del proyecto

````

---

## 🚀 Cómo visualizar el proyecto

1. Clona el repositorio:
   ```bash
   git clone https://github.com/hcolmenares/git-installation-alpine.git
````

2. Abre el archivo `index.html` en tu navegador.

---

## 🐳 Comandos básicos usados

```bash
docker run -it --name alpine-git alpine:latest sh
apk update
apk add git
git --version
git config --global user.name "hcolmenares"
git config --global user.email "tu-correo@ejemplo.com"
```

---

## 📬 Contacto

Autor: [hcolmenares](https://github.com/hcolmenares)
Proyecto educativo para el SENA - 2025