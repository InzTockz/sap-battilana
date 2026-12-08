# SAP Battilana · API de consultas a SAP Business One

API REST de **solo lectura** que expone datos de **SAP Business One (sobre SAP HANA)** para que otras aplicaciones internas puedan consultarlos sin entrar a SAP: clientes, vendedores, artículos y stock, pedidos en borrador, facturas por cobrar y por pagar, y reportes de cartera.

Forma parte de una arquitectura de microservicios: se registra en un servidor **Eureka** con el nombre `sap-service`.

## Tecnologías

- **Java 21** y **Spring Boot 4** (Spring Web MVC, Spring Data JPA)
- **SAP HANA** con el driver JDBC oficial (`ngdbc`)
- **Spring Cloud Netflix Eureka Client** para descubrimiento de servicios
- **Lombok**
- **Maven** (incluye Maven Wrapper)
- **Docker** y **Docker Compose**

## Funcionalidades

| Módulo | Qué permite consultar |
|---|---|
| **Clientes** | Listado de clientes, búsqueda por código, clientes de un vendedor, búsqueda por nombre y clientes con deuda. |
| **Vendedores** | Listado de vendedores y búsqueda por código. |
| **Artículos** | Artículos por almacén, búsqueda por nombre, stock de un artículo en un almacén, unidades de medida y precios especiales por cliente y lista de precios. |
| **Borradores (pedidos)** | Pedidos en borrador por vendedor y rango de fechas, cabecera y detalle de un pedido, pedidos del día con la situación crediticia del cliente y pedidos aprobados. |
| **Facturas de cliente** | Facturas por cobrar (todas, por cliente, por vendedor o ambos), top 10 de deudas, top 10 de las más vencidas y resumen de cartera por antigüedad de deuda. |
| **Facturas de proveedor** | Facturas por pagar, filtradas por tipo de proveedor (importación o nacional) y por fechas de vencimiento. |

## Estructura del proyecto

```
src/main/java/com/battilana/sap/
├── controller/   # Endpoints REST
├── service/      # Interfaces de la lógica de negocio
│   └── impl/     # Implementaciones
├── repository/   # Consultas a SAP (JPQL y SQL nativo de HANA)
├── entity/       # Mapeo de tablas de SAP B1 (OCRD, OINV, OITM, ODRF, OSLP...)
└── dto/          # Respuestas de los reportes (Java records)
```

## Requisitos

- Java 21
- Acceso de red a una base de datos SAP HANA con SAP Business One y un usuario con permisos de lectura
- (Opcional) Docker y Docker Compose
- (Opcional) Un servidor Eureka. Sin él la API funciona igual, pero mostrará en consola avisos de que no puede registrarse.

## Configuración

Las credenciales no se guardan en el código: se leen de variables de entorno. Copia el archivo de ejemplo y complétalo:

```bash
cp .env.example .env
```

```env
DB_URL=jdbc:sap://<host>:<puerto>
DB_USER=<usuario>
DB_PASSWORD=<contraseña>
```

Otros valores en `src/main/resources/application.properties`:

| Propiedad | Valor por defecto | Descripción |
|---|---|---|
| `server.port` | `8082` | Puerto de la API |
| `spring.jpa.properties.hibernate.default_schema` | esquema de producción | Esquema de SAP B1 que se consulta (hay uno de pruebas comentado) |
| `eureka.client.service-url.defaultZone` | `http://eureka-server:8761/eureka/` | Dirección de Eureka. Para desarrollo local, usa la línea comentada con `localhost`. |

## Cómo levantarlo

### Opción 1: con Maven

```bash
# Linux / macOS
export DB_URL=jdbc:sap://<host>:<puerto> DB_USER=<usuario> DB_PASSWORD=<contraseña>
./mvnw spring-boot:run
```

```powershell
# Windows (PowerShell)
$env:DB_URL="jdbc:sap://<host>:<puerto>"; $env:DB_USER="<usuario>"; $env:DB_PASSWORD="<contraseña>"
.\mvnw.cmd spring-boot:run
```

La API queda disponible en `http://localhost:8082`.

### Opción 2: con Docker Compose

El `docker-compose.yml` usa una red externa compartida con los demás microservicios. Créala una sola vez:

```bash
docker network create network-battilana
docker compose up -d --build
```

La API queda disponible en `http://localhost:8081` (el contenedor expone el `8082` interno en el `8081` del host).

## Endpoints

Todas las rutas empiezan con `/api/v2`. Todas son `GET`.

### Clientes · `/clientes`

| Ruta | Descripción |
|---|---|
| `/clientes` | Lista todos los clientes |
| `/clientes/{cardCode}` | Busca un cliente por su código |
| `/clientes/vendedor/{idVendedor}` | Clientes asignados a un vendedor |
| `/clientes/vendedor/{idVendedor}/nombres?cardName=` | Clientes de un vendedor filtrados por nombre |
| `/clientes/deudor` | Clientes con deuda |
| `/clientes/deudor/vendedor?idVendedor=` | Clientes con deuda de un vendedor |

### Vendedores · `/vendedores`

| Ruta | Descripción |
|---|---|
| `/vendedores` | Lista todos los vendedores |
| `/vendedores/{slpCode}` | Busca un vendedor por su código |

### Artículos · `/articulos`

| Ruta | Descripción |
|---|---|
| `/articulos/{idAlmacen}` | Artículos de un almacén |
| `/articulos/articulos/{idAlmacen}?nombre=` | Artículos de un almacén filtrados por nombre |
| `/articulos/stock/articulo/{idArticulo}/almacen/{idAlmacen}` | Stock de un artículo en un almacén |
| `/articulos/umg` | Grupos de unidades de medida |
| `/articulos/umm` | Unidades de medida |
| `/articulos/precios-especiales?cardCode=&itemCode=&priceList=` | Precio especial de un artículo para un cliente |

### Borradores (pedidos) · `/borradores`

| Ruta | Descripción |
|---|---|
| `/borradores/vendedor/{idVendedor}?fechaInicio=&fechaFin=` | Pedidos en borrador de un vendedor (fechas `AAAA-MM-DD`) |
| `/borradores/id/{docEntryId}` | Cabecera de un pedido |
| `/borradores/detalle/{docEntryId}` | Líneas de un pedido |
| `/borradores/pedidos-diario` | Pedidos del día con condición de pago, límite de crédito, deuda vencida y por vencer del cliente |
| `/borradores/aprobados` | Pedidos aprobados |

### Facturas de cliente · `/facturas-cliente`

| Ruta | Descripción |
|---|---|
| `/facturas-cliente/facturas-por-cobrar` | Todas las facturas pendientes de cobro |
| `/facturas-cliente/facturas-por-cobrar/cliente/{ruc}` | Por cliente |
| `/facturas-cliente/facturas-por-cobrar/vendedor/{slpCode}` | Por vendedor |
| `/facturas-cliente/facturas-por-cobrar/vendedor/{slpCode}/cliente/{ruc}` | Por vendedor y cliente |
| `/facturas-cliente/facturas-por-cobrar/top-diez` | Los 10 clientes con mayor deuda |
| `/facturas-cliente/facturas-por-cobrar/vencidos/top-diez` | Las 10 deudas más vencidas |
| `/facturas-cliente/resumen-cartera` | Cartera por antigüedad: no vencido, 0-30, 31-45, 46-60, 61-90, 91-180 y más de 180 días |

### Facturas de proveedor · `/facturas`

| Ruta | Descripción |
|---|---|
| `/facturas` | Todas las facturas de proveedor |
| `/facturas/fechas?fecha1=&fecha2=` | Facturas abiertas por rango de vencimiento |
| `/facturas/imp` | Facturas de proveedores de importación |
| `/facturas/imp/fechas?fecha1=&fecha2=` | Ídem, por rango de vencimiento |
| `/facturas/p` | Facturas de proveedores nacionales |
| `/facturas/p/fechas?fecha1=&fecha2=` | Ídem, por rango de vencimiento |

### Ejemplo

```bash
curl "http://localhost:8082/api/v2/facturas-cliente/resumen-cartera"
```

```json
[
  {
    "noVencido": 0.00,
    "vencido0a30": 0.00,
    "vencido31a45": 0.00,
    "vencido46a60": 0.00,
    "vencido61a90": 0.00,
    "vencido91a180": 0.00,
    "vencido180aMas": 0.00
  }
]
```

## Decisiones de diseño

- **Solo lectura sobre SAP**: `ddl-auto=none`, porque Hibernate nunca debe crear ni modificar tablas de SAP. Las escrituras en SAP B1 se hacen por sus canales oficiales, no por la base de datos.
- **SQL nativo para los reportes**: la cartera por antigüedad, los pedidos del día y el top 10 cruzan varias tablas y agregan montos. Esto es más claro y eficiente en SQL de HANA que en JPQL.
- **DTOs como `record`**: los reportes devuelven solo los campos necesarios, inmutables, en lugar de entidades completas.
- **Credenciales por variables de entorno**: el `.env` está en `.gitignore` y solo se versiona `.env.example`.
- **Pool de conexiones pequeño** (máximo 5): para no cargar la base de datos de producción de SAP.
- **Capas controller → service → repository**: los servicios se definen como interfaces con su implementación en `impl/`.

## Pendientes y mejoras

- Agregar pruebas unitarias y de integración (hoy solo existe la prueba de arranque del contexto).
- Manejo centralizado de errores (`@ControllerAdvice`) para responder `404` cuando un recurso no existe.
- Documentación interactiva con OpenAPI/Swagger.
- Paginación en los listados grandes (clientes, facturas).
- Mover el nombre del esquema de SAP a una variable de entorno.

## Autor

**Fredy Hurtado** · [GitHub @InzTockz](https://github.com/InzTockz)
