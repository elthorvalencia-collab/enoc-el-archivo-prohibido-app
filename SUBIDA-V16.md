# Subida v1.6 GRANDE — lista exacta (sin publicar todavía)

Solo archivos nuevos o cambiados desde v1.5. Cada uno pesa menos de
25 MB. Los paquetes de niveles 1-7 y el Museo anterior ya están en
GitHub y se omiten. NO subir los .mp4 completos (van en
.part0/.part1), ni llaves, ni el APK ligero suelto (viaja en
`apk.b64`, como en v1.5). Los 28 trozos de `apk-grande-partes/`
reemplazan los 24 de v1.5: `.part24`-`.part27` son nuevos y no debe quedar
ningún trozo extra de la versión anterior.

| Archivo | Bytes |
|---|---:|
| `index.html` | 8.254.268 |
| `descarga.html` | 3.893 |
| `sw.js` | 789 |
| `manifest.webmanifest` | 714 |
| `README.md` | 13.631 |
| `que-sigue.md` | 1.726 |
| `apk.b64` | 9.897.864 |
| `.github/workflows/publicar.yml` | 4.602 |
| `android/app/src/main/AndroidManifest.xml` | 927 |
| `scripts/build-apk.sh` | 3.392 |
| `investigacion/fuentes-verificadas.json` | 91.032 |
| `investigacion/fuentes-verificadas.md` | 65.281 |
| `investigacion/fichas-v16-suenos.json` | 16.755 |
| `paquetes/manifest-grande.json` | 12.816 |
| `paquetes/manifest.json` | 26.385 |
| `paquetes/README.md` | 1.363 |
| `paquetes/nivel8-suenos-banda-sonora.m4a` | 5.793.222 |
| `paquetes/nivel8-suenos-cinematica.mp4.part0` | 16.000.000 |
| `paquetes/nivel8-suenos-cinematica.mp4.part1` | 14.860.024 |
| `paquetes/nivel8-suenos-fondo-4k.webp` | 1.994.226 |
| `paquetes/nivel8-suenos-textura-2k.webp` | 1.443.092 |
| `paquetes/cartel-capitulo8-suenos.png` | 1.602.852 |
| `paquetes/nivel8-suenos-banda-sonora.flac` | 17.589.280 |
| `apk-grande-partes/README.md` | 858 |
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
| `apk-grande-partes/enoc-el-archivo-prohibido-grande.apk.part27` | 2.981.000 |
| `SUBIDA-V16.md` | 4.451 |

**Total: 54 archivos, 512.664.642 bytes.**
El workflow `.github/workflows/publicar.yml` reensambla las
cinemáticas 1-8 desde sus partes, verifica bytes y SHA-256 de los 52
archivos de paquetes contra `paquetes/manifest-grande.json` (total
427.541.278 B), reensambla el APK GRANDE desde los 28 trozos y
verifica su SHA-256, prepara el sitio y publica la release v1.6 con
ambos APK. Nada de esto se ha publicado todavía: falta la
autorización del agente principal y el visto bueno de Héctor.
© 2026 Héctor Valencia. Gratis en prueba.
