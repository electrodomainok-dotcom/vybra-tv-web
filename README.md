# VYBRA TV Web (gratis, sin VPS)

Versión en navegador de Vybra TV: el cliente entra a la página, pone su
código de 8 dígitos del panel y mira los canales sin instalar nada.
Sirve para iPhone, PC y quien no quiere APK.

## Qué hace
- Mismo panel y mismo código que las apps (Supabase, `validar_codigo_app`,
  `p_app='iptv'`, máximo 4 dispositivos; cada navegador cuenta como uno).
- Revalidación cada 60 segundos: si el código vence o se desactiva en el
  panel, el acceso web se corta solo. Sin conexión no expulsa.
- Muestra los días restantes del código.
- Misma lista de Vybra TV (la que manda `tvplay_config`), categorías por
  país, buscador, favoritos y suplentes automáticos (`vybra-backup`).
- Instalable como app desde el navegador (PWA).

## Límite de la versión gratis (sin servidor)
Sin VPS no hay proxy, así que el navegador manda:
- Los canales HTTP quedan bloqueados en una página HTTPS: se muestran con
  la marca **SOLO APP**. Al 13/12/2026 son 338 de 2.280, incluidos casi
  todos los premium de fútbol (18 de los primeros 20 de la lista).
- Algunos canales HTTPS pueden fallar por CORS o códec.
- Los marcados **WEB** tienen al menos una señal HTTPS para intentar.

Para que se vea todo igual que en la app hace falta la versión con VPS
(nodecast-tv adaptado, ya empaquetada en `vybra-tv-web.zip`), que tiene
proxy y transcodificación.

## Publicarla gratis
Es una página estática: alcanza con subir esta carpeta a un hosting
estático gratuito con HTTPS.

- **GitHub Pages**: crear un repo público (ej. `vybra-tv-web`), subir
  estos archivos y activar Pages en Settings → Pages → rama `main`.
  Queda en `https://electrodomainok-dotcom.github.io/vybra-tv-web/`.
- **Netlify Drop**: arrastrar la carpeta a app.netlify.com/drop.

Actualizarla = reemplazar los archivos; la lista de canales se carga sola
desde el panel, no hay que tocar la página cuando cambia la lista.
