# FridaMusic Desktop Rust v3.0.2

La nueva versión nativa oficial de FridaMusic Desktop para Windows, macOS y Linux.

## 👋 ¿No sabes cuál descargar?

### 🪟 Windows

Para la mayoría de equipos modernos, recomendamos Windows x64. Todos los EXE son portables; no son instaladores.

- **[Windows x64 · ZIP portable](https://github.com/jagrdev-MX/FridaMusic-Desktop-Releases/releases/download/rust-v3.0.2/FridaMusic-Desktop-Rust-v3.0.2-windows-x64.zip)**
- **[Windows x64 · EXE portable](https://github.com/jagrdev-MX/FridaMusic-Desktop-Releases/releases/download/rust-v3.0.2/FridaMusic-Desktop-Rust-v3.0.2-windows-x64.exe)**
- **[Windows x86 · ZIP portable](https://github.com/jagrdev-MX/FridaMusic-Desktop-Releases/releases/download/rust-v3.0.2/FridaMusic-Desktop-Rust-v3.0.2-windows-x86.zip)**
- **[Windows x86 · EXE portable](https://github.com/jagrdev-MX/FridaMusic-Desktop-Releases/releases/download/rust-v3.0.2/FridaMusic-Desktop-Rust-v3.0.2-windows-x86.exe)**

### 🍎 macOS

Apple Silicon (M1 y posteriores) usa ARM64; los Mac con procesador Intel usan x86_64. Universal incluye ambas arquitecturas.

- **[macOS Apple Silicon ARM64 · DMG](https://github.com/jagrdev-MX/FridaMusic-Desktop-Releases/releases/download/rust-v3.0.2/FridaMusic-Desktop-Rust-v3.0.2-macos-arm64.dmg)**
- **[macOS Apple Silicon ARM64 · ZIP](https://github.com/jagrdev-MX/FridaMusic-Desktop-Releases/releases/download/rust-v3.0.2/FridaMusic-Desktop-Rust-v3.0.2-macos-arm64.zip)**
- **[macOS Intel x86_64 · DMG](https://github.com/jagrdev-MX/FridaMusic-Desktop-Releases/releases/download/rust-v3.0.2/FridaMusic-Desktop-Rust-v3.0.2-macos-x86_64.dmg)**
- **[macOS Intel x86_64 · ZIP](https://github.com/jagrdev-MX/FridaMusic-Desktop-Releases/releases/download/rust-v3.0.2/FridaMusic-Desktop-Rust-v3.0.2-macos-x86_64.zip)**
- **[macOS Universal · DMG](https://github.com/jagrdev-MX/FridaMusic-Desktop-Releases/releases/download/rust-v3.0.2/FridaMusic-Desktop-Rust-v3.0.2-macos-universal.dmg)**
- **[macOS Universal · ZIP](https://github.com/jagrdev-MX/FridaMusic-Desktop-Releases/releases/download/rust-v3.0.2/FridaMusic-Desktop-Rust-v3.0.2-macos-universal.zip)**

### 🐧 Linux

Elige TAR.GZ para un archivo portable x64, DEB para Ubuntu/Debian, RPM para Fedora/RHEL o PKG.TAR.ZST para Arch Linux.

- **[Linux x64 · TAR.GZ](https://github.com/jagrdev-MX/FridaMusic-Desktop-Releases/releases/download/rust-v3.0.2/FridaMusic-Desktop-Rust-v3.0.2-linux-x64.tar.gz)**
- **[Ubuntu/Debian x64 · DEB](https://github.com/jagrdev-MX/FridaMusic-Desktop-Releases/releases/download/rust-v3.0.2/fridamusic-desktop-rust_3.0.2-1_amd64.deb)**
- **[Fedora/RHEL x64 · RPM](https://github.com/jagrdev-MX/FridaMusic-Desktop-Releases/releases/download/rust-v3.0.2/fridamusic-desktop-rust-3.0.2-1.x86_64.rpm)**
- **[Arch Linux x64 · PKG.TAR.ZST](https://github.com/jagrdev-MX/FridaMusic-Desktop-Releases/releases/download/rust-v3.0.2/fridamusic-desktop-rust-3.0.2-1-x86_64.pkg.tar.zst)**

### 🧠 ¿Qué arquitectura necesito?

x64, AMD64 y x86_64 son nombres de la arquitectura de 64 bits habitual en PC. x86 indica Windows de 32 bits. ARM64 corresponde a Apple Silicon; Universal macOS combina ARM64 e Intel x86_64.

### 🔐 Integridad de archivos

Descarga **[SHA256SUMS.txt](https://github.com/jagrdev-MX/FridaMusic-Desktop-Releases/releases/download/rust-v3.0.2/SHA256SUMS.txt)** y compara el SHA-256 del archivo descargado con su línea en la lista. En Windows puedes usar `Get-FileHash ARCHIVO -Algorithm SHA256`; en macOS o Linux, `shasum -a 256 ARCHIVO` o `sha256sum ARCHIVO`.

### ℹ️ Información importante

- FridaMusic Desktop Rust sustituye oficialmente a Electron V1.0.5. Las releases Electron siguen disponibles como historial.
- La descarga e instalación automática desde la aplicación siguen deshabilitadas; descarga manualmente los archivos de esta release.
- Los binarios pueden mostrar avisos de Windows SmartScreen o macOS Gatekeeper si aún no están firmados digitalmente. Verifica el origen y el SHA-256 antes de abrirlos.
- Compilación Rust: commit privado `d803c1a492675cbd2b0b8142ee0c2e5caabe738b`. Este tag público identifica metadatos de distribución, no publica el código fuente privado.
- Licencia GPL-3.0. Se conservan los créditos y atribuciones a Mochy, sus autores originales y los componentes de terceros según los avisos del proyecto.
