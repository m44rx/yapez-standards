# Reglas comunes de calidad para microservicios Java

## Propósito y alcance

Esta guía define un estándar reutilizable para los microservicios Java que se compilan con Maven. Es un documento independiente: no forma parte del código ni de los cambios de ningún microservicio. Su adopción debe realizarse desde la configuración compartida de ingeniería (por ejemplo, un parent POM corporativo o una configuración central), no copiando reglas distintas en cada servicio.

## 1. Cobertura de pruebas con JaCoCo

- Todo microservicio debe ejecutar sus pruebas mediante el ciclo de vida estándar de Maven y medir la cobertura con JaCoCo.
- La cobertura de líneas ejecutadas (`LINE` / `COVEREDRATIO`) debe ser como mínimo **80 %** para el artefacto (`BUNDLE`).
- Maven debe fallar si no se alcanza el umbral; no basta con generar o publicar un reporte.
- La verificación debe ejecutarse en `prepare-package` (o en una fase anterior alcanzada por `package`). Así, tanto `mvn package` como `mvn verify` aplican la regla antes de dar por válida la compilación del JAR.
- La compilación no debe omitir las pruebas ni la regla de cobertura mediante opciones como `-DskipTests` o perfiles que desactiven el chequeo en CI.
- El umbral es un mínimo global del microservicio; los equipos deben procurar cobertura significativa y no escribir pruebas que solo ejecuten líneas sin verificar comportamiento.

Ejemplo orientativo para el parent POM compartido:

```xml
<plugin>
  <groupId>org.jacoco</groupId>
  <artifactId>jacoco-maven-plugin</artifactId>
  <version>${jacoco.version}</version>
  <executions>
    <execution>
      <id>attach-coverage-agent</id>
      <goals>
        <goal>prepare-agent</goal>
      </goals>
    </execution>
    <execution>
      <id>enforce-minimum-coverage</id>
      <phase>prepare-package</phase>
      <goals>
        <goal>check</goal>
      </goals>
      <configuration>
        <rules>
          <rule>
            <element>BUNDLE</element>
            <limits>
              <limit>
                <counter>LINE</counter>
                <value>COVEREDRATIO</value>
                <minimum>0.80</minimum>
              </limit>
            </limits>
          </rule>
        </rules>
      </configuration>
    </execution>
  </executions>
</plugin>
```

La versión debe administrarse centralmente. La configuración debe comprobar que los datos de cobertura se generan después de ejecutar las pruebas y que una ejecución sin cobertura no se considera aprobada.

## 2. Detección genérica de code smells con PMD

- Todos los microservicios deben ejecutar análisis estático de code smells con **PMD** mediante su plugin de Maven.
- PMD es el analizador base genérico y no requiere un servidor externo para aplicar reglas comunes en la compilación.
- El conjunto de reglas debe mantenerse en una configuración compartida y aplicarse de forma uniforme. Debe cubrir, como mínimo, buenas prácticas, errores potenciales, diseño y complejidad/mantenibilidad.
- El análisis debe ejecutarse al menos en `prepare-package` para que `mvn package` y `mvn verify` no produzcan un JAR si existen violaciones bloqueantes.
- Las violaciones deben hacer fallar la compilación. Las excepciones justificadas deben ser puntuales, documentadas y aprobadas según el proceso común; no se deben desactivar reglas globalmente para un microservicio.
- Si la organización utiliza SonarQube, este puede complementar la visualización y el seguimiento centralizados, pero no sustituye la ejecución local de PMD ni el chequeo de cobertura de JaCoCo.

## 3. Aplicación consistente

- Las versiones de plugins y reglas deben fijarse y actualizarse desde el parent POM o la configuración central aprobada.
- El mismo estándar debe aplicarse localmente y en CI, como parte del ciclo Maven que empaqueta y verifica el servicio.
- Los equipos deben resolver los incumplimientos en el código o solicitar una excepción documentada; no deben añadir configuraciones particulares que eludan el estándar.
- La adopción de estas reglas es una decisión/configuración de plataforma y no implica cambios automáticos en este microservicio ni en otros repositorios.
