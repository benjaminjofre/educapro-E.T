# educapro-E.T

Arquitectura de microservicios desarrollada con Java y Spring Boot para la gestión de una plataforma educativa: usuarios, catálogo, ventas, académica y enrutamiento mediante gateway.

## Arquitectura

El proyecto es un proyecto padre Maven que agrupa cinco módulos independientes:

| Módulo | Responsabilidad |
|---|---|
| `gateway` | Punto de entrada y enrutamiento hacia los microservicios |
| `ms-usuarios` | Gestión de usuarios y seguridad |
| `ms-catalogo` | Gestión del catálogo |
| `ms-ventas` | Gestión de ventas |
| `ms-academico` | Gestión académica |

## Tecnologías

- Java 21
- Spring Boot 4.1.3
- Spring Data JPA
- Spring Security
- JWT (JJWT)
- Spring Cloud Gateway WebFlux
- MySQL
- H2 para pruebas
- SpringDoc OpenAPI
- Maven
- Lombok
- JaCoCo
- Spring Boot Actuator

## Requisitos

- JDK 21
- Maven 3.9 o superior
- MySQL
- Git

## Estructura del proyecto

```text
educapro-E.T/
├── pom.xml
├── gateway/
├── ms-usuarios/
├── ms-catalogo/
├── ms-ventas/
└── ms-academico/
```

Cada módulo contiene su propio `pom.xml` y sigue la estructura estándar de Maven:

```text
src/
├── main/
│   ├── java/
│   └── resources/
└── test/
    └── java/
```

## Instalación

Clona el repositorio:

```bash
git clone https://github.com/benjaminjofre/educapro-E.T.git
cd educapro-E.T
```

Compila todos los módulos:

```bash
./mvnw clean install
```

Nota: el proyecto padre no incluye actualmente un wrapper Maven. Puedes usar Maven instalado globalmente:

```bash
mvn clean install
```

## Ejecución

Desde cada módulo, ejecuta:

```bash
cd gateway
mvn spring-boot:run
```

Repite el proceso para los microservicios requeridos:

```bash
cd ms-usuarios
mvn spring-boot:run
```

```bash
cd ms-catalogo
mvn spring-boot:run
```

```bash
cd ms-ventas
mvn spring-boot:run
```

```bash
cd ms-academico
mvn spring-boot:run
```

## Configuración

Los microservicios utilizan Spring Data JPA y el controlador MySQL. Define sus propiedades de conexión y JWT en `src/main/resources/application.properties` o `application.yml`, por ejemplo:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/educapro
spring.datasource.username=tu_usuario
spring.datasource.password=tu_password
spring.jpa.hibernate.ddl-auto=update
```

Los nombres reales de las propiedades, puertos y rutas pueden variar según la configuración incluida en cada módulo.

## Pruebas

Para ejecutar las pruebas de todos los módulos:

```bash
mvn test
```

Los microservicios incluyen H2 como base de datos de prueba y integración con JaCoCo para generar reportes de cobertura.

## Documentación API

Los módulos basados en Spring MVC incluyen SpringDoc OpenAPI. Una vez iniciados, la documentación puede estar disponible en rutas similares a:

```text
http://localhost:<puerto>/swagger-ui.html
http://localhost:<puerto>/swagger-ui/index.html
```

## Contribuciones

1. Crea una rama desde `main`.
2. Realiza los cambios en el módulo correspondiente.
3. Ejecuta las pruebas.
4. Envía un Pull Request con una descripción clara.

## Licencia

No se ha definido una licencia en el repositorio. Añade un archivo de licencia antes de distribuir o reutilizar el proyecto públicamente.
