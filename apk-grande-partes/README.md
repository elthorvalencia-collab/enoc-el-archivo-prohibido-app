# APK GRANDE v1.7 en trozos — Enoc: El Archivo Prohibido

**© 2026 Héctor Valencia**

El APK GRANDE v1.7 FINAL (487.545.524 bytes. versionCode 17. firmado con la
llave fija de Héctor. con los 9 paquetes y el Museo del Archivo dentro:
cinemáticas 1080p. banda sonora y arte 4K) viaja partido en 31 trozos
de 16.000.000 bytes (el último. 7.545.524) para poder subirlo por el
navegador de GitHub (cada archivo < 25 MB):

`enoc-el-archivo-prohibido-grande.apk.part00` … `.part30`

GitHub Actions (`.github/workflows/publicar.yml`) los reensambla con
`cat …part* > enoc-el-archivo-prohibido-grande.apk`. verifica el
SHA-256 contra `SHA256SUMS` de esta carpeta y lo publica como asset de
la release **v1.7**. junto al APK ligero y `apk-sha256.txt`.

La llave de firma **no** está en el repo ni en estos trozos: vive fuera.
en local. Sin secretos en el repo.
