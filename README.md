Repositorio con el proyecto realizado en **Proteus** y su documentación básica.  
Incluye el archivo principal del proyecto y una carpeta con respaldos/auto-guardados.

## Estructura del repositorio

- `hardware/proteus/`
  - Proyecto principal en Proteus (`.pdsprj`).
  - Archivos de workspace (si se incluyen).
  - `backups/`: respaldos con fecha y auto-guardados.
- `docs/`
  - Documentación y recursos del proyecto.
- `docs/assets/`
  - Imágenes/diagramas (por ejemplo, `Proyecto1.SVG`).

## Requisitos

- **Proteus** (versión compatible con archivos `.pdsprj`).

## Cómo abrir el proyecto

1. Clona o descarga este repositorio.
2. Abre Proteus.
3. Ve a **File > Open Project**.
4. Abre el proyecto principal:
   - `hardware/proteus/Proyecto1.pdsprj`

### Restaurar desde un respaldo (si hace falta)
Si el proyecto principal no abre o necesitas volver a un estado anterior:
1. Abre alguno de estos archivos:
   - `hardware/proteus/backups/Proyecto1 [Autosaved].pdsprj`
   - `hardware/proteus/backups/Proyecto1 [YYYYMMDD, HH-MM-SS].pdsprj`
2. Guarda como un nuevo proyecto o reemplaza el principal si corresponde.

## Documentación / Recursos

- Diagrama o evidencia: `docs/assets/Proyecto1.SVG`

## Notas

- Los archivos `*.workspace` guardan la configuración del entorno (layout/ventanas).  
  Son opcionales: puedes subirlos si quieres conservar el layout, o ignorarlos si no son necesarios.
- Si el proyecto depende de librerías/componentes externos de Proteus, asegúrate de tenerlos instalados para abrirlo sin errores.


