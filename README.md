# Landing "¿Quién responde por los daños?"

Página única y autosuficiente (`index.html`, sin build, sin backend) que recrea el diseño
aprobado y envía cada caso por correo a Pablo y Camilo usando Web3Forms (gratis, sin
adjuntos — cumple la restricción de "no admite archivos").

## 1. Consigue los dos Access Keys de Web3Forms (gratis)

El plan gratuito de Web3Forms permite **2 correos vinculados** a una sola cuenta, pero
**cada formulario/Access Key solo puede notificar a 1 destinatario**. Por eso la página
envía el mismo caso dos veces en paralelo, una vez por cada Access Key — así cada abogado
recibe su propio correo sin pagar el plan Pro (que sí permite varios destinatarios en un
solo Access Key).

Pasos:
1. Entra a https://web3forms.com y crea una cuenta gratuita verificando
   **pablorestrepolemos@gmail.com**.
2. En el dashboard, crea un formulario nuevo con ese correo como destinatario → copia el
   **Access Key** que te da.
3. Pega ese Access Key en `index.html`, en la constante `RECIPIENTS`, reemplazando
   `REEMPLAZAR_CON_ACCESS_KEY_PABLO`.
4. Cuando tengas el correo de Camilo, en el mismo dashboard añade ese segundo correo como
   "linked email" (el plan free permite 2), crea un segundo formulario apuntando a su
   correo, y pega ese Access Key reemplazando `REEMPLAZAR_CON_ACCESS_KEY_CAMILO`.

Mientras un Access Key siga con el placeholder, la página lo ignora automáticamente y sigue
enviando a los demás — no se rompe nada. Si algún día pasan de 250 envíos gratis al mes o
quieren un solo correo con todos como destinatarios, el plan Pro de Web3Forms lo permite
(~COP 39.000/mes).

Hay un tercer destinatario ya declarado en `RECIPIENTS` para
`saralopezarbelaez@gmail.com` (copia de control) — mismo procedimiento: crear cuenta o
usar la misma cuenta y vincular ese correo, generar Access Key, reemplazar
`REEMPLAZAR_CON_ACCESS_KEY_SARA`. El plan free permite 2 correos vinculados por cuenta; si
se quieren los 3 correos (Pablo, Camilo, Sara) en una sola cuenta gratuita, hay que crear 2
cuentas separadas de Web3Forms (una para 2 de los correos, otra para el tercero) o pasar a
un plan pago que permite más "linked emails".

## 2. Publica la página (elige una)

Cualquier hosting estático sirve porque no hay backend:

- **Netlify** (más simple): arrastra la carpeta `landing-quien-responde` a
  https://app.netlify.com/drop → te da una URL en segundos.
- **GitHub Pages**: sube esta carpeta a un repo y activa Pages.
- **Vercel**: `vercel deploy` desde esta carpeta.

## 3. Actualiza el QR de la pieza gráfica

El QR de `Terremoto Asesoria Juridica.dc.html` (la pieza para WhatsApp) hoy es un
placeholder. Genera un QR real que apunte a la URL donde publiques esta landing (por
ejemplo con https://www.qr-code-generator.com) y reemplaza el cuadro placeholder por la
imagen del QR antes de exportar el PNG final para difusión.

## Notas de seguridad / privacidad

- El Access Key de Web3Forms queda visible en el HTML (es público por diseño del
  servicio — solo autoriza envíos hacia el correo configurado, no da acceso a nada más).
  Si algún día lo publican en un repositorio de código abierto, no pasa nada: Web3Forms
  permite regenerar el key si se recibe spam.
- El formulario no acepta archivos adjuntos (foto, video, PDF), tal como se definió en el
  brief de diseño.
- Se incluyó honeypot (`botcheck`) para reducir spam automatizado sin fricción para el
  usuario real.
- Para cumplir la Ley 1581 de 2012 (Colombia) de forma más completa, conviene reemplazar el
  texto corto de `#politica` en `index.html` por una política de tratamiento de datos
  completa redactada por los abogados.
