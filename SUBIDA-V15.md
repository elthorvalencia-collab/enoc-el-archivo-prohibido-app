# Subida v1.5 por navegador — Enoc: El Archivo Prohibido

**© 2026 Héctor Valencia.** Solo archivos nuevos/cambiados desde v1.4
(niveles 1-6 ya están en GitHub), cada uno < 25 MB. **NO subir** los
`paquetes/*.mp4` completos: viajan en `.part0`/`.part1` y GitHub Actions
los reensambla. Tampoco subir `keys/` ni la llave: no están en esta carpeta.
Ojo: los 24 trozos del APK GRANDE v1.5 reemplazan a los 15 de v1.4
(part00-part23; si quedan part15+ viejos con otro contenido, se
reemplazan; no debe quedar ningún trozo extra fuera de part00-part23).

Total: **62 archivos** (incluido este).

| Archivo | Bytes |
|---|---:|
| `index.html` | 7091347 |
| `descarga.html` | 3718 |
| `sw.js` | 789 |
| `manifest.webmanifest` | 697 |
| `README.md` | 11025 |
| `que-sigue.md` | 1087 |
| `apk.b64` | 8750984 |
| `.github/workflows/publicar.yml` | 4194 |
| `android/app/src/main/AndroidManifest.xml` | 927 |
| `scripts/build-apk.sh` | 3392 |
| `investigacion/fuentes-verificadas.json` | 74280 |
| `investigacion/fuentes-verificadas.md` | 59065 |
| `investigacion/fichas-v15-parabolas.json` | 17920 |
| `paquetes/manifest-grande.json` | 11413 |
| `paquetes/README.md` | 1119 |
| `paquetes/manifest.json` | 18028 |
| `paquetes/nivel7-parabolas-banda-sonora.m4a` | 5792305 |
| `paquetes/nivel7-parabolas-cinematica.mp4.part0` | 16000000 |
| `paquetes/nivel7-parabolas-cinematica.mp4.part1` | 4825886 |
| `paquetes/nivel7-parabolas-fondo-4k.webp` | 1122510 |
| `paquetes/nivel7-parabolas-textura-2k.webp` | 1215020 |
| `paquetes/cartel-capitulo1-hermon.png` | 1435338 |
| `paquetes/cartel-capitulo2-diluvio.png` | 1391615 |
| `paquetes/cartel-capitulo3-qumran.png` | 1411140 |
| `paquetes/cartel-capitulo4-etiopia.png` | 1538969 |
| `paquetes/cartel-capitulo5-observatorio.png` | 1543621 |
| `paquetes/cartel-capitulo6-luminarias.png` | 1424025 |
| `paquetes/cartel-capitulo7-parabolas.png` | 1153652 |
| `paquetes/nivel1-hermon-banda-sonora.flac` | 16797612 |
| `paquetes/nivel2-diluvio-banda-sonora.flac` | 21946552 |
| `paquetes/nivel3-qumran-banda-sonora.flac` | 12306106 |
| `paquetes/nivel4-etiopia-banda-sonora.flac` | 12789884 |
| `paquetes/nivel5-observatorio-banda-sonora.flac` | 7881241 |
| `paquetes/nivel6-luminarias-banda-sonora.flac` | 14613436 |
| `paquetes/nivel7-parabolas-banda-sonora.flac` | 14261900 |
| `apk-grande-partes/README.md` | 858 |
| `apk-grande-partes/SHA256SUMS` | 199 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part00` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part01` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part02` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part03` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part04` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part05` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part06` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part07` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part08` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part09` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part10` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part11` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part12` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part13` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part14` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part15` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part16` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part17` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part18` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part19` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part20` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part21` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part22` | 16000000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part23` | 6834792 |
| `SUBIDA-V15.md` | este archivo |

Suma (sin contar este archivo): **530.336.646 bytes**.

Al hacer push a `main`. el workflow `publicar.yml` reensambla las
7 cinemáticas y el APK GRANDE. verifica SHA-256 de los 46 archivos de
paquetes (368.258.582 bytes. con Museo del Archivo sin pérdida).
despliega Pages y publica la release **v1.5** con APK ligero + GRANDE +
`apk-sha256.txt`.
