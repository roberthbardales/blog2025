# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Blog + red social en **Django 3.2** (DRF, SimpleJWT, Channels 4 + Daphne, PostgreSQL). Código, comentarios, nombres de modelos/vistas y documentación están en español; mantener esa convención.

## Comandos

El virtualenv vive **fuera** del repo: `D:\Proyectos GIT\env_blog2025` (ver `activar blog.bat`).

```bash
# Activar entorno (Windows)
"D:\Proyectos GIT\env_blog2025\Scripts\activate"

python manage.py runserver 8000          # 'daphne' está en INSTALLED_APPS → runserver sirve HTTP + WebSockets (ASGI)
python manage.py makemigrations && python manage.py migrate
python manage.py test                     # todos los tests (requiere PostgreSQL: crea BD de test)
python manage.py test applications.entrada.tests.EntryDetailViewTests            # una clase
python manage.py test applications.entrada.tests.EntryDetailViewTests.<metodo>   # un test
python manage.py check --deploy           # ver seguro.md (endurecimiento HTTPS pendiente)

# Empleos (pensados para cron cada hora)
python manage.py actualizar_ofertas [--keywords ...] [--max-pages N]
python manage.py notificar_empleos
```

No hay linter, formatter ni build de frontend configurados. Solo `applications/entrada/tests.py` tiene tests reales; el resto de `tests.py` están vacíos.

## Configuración y arranque

- `blog/settings.py` lee `.env` con `django-environ` y usa `unipath` (`BASE_DIR.child(...)`). Variables: ver README (DB_*, EMAIL_*, FIREBASE_*, GEMINI_*, `TELEGRAM_BOT_TOKEN`/`TELEGRAM_CHAT_ID`, `CSRF_TRUSTED_ORIGINS`; el módulo empleos además lee `CVM_*` con `os.environ`).
- **`firebase_admin.initialize_app()` se ejecuta al importar settings**: sin `firebase-key.json` válido en la raíz, cualquier comando `manage.py` falla.
- `.env` y `firebase-key.json` están en `.gitignore`; no leerlos ni volcar su contenido.
- Cache `LocMemCache` y `InMemoryChannelLayer` (un solo proceso; en producción se recomienda Redis, ver README).
- Producción: Daphne (`blog.asgi:application`) detrás de Nginx.

## Arquitectura

- Todas las apps viven en `applications/<app>/` y se registran en `LOCAL_APPS`. Casi todas se montan en la **raíz** en `blog/urls.py` (`re_path('', include(...))`), así que las rutas de distintas apps comparten espacio de nombres de URL y el orden de `include` importa. Cada app define `app_name` (`entrada_app`, `users_app`, `empleos_app`, …) → usar `reverse('<app>_app:<name>')`.
- Apps: `users`, `home`, `entrada` (posts), `favoritos`, `amigos`, `chat`, `notas`, `evaluaciones`, `empleos`, `notificaciones`. El README no cubre las tres últimas.
- **Usuario custom** `users.User` (`AUTH_USER_MODEL`), login por email. El rol está en `User.ocupation` (`'0'` Administrador, `'1'` Usuario, `'2'` Otro). Control de acceso:
  - Vistas HTML: `AdministradorPermisoMixin` / `UsuarioPermisoMixin` en `applications/users/mixins.py` (superuser siempre pasa).
  - DRF: `EsAdministrador` / `EsUsuario` en `applications/users/permissions.py`.
- **Autenticación**: `ModelBackend` + `FirebaseBackend` (`applications/users/backends.py`, login Google vía id_token de Firebase). API REST con sesión + JWT (`/api/token/`), APIs en `api_urls.py`/`api_views.py`/`serializers.py` de `entrada` y `users`. Throttling global configurado en `REST_FRAMEWORK`.
- **Datos globales en templates** vía context processors en `applications/processors.py` (contacto, IP/geolocalización, clima Lima de Open-Meteo con caché, solicitudes de amistad pendientes, notificaciones no leídas). Se ejecutan en cada render: cuidado con consultas/llamadas externas costosas.
- **Middleware** `applications/home/middleware.py` (`VisitorLogMiddleware`) registra cada visita con geolocalización (ipapi.co, cacheada).
- **Tiempo real**: `blog/asgi.py` → `applications/chat/routing.py` con `ws/chat/<user_id>/` (`ChatConsumer`) y `ws/notifications/` (`NotificationConsumer`). Cada usuario está en el grupo `user_<id>`. Para notificar desde código síncrono usar `applications/notificaciones/services.py` (`crear_notificacion`, `marcar_todas_leidas`, `marcar_mensajes_leidas`, `sincronizar_badge`), que guarda en BD y empuja por el channel layer.
- **Empleos**: `applications/empleos/services.py` consume la API externa cvmatcher/getinjob (login, paginación, reintentos, clasificación por seniority con regex) y envía resúmenes por email/Telegram. `FiltroEmpleo` (configurable en web `/empleos/filtros/` y admin) define qué buscar; los comandos de management orquestan el cron.
- **Búsqueda** de entradas usa trigram de PostgreSQL (`django.contrib.postgres`); los tests y la app requieren PostgreSQL, no SQLite.

## Frontend

- Templates en `templates/<app>/`, base `templates/base.html` y `layout_sidebar.html`; parciales en `templates/includes/` (header, sidebar `barra_lateral.html`, footer, widgets). Las nuevas secciones suelen añadir enlace en `barra_lateral.html`.
- Las vistas recientes usan **Tailwind vía CDN** (configurado inline en `base.html`) + Font Awesome; quedan restos de Bootstrap/jQuery en `static/js/`. JS por funcionalidad en `static/js/` (p. ej. `empleos_*.js`).
- CKEditor (`ckeditor_uploader`) con configs `default` y `special` (code snippets) en settings.

## Documentos de trabajo en la raíz

`REVIEW.md` (bitácora de avances por app), `seguro.md` (plan de hardening HTTPS, pendiente), `ultimo.md` (uso de filtros de empleo), `generarpostia.md` (plan de generación de posts con Gemini), `empleo_movil.md` (spec de app móvil de empleos). Consultarlos antes de trabajar en esas áreas.
