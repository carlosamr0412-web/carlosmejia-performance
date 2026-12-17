# Cómo personalizar y publicar gratis tu sitio web (en 3 minutos)

Tu sitio (`index.html`) está construido **100% autocontenido**: no depende de librerías externas ni servidores complejos. Puedes abrirlo hoy mismo con doble clic en tu laptop o subirlo gratis a internet para poner el enlace en tu biografía de Instagram, TikTok, WhatsApp Business y campañas de Meta Ads.

---

## Paso 1 · Personaliza tus 3 detalles clave antes de subirlo

1. **Agrega tus 3 fotografías reales** en esta misma carpeta (`04_Sitio_Web_Interactivo\`) con estos nombres exactos:
   - `foto_perfil.jpg` → Tu foto en sesión de Google Meet o retrato profesional.
   - `foto_mep.jpg` → Tu foto aplicando MEP o descarga muscular en camilla.
   - `foto_gym.jpg` → Tu foto entrenando en el gimnasio.
   *(Tip: También puedes hacer clic sobre cualquiera de los 3 recuadros abriendo `index.html` en tu navegador para previsualizar al instante cómo luce cualquier foto).*

2. **Coloca tu número real de WhatsApp (Chihuahua)**:
   - Haz clic derecho en `index.html` → **Abrir con → Bloc de notas** (o VS Code).
   - Busca al final del archivo la línea:
     ```js
     const CARLOS_WHATSAPP = "526140000000";
     ```
   - Reemplaza `526140000000` por tu número con `52` al inicio (sin espacios ni signos `+`, por ejemplo: `"526141234567"`). Guarda los cambios (`Ctrl + G` o `Ctrl + S`).

3. **(Opcional) Ajusta tus horarios de citas (Meet y MEP)**:
   - Unas líneas más abajo verás `const bookingSchedules = {...}`. Ahí cambias días, horas o marcas `available: false` cuando un bloque ya esté lleno (por ejemplo, en semana de exámenes).

4. **(Opcional) Conecta tu agenda oficial de Google Calendar (gratis)**:
   - Abre Google Calendar en la computadora → botón **Crear** → **Agenda de citas** (Appointment schedule).
   - Pon nombre "Sesión Inicial Google Meet", duración 40 min, tus horarios libres y activa **Google Meet** como lugar. Guarda.
   - Abre la agenda → **Compartir** → copia el enlace de la página de reservas.
   - Pégalo en `index.html` en la línea `const GOOGLE_CALENDAR_BOOKING_URL = "";` (entre las comillas). Desde ese momento el botón reserva directo en tu calendario con link de Meet automático.

---

## Paso 2 · Publícalo GRATIS en internet (2 opciones sin costo)

### Opción A: Netlify Drop (La más rápida · Arrastrar y soltar en 60 segundos)
1. Entra a **[app.netlify.com/drop](https://app.netlify.com/drop)** y crea una cuenta gratuita (puedes entrar con Google).
2. Arrastra la carpeta completa **`04_Sitio_Web_Interactivo`** (ya con tu `index.html` y tus 3 fotos adentro) hacia el recuadro punteado de la página.
3. ¡Listo! En segundos te dará un enlace seguro `https://...netlify.app`.
4. En **Site configuration → Change site name** puedes cambiar el nombre gratis a algo limpio como:
   `https://carlosmejia-cuu.netlify.app`

### Opción B: Cloudflare Pages (Ultra rápida y ancho de banda ilimitado gratis)
1. Crea una cuenta gratis en **[dash.cloudflare.com](https://dash.cloudflare.com)**.
2. Ve a **Compute (Workers & Pages) → Pages → Upload assets**.
3. Escribe el nombre de tu proyecto (ej. `carlos-performance-cuu`) y arrastra la carpeta `04_Sitio_Web_Interactivo`.
4. Obtendrás al instante tu dominio gratuito `https://carlos-performance-cuu.pages.dev` con certificado SSL incluido.

---

## Paso 3 · Conéctalo a tu embudo en Chihuahua Norte
- Pega tu enlace publicado en tu perfil de **Instagram**, **TikTok** y catálogo de **WhatsApp Business**.
- Cuando actualices precios (por ejemplo, al terminar la **Preventa Fundador Enero**) o cambies fotos, solo vuelve a arrastrar la carpeta y se actualizará en segundos.
