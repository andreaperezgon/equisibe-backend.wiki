# Descripción y tecnologías

[Volver al índice](Home)

El backend es el servidor de Equisibé. Recibe las peticiones de la web, comprueba que sean válidas, aplica las reglas y guarda los datos.

Por ejemplo: al preparar una compra, comprueba las prendas, la talla, la cantidad, la dirección y el precio. El precio calculado en el navegador no se utiliza como importe definitivo.

## Tecnologías

| Tecnología | Para qué se usa |
|---|---|
| Java 21 | Lenguaje del servidor |
| Spring Boot 4.1.1 | Arranque y configuración de la aplicación |
| Spring MVC | Rutas HTTP que utiliza la web |
| Spring Security | Sesiones y permisos |
| Bean Validation | Validar los datos recibidos |
| Spring Data JPA y Hibernate | Trabajar con la base desde clases Java |
| MySQL 8.4 | Guardar los datos de la aplicación |
| Docker Compose | Ejecutar MySQL en desarrollo |
| Stripe Java 34.0.0 | Crear pagos en entorno de prueba |
| JUnit y Mockito | Comprobar código de forma automática |
| H2 | Base temporal para pruebas |

Las dependencias y su configuración se encuentran en pom.xml.

## Qué gestiona

Cuentas, contacto, productos, stock por talla, rebajas, imágenes, direcciones, favoritos, compra, pedidos, pagos de prueba, anuncios y cierre de Tienda.

## Roles

- CUSTOMER: operaciones de cliente y datos propios.
- ADMIN: administración de productos, pedidos, anuncios y configuración de Tienda.

El registro público no permite elegir ADMIN. El rol se asigna de forma controlada. No hay contraseñas ni cuentas personales publicadas en esta wiki.

## Límites de la versión

Se trabaja con España, moneda EUR y Stripe en pruebas. Los códigos previstos son EQUISIBE10 y EQUISIBE20.

El stock se valida, pero todavía no se reserva ni se reduce automáticamente al pagar. El panel actual permite ajustar las cantidades manualmente.

La configuración local no se considera preparada para ventas reales sin una revisión adicional.
