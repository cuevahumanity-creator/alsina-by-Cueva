# alsina-by-Cueva

Presentación privada Alsina × CUEVA (16/12/2026).

`index.html` pide un PIN y lleva la presentación cifrada (AES-GCM 256, clave PBKDF2-SHA256 de 600.000 iteraciones). El PIN no está en el repositorio; sin él no hay contenido legible.

Para regenerarla: `python cifrar.py <PIN> <carpeta>` desde `moolde\Alsina_2026-12-16`.
