# vc-corredor

Corredor de la nube del sistema de alertas ntfy (VidaCampista). Sustituye al viejo
`vidacampista-bot/vc-runners`.

Repositorio **público a propósito**: los repos públicos tienen GitHub Actions gratis
e ilimitadas (los privados queman minutos de pago con la cadencia de 5 min que
necesitamos). El código no revela nada sensible.

## Qué corre

`alertas-pedidos.yml` — cron cada 6 min + un `workflow_dispatch` cada 5 min desde
Google Apps Script (despertador), 24/7 sin depender del PC:

1. **Pedidos nuevos** — API PrestaShop (solo lectura, criterio `paid=1` espejo del
   detector local) → push individual por pedido al topic de ventas, resúmenes
   horarios, cierre del día, avisos de huecos > 4 h.
2. **Errores de pago ≥ 300 €** — estado 8 de la pasarela → push de aviso posible
   venta perdida (día prio 4 / noche silencioso).
3. **Vigilancia de transporte** — IMAP de solo lectura sobre los remitentes
   (REDUR, GLS, DHL, Correos Express) → push "correo nuevo".

## Seguridad y privacidad

- Topics ntfy, webservice key y credenciales IMAP viven en **Secrets cifrados** de
  GitHub (nunca en el código ni en el historial).
- El estado que persiste en el repo (`estado-*.bin`) está **cifrado con
  AES-256-GCM** con la clave del secreto `STATE_KEY`. Es un blob opaco: sin él no
  se puede leer nada.
- Regla RGPD: los corredores jamas empujan datos personales — solo `id_order`,
  importe y hora; el usuario resuelve cualquier identidad en el back office.

## Arranque en frío

Tras un cambio de `STATE_KEY`: los tres corredores siembran (marcan sin avisar)
en su primer ciclo para no encharcar histórico.
