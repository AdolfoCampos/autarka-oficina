# Receptor de WhatsApp (Meta Cloud API)

Recibe los avisos (webhooks) de Meta, comprueba su firma y guarda cada mensaje como archivo en `mensajes/nuevos/`.
No responde ni envía nada. No tiene dependencias (solo Node 22).

## Uso
1. `Copy-Item receptor\.env.example receptor\.env` y llenar `VERIFY_TOKEN` (frase inventada) y `APP_SECRET` (Meta > Configuración de la app > Básica). Nunca subir `.env`.
2. `node receptor\servidor.js` (escucha en 127.0.0.1:4800, ruta `/webhook`).
3. Exponerlo: en pruebas, `cloudflared tunnel --url http://127.0.0.1:4800` (la dirección cambia cada vez y el túnel gratuito se cae). En producción, servidor con dirección fija y HTTPS.

## Pasos en Meta (probados el 22 dic 2026)
1. developers.facebook.com > Crear app, tipo Business, caso de uso "Conectarte con los clientes a través de WhatsApp", con un portafolio comercial.
2. Casos de uso > Personalizar > Paso 2 > Configurar webhooks: URL `https://<dirección>/webhook` (con `/webhook` al final) y el `VERIFY_TOKEN`. Suscribir el campo `messages`.
3. **Publicar la app.** Mientras no esté publicada, Meta solo entrega webhooks de prueba del panel (los reales no llegan). Para publicar pide URL de política de privacidad y categoría (Configuración de la app > Básica).
4. **Suscribir la cuenta de WhatsApp (WABA) a la app.** No es automático: `POST https://graph.facebook.com/v27.0/<WABA_ID>/subscribed_apps` con un token de la app. Se comprueba con `GET` a la misma ruta: debe aparecer la app propia, no solo "WA DevX Webhook Events 1P App" (de Meta). Sin esto, Meta muestra los mensajes en su panel pero no los manda al receptor.
5. Los tokens se pegan solo en la terminal (con `Read-Host -AsSecureString`), nunca en chats ni en archivos del repo.

## Notas
- Meta reintenta si no recibe 200; el receptor evita duplicados con `receptor/registro/vistos.txt`.
- Los mensajes pueden venir sin teléfono (solo `user_id`); ya se contempla.
- Una línea `Aviso valido de Meta: campos=... mensajes=N estados=M` aparece por cada aviso verificado (sin datos personales).
