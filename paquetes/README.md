# Arquitectura por paquetes — Enoc: El Archivo Prohibido v1.2

**© 2026 Héctor Valencia**

Héctor autorizó un juego instalado de **150–200 MB, o más solo si aporta
calidad real**, con carga por partes y aviso de Wi-Fi. Regla estricta:
**nada de duplicados ni relleno**. `manifest.json` (esta carpeta) registra
rutas, bytes exactos y hashes; las carpetas `nivel-*/` solo llevan README
que apunta a la ruta canónica de cada archivo, sin copias.

## Estado honesto hoy

- Único instalado estimado hoy: **`index.html` completo 4,737,388 B
  (~4.74 MB)**, con los 5 fondos HD y el arte v1.2 incrustados en data URI
  para abrir como archivo local completo (sin canvas contaminado al guardar
  foto/tarjeta). `assets-hd/` y `assets-v12/` son la fuente para paquetes por
  nivel y **no se cuentan dos veces**. **No es 150 MB** y no se infló.
- En un APK/link futuro con carga externa por nivel, el mismo contenido sin
  base64 sería ~3.61 MB + sobrecarga del contenedor: mejor carga por partes.
- Originales (`assets-v12/originales/`, `assets-originales/`), archivos
  `media-generation-*` y fuentes (`investigacion/`) son producción: **no se
  instalan ni cuentan** en el peso.

## Arte v1.2 procesado

Personajes con alpha (fondo negro conectado desde los bordes, cierre
morfológico donde hay color para no agujerear ropa oscura, feather por
zonas: estrecho en ropa/pies, ancho solo en el brillo del farol/gema;
interior opaco forzado). Limitación honesta: el bolsillo negro encerrado
entre báculo y capa del personaje queda opaco — quitarlo con umbral global
agujerea la túnica (probado) — e invisible sobre escenas oscuras.

| Personaje | Tamaño | Bytes | Alpha |
|---|---|---|---|
| `../assets-v12/personaje.webp` | 601×900 RGBA | 118,122 B (115 KiB) | alpha transparente 44.0% · semi 6.1% · opaco 49.9% |
| `../assets-v12/sabio.webp` | 492×900 RGBA | 128,726 B (126 KiB) | alpha transparente 36.7% · semi 4.8% · opaco 58.5% |
| `../assets-v12/guardian.webp` | 794×1000 RGBA | 246,956 B (241 KiB) | alpha transparente 23.2% · semi 8.3% · opaco 68.5% |

Texturas del atlas 3×2 (Hermón, Diluvio, Qumrán / Etiopía, Observatorio,
pergamino), recortadas a 640×640:

| Textura | Tamaño | Bytes |
|---|---|---|
| `../assets-v12/textura-hermon.webp` | 640×640 | 167,948 B (164 KiB) |
| `../assets-v12/textura-diluvio.webp` | 640×640 | 155,668 B (152 KiB) |
| `../assets-v12/textura-qumran.webp` | 640×640 | 169,680 B (166 KiB) |
| `../assets-v12/textura-etiopia.webp` | 640×640 | 173,342 B (169 KiB) |
| `../assets-v12/textura-observatorio.webp` | 640×640 | 157,706 B (154 KiB) |
| `../assets-v12/textura-pergamino.webp` | 640×640 | 135,692 B (133 KiB) |

## Paquetes y carga

| Paquete | Bytes actuales | Carga | Presupuesto futuro |
|---|---|---|---|
| Core compartido (personaje, Sabio, Guardián, pergamino) | 629,496 B (615 KiB) | personaje+pergamino al inicio; Sabio+Guardián precarga en menú | 12 MB |
| Nivel 1 — Monte Hermón | 507,252 B (495 KiB) | al entrar al nivel | 22 MB |
| Nivel 2 — El Diluvio comparado | 498,212 B (487 KiB) | al entrar al nivel | 22 MB |
| Nivel 3 — Cuevas de Qumrán | 497,340 B (486 KiB) | al entrar al nivel | 22 MB |
| Nivel 4 — El canon de Etiopía | 640,190 B (625 KiB) | al entrar al nivel | 22 MB |
| Nivel 5 — Planeta X y las eras | 592,852 B (579 KiB) | al entrar al nivel | 22 MB |
| Archivo Mundial (datos ya en index) | 0 extra | con el core | 10 MB |
| Cinemáticas | 0 (por producir) | bajo demanda por capítulo | 20 MB |
| Audio global (hoy WebAudio) | 0 (por producir) | por nivel / bajo demanda | 18 MB |

## Qué falta para 150–200 MB con calidad real (plan 170 MB)

7 cinemáticas reales 1080p (~60 MB) · 5 niveles completos con variantes
4K, texturas PBR 2K y props/enemigos (~50 MB) · audio real música/ambiente/
voces con permiso (~33 MB) · Archivo Mundial con media licenciada (~10 MB) ·
personajes en alta con variantes/animación (~12 MB) · mundos y capítulos
nuevos verificados (~5 MB). Cada pieza se produce, se mide y se registra en
`manifest.json` antes de declarar el peso.

## Entrega futura

Solo con aprobación de Héctor: APK/link con carga por partes, aviso claro de
**descarga grande por Wi-Fi**, verificación de hashes del manifest y prueba
en gama alta y en gráficos Bajo. Sin publicar ni gastar por ahora.
