# Gestor de Seguros de Coche (doble carpeta)
Estructura: carpeta exterior con `netlify.toml` y carpeta interior `/seguro-autos/*`.

- Publish directory: `seguro-autos-doble/seguro-autos`
- Functions directory: `seguro-autos-doble/seguro-autos/netlify/functions`

Variables de entorno (Netlify):
- `MAILGUN_DOMAIN`
- `MAILGUN_API_KEY`
- `MAILGUN_FROM`

Pruebas:
- `/.netlify/functions/send-email` → 405 (OK).
