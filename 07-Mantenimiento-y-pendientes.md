# Mantenimiento y pendientes

[Volver al índice](Home)

## Datos que se deben conservar

- Base MySQL: volumen equisibe_mysql_data.
- Imágenes: uploads/products o la carpeta configurada.
- Configuración privada necesaria para recuperar el entorno.

Git no incluye la base ni las imágenes subidas. Una copia del código no sustituye sus copias de seguridad.

target contiene archivos generados. uploads contiene imágenes y no se debe borrar como una limpieza de compilación.

backend-startup.log es un registro, no código. Un ZIP solo se elimina si no es la única copia que se quiere conservar.

## Problemas habituales

| Problema | Qué revisar |
|---|---|
| No arranca | Error de la terminal, Java, Docker, MySQL y puerto 8080 |
| Fallo después de recompilar | Detener y arrancar una sola instancia con clean |
| Stripe devuelve 401 | Reautorizar y arrancar el listener |
| Webhook devuelve 503 | Revisar el secreto whsec_ del proceso y reiniciar |
| Pago en Stripe pero pedido pendiente | Revisar el evento real; no pagar otra vez |
| Catálogo o checkout devuelve 503 | Comprobar /api/shop/status |
| Imagen no visible | Revisar ruta y archivo en uploads |
| Cambio de rol no aparece | Cerrar sesión y volver a entrar |

No se debe marcar un pedido como pagado para ocultar un fallo del webhook: antes hay que comprobar el pago real.

## Pendiente

- Acceso con Google.
- Recuperación de contraseña por correo.
- Reserva o reducción automática de stock al comprar.
- Más pruebas de administración, imágenes, anuncios y cierre.
- Migraciones y configuración de producción.
- Revisión de pagos reales, almacenamiento y copias.
- Gestión completa de cancelaciones, expiraciones y devoluciones.

Crear nuevos códigos o configurar su vigencia se deja para más adelante. Restringir usuarios se ha quitado del alcance actual.

## Trabajo con Git

Un commit guarda una versión local. Push la envía a GitHub. Fusionar una rama incorpora su trabajo en otra. Desplegar pone la aplicación en un entorno donde se pueda utilizar.

Antes de publicar: revisar cambios, ejecutar pruebas, comprobar que no hay secretos y actualizar la documentación afectada.

La wiki tiene su propio repositorio .wiki.git y sus propios commits.
