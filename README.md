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
  "version": "1.0.92",
  "active": true,
  "title": "StreamNex 1.0.92 disponible",
  "notes": "Actualizaciones: el banner solo muestra la versión; pulsa «Ver detalles» o pasa el cursor por «Descargar actualización» para ver las novedades.\nAviso «sin actualizaciones» con ventana estilo StreamNex.\n«Ver términos y condiciones» abre una ventana aparte.\nEnlaces de la WebView abiertos con el navegador predeterminado de Windows; corregido el error de BrowserPicker.\nIncluye la ventana propia de Apoyo y a Moka como tester principal.",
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
