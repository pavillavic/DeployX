# DeployX 2.0

**Windows x64 · Freeware · Closed source / Código cerrado**

Mirror your Android screen in its own window, install APKs and manage files from a Windows PC.

[**Download Beta 1 for Windows x64 · Descargar Beta 1**](https://github.com/pavillavic/DeployX/releases/download/v2.0.0-beta.1/DeployX-2.0.0-beta.1-win-x64-Setup.exe) · [Release notes / Novedades](https://github.com/pavillavic/DeployX/releases/tag/v2.0.0-beta.1) · [SHA-256](https://github.com/pavillavic/DeployX/releases/download/v2.0.0-beta.1/SHA256SUMS.txt)

[English](#english) · [Español](#español) · [Français · Deutsch · Português · 中文 · 日本語 · Русский](#quick-start) · [1.x manual in eight languages](https://github.com/pavillavic/DeployX/blob/79087affe296749b6d7c3721f553ad2eb60a1542/README.md)

[**12 screenshots in English**](GALLERY.md) · [**12 capturas en español**](GALERIA.md)

[![A Galaxy S21+ connected over USB, with battery, memory, storage and app shortcuts](images/en-home.png)](https://raw.githubusercontent.com/pavillavic/DeployX/main/images/en-home.png)

*Galaxy S21+ · Sample device data / Datos de prueba*

## Screenshots · Capturas

| **Screen mirroring · Duplicar pantalla**<br>[![Balanced profile with 1080 px, 60 FPS, 8 Mbps and advanced window controls](images/en-mirror.png)](https://raw.githubusercontent.com/pavillavic/DeployX/main/images/en-mirror.png) | **Recording · Grabación**<br>[![Five-minute MP4 recording with device audio and preview enabled](images/en-record.png)](https://raw.githubusercontent.com/pavillavic/DeployX/main/images/en-record.png) |
| :---: | :---: |
| **File manager · Gestor de archivos**<br>[![Windows documents on the left and Android downloads on the right with Viaje.mp4 selected](images/en-files.png)](https://raw.githubusercontent.com/pavillavic/DeployX/main/images/en-files.png) | **Installed apps · Aplicaciones instaladas**<br>[![VLC selected in the app list with launch, export and permissions actions](images/en-apps.png)](https://raw.githubusercontent.com/pavillavic/DeployX/main/images/en-apps.png) |
| **APK installation · Instalación de APK**<br>[![Two APK files in the installation queue and the target tablet on the install button](images/en-apk.png)](https://raw.githubusercontent.com/pavillavic/DeployX/main/images/en-apk.png) | **Settings · Ajustes**<br>[![Language, theme and glass controls with transparency set to 40 percent](images/en-settings.png)](https://raw.githubusercontent.com/pavillavic/DeployX/main/images/en-settings.png) |

[Compare duplicate files](GALLERY.md#exact-duplicates) · [Ver cómo se comparan los duplicados](GALERIA.md#duplicados-exactos)

[**12 screenshots in English**](GALLERY.md) · [**12 capturas en español**](GALERIA.md)

## English

1. Run **DeployX-2.0.0-beta.1-win-x64-Setup.exe**. This unsigned beta installs for your Windows account. Keep the suggested folder. DeployX 1.x can remain installed.
2. Open **DeployX 2.0** from Start and select a language. Enable USB debugging on your Android device, connect a data cable and approve only a PC you trust.
3. Check the selected phone and click **Mirror screen**. Use **Devices → Connect via Wi-Fi** to discover a wireless connection. Pairing and connection ports can differ.

**What’s new**  
The redesigned home screen brings together battery, memory, storage and shortcuts. Open compatible apps in separate windows, take screenshots, record video, manage packages and compare duplicate files by content.

**Installation and testing**  
Setup includes .NET 10 and retrieves [scrcpy 5.1 with ADB](https://github.com/Genymobile/scrcpy/releases/tag/v5.1) directly from Genymobile. For offline setup, place the official `scrcpy-win64-v5.1.zip` beside the installer. Both paths verify SHA-256. Embedded stores use WebView2.

Back up your files before testing. Try file transfers and quarantine with disposable data. Quarantine keeps files on the phone and does not free space. First-time wireless pairing and Multiview with two physical devices still need validation. See the release notes for other limitations.

## Español

1. Ejecuta **DeployX-2.0.0-beta.1-win-x64-Setup.exe**. Esta beta sin firma digital se instala para tu cuenta de Windows. Conserva la carpeta sugerida. Puedes mantener instalada la versión 1.x.
2. Abre **DeployX 2.0** desde Inicio y elige el idioma. Activa la depuración USB en Android, conecta el cable de datos y autoriza únicamente un PC de confianza.
3. Comprueba el teléfono seleccionado y pulsa **Duplicar pantalla**. Para conexión inalámbrica, entra en **Equipos → Conectar por Wi-Fi**. Los puertos de vinculación y de conexión pueden ser distintos.

**Novedades**  
El nuevo panel de Inicio reúne los accesos rápidos y muestra la batería, la memoria y el almacenamiento. Puedes abrir aplicaciones compatibles en ventanas independientes, hacer capturas, grabar vídeo, gestionar APK y comparar archivos duplicados por contenido.

**Instalación y pruebas**  
El instalador incluye .NET 10 y descarga [scrcpy 5.1 con ADB](https://github.com/Genymobile/scrcpy/releases/tag/v5.1) directamente de Genymobile. Para instalar sin conexión, coloca el archivo oficial `scrcpy-win64-v5.1.zip` junto al instalador. En ambos casos se verifica la huella SHA-256. Las tiendas integradas utilizan WebView2.

Haz una copia de seguridad antes de probar la beta. Usa archivos desechables para probar las transferencias y la cuarentena. La cuarentena conserva los archivos en el teléfono y no libera espacio. Quedan por validar la vinculación inicial por Wi-Fi y Multivista con dos equipos físicos. Consulta las demás limitaciones en las notas de la versión.

## Quick start

- **Français** — Lancez le programme d’installation, choisissez votre langue et activez le débogage USB. Autorisez uniquement un ordinateur de confiance. Vérifiez l’appareil et lancez la duplication de l’écran.
- **Deutsch** — Starten Sie das Installationsprogramm, wählen Sie Ihre Sprache und aktivieren Sie das USB-Debugging. Erlauben Sie nur einem vertrauenswürdigen PC den Zugriff. Prüfen Sie das Gerät und starten Sie die Bildschirmspiegelung.
- **Português do Brasil** — Execute o instalador, escolha o idioma e ative a depuração USB. Autorize apenas um computador de confiança. Confira o aparelho e inicie o espelhamento.
- **简体中文** — 运行安装程序，选择语言并启用 USB 调试。仅授权信任的电脑。确认设备后启动屏幕镜像。
- **日本語** — インストーラーを実行し、言語を選んで USB デバッグを有効にします。信頼できる PC のみを許可し、端末を確認して画面のミラーリングを開始します。
- **Русский** — Запустите установщик, выберите язык и включите отладку по USB. Разрешите доступ только доверенному компьютеру. Проверьте устройство и запустите трансляцию экрана.

## Privacy and distribution / Privacidad y distribución

DeployX keeps settings, Android tools and browser data under `%LOCALAPPDATA%\DeployX\2.0`. The uninstaller preserves this folder. External stores receive requests when opened. Keep pairing codes, device IDs and unredacted logs out of public reports.

DeployX conserva la configuración, las herramientas de Android y el perfil del navegador en `%LOCALAPPDATA%\DeployX\2.0` al desinstalar. Las tiendas externas reciben solicitudes al abrirlas. Evita publicar códigos de vinculación, identificadores o registros con información personal.

© 2026 Pablo Villavicencio · [Freeware terms / Condiciones de uso](FREEWARE.txt) · [Third-party notices / Avisos de terceros](https://github.com/pavillavic/DeployX/releases/download/v2.0.0-beta.1/THIRD-PARTY-NOTICES.txt)

DeployX is free to use. Its source code is private. GitHub’s automatic archives contain only this repository’s documentation and assets.

DeployX es gratuito y su código fuente es privado. Los archivos automáticos de GitHub contienen únicamente la documentación y los recursos de este repositorio.
