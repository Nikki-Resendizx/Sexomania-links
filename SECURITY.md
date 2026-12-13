# Seguridad del panel y Firestore

La contraseña anterior del panel estaba en el código público y debe
considerarse expuesta. No la reutilices en Firebase Auth ni en ningún otro
servicio.

## Activación en orden

1. En Firebase Console, abre **Authentication > Sign-in method** y habilita
   **Email/Password**. No habilites registro público desde la app.
2. En **Authentication > Users**, crea manualmente la cuenta administradora
   con una contraseña nueva y copia su UID.
3. El UID administrador ya está incluido en `firestore.rules` y en la
   comprobación de acceso de `admin.html`. Como alternativa para futuras
   cuentas, también se acepta el custom claim `admin=true`, asignable con
   `node scripts/set-admin-claim.js <UID>` desde el proyecto del bot.
4. Publica esta versión de `admin.html` e inicia sesión para comprobar que
   la cuenta tiene acceso.
5. Despliega `firestore.rules` desde Firebase Console o con Firebase CLI:

   ```bash
   firebase deploy --only firestore:rules
   ```

6. Comprueba que la Mini App sigue leyendo el catálogo, que el panel puede
   crear/editar/borrar y que una ventana sin sesión no puede escribir en
   Firestore salvo incrementar `clicks` de uno en uno.

## Modelo de permisos

- `chats`: lectura pública para la Mini App.
- Crear, borrar y editar publicaciones: solo el UID administrador incluido
  en las reglas o cuentas con el custom claim `admin=true`.
- Cliente público: solo puede cambiar `clicks` a su valor anterior + 1.
- Calificaciones: se registran desde el bot, que valida al usuario de
  Telegram y escribe con Firebase Admin SDK.
- Las demás colecciones quedan cerradas para clientes web.

La `apiKey` web de Firebase identifica el proyecto; no sustituye a estas
reglas ni debe tratarse como autorización.
