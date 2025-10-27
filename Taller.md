Proyecto: Registro de Votantes (Clases de Equivalencia)

## Descripción del dominio:
Este proyecto implementa un sistema básico de registro de votantes. El dominio está centrado en la clase Person, que representa a un ciudadano con los siguientes atributos:

- **name:** nombre de la persona

- **id:** número identificador único (no puede repetirse ni ser negativo o cero)

- **age:** edad (solo mayores de 18 y menores o iguales a 120 pueden registrarse)

- **gender:** género de la persona (MALE, FEMALE, UNDENTIFIED)

- **alive:** estado de vida (solo personas vivas pueden registrarse)

El servicio principal Registry se encarga de aplicar las reglas del dominio y devolver un resultado de tipo RegisterResult.

### Reglas validadas:

1. **Nulidad:** No se permite registrar una persona nula.

2. **Estado de vida:** Solo se pueden registrar personas vivas.

3. **Identificador:**

- El ID debe ser mayor que 0.

- No se permiten IDs duplicados.

4. **Edad:**

- Menores de 0 o mayores de 120 → INVALID_AGE.

- Menores de 18 → UNDERAGE.

- De 18 a 120 años → VALID.

## Instrucciones para compilar y ejecutar pruebas:

1. Abre una terminal en la raíz del proyecto.

2. Ejecuta los siguientes comandos Maven:

```
mvn clean test
```

Este comando:

* clean -> Limpia los archivos de compilación previos.

* test -> Ejecuta todos los casos de prueba unitarios usando JUnit 4.13.2.

Los resultados de ejecución y cobertura (si está habilitado JaCoCo) se generan en:
```
target/site/jacoco/index.html
```

### Desarrollo guiado por pruebas (TDD):
El desarrollo de este proyecto siguió el ciclo TDD (Test Driven Development), que consiste en tres fases:

**Red:** Primero se escribe una prueba unitaria que falla, ya que la funcionalidad aún no está implementada.

**Green:** Luego se implementa la lógica mínima necesaria en el código de producción (Registry) para que la prueba pase.

**Refactor:** Finalmente se refactoriza el código, manteniendo las pruebas en verde y mejorando la legibilidad y estructura.

Este ciclo se repitió para cada regla de validación:

* Verificación de nulidad.

* Estado de vida.

* Validación de ID.

* Reglas de edad.

* Detección de duplicados.

### Patrón AAA (Arrange – Act – Assert):
Cada prueba unitaria sigue la estructura AAA, que mejora la claridad y separación de responsabilidades en los tests:

**Arrange:** Se preparan los objetos y datos de prueba (por ejemplo, Registry registry = new Registry()).

**Act:** Se ejecuta la acción que se desea probar (por ejemplo, RegisterResult result = registry.registerVoter(person)).

**Assert:** Se verifica el resultado esperado (por ejemplo, Assert.assertEquals(RegisterResult.VALID, result)).

### Dependencias principales:

* JUnit 4.13.2 – Framework de pruebas unitarias.

* JaCoCo 0.8.12 – Generación de reportes de cobertura de código.

* Maven Surefire 3.2.5 – Ejecutor de pruebas.