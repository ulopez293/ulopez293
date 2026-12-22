<div align="center">

# ⚛︎ 🦀 Hola, soy Ubaldo López

**Desarrollador full stack · Rust, React y Next.js · Fundador de [Vindle Studio](https://vindlestudio.com)**

[![Vindle Studio](https://img.shields.io/badge/Vindle%20Studio-vindlestudio.com-c9a227?style=for-the-badge&logo=firefoxbrowser&logoColor=white)](https://vindlestudio.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ubaldo%20López-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ubaldo-lopez-87bb85160/)
[![Facebook](https://img.shields.io/badge/Facebook-Vindle%20Studio-1877f2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/vindlestudio)

</div>

Escribo código limpio, escalable y pensado para el rendimiento. Trabajo con clientes en plataformas web y, en paralelo, desarrollo videojuegos bajo mi propio estudio.

<a href="https://vindlestudio.com"><img src="https://vindlestudio.com/static/og-image.jpg" alt="Conjurion: estrategia por turnos de fantasía oscura" width="100%" /></a>

**Conjurion** es un juego de estrategia por turnos y cartas coleccionables de fantasía oscura que desarrollo en solitario en **Vindle Studio**. Armas un mazo de runas (campeones, hechizos, reliquias y equipo), las invocas sobre un tablero táctico y luchas por controlar las fuentes de poder hasta derribar el santuario rival.

- ⚔️ **Más de 1 600 campeones** repartidos en 8 facciones, cada uno con sus habilidades.
- 🃏 **Mazos iniciales temáticos** por facción y un editor para armar los tuyos.
- 📜 **Campaña con historia**, diálogos y escenas ilustradas.
- 🤖 **IA rival** para entrenar, y modo en línea contra otros jugadores.
- 🇪🇸 Totalmente en español.

**Hecho con:** Rust 🦀 (motor propio sobre macroquad), servidor en Axum + Tokio con PostgreSQL.

👉 **Descárgalo gratis (beta abierta) en [vindlestudio.com](https://vindlestudio.com)**

## 🛡️ Rusticida, mi antivirus en Rust

<a href="https://ulopez293.github.io/rusticida/"><img src="https://ulopez293.github.io/rusticida/ventana.png" alt="Ventana de Rusticida en Windows" width="100%" /></a>

**Rusticida** es un antimalware gratuito para **Windows**, en Rust, y para **Android**, en Kotlin. Analiza el equipo, vigila en segundo plano y aísla lo malicioso en cuarentena.

- 🔎 **Detección por capas:** firmas, reglas YARA, heurística y comportamiento de los programas.
- 🕵️ **Busca programas espía** y los rastros que dejan los de uso policial, en el PC y en el teléfono.
- 💬 **Explica cada detección:** qué es el fichero, de dónde salió y si es el original de su autor.
- 🐀 **Busca troyanos de control remoto**, código inyectado en memoria y cifrado masivo típico del ransomware.
- 🧩 **Revisa navegadores, Docker y código fuente** con trampas ocultas.
- 🔄 **Se actualiza solo** con versiones firmadas.

**Hecho con:** Rust 🦀, YARA-X, Tauri y Kotlin.

👉 **Beta gratuita para Windows y Android en [ulopez293.github.io/rusticida](https://ulopez293.github.io/rusticida/)**

## 🐉 RuxOS, mi sistema operativo en Rust

<a href="https://ulopez293.github.io/RuxOS/"><img src="https://ulopez293.github.io/RuxOS/banner.png" alt="RuxOS: blindado desde el kernel, con kernel propio escrito desde cero en Rust" width="100%" /></a>

**RuxOS** es un sistema operativo con **kernel propio, escrito desde cero en Rust**: no está basado en Linux. Arranca en PCs con BIOS o UEFI, en una máquina virtual o desde una USB. Su meta: **ser más seguro y más rápido que Linux**.

- 🛡️ **8/8 ataques bloqueados:** trae programas que atacan al propio sistema (leer el kernel, inyectar código, colgar el equipo...) y el kernel los detiene todos.
- 🧩 **Programas aislados:** cada uno corre en modo usuario con su propia memoria, que se borra al terminar.
- 🧱 **Protecciones de CPU desde el arranque:** NX, WP, SMEP, SMAP y UMIP, con W^X en todo el sistema.
- 🔐 **Cuentas protegidas:** contraseñas con PBKDF2-HMAC-SHA256, sin contraseñas de fábrica y con bloqueo contra fuerza bruta.
- 👮 **Roles y auditoría:** las órdenes de administrador piden la contraseña otra vez y todo queda registrado.
- 🐧 **Ejecuta programas de Linux sin ser Linux:** herramientas de consola como `wc`, `cat` o `base64`, con una capa de compatibilidad propia.
- ✍️ **Multitarea, archivos cifrados y programas firmados** con Ed25519.
- 🖥️ **Escritorio propio:** ventanas, ratón, siete aplicaciones y teclado en español.
- 🤖 **Red y Claude con permisos:** el asistente puede actuar en el sistema, pero cada acción la apruebas tú.
- 💼 **RuxOS Trabajo:** otra edición, sobre Ubuntu (con Linux), con Teams, VS Code, Claude, WorkSpaces y Docker.
- 🗺️ **Próximamente:** actualizaciones firmadas del sistema, USB e integración con Rusticida.

**Hecho con:** Rust 🦀, `no_std`, x86_64, kernel propio.

👉 **Versión alfa gratuita en [ulopez293.github.io/RuxOS](https://ulopez293.github.io/RuxOS/)**

## 🚀 Sobre mí
- 💻 Trabajo con **Rust, React, Next.js y TypeScript**.
- 🎨 Me gusta usar **Tailwind CSS** para estilos rápidos y mantenibles.
- 🛠️ Prefiero herramientas que optimicen mi flujo de trabajo, como **ESLint, Prettier y Turborepo**.
- 📦 Uso **Prisma** para manejar bases de datos y **tRPC** para comunicación eficiente entre frontend y backend.
- 🔥 Creo en el desarrollo basado en la experiencia del usuario y la accesibilidad.
- 📚 Me apasiona aprender y compartir conocimientos con la comunidad.

## 🛠️ Tech Stack
- **Frontend:** React, Next.js, Tailwind CSS, ShadCN/UI
- **Backend:** Node.js, Deno, Oak, Express, tRPC, Axum, Tokio, Serde, Fiber
- **Videojuegos:** Rust, macroquad
- **Base de Datos:** PostgreSQL, Prisma, PlanetScale, SQLx, SeaORM, Prisma Go Client
- **Herramientas:** Git, Vercel, Railway, Shuttle rs, Zod, ESLint, Prettier

## 🌎 Proyectos y plataformas
- 🎮 [Vindle Studio · Conjurion](https://vindlestudio.com)
- 🛡️ [Rusticida](https://ulopez293.github.io/rusticida/): antivirus para Windows y Android
- 🐉 [RuxOS](https://ulopez293.github.io/RuxOS/): sistema operativo con kernel propio escrito en Rust
- 🌐 [Gestor de Despachos](https://gestordespachosfrontac.onrender.com)
- 🌐 [Curanextgen](https://curanextgen.com)
- 🌐 [Liderly](https://liderly.com/)
- 🌐 [PeerMentoring](https://pm.tecmilab.com.mx)
- 🌐 [SoyTutor](https://soytutor.io/)
- 🌐 [Ople Veracruz](https://srcl.oplever.org.mx)
- 🌐 [Inteligencia EDUCA](https://campus.cever.edu.mx/login)
- 🌐 [Jurista Servicios Legales](https://jurista.vercel.app/)
- 🌐 [Gestion de Despachos Jurista](https://despacho.ijurista.com/)

## 📜 Encuéntrame en
- 🎮 [Vindle Studio](https://vindlestudio.com): mi estudio de videojuegos
- 📘 [Facebook de Vindle Studio](https://www.facebook.com/vindlestudio)
- 💼 [LinkedIn](https://www.linkedin.com/in/ubaldo-lopez-87bb85160/)

Siempre estoy abierto a colaborar en proyectos interesantes. 🚀

## 💻 Apoya mi trabajo
Si te gusta lo que hago y quieres apoyarme, puedes hacer una donación aquí:

[![Donar con PayPal](https://img.shields.io/badge/Donar%20con-PayPal-0070ba?style=for-the-badge&logo=paypal)](https://www.paypal.com/paypalme/ulopez293/100MXN)
