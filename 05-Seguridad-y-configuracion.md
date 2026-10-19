# Seguridad y configuración

[Volver al índice](Home)

## Seguridad utilizada

- Las contraseñas se guardan codificadas mediante PasswordEncoder, no en texto plano.
- La cuenta se reconoce mediante una sesión.
- Los roles separan cliente y administrador.
- El servidor protege las rutas administrativas y comprueba la propiedad de los datos privados.
- Las operaciones que cambian datos requieren un token CSRF.
- El webhook verifica la firma de Stripe antes de confirmar el pago.
- El servidor calcula los precios: no acepta como definitivo el importe del navegador.

Al iniciar sesión se cambia el identificador de una sesión existente y se invalida el token CSRF anterior. Cerrar sesión invalida la sesión y elimina su cookie.

Las comprobaciones de Vue Router ayudan a organizar la navegación. La protección real también debe existir en el backend.

## CORS

CORS indica desde qué origen puede hacer peticiones el navegador. El origen permitido actual es http://localhost:5173.

Se admiten GET, POST, PUT, DELETE y OPTIONS, las cabeceras Content-Type y X-CSRF-TOKEN, y el envío de credenciales.

Cambiar el puerto o dominio exige revisar esta configuración.

## Variables y propiedades

| Nombre | Para qué sirve |
|---|---|
| STRIPE_SECRET_KEY | Clave de pruebas para preparar pagos |
| STRIPE_WEBHOOK_SECRET | Secreto para verificar los avisos de Stripe |
| app.frontend-url | Dirección a la que se vuelve tras Stripe; por defecto localhost:5173 |
| app.product-images-directory | Carpeta de imágenes; por defecto uploads/products |
| app.seed-products | Activa los productos de ejemplo si no hay ninguno |
| spring.datasource.* | Conexión con la base de datos |
| spring.jpa.hibernate.ddl-auto | Cómo gestiona Hibernate el esquema; actualmente update en desarrollo |
| spring.servlet.multipart.max-file-size | Máximo de imagen: 10 MB |
| spring.servlet.multipart.max-request-size | Máximo de la petición de subida: 11 MB |

Las propiedades de Spring pueden tener equivalente de entorno, como APP_FRONTEND_URL.

El frontend todavía contiene direcciones fijas a localhost. No hay una configuración de despliegue única que cambie todas las direcciones.

## Subida de imágenes

Solo puede subir imágenes una cuenta ADMIN. Se comprueban tamaño, formato real y dimensiones, y se guarda una nueva versión con nombre aleatorio UUID.

Se admiten JPG y PNG de hasta 10 MB y 16 megapíxeles. HEIC no está admitido.

La lectura de imágenes es pública. Las imágenes subidas quedan fuera de Git y necesitan conservarse por separado.

Actualmente no se borran automáticamente las imágenes antiguas o que se han subido sin llegar a guardar el producto.

## Qué no se publica

No incluir en código, commits, capturas ni wiki:

- Claves reales de Stripe y secretos whsec_.
- Contraseñas personales o de administrador.
- Cookies, tokens o datos privados de clientes.
- Copias de la base de datos o registros sin revisar.
- El archivo .env.local.

Esta documentación no contiene claves ni credenciales personales.

## Antes de utilizarlo en producción

Producción significa el entorno que utilizarían clientes reales. La configuración local actual no se presenta como preparada para ese uso.

Hay que revisar HTTPS, cookies, credenciales, copias de seguridad, límites de peticiones, actualizaciones simultáneas y migraciones de base de datos.

Una migración es un cambio controlado y versionado del esquema de la base. La configuración update de desarrollo no sustituye ese trabajo.

Stripe solo está preparado para pruebas: el código exige una clave sk_test_ y rechaza eventos de modo real.
