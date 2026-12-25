# APK GRANDE v1.8 Temporada 2 en trozos — Enoc: El Archivo Prohibido

**© 2026 Héctor Valencia**

El APK GRANDE v1.8 Temporada 2 (552.463.590 bytes, versionCode 18 /
versionName 1.8, targetSdk 35, firmado con la llave fija de Héctor e
instalable encima de la v1.7, con los 10 paquetes y el Museo del
Archivo dentro: cinemáticas 1080p, banda sonora y arte 4K) viaja
partido en 35 trozos de 16.000.000 bytes (el último, 8.463.590
bytes) para poder
subirlo por el navegador de GitHub (cada archivo < 25 MB):

`enoc-el-archivo-prohibido-grande.apk.part00` … `.part34`

GitHub Actions (`.github/workflows/publicar.yml`) los reensambla con
`cat …part* > enoc-el-archivo-prohibido-grande.apk`, verifica el
SHA-256 contra `SHA256SUMS` de esta carpeta y lo publica como asset de
la release **v1.8**, junto al APK ligero (8.893.861 bytes, que viaja
en `apk.b64`) y `apk-sha256.txt`.

La llave de firma **no** está en el repo ni en estos trozos: vive fuera,
en local. Sin secretos en el repo.
