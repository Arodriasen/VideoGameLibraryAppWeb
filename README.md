# VideoGameLibraryAppWeb

Versión web (PWA) de [VideoGameLibrary](https://github.com/Arodriasen/VideoGameLibrary) pensada para el iPhone:
consultar la colección, escanear códigos de barras con la cámara, editar juegos, ver estadísticas y la papelera. Se
instala desde Safari con «Añadir a pantalla de inicio».

Usa la misma cuenta y la misma base de datos que la app de escritorio y la de Android: lo que cambias en una aparece en
las demás.

React + Vite + TypeScript, publicada en Cloudflare Pages con Pages Functions. Los datos van en PostgreSQL (Neon) y las
cuentas en Supabase.

## Usarla con tu propia cuenta

Este repositorio solo tiene el código: no trae ningún dato, clave ni acceso a las cuentas del autor. Necesitas las
tuyas, y todo cabe en los planes gratuitos:

1. **Base de datos en Neon.** Créala como se explica en
   [Configurar la base de datos](https://github.com/Arodriasen/VideoGameLibrary#configurar-la-base-de-datos) de
   VideoGameLibrary. La app de escritorio crea las tablas la primera vez que se conecta.
2. **Proyecto en Supabase** para las cuentas. Necesita la tabla `user_settings` con sus políticas de seguridad (RLS):
   ver [Configurar la base de datos](https://github.com/Arodriasen/VideoGameLibraryAndroid/wiki/Configurar-la-base-de-datos)
   en la wiki de la versión de Android.
3. **Tus claves de Supabase.** Copia `.env.example` a `.env.local` y `.dev.vars.example` a `.dev.vars`, y pon en los
   dos la URL y la *anon key* de tu proyecto. Esos dos archivos no se suben nunca al repositorio.
4. **Tu proyecto de Cloudflare.** El nombre `videogamelibraryappweb` ya está cogido, así que elige otro y cámbialo en
   `wrangler.toml` (`name`), en `package.json` (script `deploy`) y en `scripts/primer-despliegue.mjs` (`PROJECT`).
5. **Publicar:**
   ```bash
   npm install
   npx wrangler login         # entra en TU cuenta de Cloudflare
   npm run primer-despliegue  # crea el proyecto, sube tus claves de Supabase y publica
   ```
   Después, para publicar cambios, basta con `npm run deploy`.
6. Entra con tu cuenta y, en **Ajustes**, pega la cadena de conexión de tu base de datos de Neon.

Para probarla en local: `npm run build` y `npm run dev:api` (http://localhost:8789). Tests: `npm test`.

## Licencia

[PolyForm Noncommercial 1.0.0](LICENSE.md): puedes usar, estudiar, modificar y compartir este código para fines **no
comerciales** (uso personal, estudio, aficiones, o en organizaciones sin ánimo de lucro, educativas o públicas),
manteniendo el aviso de copyright. **No se permite usarlo para ganar dinero** (venderlo, cobrar por él o usarlo en un
producto o servicio comercial). Para un uso comercial, pide permiso al autor.
