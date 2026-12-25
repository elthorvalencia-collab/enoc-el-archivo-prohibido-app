# Subida v1.8 GRANDE Temporada 2 — Enoc: El Archivo Prohibido

**© 2026 Héctor Valencia.** Lista exacta de archivos nuevos o cambiados
desde v1.7 para subir al repo `enoc-el-archivo-prohibido-app`, cada uno
menor de 25 MB. Total: **61 archivos, 639.157.778 bytes**.

## Reglas de esta subida

- **NO subir** `paquetes/nivel10-secretos-cinematica.mp4` completo
  (35.705.455 bytes): viaja en `.part0` (16.000.000) + `.part1`
  (19.705.455) y GitHub Actions lo reensambla y verifica su SHA-256.
- **NO subir** el APK ligero suelto: viaja dentro de `apk.b64`
  (8.893.861 bytes de APK, versionCode 18 / versionName 1.8,
  targetSdk 35) y Actions lo restaura.
- Los trozos `apk-grande-partes/*.part00` a `.part34` (35 trozos de
  16.000.000 bytes, el último de 8.463.590) **reemplazan** los 31 de
  v1.7: no dejar trozos extra de v1.7 en el repo. Actions reensambla
  el APK GRANDE v1.8 (552.463.590 bytes), verifica `SHA256SUMS` y
  publica la release **v1.8** con APK ligero + APK GRANDE +
  `apk-sha256.txt`.
- La llave de firma **no** se sube: vive fuera del repo, en local.
- Tras subir, Actions publica Pages y la release v1.8; verificar en
  vivo: capítulo 10 «Los Secretos de Enoc» (Temporada 2), Archivo
  Mundial 94 con filtro «Los Secretos de Enoc», Liga del Archivo,
  Sabio 16 preguntas, Museo 10, mapa de los 10 capítulos, Ruta
  completa de 10, certificado de 10 sellos, paquetes total
  543.550.496 bytes y aviso de actualización. Intro oficial Héctor
  Valencia v22.4 intacta. Gratis en prueba. Arte IA: recreación, no
  evidencia. Desclasificado no significa verdadero.

## Archivos (bytes exactos)

| Archivo | Bytes |
|---|---:|
| `index.html` | 10.250.073 |
| `descarga.html` | 4.569 |
| `sw.js` | 800 |
| `manifest.webmanifest` | 791 |
| `README.md` | 19.552 |
| `que-sigue.md` | 2.415 |
| `apk.b64` | 12.014.517 |
| `.github/workflows/publicar.yml` | 5.136 |
| `android/app/src/main/AndroidManifest.xml` | 927 |
| `scripts/build-apk.sh` | 3.418 |
| `investigacion/fuentes-verificadas.json` | 128.369 |
| `investigacion/fuentes-verificadas.md` | 78.210 |
| `investigacion/fichas-v18-secretos.json` | 18.632 |
| `paquetes/manifest-grande.json` | 15.662 |
| `paquetes/manifest.json` | 28.814 |
| `paquetes/README.md` | 1.555 |
| `paquetes/nivel10-secretos-cinematica.mp4.part0` | 16.000.000 |
| `paquetes/nivel10-secretos-cinematica.mp4.part1` | 19.705.455 |
| `paquetes/nivel10-secretos-banda-sonora.m4a` | 5.792.367 |
| `paquetes/nivel10-secretos-banda-sonora.flac` | 17.625.653 |
| `paquetes/nivel10-secretos-fondo-4k.webp` | 1.844.994 |
| `paquetes/nivel10-secretos-textura-2k.webp` | 1.474.174 |
| `paquetes/cartel-capitulo10-secretos.png` | 1.671.248 |
| `apk-grande-partes/README.md` | 994 |
| `apk-grande-partes/SHA256SUMS` | 199 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part00` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part01` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part02` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part03` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part04` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part05` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part06` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part07` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part08` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part09` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part10` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part11` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part12` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part13` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part14` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part15` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part16` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part17` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part18` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part19` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part20` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part21` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part22` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part23` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part24` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part25` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part26` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part27` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part28` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part29` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part30` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part31` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part32` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part33` | 16.000.000 |
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part34` | 8.463.590 |
| `SUBIDA-V18.md` | 5.664 |
| **Total** | **639.157.778** |
