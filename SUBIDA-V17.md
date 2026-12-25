# Subida v1.7 GRANDE FINAL — Enoc: El Archivo Prohibido

**© 2026 Héctor Valencia.** Lista exacta de archivos nuevos o cambiados
desde v1.6 para subir al repo `enoc-el-archivo-prohibido-app`, cada uno
menor de 25 MB. Total: **57 archivos, 559.676.234 bytes**.

## Reglas de esta subida

- **NO subir** `paquetes/nivel9-epistola-cinematica.mp4` completo
  (25.369.929 bytes): viaja en `.part0` (16.000.000) + `.part1`
  (9.369.929) y GitHub Actions lo reensambla y verifica su SHA-256.
- **NO subir** el APK ligero suelto: viaja dentro de `apk.b64`
  (8.091.045 bytes de APK, versionCode 17) y Actions lo restaura.
- Los trozos `apk-grande-partes/*.part00` a `.part30` (31 trozos de
  16.000.000 bytes, el último de 7.545.524) **reemplazan** los 28 de
  v1.6: no dejar trozos extra de v1.6 en el repo. Actions reensambla
  el APK GRANDE v1.7 (487.545.524 bytes), verifica `SHA256SUMS` y
  publica la release **v1.7** con APK ligero + APK GRANDE +
  `apk-sha256.txt`.
- La llave de firma **no** se sube: vive fuera del repo, en local.
- Tras subir, Actions publica Pages y la release v1.7; verificar en
  vivo: capítulo 9 «La Epístola de Enoc», Archivo Mundial 84, mapa de
  los 9 capítulos, Archivo Completo con certificado, Sabio, Museo 9 y
  Ruta completa de 9. Intro oficial Héctor Valencia v22.4 intacta.
  Gratis en prueba. Arte IA: recreación, no evidencia.

## Archivos (bytes exactos)

| Archivo | Bytes |
|---|---:|
| `index.html` | 9.164.406 |
| `descarga.html` | 4.051 |
| `sw.js` | 789 |
| `manifest.webmanifest` | 733 |
| `README.md` | 16.422 |
| `que-sigue.md` | 2.013 |
| `apk.b64` | 10.788.060 |
| `.github/workflows/publicar.yml` | 4.783 |
| `android/app/src/main/AndroidManifest.xml` | 927 |
| `scripts/build-apk.sh` | 3.398 |
| `investigacion/fuentes-verificadas.json` | 109.740 |
| `investigacion/fuentes-verificadas.md` | 71.981 |
| `investigacion/fichas-v17-epistola.json` | 18.711 |
| `paquetes/manifest-grande.json` | 14.228 |
| `paquetes/manifest.json` | 27.605 |
| `paquetes/README.md` | 1.365 |
| `paquetes/nivel9-epistola-cinematica.mp4.part0` | 16.000.000 |
| `paquetes/nivel9-epistola-cinematica.mp4.part1` | 9.369.929 |
| `paquetes/nivel9-epistola-banda-sonora.m4a` | 5.793.263 |
| `paquetes/nivel9-epistola-banda-sonora.flac` | 16.373.322 |
| `paquetes/nivel9-epistola-fondo-4k.webp` | 1.436.092 |
| `paquetes/nivel9-epistola-textura-2k.webp` | 1.382.696 |
| `paquetes/cartel-capitulo9-epistola.png` | 1.540.025 |
| `apk-grande-partes/README.md` | 864 |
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
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part30` | 7.545.524 |
| `SUBIDA-V17.md` | 5.108 |
| **Total** | **559.676.234** |
