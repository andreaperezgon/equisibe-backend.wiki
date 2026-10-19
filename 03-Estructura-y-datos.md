# Estructura y base de datos

[Volver al índice](Home)

## Organización del código

| Carpeta | Responsabilidad |
|---|---|
| controller | Recibir peticiones HTTP y devolver respuestas |
| dto | Definir los datos de entrada y salida |
| service | Aplicar las reglas de negocio |
| repository | Consultar y guardar datos |
| model | Representar entidades y relaciones |
| config | Configurar seguridad, Stripe, CORS y otras funciones |

Un DTO transporta datos entre la API y quien la utiliza. Una entidad representa datos guardados mediante JPA.

La separación no es idéntica en todas las funciones: ShopSettingsController también actualiza la configuración y ProductImageController gestiona los archivos.

## Datos principales

| Modelo | Información |
|---|---|
| User | Nombre, correo, contraseña codificada, rol y estado |
| ShippingAddress | Dirección de un usuario |
| Product | Prenda, precios, imagen, categoría y estado |
| Stock por talla | Mapa de cantidades por talla del producto |
| Favorite | Relación única entre usuario y producto |
| Order | Cliente, dirección copiada, líneas, fecha, estado e importes |
| OrderItem | Copia de la prenda, talla, cantidad y precio comprado |
| OrderPayment | Preparación y sesión del pago |
| PromotionalCode | Código, porcentaje y estado |
| PromotionalPopup | Título, texto, código, estado y fecha |
| ShopSettings | Cierre de Tienda y cuenta atrás; registro con id 1 |
| Contact | Mensaje enviado desde contacto |

OrderItem y el stock son colecciones de valores asociadas a otros modelos. Las imágenes están en archivos: la base guarda su dirección.

## Flujo de compra

1. Comprobar la dirección, las prendas y sus cantidades.
2. Calcular los precios y el código promocional, si existe.
3. Crear un pedido PENDING_PAYMENT con los datos comprobados.
4. Preparar la sesión de Stripe con ese importe.
5. Recibir el webhook de pago.
6. Comprobar firma, entorno, sesión, pedido, importe y moneda.
7. Marcar PAID y permitir la gestión posterior.

Volver desde Stripe no confirma por sí solo el pago.

~~~mermaid
stateDiagram-v2
    [*] --> PENDING_PAYMENT
    PENDING_PAYMENT --> PAID: pago confirmado
    PAID --> PREPARING: preparación
    PREPARING --> SHIPPED: envío
    SHIPPED --> DELIVERED: entrega
~~~

El panel permite avanzar sin saltos ni retrocesos. Repetir el mismo estado no vuelve a hacer el cambio. CANCELLED y EXPIRED existen en el código, pero su gestión completa no está implementada.

Los pedidos guardan una copia de la dirección y las prendas. Cambiar después el catálogo no modifica lo que se registró en ellos.

## Reglas de precios

- El precio efectivo usa la rebaja cuando es válida.
- EQUISIBE10 y EQUISIBE20 descuentan respectivamente 10 % y 20 %.
- Se usa un código por pedido, sobre el precio efectivo de las prendas.
- El envío no se descuenta.
- Cada precio unitario se redondea a céntimos antes de sumar.
- El envío cuesta 3,95 € y es gratuito desde 80 € de subtotal tras descuento.
- El pedido guarda el importe que después se utiliza para Stripe.

## Stock y cambios simultáneos

Se comprueba el stock, pero todavía no hay reserva ni reducción automática al pagar.

Hay controles de versión en Order y PromotionalPopup y bloqueos en algunas operaciones de pagos, favoritos y estados. Sirven para evitar cambios incompatibles al trabajar varias peticiones a la vez. No significa que todo el catálogo esté protegido frente a cualquier cambio simultáneo.
