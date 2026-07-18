# gitster-years

Base de datos **pública y de solo-lectura** de años de lanzamiento corregidos para
[Gitster App](https://github.com/Guillermo-Gil-Garro/gitster-app).

Spotify devuelve a menudo el año del *remaster*, que arruina un juego de línea temporal.
Este repo es la **fuente de verdad** de años buenos: las builds de la app lo leen gratis
al empezar la partida vía `raw.githubusercontent.com`, sin autenticación ni servidor.

## Modelo

- **Lectura**: cualquier build (host o invitado). Es un fichero público.
- **Escritura**: **solo el host** (móvil de Guille), desde su build personal, con un token
  *fine-grained* de GitHub limitado a este repo. **Sin crowd-sourcing.** El token **nunca**
  se commitea; entra en la build vía config local.
- **Semilla**: exportación del *global store* curado del pipeline `gitster`.

## Contrato de datos

Clave de identidad: **ISRC** como principal, `spotify_track_id` como *fallback* (la misma
canción tiene muchos track IDs).

`years.json`:

```json
{
  "version": 1,
  "updated_at": "2026-07-17T00:00:00Z",
  "by_isrc":  { "GBAYE0601498": 2006 },
  "by_track": { "spotify:track:XXETC": 2006 }
}
```

> Estado: **sembrado** (2026-07-18) desde el global store real: ~13k canciones. Es
> **baseline + overrides curados** (los `year_override` manuales ya van aplicados y ganan
> sobre la fecha de Spotify). El resto se irá curando in-situ durante las partidas —
> muchos años baseline ya son correctos y no necesitan curación. Generado con
> `gitster/pipeline/scripts/export_years.py`.
