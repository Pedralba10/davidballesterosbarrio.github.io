# Portfolio profesional · David Ballesteros Barrio

Portfolio de un desarrollador Java Backend Junior, Técnico Superior en DAM y estudiante de DAW pendiente del proyecto final.

**[Visitar portfolio](https://pedralba10.github.io/davidballesterosbarrio.github.io/)** · [LinkedIn](https://www.linkedin.com/in/david-ballesteros-barrio-68a645287) · [Guardian del Fuego en Google Play](https://play.google.com/store/apps/details?id=com.app.puestos)

## Sobre el proyecto

Sitio responsive con cuatro páginas: inicio, experiencia, formación y perfil personal. El contenido se centraliza en JSON y se puede editar mediante TinaCMS.

- HTML5, CSS3 y JavaScript.
- TinaCMS para gestión de contenidos.
- GitHub Actions y GitHub Pages para compilación y publicación.
- Enlaces de contacto y descarga del CV.

## Configuración técnica

## TinaCMS

TinaCMS administra `content/portfolio.json`, que contiene los textos de las cuatro páginas; el campo del CV acepta únicamente archivos PDF y los medios se guardan en `content/`.

1. Crea un proyecto en [Tina Cloud](https://app.tina.io), conecta este repositorio y configura los usuarios autorizados.
2. Ejecuta `npm ci`, copia `.env.example` a `.env` y añade el Client ID del proyecto y su token de solo lectura. No publiques el token.
3. Ejecuta `npx tinacms dev` una vez para generar `tina/tina-lock.json` y sube ese archivo al repositorio.
4. En GitHub, añade `NEXT_PUBLIC_TINA_CLIENT_ID` y `TINA_TOKEN` como secretos del repositorio. En **Settings → Pages**, selecciona **GitHub Actions** como origen.
5. Ejecuta `npm run build` para probar la compilación local. El panel se genera en `admin/` y el sitio completo queda en `_site/`.

El workflow de GitHub Actions compila TinaCMS y publica el sitio; el panel estará disponible en `/admin/`.

El acceso de los editores lo gestiona Tina Cloud mediante las cuentas autorizadas en el proyecto.

El documento aparece en **COLLECTIONS** y abre la página principal desde `/admin/`. Las cuatro páginas cargan el mismo contenido estático y permiten editar visualmente sus campos con clic en la vista previa; la navegación entre ellas conserva la edición contextual.
