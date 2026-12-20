# StreamNexUpdates

Feed público de actualizaciones y descargas de StreamNex.

## Descarga actual

Por ahora la descarga se publica en Discord:

- https://discord.gg/dj7y9k5Eyq

## Manifiesto de actualizaciones

La ventana nativa consulta:

`https://github.com/NexifyVe/StreamNexUpdates/raw/refs/heads/main/updates.json`

Se usa esa ruta de GitHub porque sirve el archivo al instante; `raw.githubusercontent.com` mantiene una caché de hasta 5 minutos.

`updates.json` contiene la última versión publicada y el botón de descarga:

```json
{
  "version": "1.0.96",
  "active": true,
  "title": "StreamNex 1.0.96 disponible",
  "notes": "Vista previa de overlays: «Probar» ahora espera a que la vista previa confirme que ya conectó y muestra la prueba al instante. En Regalos grandes la prueba ya no queda oculta detrás de la muestra automática (María · León · 9,5 s): se cancela solo esa muestra del panel y aparece la prueba real; OBS no cambia. La muestra automática tampoco tapa una prueba recién lanzada.",
  "downloadLabel": "Descargar actualización",
  "downloadUrl": "https://discord.gg/dj7y9k5Eyq",
  "publishedAt": "2026-12-19"
}
```

La app muestra el botón solo si `version` es mayor que la versión instalada.

## Cómo publicar una actualización

1. Edita `updates.json` desde GitHub.
2. Cambia `version`, `title`, `notes`, `downloadLabel` y `downloadUrl`.
3. Haz commit. No hace falta recompilar la app para cambiar el enlace.
4. Cuando exista la página web, sustituye `downloadUrl` por su dirección. El resto no cambia.

No uses enlaces directos `cdn.discordapp.com/attachments/...`: los adjuntos de Discord caducan. Usa el enlace del mensaje o del canal, o la página web.

