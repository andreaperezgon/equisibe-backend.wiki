# API: comunicación con el servidor

[Volver al índice](Home)

La API local empieza por http://localhost:8080/api.

Una ruta o endpoint es una dirección que recibe una petición. El método indica la operación:

- GET: consultar.
- POST: crear o ejecutar una acción.
- PUT: actualizar.
- DELETE: eliminar.

Los datos se envían normalmente en JSON. Las imágenes usan FormData y el webhook recibe el cuerpo original de Stripe.

## Sesión y token CSRF

La sesión utiliza una cookie llamada JSESSIONID. Para enviarla con Axios se usa withCredentials: true.

Antes de modificar datos:

1. Pedir GET /auth/csrf.
2. Conservar la cookie.
3. Usar la cabecera indicada por headerName y el valor token.
4. Enviar la operación desde la misma sesión.

El token CSRF ayuda a evitar que otra página envíe acciones no deseadas con nuestra sesión. Tras iniciar sesión se solicita uno nuevo.

Registro, login y contacto son públicos, pero también requieren CSRF. El webhook no usa CSRF: comprueba la firma de Stripe.

## Cuentas y contacto

| Método | Ruta | Uso |
|---|---|---|
| GET | /auth/csrf | Obtener token CSRF |
| POST | /auth/register | Registrar cliente |
| POST | /auth/login | Iniciar sesión |
| GET | /auth/me | Consultar la cuenta actual |
| POST | /auth/logout | Cerrar sesión |
| POST | /contacts | Guardar consulta de contacto |

Registro: name, email y password. La contraseña admite de 8 a 64 caracteres.

Login: email y password. Contacto: name, email y message.

Registro y contacto devuelven 201 cuando se crean. Login y logout devuelven 204 cuando terminan correctamente.

## Catálogo y datos del cliente

| Método | Ruta | Uso |
|---|---|---|
| GET | /products | Listar prendas activas |
| GET | /products/{id} | Consultar una prenda activa |
| GET | /product-images/{filename} | Mostrar una imagen subida |
| GET | /favorites | Listar favoritos propios |
| PUT | /favorites/{productId} | Añadir favorito |
| DELETE | /favorites/{productId} | Quitar favorito |
| GET | /addresses | Listar direcciones propias |
| GET | /addresses/{id} | Consultar dirección propia |
| POST | /addresses | Crear dirección |
| PUT | /addresses/{id} | Editar dirección propia |

Catálogo e imágenes son públicos. Direcciones y favoritos requieren sesión; las modificaciones requieren CSRF.

El catálogo devuelve price como precio efectivo y originalPrice como precio anterior cuando existe una rebaja válida.

Dirección: recipientName, phone, addressLine1, addressLine2, city, province, postalCode y countryCode. addressLine2 y province son opcionales. El país admitido es ES y el código postal tiene cinco cifras.

## Cesta, checkout y pedidos

Checkout es el paso final donde se comprueban la dirección y los importes antes de pagar.

| Método | Ruta | Uso |
|---|---|---|
| POST | /cart/validate | Comprobar productos, tallas, stock e importes |
| POST | /checkout/validate | Comprobar compra y código |
| GET | /orders | Consultar pedidos propios |
| GET | /orders/{id} | Consultar un pedido propio |
| POST | /orders | Crear pedido pendiente |
| POST | /orders/{id}/checkout-session | Preparar pago en Stripe |

Estas rutas requieren sesión. Las operaciones POST requieren CSRF.

Ejemplo de petición para comprobar compra o crear un pedido:

~~~json
{
  "shippingAddressId": 1,
  "items": [
    { "productId": 1, "size": "S", "quantity": 1 }
  ],
  "promoCode": "EQUISIBE10"
}
~~~

Los identificadores son ejemplos: deben existir y pertenecer a la cuenta cuando corresponda. promoCode es opcional. Para /cart/validate solo se envía items.

La comprobación devuelve shippingAddress y cart. En cart se incluyen:

- valid: si la cesta es válida.
- items e issues: líneas e incidencias.
- subtotal, shippingCost y total: subtotal, envío y total.
- promoCode y discountAmount: código y ahorro.
- originalSubtotal: subtotal antes del código.
- currency: moneda.

Las incidencias pueden ser PRODUCT_UNAVAILABLE, INVALID_SIZE o INSUFFICIENT_STOCK. Si valid es false no debe continuarse al pago.

Crear un pedido devuelve 201 con su id. Preparar el pago devuelve sessionId y url. El frontend solo acepta redirección HTTPS a checkout.stripe.com.

## Productos de administración

Todas estas rutas requieren ADMIN. Las modificaciones también requieren CSRF.

| Método | Ruta | Uso |
|---|---|---|
| GET | /admin/products | Listar prendas activas y retiradas |
| GET | /admin/products/{id} | Consultar prenda |
| POST | /admin/products | Crear prenda |
| PUT | /admin/products/{id} | Editar datos |
| PUT | /admin/products/{id}/active | Retirar o reactivar |
| PUT | /admin/products/{id}/stock | Cambiar unidades por talla |
| PUT | /admin/products/{id}/sale | Establecer o quitar rebaja |
| POST | /admin/product-images | Subir imagen |

Crear o editar requiere name, description, price, imageUrl y category.

Retirar o reactivar:

~~~json
{ "active": false }
~~~

Cambiar stock:

~~~json
{ "stockBySize": { "S": 5, "M": 4, "L": 2, "XL": 0 } }
~~~

Se envían todas las tallas actuales con enteros no negativos. En productos de talla única se envía únicamente TU. Esta operación no cambia el tipo de tallas de la prenda.

Establecer rebaja:

~~~json
{ "salePrice": 39.90 }
~~~

Para quitarla se envía salePrice: null. Debe ser mayor que cero y menor que el precio habitual.

La respuesta administrativa usa price para el precio habitual y salePrice para la rebaja.

La subida usa el campo multipart file. Admite JPG y PNG de hasta 10 MB y 16 megapíxeles. Devuelve imageUrl. Con FormData no se fija Content-Type manualmente: el navegador completa la cabecera.

## Pedidos de administración

| Método | Ruta | Uso |
|---|---|---|
| GET | /admin/orders | Listar pedidos pagados y en preparación, envío o entrega |
| GET | /admin/orders/{id} | Ver detalle |
| PUT | /admin/orders/{id}/status | Avanzar estado |

Requieren ADMIN; PUT necesita CSRF.

~~~json
{ "status": "PREPARING" }
~~~

La secuencia es PAID → PREPARING → SHIPPED → DELIVERED. Esta ruta no confirma pagos pendientes.

## Anuncios

| Método | Ruta | Uso |
|---|---|---|
| GET | /popups/active | Consultar anuncio público; 204 si no hay |
| GET | /admin/popups | Listar anuncios |
| POST | /admin/popups | Crear desactivado |
| PUT | /admin/popups/{id} | Editar |
| PUT | /admin/popups/{id}/active | Activar o desactivar |
| DELETE | /admin/popups/{id} | Eliminar |
| POST | /admin/popups/examples | Crear ejemplos que falten |

Las rutas /admin requieren ADMIN y CSRF si modifican datos.

~~~json
{
  "title": "10 % DE BIENVENIDA",
  "text": "Gracias por descubrir Equisibé.",
  "promoCode": "EQUISIBE10"
}
~~~

El código puede estar vacío. Si se indica, debe existir y estar activo. Los anuncios de esta versión no tienen imágenes.

## Cierre de Tienda

| Método | Ruta | Uso |
|---|---|---|
| GET | /shop/status | Estado público de Tienda |
| PUT | /admin/shop/settings | Guardar configuración; ADMIN y CSRF |

~~~json
{
  "closed": true,
  "title": "Estamos preparando la próxima colección",
  "text": "Volvemos pronto.",
  "countdownEnabled": true,
  "countdownTarget": "2026-12-01T09:00:00Z"
}
~~~

La fecha es ilustrativa. Se envía en formato ISO 8601. Sin cuenta atrás: countdownEnabled: false y countdownTarget: null.

La respuesta incluye serverNow para calcular el tiempo restante. Llegar a cero no abre la tienda.

## Avisos de Stripe

POST /payments/stripe/webhook recibe el contenido original y la cabecera Stripe-Signature. Devuelve 204 cuando el evento se acepta.

Se procesan checkout.session.completed y checkout.session.async_payment_succeeded cuando el pago está confirmado. Se comprueban firma, entorno de prueba, pedido, sesión, importe y moneda.

## Códigos de respuesta habituales

| Código | Significado |
|---|---|
| 200 | Consulta o actualización correcta |
| 201 | Recurso creado |
| 204 | Operación correcta sin cuerpo de respuesta |
| 400 | Datos incorrectos, código no válido o firma inválida |
| 401 / 403 | Problema de sesión, permisos o CSRF |
| 404 | Recurso no encontrado o no accesible |
| 409 | Estado incompatible o conflicto |
| 413 | Archivo o petición demasiado grande |
| 503 | Tienda cerrada o webhook sin configurar, según la ruta |

El cuerpo de los errores depende de Spring. No se debe asumir que siempre devuelve el mensaje interno.
