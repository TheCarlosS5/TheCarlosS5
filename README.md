<h1 align="center">Hola, soy Carlos :D</h1>

<p align="center">
  <strong>Desarrollador de software en formación · ADSO (SENA Regional Huila)</strong><br />
  Sistemas y escritorio en Windows · Herramientas para agentes de IA · Web, Backend y Android<br />
  Huila, Colombia
</p>

<p align="center">
  Flujo de desarrollo asistido con <strong>Claude Code</strong>, <strong>Antigravity CLI</strong> y <strong>Codex</strong>
</p>

<p align="center">
  <a href="https://github.com/TheCarlosS5/ii-windows">ii-windows</a> ·
  <a href="https://github.com/TheCarlosS5/computer-use-for-agy">Ghosthand (MCP)</a> ·
  <a href="https://github.com/TheCarlosS5/KuraStream">KuraStream</a> ·
  <a href="https://github.com/TheCarlosS5/KuraScroll">KuraScroll</a> ·
  <a href="https://github.com/TheCarlosS5/quickshell-windows">Quickshell for Windows</a>
</p>

## Sobre mí

Estudio el **Tecnólogo en Análisis y Desarrollo de Software (ADSO)** en el **SENA Regional Huila**. Empecé por la lógica de programación y el desarrollo web; hoy me enfoco en construir **interfaces y herramientas nativas para Windows**, **utilidades para agentes de IA**, **plataformas multimedia autohospedadas** y **servicios backend contenerizados**.

Me gusta entender cómo funcionan las cosas por debajo, experimentar con tecnologías exigentes y hacer software que realmente uso a diario. Mis proyectos evolucionan de forma continua: prefiero iterar, medir y mejorar antes que dar algo por terminado demasiado pronto.

---

## Proyectos principales

### Sistemas de escritorio e IA en Windows

#### [ii-windows — Illogical Impulse para Windows](https://github.com/TheCarlosS5/ii-windows)
Port **en desarrollo activo** de [Illogical Impulse (end-4/dots-hyprland)](https://github.com/end-4/dots-hyprland) a Windows 11. Ejecuta el QML original adaptado sobre un backend nativo y mi fork de Quickshell para Windows.
- Barra de sistema, dock, lanzador, vista general con miniaturas en vivo y escritorios virtuales.
- Paneles, notificaciones, controles multimedia, widgets y colores dinámicos Material You / Material 3.
- Integración con APIs de Windows y mecanismos de rescate para restaurar el escritorio.

**Stack:** C++, Qt / QML, Quickshell, Win32, PowerShell · [Repositorio](https://github.com/TheCarlosS5/ii-windows) · [Progreso](https://github.com/TheCarlosS5/ii-windows/blob/main/PROGRESS.md)

#### [Ghosthand (`computer-use-for-agy`) — Servidor MCP y CLI para Windows](https://github.com/TheCarlosS5/computer-use-for-agy)
Control nativo del escritorio de Windows para agentes de IA (Antigravity, Claude Code, Codex, VS Code, Cursor y CLI), construido en **Python puro sin dependencias externas**.
- Combina Win32 (`ctypes`), DXGI Desktop Duplication, UI Automation y `Windows.Media.Ocr` nativo.
- Incluye cursor virtual animado, restauración del puntero físico y pausa por intervención humana.

**Stack:** Python (stdlib), Win32, DXGI, UI Automation, MCP · [Repositorio](https://github.com/TheCarlosS5/computer-use-for-agy)

#### [Quickshell for Windows — Fork y backend nativo](https://github.com/TheCarlosS5/quickshell-windows)
Fork no oficial de [Quickshell](https://quickshell.org/) orientado a llevar su infraestructura a Windows (`src/win32`). Es la base técnica de `ii-windows` y aporta soporte para paneles, lista y miniaturas de ventanas, notificaciones, bandeja del sistema, audio, red, Bluetooth y escritorios virtuales.

**Stack:** C++, Qt / QML, CMake, Win32 · [Repositorio](https://github.com/TheCarlosS5/quickshell-windows)

---

### Ecosistema multimedia autohospedado

#### [KuraStream — Streaming de anime y cine](https://github.com/TheCarlosS5/KuraStream)
Plataforma autohospedada para organizar y reproducir bibliotecas personales de anime y películas. Combina cliente web y **aplicación nativa para Android** en desarrollo.
- Reproducción y remux/transcodificación al vuelo con FFmpeg, múltiples pistas de audio y renderizado de subtítulos `.ass`/`.ssa` con libass en WebAssembly.
- **Watch Party** sincronizado en tiempo real mediante Server-Sent Events, perfiles aislados y enriquecimiento de metadatos (AniList / TMDB).

**Stack:** PHP 8.4, JavaScript, Kotlin, Jetpack Compose, MySQL / MariaDB, FFmpeg · [Repositorio](https://github.com/TheCarlosS5/KuraStream)

#### [KuraScroll — Lector de manga, manhwa y webtoon](https://github.com/TheCarlosS5/KuraScroll)
Plataforma hermana de `KuraStream` diseñada bajo presupuestos estrictos de CPU y memoria para ofrecer lectura fluida a 60 FPS incluso en equipos de bajos recursos.
- Interfaz minimalista con HUD flotante, ingesta de archivos, procesamiento de imágenes con Sharp y despliegue en contenedores.

**Stack:** TypeScript, Fastify, React 19, Tailwind CSS, Vite, Sharp, Docker · [Repositorio](https://github.com/TheCarlosS5/KuraScroll)

---

## Otros proyectos: web, arquitectura backend y herramientas

| Proyecto | Descripción | Tecnologías |
| :--- | :--- | :--- |
| [**la-unica**](https://github.com/TheCarlosS5/la-unica) | Sistema web local de clientes, productos, inventario, facturación transaccional y reportes | PHP · MySQL · CSS · JavaScript |
| [**sena-crud-capas**](https://github.com/TheCarlosS5/sena-crud-capas) / [**python-capas**](https://github.com/TheCarlosS5/sena-crud-python-capas) | API REST en arquitectura por capas implementada en paralelo en **Spring Boot** y **Django REST**, con Nginx y modo protegido en Docker | Java 17 · Spring Boot · Python · Django · PostgreSQL · Docker |
| [**tienda-huilense-docker**](https://github.com/TheCarlosS5/tienda-huilense-docker) | Despliegue fullstack multicontenedor con red interna, build multi-etapa y healthchecks | React · Vite · Nginx · Node.js · Express · MySQL · Docker |
| [**proyecto-mercanex**](https://github.com/TheCarlosS5/proyecto-mercanex) | Marketplace SaaS colaborativo para bienes y licencias digitales *(rol: UI/UX y Frontend)* | Laravel 11 · PHP · Tailwind CSS · PostgreSQL |
| [**documentation-powers**](https://github.com/TheCarlosS5/documentation-powers) | Skill reutilizable para crear y auditar documentación técnica sin inventar datos del proyecto | Python · Markdown · AI Skills |

---

## Tecnologías y herramientas

**Sistemas, escritorio y automatización**

<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" height="30" alt="C++" title="C++" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/qt/qt-original.svg" height="30" alt="Qt / QML" title="Qt / QML" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="30" alt="Python" title="Python" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/powershell/powershell-original.svg" height="30" alt="PowerShell" title="PowerShell" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" height="30" alt="Linux" title="Linux" />
</p>

**Web y backend**

<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" height="30" alt="TypeScript" title="TypeScript" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" height="30" alt="JavaScript" title="JavaScript" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" height="30" alt="React" title="React" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vitejs/vitejs-original.svg" height="30" alt="Vite" title="Vite" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tailwindcss/tailwindcss-original.svg" height="30" alt="Tailwind CSS" title="Tailwind CSS" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" height="30" alt="Node.js" title="Node.js" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/php/php-original.svg" height="30" alt="PHP" title="PHP" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/laravel/laravel-original.svg" height="30" alt="Laravel" title="Laravel" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" height="30" alt="Java" title="Java" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/spring/spring-original.svg" height="30" alt="Spring Boot" title="Spring Boot" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/django/django-plain.svg" height="30" alt="Django" title="Django" />
</p>

**Móvil, datos e infraestructura**

<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/kotlin/kotlin-original.svg" height="30" alt="Kotlin" title="Kotlin" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/android/android-original.svg" height="30" alt="Android" title="Android" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jetpackcompose/jetpackcompose-original.svg" height="30" alt="Jetpack Compose" title="Jetpack Compose" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" height="30" alt="PostgreSQL" title="PostgreSQL" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg" height="30" alt="MySQL" title="MySQL" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" height="30" alt="Docker" title="Docker" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nginx/nginx-original.svg" height="30" alt="Nginx" title="Nginx" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" height="30" alt="Git" title="Git" />
</p>

---

## Actividad y contribuciones

<p align="center">
  <img src="https://streak-stats.demolab.com?user=TheCarlosS5&theme=tokyonight&hide_border=true&locale=es" alt="Racha de contribuciones en GitHub" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TheCarlosS5/TheCarlosS5/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/TheCarlosS5/TheCarlosS5/output/snake.svg" />
  <img alt="Animación de contribuciones" src="https://raw.githubusercontent.com/TheCarlosS5/TheCarlosS5/output/snake.svg" />
</picture>

---

<p align="center"><em>Aprender, construir, probar y mejorar. Una versión a la vez.</em></p>
