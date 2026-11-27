<p align="center">
  <img src="https://raw.githubusercontent.com/ElGuaman/god-hand-port/main/header-artwork.png" alt="God Hand PC Port" width="100%" />
</p>

<h1 align="center">👊 God Hand PC Port</h1>

<p align="center">
  <strong>Port nativo para Windows de <em>God Hand</em> (PlayStation 2) mediante recompilación estática.</strong>
</p>

<p align="center">
  <a href="https://github.com/ElGuaman/god-hand-port/releases/latest">
    <img src="https://img.shields.io/github/v/release/ElGuaman/god-hand-port?style=for-the-badge&color=e6a825&label=Última%20versión" alt="Última versión" />
  </a>
  <a href="https://github.com/ElGuaman/god-hand-port/releases">
    <img src="https://img.shields.io/github/downloads/ElGuaman/god-hand-port/total?style=for-the-badge&color=d9532f&label=Descargas" alt="Descargas" />
  </a>
  <img src="https://img.shields.io/badge/Plataforma-Windows%20x64-0078D6?style=for-the-badge&logo=windows" alt="Windows x64" />
  <img src="https://img.shields.io/badge/GPU-OpenGL%204.3%2B-5586A4?style=for-the-badge&logo=opengl" alt="OpenGL 4.3+" />
  <img src="https://img.shields.io/badge/Versión%20PS2-PAL%20SLES__544.90-4a4a4a?style=for-the-badge" alt="PAL SLES_544.90" />
</p>

---

## ✨ Características

- **Ejecución nativa en PC** mediante recompilación estática de PS2 (`PS2Recomp`), sin necesidad de configurar emuladores externos.
- **Lanzador gráfico en español** con extractor automático de ISO integrado.
- **Renderizado por GPU (OpenGL 4.3)** con escala interna ajustable de **1x (nativo)** hasta **6x (4K)** y filtrado anisotrópico hasta **16x**.
- **Modos de imagen y post-proceso:** relación de aspecto **4:3** o **16:9** (estirado o HUD 4:3), **FXAA**, nitidez **AMD FidelityFX CAS**, filtros de textura (*PS2 Bilinear* / *Crunchy*) y scanlines CRT opcionales.
- **Modos de velocidad:** `50Hz PAL`, `60Hz NTSC` y **`60 FPS` experimental**.
- **Presets rápidos y auto-detección de hardware:** al abrir por primera vez detecta tu PC y ajusta automáticamente entre **PC Humilde (1x)**, **Clásico (2x)** y **Remaster (60 FPS)**.
- **Compatibilidad ampliada:** compilado sin requisito de AVX2 para funcionar también en CPUs y laptops más antiguos (desde Intel Core 2008+ / AMD FX+).
- **Controles modernos:** teclado totalmente remapeable y mando con vibración, zonas muertas configurables, dash con click de stick y ruleta en D-Pad.
- **Actualizador automático integrado:** detecta nuevas versiones desde GitHub Releases y actualiza conservando tus partidas (`mc0/`), datos del juego (`game_data/`) y configuración (`settings.json`).

---

## 📥 Cómo instalar y jugar

> ⚠️ **Importante:** Este repositorio **NO incluye** archivos comerciales del juego, BIOS ni ISOs. Necesitás tu propia copia legal de **God Hand PAL (`SLES_544.90`)**.

1. Descargá el archivo `.zip` desde la sección [**Releases**](https://github.com/ElGuaman/god-hand-port/releases/latest) y descomprimilo en una carpeta.
2. Ejecutá **`GodHandPC.exe`** para abrir el lanzador (en el primer arranque auto-configura los gráficos según tu PC).
3. En la pestaña **Juego**, hacé clic en **Seleccionar ISO** y elegí tu archivo `.iso` de **God Hand PAL (`SLES_544.90`)**.
4. Esperá a que el lanzador extraiga automáticamente los archivos necesarios en la carpeta `game_data/`.
5. *(Opcional)* Elegí tu preset rápido (**PC Humilde 1x**, **Clásico 2x** o **Remaster 60 FPS**) y configurá tus controles.
6. Pulsá **JUGAR**. La primera vez compilará la caché de shaders (1 a 2 minutos); las siguientes veces arrancará al instante.

---

## 💻 Requisitos del sistema

| Componente | Mínimo (`PC Humilde 1x`) | Recomendado (`2x`–`4x`) |
| :--- | :--- | :--- |
| **Sistema Operativo** | Windows 10 / 11 (64-bit) | Windows 10 / 11 (64-bit) |
| **Procesador (CPU)** | x64 con SSE4.1 (2 núcleos, no requiere AVX2) | 4 núcleos o superior |
| **Memoria RAM** | 4 GB | 8 GB o más |
| **Gráfica (GPU)** | Compatible con **OpenGL 4.3** (Intel UHD / Vega / GT) | GTX 1050 Ti / RX 570 o superior |
| **Almacenamiento** | ~2.5 GB libres (para archivos extraídos y caché) | SSD recomendado |

---

## ⌨️ Atajos útiles dentro del juego

- **`ESC`** — Abrir menú de pausa / ajustes en tiempo real (gráficos, controles, audio).
- **`F11`** — Alternar pantalla completa sin bordes / ventana.
- **`F9`** — Capturar un perfil de rendimiento de 10 segundos durante el combate (`combat_profile.txt`).

---

## 🐛 ¿Encontraste un error o bajón de FPS?

Si el juego se cierra o te anda lento en tu PC:
1. Abrí el lanzador y presioná el botón **`Reporte FPS`** (genera `reporte_rendimiento.txt` con los datos de tu hardware, FPS y `crash_log.txt`).
2. Creá un ticket en la pestaña [**Issues**](https://github.com/ElGuaman/god-hand-port/issues) adjuntando ese archivo y contando en qué parte ocurrió.

---

## ⚖️ Aviso legal

*God Hand* es propiedad de Capcom / Clover Studio. Este proyecto es una iniciativa comunitaria independiente sin fines de lucro que no distribuye ningún recurso protegido por derechos de autor.
