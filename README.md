# Desarrollo de Software · UTN FRRe 2026

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Arquitectura](https://img.shields.io/badge/arquitectura-hexagonal-informational)

[![HU-09 tests](https://github.com/gustavoffc/desarrollo-de-software-2026/actions/workflows/hu-09.yml/badge.svg)](https://github.com/gustavoffc/desarrollo-de-software-2026/actions/workflows/hu-09.yml)

> **In English:** an urban mobility platform built as microservices by a whole university course. My team owned the
> drivers and vehicles service, in **Java 21 and Spring Boot** with hexagonal architecture. I built the feature that
> decides whether a driver is cleared to work and explains every reason when they are not. Its core runs on its own in
> [`hu-09/`](hu-09/).

| Our service, as a team | |
|---|---|
| **518** tests | unit, integration, security and architecture rules (ArchUnit) |
| **84** routes | REST API with OpenAPI contract, plus web screens |
| **12** migrations | versioned database with Flyway and PostgreSQL |
| Around it | events with RabbitMQ, sign-in with Keycloak, metrics with OpenTelemetry, CI and Docker images |

Lo que hice en la materia: mi parte del **TPI**, una plataforma de movilidad urbana en microservicios que
construyó todo el curso, y el **trabajo de investigación sobre idempotencia y control de concurrencia** (Grupo 2).

## 1 · TPI: módulo M3, Conductores y Vehículos

El curso desarrolló una plataforma de movilidad dividida en módulos (M1…M6) que se integran por APIs y eventos.
Nuestro grupo tuvo a cargo el **M3**: alta y habilitación de conductores, sus documentos y sus vehículos.

- **Repositorio del curso:** [FRRe-DS/2026-02-TPI](https://github.com/FRRe-DS/2026-02-TPI) (mi fork: [gustavoffc/2026-02-TPI](https://github.com/gustavoffc/2026-02-TPI))
- **Stack:** Java 21 · Spring Boot 3 · Spring Security (JWT/Keycloak) · Spring Data JPA · PostgreSQL · Flyway · Docker Compose · OpenAPI

### Mi aporte: HU-09 «Consultar aptitud para trabajar»

Un conductor puede consultar si está habilitado para tomar viajes, y los otros módulos pueden consultar la
aptitud de uno o de varios conductores a la vez. La regla de negocio vive en el dominio, sin depender del framework:

| Capa (hexagonal) | Clases |
|---|---|
| Dominio | [`EligibilityChecker`](https://github.com/FRRe-DS/2026-02-TPI/blob/main/src/main/java/ar/edu/utn/frre/m3/domain/eligibility/EligibilityChecker.java): evalúa documentos vencidos o faltantes, el vehículo y el estado del conductor, y devuelve **todos** los motivos (`EligibilityReason`), no solo el primero |
| Aplicación | puerto de entrada `CheckDriverAptitudeUseCase` y [`CheckDriverAptitudeService`](https://github.com/FRRe-DS/2026-02-TPI/blob/main/src/main/java/ar/edu/utn/frre/m3/application/usecase/CheckDriverAptitudeService.java): controla que un conductor solo consulte su propia aptitud y usa un `ClockPort` para que las fechas sean testeables |
| Adaptadores | [`DriverEligibilityAdapter`](https://github.com/FRRe-DS/2026-02-TPI/blob/main/src/main/java/ar/edu/utn/frre/m3/adapter/persistence/DriverEligibilityAdapter.java) (JPA → snapshots de dominio), [`IntegrationController`](https://github.com/FRRe-DS/2026-02-TPI/blob/main/src/main/java/ar/edu/utn/frre/m3/adapter/rest/IntegrationController.java) (REST individual y por lotes para otros módulos) y [`QualificationWebController`](https://github.com/FRRe-DS/2026-02-TPI/blob/main/src/main/java/ar/edu/utn/frre/m3/adapter/web/QualificationWebController.java) (vista Thymeleaf) |

El núcleo de la HU-09 está en [`hu-09/`](hu-09/) como proyecto independiente: Java puro, sin Spring ni base de datos,
con sus 16 pruebas de dominio y de caso de uso (`mvn -f hu-09/pom.xml test`).

En el servicio completo son **31 tests** (unitarios del dominio, del caso de uso y de los controladores con MockMvc), todos en verde:

```bash
git clone https://github.com/FRRe-DS/2026-02-TPI && cd 2026-02-TPI
./mvnw test -Dtest='EligibilityCheckerTest,CheckDriverAptitudeUseCaseTest,IntegrationControllerTest,QualificationWebControllerTest'
```

## 2 · Investigación: idempotencia, deduplicación y control de concurrencia

Temas 9 y 10 de la materia, aplicados al escenario del TPI (pasajeros que reservan conductores, pagos a conductores):

| Caso | Sin el concepto | Con el concepto |
|---|---|---|
| Idempotencia | La app reintenta → 2 reservas | `Idempotency-Key` → 1 reserva y la misma respuesta |
| Deduplicación | La cola reentrega → se paga 2 veces | Se registra el id del mensaje → la reentrega se descarta |
| Condición de carrera | Acreditaciones intercaladas → actualización perdida | Operación atómica en SQL |
| Control de concurrencia | Dos pasajeros piden al mismo conductor → doble asignación | Bloqueo optimista con `version` → un éxito y un 409 |

- [`investigacion-idempotencia-concurrencia/informe.pdf`](investigacion-idempotencia-concurrencia/informe.pdf): informe escrito
- [`presentacion.pdf`](investigacion-idempotencia-concurrencia/presentacion.pdf) y [`guia-teorica-y-guion.pdf`](investigacion-idempotencia-concurrencia/guia-teorica-y-guion.pdf): exposición del grupo
- Código de la demo (Python + SQLite, con pruebas que usan hilos reales): [wolkowyski/tp-investigacion-grupo2-ds](https://github.com/wolkowyski/tp-investigacion-grupo2-ds)

> Los datos personales de los integrantes están censurados en todos los documentos.

---

*Universidad Tecnológica Nacional · Facultad Regional Resistencia · Ingeniería en Sistemas de Información · 3.er año*
