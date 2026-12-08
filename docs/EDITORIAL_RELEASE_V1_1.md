# Paquete editorial v1.1

Complementa el contrato de [sidecar](SUNO_TRACK_SIDECAR.example.json), sin sustituir el validador ni habilitar publicación pública.

## Entregables por canción
- WAV maestro RIFF/WAVE en USB; SHA-256 local; nunca audio en Git.
- Portada 1:1 PNG/JPEG, 3000 × 3000 recomendado; única portada enviada a SoundCloud.
- Panorámica 16:9 PNG/JPEG, 1920 × 1080 recomendado; promoción, reproductor y video.
- Ambas derivadas de una misma dirección artística, con composición adaptada y sin estirar ni recortar texto. Revisar legibilidad en miniatura, márgenes y contraste.
- Fuentes SVG de ejemplo en portadas/templates; son borradores gráficos, no portadas aprobadas ni imágenes aceptadas por el uploader.

## Metadatos
Conservar los campos existentes: id, title, sunoUrl, artist, recordLabel, genre, style, tags, lyrics, instrumental, metadataStatus, coverStatus, coverPath, coverAspectRatio, coverInspirationUrl, coverPrompt, coverText, soundcloudSharing.
Añadir extensión editorial: versión, idioma, duración, BPM, tonalidad, fecha de creación, fecha de lanzamiento, descripción, autores, productores, créditos, explicit, derechos comerciales, ISRC (si asignado), identificador de serie, hash del WAV y panorámica. Valores desconocidos quedan null; nunca inventar créditos, ISRC, derechos ni letras.
Las rutas privadas y datos de canciones inéditas se guardan localmente, no en este repositorio público. 

## Puerta de aceptación
1. Confirmar derechos, título definitivo y créditos; validar letra o instrumental.
2. Validar WAV y huella; comprobar duplicados por ID y SHA.
3. Exportar y comprobar dimensiones reales, formato y aprobación de ambas imágenes.
4. Mantener metadataStatus y coverStatus pendientes hasta aprobación real.
5. Ejecutar doctor, simulación y auditoría SoundCloud; canario privado antes del lote.
6. Guardar ID remoto y verificar privacidad. No publicar automáticamente.

La extensión editorial es aditiva y todavía no está conectada al validador ni al reproductor; no cambia el contrato de seguridad existente.
