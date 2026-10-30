# 🚀 VERO Desktop para GNU/Linux: Ejercicio Académico de Portabilidad con IA

[![Plataforma: GNU/Linux x86_64](https://img.shields.io/badge/Plataforma-GNU%2FLinux%20x86__64-323330?logo=linux&logoColor=white)](doc/linux-porting-guide.md)[![Runtime: Electron 32](https://img.shields.io/badge/Runtime-Electron%2032.2.8-47848F?logo=electron&logoColor=white)](doc/build-and-packaging.md)[![Tipo: Caso de Estudio Académico](https://img.shields.io/badge/Tipo-Ejercicio%20Académico%20%7C%20Curso%20Intensivo-blueviolet)](#-contexto-académico-del-proyecto)[![Estado: 100% Funcional](https://img.shields.io/badge/Estado-100%25%20Operativo%20en%20Prerelease-brightgreen)](doc/README.md)[![Protocolo: SRP--6a + WAMP v2](https://img.shields.io/badge/Cripto-SRP--6a%20%2B%20WAMP%20v2-orange)](doc/protocol-specification.md)

Este repositorio contiene los artefactos, bitácoras de ingeniería inversa, código desensamblado y documentación técnica resultantes de un **ejercicio técnico-académico intensivo** enfocado en demostrar la metodología más simple, limpia y moderna para **portar aplicaciones propietarias de Windows a GNU/Linux con asistencia de Inteligencia Artificial**.

Como caso de estudio real se seleccionó el cliente de escritorio oficial de la red social **VERO True Social** (`VERO.exe` v0.20.2651-beta), una aplicación comercial con autenticación criptográfica de conocimiento cero (SRP-6a), sockets en tiempo real (WAMP v2), almacenamiento cifrado en llavero nativo (`keytar`) y mecanismos de detección/bloqueo de plataforma.

El resultado es un **portado 100% nativo para GNU/Linux (x86_64)** empaquetado en formato universal [AppImage](VERO-0.20.2651-x86_64.AppImage), eliminando por completo la necesidad de capas de emulación como Wine y sirviendo de material didáctico para la comunidad de software libre.

---

## 🎯 Contexto Académico del Proyecto

Este proyecto nació en el marco de un **curso intensivo de fin de semana para desarrolladores de software**, diseñado con el propósito de:

1. **Desmitificar la migración de software entre plataformas**: Enseñar a los participantes a identificar rápidamente si un software "para Windows" es realmente binario nativo puro (C++/Win32) o si se trata de una aplicación empaquetada sobre runtimes híbridos modernos (Electron, Chromium, Node.js, CEF, Flutter, etc.).
2. **Utilizar la IA como un agente analítico y copiloto de ingeniería**: Aprovechar modelos de lenguaje avanzados para navegar bases de código ofuscadas y minificadas (Webpack), rastrear protocolos criptográficos complejos, diagnosticar colisiones de IPC (Inter-Process Communication) y generar parches quirúrgicos precisos sin alterar la lógica de negocio.
3. **Fomentar la interoperabilidad y el software libre**: Demostrar cómo los usuarios de GNU/Linux pueden acceder a plataformas modernas respetando los estándares de seguridad de FreeDesktop (`libsecret`, `XDG`, temas oscuros GTK/Chromium Views) y el rendimiento nativo del sistema operativo.

---

## 🧠 Marco Conceptual: Proceso de Portabilidad Asistido por IA

El enfoque didáctico del taller se estructuró en **5 etapas conceptuales** iterativas:

```mermaid
flowchart TD
    A["1. Inspección & Deconstrucción<br/>(Análisis PE32+ & app.asar)"] --> B["2. Aislamiento de Binarios Nativos<br/>(Detección de DLLs en node_modules)"]
    B --> C["3. Sustitución por Equivalentes Linux<br/>(Compilación ELF: keytar + libsecret)"]
    C --> D["4. Diagnóstico de Incompatibilidades con IA<br/>(Depuración de Webpack ofuscado)"]
    D --> E["5. Aplicación de Parches Quirúrgicos<br/>(User-Agent, WAMP, IPC, CSS/Fuentes)"]
    E --> F["6. Reempaquetado & Distribución<br/>(AppImage autónomo x86_64)"]
    
    style A fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#fff
    style B fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#fff
    style C fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#fff
    style D fill:#312e81,stroke:#a855f7,stroke-width:2px,color:#fff
    style E fill:#312e81,stroke:#a855f7,stroke-width:2px,color:#fff
    style F fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#fff
```

### 1. Deconstrucción y Arqueología Binaria
- **El Hallazgo**: Muchas aplicaciones modernas de Windows son ejecutables PE de Electron que envuelven un archivo contenedor `resources/app.asar`.
- **Aislamiento de la lógica vs. plataforma**: Más del 95% del código reside en capas de abstracción web (JavaScript/CSS en V8 y Chromium). Solo los módulos nativos compilados en C/C++ (`.node`) tienen dependencias duras del sistema operativo.
- **Caso VERO**: El único binario nativo Win32 presente era `keytar.node`, encargado de almacenar credenciales en el *Windows Credential Manager*.

### 2. Sustitución de Módulos Nativos de Plataforma
- **El Principio**: En lugar de ejecutar el binario completo bajo emulación (Wine), se extrae el código fuente (`app.asar`) y se sustituyen únicamente las bibliotecas nativas de Windows por binarios nativos ELF compilados para GNU/Linux contra la misma ABI (Node-API / Node v20).
- **Integración con GNU/Linux**: Se reemplazó la DLL de `keytar` por una versión ELF x86-64 vinculada a `libsecret-1.so.0` (`org.freedesktop.secrets`), permitiendo almacenar tokens de sesión de manera segura y determinista en el llavero de Linux (KWallet / GNOME Keyring).

### 3. El Rol Estratégico de la Inteligencia Artificial
La IA actuó como un ingeniero de par de alta velocidad para abordar tareas críticas que usualmente consumen semanas de trabajo manual:
- **Navegación en código ofuscado**: El código fuente original fue compilado con Webpack y protegido con `javascript-obfuscator` (funciones auto-defensivas, tablas de cadenas rotadas y módulos con IDs hexadecimales). La IA permitió localizar los puntos exactos de invocación de APIs, hooks de autenticación y manejadores de sockets sin necesidad de desofuscar todo el paquete.
- **Detección de trampas de runtime**: Identificó colisiones fatales de eventos en Electron (como manejadores IPC duplicados que abortaban silenciosamente el ciclo de vida de la aplicación).
- **Rastreo y especificación de protocolos**: Aceleró la ingeniería inversa del flujo de autenticación SRP-6a (Secure Remote Password) y la sincronización WAMP v2 sobre WebSocket, permitiendo documentar exhaustivamente más de 110 endpoints de la API.

### 4. Neutralización de Bloqueos de Plataforma y Parches de Resiliencia
- **Suplantación de User-Agent y Plataforma**: El API Gateway del servidor rechazaba intencionalmente peticiones desde sistemas Linux con errores engañosos (`HTTP 400 INVALID_CREDENTIALS`). Se implementó un interceptor en el proceso principal de Electron y en el preload script para emular transparentemente el entorno de escritorio de Windows (`navigator.platform = 'Win32'`).
- **Desacoplamiento de Servicios No Críticos**: Se convirtió la conexión WebSocket/WAMP en asíncrona no bloqueante, evitando que fallos transitorios de red en el chat en tiempo real provocaran el cierre de sesión del usuario en la API REST.
- **Transparencia en Depuración**: Se neutralizó un módulo interno de cifrado de logs AES-256-CBC para permitir diagnósticos en texto plano en la consola del sistema.

### 5. Adaptación Visual y Subsistema Gráfico
- **Incrustación de Fuentes Base64**: En Linux, Chromium a menudo presenta bloqueos FOIT (*Flash of Invisible Text*) al resolver fuentes relativas dentro de archivos virtuales `app.asar`. Se inyectaron tipografías e iconos (`DesktopIcons`, `Proxima Nova`) en Base64 Data URIs directamente en el CSS global.
- **Compatibilidad con Chromium Views y GTK**: Se configuró `nativeTheme.themeSource = 'dark'` para habilitar el tema oscuros de Linux, y se integró Fontconfig en el lanzador portable.

---

## 🛠️ Resumen de Parches Técnicos Aplicados

Para los participantes del curso que deseen profundizar en los detalles de implementación, estos fueron los 7 parches centrales documentados en [doc/linux-porting-guide.md](doc/linux-porting-guide.md):

| # | Componente Afectado | Problema Identificado en Linux | Solución Técnica Implementada |
| :---: | :--- | :--- | :--- |
| **1** | [`main.prod.js`](extracted_asar/dist/prod/main.prod.js) | Logs de consola cifrados con AES-256 (`U2FsdGVkX1...`). | Reemplazo del módulo `0x12a9b` por funciones de identidad en texto plano. |
| **2** | [`main.prod.js`](extracted_asar/dist/prod/main.prod.js) | Colisión IPC fatal al duplicar el handler `check-for-updates`. | Eliminación de inyecciones prematuras y desactivación limpia de `AppUpdater`. |
| **3** | [`renderer.prod.js`](extracted_asar/dist/prod/renderer.prod.js) | `WampClient.apiConnect` bloqueaba y abortaba el auto-login si el WebSocket fallaba. | Conversión de la llamada a modo asíncrono no bloqueante con captura de excepciones. |
| **4** | [`renderer.prod.js`](extracted_asar/dist/prod/renderer.prod.js) | Solicitud de recuperación de contraseña congelaba la app en sockets no autenticados. | Redirección externa directa y limpia hacia el portal oficial de soporte web. |
| **5** | [`main.prod.js`](extracted_asar/dist/prod/main.prod.js) / [`preload.prod.js`](extracted_asar/dist/prod/preload.prod.js) | El Gateway bloqueaba conexiones Linux en `/api/auth/challenge` con HTTP 400. | Suplantación de User-Agent oficial de Windows y sobrescritura de `navigator.platform`. |
| **6** | [`renderer.prod.js`](extracted_asar/dist/prod/renderer.prod.js) | `ReferenceError: _0x2df09d is not defined` en el handshake SRP-6a. | Corrección de ámbito en la desestructuración encadenada de variables. |
| **7** | [`styles__global.css`](extracted_asar/dist/prod/styles__global.css) / [`styles__modules.css`](extracted_asar/dist/prod/styles__modules.css) / [`main.prod.js`](extracted_asar/dist/prod/main.prod.js) | Iconos superiores, panel lateral de contactos y menú de sistema secuestrado con opciones en blanco en Linux. | Supresión del menú de aplicación de Electron (`setApplicationMenu(null)`), incrustación síncrona de `DesktopIcons` en Base64 puro y estilos explícitos de alto contraste en panel lateral. |

---

## 📚 Índice de la Documentación Técnica (`doc/`)

El repositorio incluye un cuerpo documental exhaustivo que sirvió como guía de laboratorio durante el curso:

- 📖 [**`doc/linux-porting-guide.md`**](doc/linux-porting-guide.md): Bitácora técnica completa de la deconstrucción de Windows, reemplazo de dependencias nativas y detalle línea a línea de los parches.
- 🤖 [**`doc/AI_CONTEXT.md`**](doc/AI_CONTEXT.md): Manual de inducción y reglas inviolables para asistentes de IA y agentes de desarrollo que trabajen en este repositorio.
- 🔐 [**`doc/protocol-specification.md`**](doc/protocol-specification.md): Especificación formal del protocolo criptográfico SRP-6a, gestión de sesiones JWT y arquitectura WebSocket WAMP v2.
- 🌐 [**`doc/api-reference.md`**](doc/api-reference.md): Catálogo exhaustivo de más de 110 endpoints REST de VERO (autenticación, streams, feeds, perfiles, chat, multimedia) con ejemplos en cURL.
- 💻 [**`doc/client-implementation-guide.md`**](doc/client-implementation-guide.md): Código de referencia para desarrolladores interesados en construir clientes headless, bots o interfaces alternativas en Node.js, Go o Rust.
- 📦 [**`doc/build-and-packaging.md`**](doc/build-and-packaging.md): Guía paso a paso para compilar parches, empaquetar contenedores ASAR, construir el AppImage e integrarlo en el entorno de escritorio.

---

## 📂 Estructura del Repositorio

```text
.
├── VERO-0.20.2651-x86_64.AppImage  # Binario final portable y autónomo para GNU/Linux
├── vero-linux-x64/                 # Distribución desempaquetada sobre Electron 32 para Linux
│   ├── AppRun                      # Script de arranque con configuración de librerías y fuentes
│   ├── vero                        # Binario ejecutable nativo de Electron
│   ├── vero.desktop                # Entrada estándar XDG para menús de escritorio
│   └── resources/
│       └── app.asar                # Contenedor compilado con los parches aplicados
├── extracted_asar/                 # Código fuente JavaScript/CSS extraído con los parches activos
│   ├── dist/prod/                  # main.prod.js, renderer.prod.js, preload.prod.js y estilos
│   └── node_modules/keytar/        # Biblioteca nativa compilada en formato ELF x86-64
├── scratch/                        # Scripts auxiliares (validación SRP, importador de sesiones)
├── doc/                            # Documentación técnica, guías de arquitectura y especificaciones
└── README.md                       # Presentación del proyecto y guía académica
```

---

## 🚀 Inicio Rápido: Cómo Probar la Aplicación

### Opción A: Ejecutar el paquete universal AppImage (Recomendada)

1. Otorga permisos de ejecución al binario:
   ```bash
   chmod +x VERO-0.20.2651-x86_64.AppImage
   ```
2. Ejecuta la aplicación directamente:
   ```bash
   ./VERO-0.20.2651-x86_64.AppImage
   ```

*Nota para sistemas Linux modernos*: Asegúrate de contar con la biblioteca `libsecret-1` instalada (`sudo apt install libsecret-1-0` en Debian/Ubuntu o `sudo dnf install libsecret` en Fedora).

### Opción B: Ejecución desde el entorno desempaquetado

Si deseas depurar el proceso principal o consultar la salida en vivo:
```bash
./vero-linux-x64/vero
```

### Opción C: Recompilación y Generación del Paquete

Si realizas modificaciones en el código dentro de `extracted_asar/`:
```bash
# 1. Validar sintaxis
node -e "new (require('vm').Script)(require('fs').readFileSync('extracted_asar/dist/prod/main.prod.js', 'utf8'))"

# 2. Reempaquetar el ASAR
npx --yes @electron/asar pack extracted_asar vero-linux-x64/resources/app.asar

# 3. Generar un nuevo AppImage
ARCH=x86_64 appimagetool vero-linux-x64 VERO-0.20.2651-x86_64.AppImage
```

---

## 💡 Lecciones Clave para Desarrolladores

Para los alumnos y entusiastas del curso, este ejercicio deja cinco conclusiones técnicas fundamentales:

1. **La barrera de plataforma ya no es lo que solía ser**: Gran parte del software de escritorio moderno comparte un núcleo web/Node común. Entender la anatomía de un paquete ASAR permite liberar aplicaciones hacia Linux en una fracción del tiempo que tomaría reescribirlas.
2. **La IA es un multiplicador analítico, no un reemplazo del criterio de ingeniería**: La IA destaca analizando código ofuscado y localizando patrones sutiles, pero la formulación de hipótesis (ej. "el gateway nos rechaza por el User-Agent", "Chromium Views dibuja el menú con fondo claro") sigue requiriendo comprensión sólida de sistemas operativos y redes.
3. **Cuidado con las llamadas asíncronas en cadenas críticas**: El uso indebido de `await` en inicializaciones de sockets o telemetría puede arruinar una experiencia de usuario perfecta. Diseña subsistemas resilientes y desacoplados.
4. **Respeta los estándares del sistema operativo anfitrión**: Una buena migración no consiste únicamente en lograr que el binario arranque; debe integrarse con el llavero seguro (`libsecret`), respetar el tema visual del usuario y acatar las directrices XDG de escritorio.

---

## ⚖️ Aviso Académico y Responsabilidad

Este repositorio se publica con **fines estrictamente educativos, académicos y de investigación técnica**, como parte del material didáctico del taller de portabilidad asistida por IA.

- Todos los nombres comerciales, marcas registradas y derechos de autor sobre **VERO** y sus servicios asociados pertenecen a sus respectivos titulares (**VERO Labs / Vero Inc.**).
- El material documentado busca ilustrar conceptos de interoperabilidad, análisis de software y desarrollo sobre plataformas libres de acuerdo con las excepciones consagradas para el estudio de la compatibilidad y la educación tecnológica. La documentación técnica detallada solo se comparte dentro del taller y no al público.
- La aplicación resultado se comparte en el repositorio con la comunidad de usuarios GNU/Linux que forman parte de la red VERO con el ánimo de proveer una alternativa para acceder a su red social desde su sistema operativo favorito GNU/Linux.
- Ninguna de las actividades realizadas (Taller técnico de portabilidad de software y portado de la aplicación VERO a GNU/Linux), tiene fines de lucro. Los talleres técnicos que realizamos son completamente gratuitos y solo se accede bajo invitación, las invitaciones son enviadas unicamente al grupo de desarrolladores seleccionados por su participación como voluntarios en proyectos de software libre o por sus méritos de aporte a la comunidad del software libre.
  Para ser considerado en la siguiente selección puedes agregarte como follower y acorde a la participación que tengas en la comunidad del software libre se te asignará una invitación para que selecciones el taller de tu interés sujeto a calendario.

---

*Proyecto desarrollado y documentado por **Julio César Mejía Terán** como ejercicio práctico para el curso intensivo de portabilidad de software.*
