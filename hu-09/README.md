# HU-09 · Is this driver cleared to work?

The core of my user story, extracted from the [course service](https://github.com/FRRe-DS/2026-02-TPI) so it can be read
and run on its own. Plain Java 21: no Spring and no database.

```bash
mvn test    # 16 tests
```

| Where | What to look at |
|---|---|
| [`EligibilityChecker`](src/main/java/ar/edu/utn/frre/m3/domain/eligibility/EligibilityChecker.java) | The rule: driver, vehicle, licence and insurance. It returns **every** reason, not just the first one, and until when the answer is valid |
| [`CheckDriverAptitudeService`](src/main/java/ar/edu/utn/frre/m3/application/usecase/CheckDriverAptitudeService.java) | The use case: finds the driver, checks who is asking and applies the rule |
| [`port/`](src/main/java/ar/edu/utn/frre/m3/application/port/) | What the use case needs from outside. In the service, JPA, Spring Security and the system clock plug in here |
| [`src/test`](src/test/java/ar/edu/utn/frre/m3/) | Tests with a fixed clock, so expiry dates never make them fail by surprise |

`ClockPort`, `CurrentPrincipalPort`, the two exceptions and the three enums in `domain/` come from my team; the rest is mine.
