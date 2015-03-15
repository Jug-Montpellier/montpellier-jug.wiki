Data Layer is based on Jooq, why ? Hum well ... just for fun :-p

That being said, here are some basic:
* Records, DTOs and DAOs are generated at [build time](https://github.com/Jug-Montpellier/montpellier-jug/blob/master/montpellier-jug-store/pom.xml#L168).
* Generated DAO are exposed as [blueprint (OSGi) services](https://github.com/Jug-Montpellier/montpellier-jug/blob/master/montpellier-jug-store/src/main/resources/OSGI-INF/blueprint/context.xml#L100).

