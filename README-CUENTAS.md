# MORDISANO – Cuentas de clientes

## Incluido
- Registro con correo y contraseña, inicio de sesión y recuperación de contraseña.
- Panel privado de perfil y mascotas.
- Secciones preparadas para favoritos e historial de pedidos.
- Supabase Auth y tablas con Row Level Security (RLS).

## Configuración necesaria
1. Crea un proyecto Supabase.
2. Copia Project URL y anon/publishable key desde Project Settings > API a supabase-config.js.
3. Nunca uses la clave service_role en archivos web ni la compartas.
4. Ejecuta supabase-schema.sql desde Supabase SQL Editor.
5. En Authentication > URL Configuration, configura como Site URL https://dprivatv-ai.github.io/MORDISANO/ y añade las URL de auth.html, cuenta.html y restablecer.html como Redirect URLs.
6. Mantén la confirmación de correo activada para producción.
7. Prueba con una cuenta de prueba y verifica que no pueda consultar datos de otra cuenta.

## Pendiente antes de producción
- Crear restablecer.html para completar el flujo de cambio de contraseña.
- Conectar las acciones de favoritos del catálogo con la tabla favorites.
- Integrar checkout y pagos mediante backend seguro. Los pedidos solo se pueden consultar desde el navegador; su creación debe realizarse desde servidor/Edge Function tras verificar el pago.
- Completar política de privacidad, términos y datos del responsable del tratamiento.
- Revisar fotos oficiales, ingredientes, fichas técnicas, precios y stock.
- Sustituir el número de ejemplo de WhatsApp en script.js por el número comercial confirmado.

La implementación se encuentra en una rama de revisión. No estará publicada en GitHub Pages hasta integrar los cambios en la rama que utiliza Pages.
