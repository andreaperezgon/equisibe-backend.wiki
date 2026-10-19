# Pruebas del backend

[Volver al índice](Home)

Las pruebas automatizadas comprueban el código sin tener que repetir cada operación desde la web.

Desde la carpeta que contiene pom.xml:

~~~bash
MAVEN_OPTS="-Xmx256m" mvn test
~~~

Las pruebas que usan el perfil test trabajan con H2, una base temporal, y desactivan Docker Compose.

Para comprobar descuentos y cálculos relacionados:

~~~bash
MAVEN_OPTS="-Xmx256m" mvn -Dtest=PromotionalDiscountServiceTest,OrderServiceTest,CartShippingTotalsTest test
~~~

## Compilar no es lo mismo que probar

~~~bash
MAVEN_OPTS="-Xmx256m" mvn -DskipTests compile
~~~

Este comando comprueba que el código compila, pero no ejecuta las pruebas.

## Pruebas existentes

Hay pruebas de autenticación, repositorios, productos, contacto, direcciones, favoritos, cesta, envío, checkout, pedidos, pagos, webhook, rebajas y descuentos.

Administración reciente, imágenes, anuncios y cierre todavía necesitan más pruebas automatizadas específicas.

Durante la integración en main, la usuaria confirmó la ejecución correcta de la batería del backend. Esto describe aquella comprobación: no garantiza que futuras versiones sigan pasando sin volver a ejecutarla.

## Qué conviene comprobar antes de publicar

- Que una cuenta no consulte datos privados de otra.
- Que CUSTOMER no pueda usar rutas ADMIN.
- Que el servidor no acepte importes manipulados.
- Que los códigos desconocidos o desactivados se rechacen.
- Que los importes del pedido coincidan con los enviados a Stripe.
- Que un webhook repetido no duplique cambios.
- Que no se salten estados de preparación.
- Que el cierre impida nuevas compras también mediante peticiones directas.

Registrar fecha, commit, comando, resultado y error permite repetir una prueba. No adjuntar claves, sesiones ni datos privados.

Esta redacción no ha ejecutado una nueva batería de pruebas.
