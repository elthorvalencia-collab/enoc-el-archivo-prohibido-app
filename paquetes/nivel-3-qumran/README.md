# Nivel 3 — Cuevas de Qumrán — paquete v1.2

**© 2026 Héctor Valencia** · Enoc: El Archivo Prohibido

Sin copias en esta carpeta: los archivos viven en su ruta canónica y este
README + `../manifest.json` son la fuente de verdad (nada de duplicar peso).

## Contenido actual

| Archivo | Qué es | Tamaño exacto |
|---|---|---|
| `../../assets-hd/nivel-qumran-1920.webp` | Fondo HD 1920×1080 (recreación artística original, no fotografía histórica) | 327,660 B (320 KiB) |
| `../../assets-v12/textura-qumran.webp` | Textura 640×640: roca y arena del desierto | 169,680 B (166 KiB) |
| **Total del paquete** | | **497,340 B (486 KiB)** |

Compartidos (no van en este paquete): `../../assets-v12/personaje.webp`,
`sabio.webp`, `guardian.webp` y `textura-pergamino.webp` — ver `../README.md`.

## Carga

Al entrar al nivel. Hoy el fondo HD ya va incrustado en `../../index.html`;
en una entrega con carga por partes se sirve desde `../../assets-hd/` y la
textura desde `../../assets-v12/`, sin duplicar. Precarga opcional del
siguiente nivel solo en Wi-Fi.

## Presupuesto futuro: 22 MB con calidad real

Cinemática de capítulo 30–40 s (~8 MB), fondos y variantes 4K (~4 MB),
texturas/materiales 2K (~3 MB), personajes/props/enemigos (~3 MB), audio
ambiente/música/voz (~3 MB), mundo/datos/misiones (~1 MB). Hoy el paquete
pesa lo de la tabla: no se declara el presupuesto hasta producirlo y medirlo
en `../manifest.json`.
