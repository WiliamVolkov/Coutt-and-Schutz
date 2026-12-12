# Coutt & Schutz — Bot + Web

Este repositorio reúne el bot de Discord y la web en un solo proyecto, manteniendo sus aplicaciones separadas.

## Estructura

- `bot.py` y `ai_assistant.py`: bot de Discord.
- `website/app.py`: aplicación web Flask.
- `website/templates/`: páginas HTML.
- `website/static/`: CSS e imágenes.
- `requirements.txt`: dependencias compartidas para ambos servicios.

## Render: crear dos servicios desde este mismo repositorio

No configures un Root Directory distinto. Ambos servicios deben usar la raíz del repositorio.

### 1. Bot de Discord

- Runtime: Python
- Build Command: `pip install -r requirements.txt`
- Start Command: `python bot.py`
- Conservá las variables de entorno que ya utiliza el bot, especialmente `DISCORD_TOKEN` y `DATABASE_URL` si usás PostgreSQL.

### 2. Sitio web

- Tipo: Web Service
- Build Command: `pip install -r requirements.txt`
- Start Command: `gunicorn --chdir website app:app`

Variables de entorno de la web:

- `FLASK_SECRET_KEY`: clave aleatoria, larga y persistente.
- `DISCORD_CLIENT_ID`: Application ID de la aplicación de Discord.
- `DISCORD_CLIENT_SECRET`: Client Secret de OAuth2.
- `DISCORD_TOKEN`: token del bot, necesario para consultar canales y gestionar tickets.
- `DISCORD_REDIRECT_URI`: `https://TU-SERVICIO.onrender.com/oauth/callback` (debe coincidir exactamente con OAuth2 > Redirects en Discord Developer Portal).
- `DISCORD_GUILD_ID`: ID del servidor (el código tiene un valor predeterminado).
- `USED_VEHICLES_CHANNEL_ID`: canal de vehículos usados (el código tiene un valor predeterminado).
- `IMPORTED_VEHICLES_CHANNEL_ID`: canal de importaciones (el código tiene un valor predeterminado).
- `TICKET_CATEGORY_ID`: categoría de tickets (el código tiene un valor predeterminado).
- `TICKET_STAFF_ROLE_ID`: rol del personal (el código tiene un valor predeterminado).
- `COOKIE_SECURE=true`: mantenerlo en `true` para HTTPS.

En Discord Developer Portal, agregá el Redirect URI exacto del servicio web en OAuth2 > Redirects. La web utiliza los scopes `identify` y `guilds`.

## Importante

- Los dos servicios son independientes y deben permanecer activos por separado. No ejecutes la web usando `python bot.py`, ni el bot usando Gunicorn.
- No subas `.env`, tokens, Client Secrets ni otras credenciales al repositorio.
- La web necesita que el bot tenga permisos para leer los canales de vehículos y crear/gestionar canales de tickets.
- El archivo `Procfile` de la raíz conserva el arranque del bot (`web: python bot.py`). Para el servicio web de Render, configurá explícitamente el Start Command indicado arriba.
