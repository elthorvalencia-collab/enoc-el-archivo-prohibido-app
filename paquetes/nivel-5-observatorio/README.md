# Nivel 5 — Planeta X y las eras — paquete v1.2

**© 2026 Héctor Valencia** · Enoc: El Archivo Prohibido

Sin copias en esta carpeta: los archivos viven en su ruta canónica y este
README + `../manifest.json` son la fuente de verdad (nada de duplicar peso).

## Contenido actual

| Archivo | Qué es | Tamaño exacto |
|---|---|---|
| `../../assets-hd/nivel-observatorio-1920.webp` | Fondo HD 1920×1080 (recreación artística original, no fotografía histórica) | 435,146 B (425 KiB) |
| `../../assets-v12/textura-observatorio.webp` | Textura 640×640: piedra oscura con círculos astronómicos | 157,706 B (154 KiB) |
| **Total del paquete** | | **592,852 B (579 KiB)** |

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
