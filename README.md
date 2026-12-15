# IA Leviatán OS (i386)

Distribución Linux Live personalizada de 32 bits (**i386**) basada en **Debian 12 (Bookworm)**, optimizada para equipos de recursos limitados y con estética **Tornasol / Iridescente** (**Openbox + tint2 + pcmanfm**).

Creada por **Pedro Otilio Salvador Méndez**. La página del proyecto está disponible en [español](https://pedrootiliosalvador-source.github.io/leviatan-so/) y [English](https://pedrootiliosalvador-source.github.io/leviatan-so/index.en.html).

## Características principales
- **Arquitectura:** `i386` (compatible con hardware de 32 bits y máquinas virtuales).
- **Entorno de escritorio:** Openbox con tema `Leviatan-Tornasol`, barra `tint2` y lanzadores de escritorio (incluyendo `AGENT PLATFORM`).
- **Fondo y protector de pantalla:**
  - Fondo: `/usr/share/backgrounds/leviatan/wallpaper.webp`
  - Protector: `/usr/local/bin/leviatan-saver` + respaldo con `xscreensaver` y recursos en `/usr/share/leviatan/screensaver/`.
- **Compresión:** SquashFS (`xz`, bloque de 1 MB) e ISO híbrida generada con `xorriso` e `ISOLINUX`.

## Descarga y verificación
1. Descarga `leviatan-i386.iso` y `leviatan-i386.iso.sha256` desde **Releases**.
2. Verifica la integridad antes de grabar o arrancar:
   ```bash
   sha256sum -c leviatan-i386.iso.sha256
   ```

## Licencia

Los materiales originales de este proyecto se distribuyen bajo la [Apache License 2.0](LICENSE). Los componentes de terceros conservan sus propias licencias.
