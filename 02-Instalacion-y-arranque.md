# Instalación y arranque

[Volver al índice](Home)

## Requisitos

Git, Java 21, Maven y Docker con Docker Compose. Para probar pagos también se necesita Stripe CLI y acceso al entorno de prueba correspondiente.

Comprueba las instalaciones:

~~~bash
java -version
mvn -version
docker compose version
stripe version
~~~

## Descargar el código

~~~bash
git clone https://github.com/andreaperezgon/equisibe-backend.git
cd equisibe-backend
~~~

Actualmente el trabajo documentado está integrado en main. En una instalación ya existente, asegúrate de entrar en la carpeta que contiene pom.xml: puede haber una carpeta interior con el mismo nombre.

## Preparar MySQL

Con Docker abierto, desde la carpeta del backend:

~~~bash
docker compose up -d mysql
~~~

compose.yaml define MySQL 8.4 y la base equisibe en el puerto 3306. El volumen equisibe_mysql_data conserva los datos entre reinicios.

Las credenciales del archivo son de desarrollo. No deben reutilizarse sin revisar en producción.

Spring Boot también incorpora integración con Docker Compose; mantén Docker disponible al arrancar.

## Terminal de Stripe

Solo es necesaria para comprobar pagos:

~~~bash
stripe login
stripe listen --events checkout.session.completed,checkout.session.async_payment_succeeded --forward-to localhost:8080/api/payments/stripe/webhook
~~~

Espera a Ready y deja la terminal abierta. El comando muestra un secreto que empieza por whsec_. Ese valor permite comprobar los avisos de pago.

## Terminal del backend

Desde la carpeta con pom.xml, ejecuta en Git Bash:

~~~bash
read -r -s -p "Pega la clave secreta de prueba y pulsa Enter: " STRIPE_SECRET_KEY
echo
export STRIPE_SECRET_KEY

read -r -s -p "Pega el secreto whsec del listener y pulsa Enter: " STRIPE_WEBHOOK_SECRET
echo
export STRIPE_WEBHOOK_SECRET

MAVEN_OPTS="-Xmx256m" mvn spring-boot:run -Dspring-boot.run.jvmArguments="-Xmx512m"
~~~

La clave sk_test_ permite preparar pagos. El secreto whsec_ comprueba los avisos. Son valores distintos y deben corresponder al mismo entorno de Stripe.

Espera a Started EquisibeBackendApplication. El servidor estará en http://localhost:8080. El frontend se arranca siguiendo su propia wiki.

Las opciones Xmx limitan la memoria. Las variables exportadas pertenecen a esa terminal: una nueva terminal no las recibe automáticamente.

La configuración revisada no carga .env.local automáticamente. Tener una clave escrita en ese archivo no garantiza que el proceso la reciba.

## Datos de ejemplo

El catálogo de ejemplo se carga únicamente con app.seed-products=true y cuando no hay productos. Se puede usar la variable APP_SEED_PRODUCTS=true al arrancar.

EQUISIBE10 y EQUISIBE20 se crean al arrancar si faltan. Los anuncios de ejemplo se crean desde el panel y empiezan desactivados.

## Reiniciar

Ctrl+C detiene el proceso de la terminal. Para un arranque limpio:

~~~bash
MAVEN_OPTS="-Xmx256m" mvn clean spring-boot:run -Dspring-boot.run.jvmArguments="-Xmx512m"
~~~

Si Stripe pierde la autorización, repite stripe login y el listener. Si cambia su secreto whsec_, actualiza la variable y reinicia el backend.
