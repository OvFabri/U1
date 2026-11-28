# Evidencia U01 · Entorno reproducible y primer arranque

## Código entregado

El proyecto Spring Boot 4.1.0 usa Java 21 como destino de compilación y conserva JDK 25 como JDK de trabajo. Se agregó el punto de entrada `BackendAcademicoApplication`, configuración externa en `application.properties`, una prueba de carga del contexto y `.gitignore`. El README y la clase de verificación inicial se retiraron según los pasos del manual.

La configuración base queda en `server.port=8080`.

## Entorno y comprobación

- JDK: OpenJDK 25.0.4.1 (Eclipse Temurin)
- Maven Wrapper: Apache Maven 3.9.11
- Compilación: `maven.compiler.release=21`
- Pruebas: `./mvnw -B test`
- Resultado: **BUILD SUCCESS**; 1 prueba, 0 fallos, 0 errores, 0 omitidas.

La salida detallada está en `pruebas.txt`.

## Reto: cambiar el puerto sin recompilar

Se ejecutó `SERVER_PORT=8081 ./mvnw -B spring-boot:run`. El registro confirma `Tomcat started on port 8081`. Una solicitud HTTP local a `/` recibió 404: el servidor arrancó correctamente, pero U01 aún no implementa una ruta para esa dirección.

Después se quitó la variable `SERVER_PORT` y se inició de nuevo la app. Spring Boot tomó el valor base `server.port=8080` y el registro confirma `Tomcat started on port 8080`. La solicitud local a `/` también recibió 404 por la misma razón. Los registros de ambos arranques están en `servidor-8081.txt` y `servidor-8080.txt`.

## ¿Por qué no hace falta recompilar?

`SERVER_PORT` es configuración del entorno. Spring Boot la lee al arrancar y la aplica a la propiedad `server.port`, que configura el servidor embebido. Cambiar esa variable solo cambia el valor de configuración que recibe el proceso; no cambia los archivos `.java` ni el bytecode. Por eso se puede arrancar el mismo artefacto en 8081 y luego volver a 8080 sin recompilar.

## Rama

El trabajo está en la rama local `reto/u01-puerto-externo`.
