Proyecto: Registro de Votantes (Clases de Equivalencia)

## Descripción del dominio:
Este proyecto implementa un sistema básico de registro de votantes. El dominio está centrado en la clase Person, que representa a un ciudadano con los siguientes atributos:

- **name:** nombre de la persona

- **id:** número identificador único ```(no puede repetirse ni ser negativo o cero)```

- **age:** edad ```(solo mayores de 18 y menores o iguales a 120 pueden registrarse)```

- **gender:** género de la persona ```(MALE, FEMALE, UNDENTIFIED)```

- **alive:** estado de vida (solo personas vivas pueden registrarse)

El servicio principal Registry se encarga de aplicar las reglas del dominio y devolver un resultado de tipo RegisterResult.

### Reglas validadas:

1. **Nulidad:** No se permite registrar una persona nula.

2. **Estado de vida:** Solo se pueden registrar personas vivas.

3. **Identificador:**

- El ID debe ser mayor que 0.

- No se permiten IDs duplicados.

4. **Edad:**

- Menores de 0 o mayores de 120 → ```INVALID_AGE.```

- Menores de 18 → ```UNDERAGE.```

- De 18 a 120 años → ```VALID.```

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

**Arrange:** Se preparan los objetos y datos de prueba ```(por ejemplo, Registry registry = new Registry())```.

**Act:** Se ejecuta la acción que se desea probar ```(por ejemplo, RegisterResult result = registry.registerVoter(person))```.

**Assert:** Se verifica el resultado esperado ```(por ejemplo, Assert.assertEquals(RegisterResult.VALID, result))```.

### Dependencias principales:

* JUnit 4.13.2 – Framework de pruebas unitarias.

* JaCoCo 0.8.12 – Generación de reportes de cobertura de código.

* Maven Surefire 3.2.5 – Ejecutor de pruebas.

### Pruebas unitarias

Las pruebas unitarias fueron diseñadas bajo el enfoque de Clases de Equivalencia y Escenarios BDD, asegurando que cada regla del dominio estuviera validada por al menos una prueba. Todas las pruebas se escribieron utilizando el patrón AAA (Arrange – Act – Assert) para mantener claridad y consistencia.

**Clases de Equivalencia**

| Caso de Prueba | Entrada | Resultado Esperado | Escenario BDD |
|----------------|---------|-------------------|--------------|
| **Persona válida** | `Person("Ana", 1, 30, FEMALE, true)` | **VALID** | Dado que la persona es mayor de edad, tiene ID válido y está viva, cuando se registra, entonces el resultado debe ser VALID. |
| **Persona muerta** | `Person("Carlos", 2, 40, MALE, false)` | **DEAD** | Dado que la persona está muerta, cuando se intenta registrar, entonces el sistema debe rechazarla con resultado DEAD. |
| **Persona con ID duplicado** | `Person("Javier", 2, 34, MALE, true)` y `Person("Francisco", 2, 76, MALE, true)` | **DUPLICATED** | Dado que ya existe una persona registrada con el mismo ID, cuando se intenta registrar otra con ese mismo ID, entonces el sistema debe devolver DUPLICATED. |
| **Persona nula** | `null` | **INVALID** | Dado que la persona no existe (es null), cuando se intenta registrar, entonces el sistema debe devolver INVALID. |
| **Persona con ID inválido** | `Person("Carlos", 0, 25, MALE, true)` | **INVALID** | Dado que el ID no es mayor que 0, cuando se intenta registrar, entonces el sistema debe devolver INVALID. |
| **Persona menor de edad** | `Person("Joel", 3, 17, MALE, true)` | **UNDERAGE** | Dado que la persona tiene menos de 18 años, cuando se intenta registrar, entonces el sistema debe devolver UNDERAGE. |
| **Persona en límite inferior de edad** | `Person("Michael", 4, 18, MALE, true)` | **VALID** | Dado que la persona tiene exactamente 18 años, cuando se registra, entonces el resultado debe ser VALID. |
| **Persona en límite superior de edad** | `Person("Luisa", 5, 120, FEMALE, true)` | **VALID** | Dado que la persona tiene la edad máxima permitida (120 años), cuando se registra, entonces el sistema debe devolver VALID. |
| **Persona con edad inválida** | `Person("Sara", 6, 121, FEMALE, true)` | **INVALID_AGE** | Dado que la persona supera el límite máximo de edad permitido, cuando se intenta registrar, entonces el sistema debe devolver INVALID_AGE. |

### Aplicación del patrón AAA (Arrange - Act- Assert)

Todas las pruebas en la clase RegistryTest se desarrollaron bajo este patrón:

* Arrange: Se crean los objetos de prueba, por ejemplo, Registry registry = new Registry(); Person person = new Person(...);

* Act: Se ejecuta la acción que se desea probar, por ejemplo, RegisterResult result = registry.registerVoter(person);

* Assert: Se verifica que el resultado sea el esperado, por ejemplo, Assert.assertEquals(RegisterResult.VALID, result);

Ejemplo práctico:

```
@Test
public void shouldRegisterValidPerson() {
```
```
// Arrange
Registry registry = new Registry();
Person person = new Person("Ana", 1, 30, Gender.FEMALE, true);
```
```
// Act
RegisterResult result = registry.registerVoter(person);
```

```
// Assert
Assert.assertEquals(RegisterResult.VALID, result);
```
### Conclusión:

Cada prueba representa una clase de equivalencia distinta que valida una regla del dominio. Las pruebas son atómicas (un solo propósito), claras y consistentes con los principios de TDD y AAA.

## Nomenclatura de métodos y estructura de pruebas

Todas las pruebas unitarias siguen una nomenclatura descriptiva y clara, basada en el formato should[Acción][Condición], lo que permite entender rápidamente el comportamiento esperado sin necesidad de leer la implementación.

**Ejemplos de métodos**

* shouldRegisterValidPerson()

* shouldRejectDeadPerson()

* shouldRejectIdDuplicated()

* shouldRejectWhenPersonIsNull()

* shouldRejectWhenIdIsZeroOrNegative()

* shouldRejectUnderageAt17()

* shouldAcceptAdultAt18()

* shouldAcceptMaxAge120()

* shouldRejectInvalidAgeOver120()

Cada método contiene un único assert principal, o varios únicamente si verifican la misma intención lógica (por ejemplo, asegurar que un mismo comportamiento se mantiene ante distintas entradas).
Esto garantiza claridad, legibilidad y trazabilidad en la relación entre pruebas y reglas de negocio.

### Cobertura de código (JaCoCo)

Se utilizó el plugin JaCoCo integrado en Maven para medir la cobertura de las pruebas.
El reporte se genera automáticamente al ejecutar el comando:

```
mvn clean test
```
El reporte HTML se encuentra en la ruta:

```
target/site/jacoco/index.html
```
**Resultados obtenidos:**

| Métrica                                                   | Porcentaje                         |
| --------------------------------------------------------- | ---------------------------------- |
| Cobertura global del proyecto                             | **≈ 90%**                          |
| Cobertura del paquete ````edu.unisabana.tyvs.domain.service```` | **≈ 95%**                          |
| Cobertura del paquete ````edu.unisabana.tyvs.domain.model````   | **100% (constructores y getters)** |

El objetivo establecido (≥ 80% de cobertura global y ≥ 80% en el paquete principal) fue cumplido y superado.
La mayoría de las rutas de decisión en ```Registry.java``` fueron validadas mediante las pruebas unitarias del archivo ```RegistryTest.java```, incluyendo todas las reglas de negocio (nulidad, unicidad, estado de vida y rangos de edad).

### Evidencia de TDD

El desarrollo de la clase ```Registry``` se realizó siguiendo el enfoque TDD (Test-Driven Development), aplicando el ciclo iterativo Rojo → Verde → Refactor en cada regla de negocio implementada.

A continuación, se describe la historia del desarrollo con al menos tres iteraciones representativas:

### ## Iteración 1: Validación de persona nula

* **Rojo (RED):**
Se escribió la prueba ```shouldRejectWhenPersonIsNull()```, la cual falló porque el método ```registerVoter()``` no manejaba el caso de un objeto ```Person``` nulo (resultado obtenido: ```null```).

* **Verde (GREEN):**
Se implementó la validación inicial dentro de ```registerVoter()```:

```
if (p == null) {
    return RegisterResult.INVALID;
}
```
Al ejecutar ```mvn clean test```, todas las pruebas existentes pasaron correctamente.

* **Refactor (REFACTOR):**
Se mantuvo el código limpio, sin duplicación, y se ajustaron los comentarios y nombres de variables para mayor claridad.

### Iteración 2: Validación de estado de vida (persona muerta)

* Rojo (RED):
Se agregó la prueba ```shouldRejectDeadPerson()```.
El test falló con salida esperada ```<DEAD>``` pero obtenida ```<null>```.

* Verde (GREEN):
Se añadió la condición correspondiente:
```
if (!p.isAlive()) {
    return RegisterResult.DEAD;
}
```
* Refactor (REFACTOR):
Se reutilizaron las variables locales ```alive```, ```age```, ```id``` para reducir llamadas repetidas a los getters y mejorar legibilidad.

### Iteración 3: Validación de duplicados e identificación

* Rojo (RED):
Se creó el test ```shouldRejectIdDuplicated()```, que falló inicialmente porque ```registerVoter()``` no verificaba duplicidad.

* Verde (GREEN):
Se agregó un bucle para recorrer la lista de personas registradas:

```
for (Person person : this.personsArray) {
    if (person.getId() == p.getId()) {
        return RegisterResult.DUPLICATED;
    }
}
```
La prueba pasó exitosamente junto con las anteriores.

* Refactor (REFACTOR):
Se extrajeron constantes ```minAge``` y ```maxAge```, y se ordenaron las validaciones para mantener coherencia de lectura.

### Iteración 4 (adicional): Validaciones de edad

* Rojo (RED):
Los tests ```shouldRejectUnderageAt17()``` y ```shouldRejectInvalidAgeOver120()``` fallaban con valores esperados ```<UNDERAGE>``` y ```<INVALID_AGE>```.

* Verde (GREEN):
Se implementaron las reglas de límite de edad:

```
if (age < 0 || age > this.maxAge) {
    return RegisterResult.INVALID_AGE;
} else if (age >= 0 && age < this.minAge) {
    return RegisterResult.UNDERAGE;
}
```

Ambos tests pasaron.

* Refactor (REFACTOR):
Se reorganizó el método y se añadieron comentarios explicativos mínimos.

## Resumen del ciclo TDD aplicado

Cada cambio en el código siguió el patrón:

1. Rojo: Crear o ejecutar una prueba que falla.

2. Verde: Implementar el código mínimo necesario para que la prueba pase.

3. Refactor: Limpiar, extraer constantes y mejorar la legibilidad sin romper las pruebas.


