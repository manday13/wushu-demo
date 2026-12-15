# Demo · Instituto de Wushu de Barcelona

Demo estática de la app web, **con datos inventados** y sin servidor: https://manday13.github.io/wushu-demo/

- En el login, elige «Alumno», «Instructor» o «Admin» y entra (cualquier correo y contraseña valen).
- Para cambiar de perfil, cierra sesión y elige otro.
- Lo que toques no se guarda: al recargar vuelve a empezar.
- Las fechas de las clases se mueven solas para que siempre haya clases esta semana.

Diferencias con la app real:
- Los enlaces a formularios (pedir cuenta, contraseña olvidada, avisar de un fallo, enviar captura) llevan a páginas de ejemplo en `formularios/`.
- Apuntarse a las clases está activado (en la app real está oculto de momento).

Novedades de la v1.1 (en desarrollo): optativas y currículum marcial, peticiones de optativas y clases sin instructor en Gestión, quién ve cada curso, tema oscuro (Ajustes) y la app en català (Ajustes o abajo del login).

Generada con `VITE_FEATURE_PARTICIPATION=true npm run build:demo` desde la rama `release/v1.1` del repo de la web (datos regrabados de la base de demostración), con los enlaces de formularios cambiados solo para la demo.
