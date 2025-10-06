# Sistema de Gestión Hospitalaria - Enunciado del Parcial

**Programación y Paradigmas Orientado a Objetos**
**Universidad UTN - Argentina**
**Versión: 2.0 (Actualizado: 2025-10-03)**

---

## 📋 Información General del Parcial

### Datos del Parcial
- **Materia**: Programación Orientada a Objetos
- **Autor**: Alberto Cortez
- **Universidad**: Universidad Tecnológica Nacional
- **Fecha de entrega**: A definir por el docente
- **Complejidad**: Alta
- **Tiempo estimado**: 15-20 horas
- **Modalidad**: Proyecto individual
- **Nota mínima de aprobación**: 60/100

### Entregables Requeridos
1. ✅ Código fuente completo en paquetes Java
2. ✅ Archivo Main.java ejecutable sin errores
3. ✅ Suite de tests (DisponibilidadTest.java) v2.0
4. ✅ Persistencia CSV funcional (citas_hospital.csv)
5. ✅ Documentación técnica (README.md, descripcion.md)
6. ✅ Diagrama UML (UmlHospital - PlantUML)

---

## 🎯 Contexto del Problema

### Descripción del Dominio

El **Hospital Central** es una institución médica de mediana complejidad ubicada en Argentina, que atiende a miles de pacientes mensualmente a través de múltiples departamentos especializados. Como centro de salud de referencia regional, el hospital debe gestionar de manera eficiente y coordinada una compleja red de recursos humanos, infraestructura física y servicios médicos.

#### Estructura Organizacional y Física

El hospital se organiza en una **jerarquía de tres niveles**:

1. **Hospital** (nivel superior): La institución como entidad completa, que contiene todos los departamentos y centraliza la gestión de pacientes. Posee identificación única (nombre, dirección) y coordina las operaciones globales del centro médico.

2. **Departamentos médicos** (nivel intermedio): Unidades organizacionales especializadas por rama médica (Cardiología, Pediatría, Traumatología, Neurología, Oncología, etc.). Cada departamento:
   - Tiene una especialidad médica única que define su ámbito de acción
   - Gestiona su propio equipo de médicos especialistas
   - Administra múltiples salas de atención asignadas exclusivamente a esa especialidad
   - Opera de forma semi-autónoma pero coordinada con el resto del hospital

3. **Salas** (nivel operativo): Espacios físicos concretos donde se realizan las consultas médicas. Cada sala:
   - Pertenece a un único departamento
   - Tiene identificación única (número de sala)
   - Está equipada según la especialidad del departamento (ej: sala de cardiología con equipamiento específico)
   - Debe programarse para evitar solapamientos de uso

#### Recursos Humanos

**Personal médico**: El hospital emplea médicos especialistas que son el recurso crítico para la atención. Cada médico:
- Posee una **matrícula profesional** única validada por el colegio médico (formato: MP-NNNNNN)
- Está certificado en una **especialidad médica específica** (ej: cardiólogo, pediatra, traumatólogo)
- Se asigna a un **único departamento** compatible con su especialidad
- Gestiona su propia agenda de consultas con restricciones de disponibilidad
- Tiene datos personales completos (nombre, apellido, DNI, fecha de nacimiento, tipo de sangre)

**Pacientes**: Ciudadanos que utilizan los servicios del hospital. Cada paciente:
- Posee una **historia clínica única** generada automáticamente al registrarse (formato: HC-{DNI}-{AÑO})
- Tiene información de contacto actualizada (teléfono, dirección)
- Registra datos médicos relevantes (tipo de sangre, fecha de nacimiento)
- Acumula un historial de consultas y tratamientos a lo largo del tiempo
- Puede tener múltiples citas médicas programadas o pasadas

#### Historia Clínica y Registros Médicos

Cada paciente cuenta con una **historia clínica electrónica** que centraliza:
- **Diagnósticos**: Enfermedades o condiciones identificadas en consultas previas
- **Tratamientos**: Medicamentos prescritos, terapias indicadas, procedimientos realizados
- **Alergias**: Alergias medicamentosas o de otro tipo que deben considerarse en futuras atenciones
- **Trazabilidad**: Fecha de creación, número único de historia, asociación con el DNI del paciente

Esta historia clínica es fundamental para garantizar la continuidad asistencial y evitar errores médicos por desconocimiento del historial del paciente.

#### Sistema de Citas Médicas

El núcleo operativo del hospital es la **gestión de citas médicas**, que coordina tres recursos escasos:

1. **Disponibilidad de médicos**: Cada profesional tiene un límite de horas de trabajo y debe respetar:
   - **Intervalos mínimos entre consultas**: 2 horas entre citas para permitir atención adecuada, documentación y descansos
   - **Especialidad compatible**: Solo puede atender en su área de especialización

2. **Disponibilidad de salas**: Los espacios físicos son limitados y deben programarse para:
   - **Evitar solapamientos**: Una sala no puede estar ocupada por dos citas simultáneas
   - **Intervalos mínimos de uso**: 2 horas entre citas para limpieza, preparación y reconfiguración del equipamiento

3. **Horarios futuros**: Las citas solo pueden programarse para fechas y horas futuras, nunca en el pasado

Una **cita médica** representa el encuentro programado entre un paciente, un médico específico, en una sala determinada, a una fecha/hora concreta, con un costo asociado. Cada cita:
- Vincula de forma única: 1 paciente + 1 médico + 1 sala + 1 fecha/hora
- Tiene un estado que evoluciona: PROGRAMADA → EN_CURSO → COMPLETADA (o CANCELADA/NO_ASISTIO)
- Registra observaciones médicas o administrativas
- Valida reglas de negocio estrictas antes de confirmarse

#### Complejidad del Dominio

La gestión hospitalaria presenta desafíos técnicos significativos:

- **Relaciones bidireccionales**: Hospital ↔ Departamentos ↔ Médicos/Salas ↔ Citas requieren sincronización constante
- **Validaciones cruzadas**: Verificar especialidad del médico vs. especialidad del departamento de la sala
- **Concurrencia potencial**: Múltiples usuarios podrían intentar programar la misma sala/médico simultáneamente
- **Integridad referencial**: Cambios en entidades superiores (ej: eliminar un departamento) impactan en entidades dependientes
- **Trazabilidad y auditoría**: Cada operación debe registrarse para cumplir normativas sanitarias

### Problemáticas Actuales

El hospital maneja sus operaciones de forma manual y con sistemas desintegrados, generando:

- ❌ **Conflictos de horarios**: Doble programación de citas en la misma sala o con el mismo médico
- ❌ **Errores en disponibilidad**: Bug crítico en el cálculo de espacios libres entre citas (v2.0: resuelto con Duration.between())
- ❌ **Código duplicado**: Validaciones repetidas en múltiples clases (v2.0: resuelto con StringValidator)
- ❌ **Incompatibilidad de especialidades**: Médicos asignados a salas de departamentos incompatibles con su especialización
- ❌ **Trazabilidad deficiente**: Dificultad para rastrear historias clínicas y relacionarlas con citas pasadas
- ❌ **Falta de validación**: Ausencia de tests automatizados (v2.0: agregado DisponibilidadTest)
- ❌ **Persistencia ineficiente**: Sin capacidad de exportar/importar datos de citas

### Solución Propuesta

Sistema de gestión hospitalaria orientado a objetos desarrollado en Java que implementa:

- ✅ **20 clases organizadas** (12 entidades + 3 enums + 1 interface + 1 implementación + 1 excepción + 1 utility + 1 test)
- ✅ **5 patrones de diseño** (Service, Strategy, Template Method, Manager, Utility)
- ✅ **14 historias de usuario** implementadas con trazabilidad completa
- ✅ **Persistencia CSV** con serialización/deserialización custom
- ✅ **Thread-safety** con ConcurrentHashMap para acceso concurrent
- ✅ **Suite de tests automatizados** v2.0 para validación de reglas críticas

### Alcance del Sistema

El sistema debe gestionar:

1. **Estructura hospitalaria**: Hospital → Departamentos → Salas
2. **Personas**: Médicos y Pacientes (heredando de Persona abstracta)
3. **Registros médicos**: Historias clínicas con diagnósticos, tratamientos y alergias
4. **Citas médicas**: Programación, validación, consulta y persistencia
5. **Validaciones de negocio**: Disponibilidad (2 horas mínimo), especialidades compatibles, fechas futuras, costos positivos
6. **Persistencia**: Exportar e importar citas en formato CSV

---

## 📚 Historias de Usuario a Implementar

### Épica 1: Gestión de Estructura Hospitalaria
- **HU-01**: Gestión de Hospital (peso 0.05)
- **HU-02**: Gestión de Departamentos (peso 0.06)
- **HU-06**: Gestión de Salas (peso 0.05)

### Épica 2: Gestión de Personal y Pacientes
- **HU-03**: Registro de Médicos (peso 0.08)
- **HU-04**: Registro de Pacientes (peso 0.08)
- **HU-05**: Historia Clínica (peso 0.05)

### Épica 3: Sistema de Citas Médicas
- **HU-07**: Programación de Citas (peso 0.12)
- **HU-08**: Validación de Disponibilidad ⚠️ **CRÍTICA** (peso 0.10 + v2.0)
- **HU-09**: Validación de Especialidades (peso 0.08)
- **HU-10**: Consulta de Citas (peso 0.08)
- **HU-12**: Gestión de Estados de Cita (peso 0.05)

### Épica 4: Persistencia y Datos
- **HU-11**: Persistencia de Datos CSV (peso 0.10)

### Épica 5: Calidad y Mantenibilidad (v2.0)
- **HU-13**: Validación Centralizada - StringValidator ⭐ **NUEVO** (peso 0.05)
- **HU-14**: Suite de Tests de Disponibilidad ⭐ **NUEVO** (peso 0.08)

**Total: 14 historias de usuario - 100% completitud requerida**

---

## 🏗️ Arquitectura del Sistema

### Estructura de Paquetes
```
src/
├── entidades/          # Modelo de dominio (12 clases + 3 enums)
├── servicio/           # Lógica de negocio (interface + implementación + excepción)
├── util/               # Utilidades (StringValidator) ⭐ v2.0
├── test/               # Tests automatizados (DisponibilidadTest) ⭐ v2.0
└── Main.java           # Punto de entrada y demostración
```

### Patrones de Diseño Obligatorios (5)

#### 1. Service Pattern
```java
// Interface del servicio
interface CitaService {
    Cita programarCita(...);
    List<Cita> getCitasPorPaciente(Paciente);
    // ... otros métodos
}

// Implementación concreta
class CitaManager implements CitaService {
    // Lógica de negocio centralizada
}
```

#### 2. Strategy Pattern (mediante Enums)
```java
enum TipoSangre {
    A_POSITIVO("A+"), O_NEGATIVO("O-"), /* ... */;
    String getDescripcion();
}
```

#### 3. Template Method (mediante Herencia)
```java
abstract class Persona {
    protected String nombre, apellido, dni;
    // Comportamiento común
}

class Medico extends Persona { /* ... */ }
class Paciente extends Persona { /* ... */ }
```

#### 4. Manager Pattern
```java
class CitaManager {
    private ConcurrentHashMap<Paciente, List<Cita>> citasPorPaciente;
    // Indexación triple para O(1) lookups
}
```

#### 5. Utility Pattern ⭐ v2.0
```java
class StringValidator {
    private StringValidator() {} // Constructor privado

    public static String validarNoVacio(String, String);
    public static String validarDni(String);
    public static String validarMatricula(String);
}
```

---

## ✅ Criterios de Evaluación (Rúbrica Detallada)

### C1: Implementación de Entidades (25%)
**Peso: 0.25 - Crítico para aprobación**

#### Entidades Obligatorias (12)
1. ✅ **Persona** (abstracta) - Template Method
   - Atributos: nombre, apellido, dni (validado), fechaNacimiento, tipoSangre
   - ⚠️ v2.0: Debe usar StringValidator.validarDni()

2. ✅ **Paciente** extends Persona
   - Atributos: historiaClinica (auto-generada), telefono, direccion, hospital, citas
   - Historia clínica formato: HC-{DNI}-{AÑO}

3. ✅ **Medico** extends Persona
   - Atributos: matricula (validada), especialidad, departamento, citas
   - ⚠️ v2.0: Matricula usa StringValidator.validarMatricula()

4. ✅ **Hospital** - Entidad contenedora
5. ✅ **Departamento** - Organización por especialidades
6. ✅ **Sala** - Espacios físicos
7. ✅ **Cita** - Clase asociativa (N:M)
8. ✅ **HistoriaClinica** - Registros médicos
9. ✅ **Matricula** - Validación profesional

#### Enums Obligatorios (3)
10. ✅ **TipoSangre** - 8 tipos (A+, A-, B+, B-, AB+, AB-, O+, O-)
11. ✅ **EspecialidadMedica** - 12 especialidades
12. ✅ **EstadoCita** - 5 estados (PROGRAMADA, EN_CURSO, COMPLETADA, CANCELADA, NO_ASISTIO)

**Todos los enums deben tener método `getDescripcion()`**

---

### C2: Lógica de Negocio - Service Pattern (20%)
**Peso: 0.20 - Implementación obligatoria**

#### Interface: CitaService
```java
Cita programarCita(Paciente, Medico, Sala, LocalDateTime, BigDecimal);
List<Cita> getCitasPorPaciente(Paciente);
List<Cita> getCitasPorMedico(Medico);
List<Cita> getCitasPorSala(Sala);
void guardarCitas(String filename);
void cargarCitas(String filename, Map<...>, Map<...>, Map<...>);
```

#### Implementación: CitaManager
- ✅ ConcurrentHashMap para thread-safety
- ✅ Indexación triple (paciente, médico, sala)
- ✅ Retornar Collections.unmodifiableList()
- ⚠️ v2.0: Sin doble copia en getters

#### CitaException
- ✅ Excepción personalizada para reglas de negocio
- ✅ Mensajes descriptivos

---

### C3: Validaciones y Reglas de Negocio (20%)
**Peso: 0.20 - ⚠️ SECCIÓN CRÍTICA v2.0**

#### Validaciones Obligatorias

1. **Fecha futura** (peso 0.025)
   ```java
   if (fechaHora.isBefore(LocalDateTime.now())) {
       throw new CitaException("No se permiten citas en el pasado");
   }
   ```

2. **Costo positivo** (peso 0.025)
   ```java
   if (costo.compareTo(BigDecimal.ZERO) <= 0) {
       throw new CitaException("El costo debe ser positivo");
   }
   ```

3. **⚠️ CRÍTICO v2.0: Disponibilidad médico** (peso 0.04)
   ```java
   // ❌ INCORRECTO (v1.0):
   if (Math.abs(citaExistente.getFechaHora().compareTo(fechaHora)) < 2) {
       return false; // compareTo() retorna -1/0/1, NO horas
   }

   // ✅ CORRECTO (v2.0):
   Duration diferencia = Duration.between(citaExistente.getFechaHora(), fechaHora);
   if (Math.abs(diferencia.toMinutes()) < 120) {  // 120 min = 2 horas
       return false;
   }
   ```
   **PENALIZACIÓN: -10% si usa compareTo() en lugar de Duration.between()**

4. **Disponibilidad sala** (peso 0.04)
   - Misma lógica con Duration.between()

5. **Especialidad compatible** (peso 0.04)
   ```java
   if (!medico.getEspecialidad().equals(sala.getDepartamento().getEspecialidad())) {
       throw new CitaException("Especialidades incompatibles");
   }
   ```

6. **⚠️ v2.0: Validaciones centralizadas** (peso 0.05)
   ```java
   // ❌ INCORRECTO: Código duplicado
   private String validarDni(String dni) { /* ... */ }

   // ✅ CORRECTO v2.0: Usar StringValidator
   StringValidator.validarDni(dni);
   StringValidator.validarMatricula(matricula);
   StringValidator.validarNoVacio(nombre, "El nombre es obligatorio");
   ```
   **PENALIZACIÓN: -5% si tiene código duplicado de validación**

---

### C4: Patrones de Diseño y Arquitectura (15%)
**Peso: 0.15**

#### Patrones Implementados
1. ✅ Service Pattern (peso 0.04)
2. ✅ Strategy Pattern - enums (peso 0.03)
3. ✅ Template Method - Persona (peso 0.03)
4. ✅ Manager Pattern - CitaManager (peso 0.02)
5. ✅ **Utility Pattern v2.0** - StringValidator (peso 0.015)

#### Separación de Responsabilidades (peso 0.015)
```
entidades/  → Modelo de dominio
servicio/   → Lógica de negocio
util/       → Utilidades v2.0
test/       → Pruebas v2.0
```

---

### C5: Relaciones entre Entidades (10%)
**Peso: 0.10**

#### Relaciones Bidireccionales Obligatorias
1. Hospital ↔ Departamento (peso 0.02)
2. Hospital ↔ Paciente (peso 0.015)
3. Departamento ↔ Medico (peso 0.02)
4. Departamento ↔ Sala (peso 0.015)
5. Paciente ↔ HistoriaClinica (1:1) (peso 0.015)
6. Cita ↔ (Paciente, Medico, Sala) (peso 0.02)

**Validación**: Usar !contains() antes de agregar a colecciones

---

### C6: Persistencia de Datos CSV (10%)
**Peso: 0.10**

#### Formato CSV
```csv
DNI_Paciente,DNI_Medico,Numero_Sala,FechaHora,Costo,Estado,Observaciones
12345678,87654321,CARD-101,2025-10-15T10:00:00,150000.00,COMPLETADA,Control rutinario
```

#### Implementación Requerida
- ✅ `toCsvString()` en Cita (peso 0.03)
- ✅ `fromCsvString()` estático en Cita (peso 0.03)
- ✅ `guardarCitas()` en CitaManager (peso 0.02)
- ✅ `cargarCitas()` en CitaManager (peso 0.02)

**Escape de comas**: Reemplazar comas por ; en observaciones

---

### C7: Programa Main - Demostración Completa (15%)
**Peso: 0.15 - Ejecución obligatoria**

#### Funcionalidades a Demostrar (8 casos de uso)

1. **Inicialización** (peso 0.02)
   - Hospital con 3 departamentos (Cardiología, Pediatría, Traumatología)
   - Salas por departamento

2. **Registro de médicos** (peso 0.02)
   - 3 médicos especialistas
   - Asignación a departamentos compatibles

3. **Registro de pacientes** (peso 0.02)
   - 3 pacientes con historias clínicas
   - Diagnósticos, tratamientos, alergias

4. **Programación de citas** (peso 0.03)
   - Al menos 3 citas en fechas futuras
   - Diferentes especialidades

5. **Consultas del sistema** (peso 0.02)
   - Información completa del hospital
   - Citas por paciente/médico/sala

6. **Persistencia** (peso 0.02)
   - Guardar en CSV
   - Cargar desde CSV
   - Verificar integridad

7. **Validaciones** (peso 0.02)
   - Demostrar rechazo de citas pasadas
   - Demostrar rechazo de costos negativos
   - Demostrar rechazo de especialidades incompatibles

8. **⭐ Tests automatizados v2.0** (peso 0.01)
   ```bash
   java -cp out test.DisponibilidadTest
   # Debe mostrar: "✓ TODOS LOS TESTS PASARON (6/6)"
   ```

9. **Estadísticas** (peso 0.005)
   - Contadores generales
   - Distribución por tipo de sangre/especialidad

**PENALIZACIÓN: -20% si Main no ejecuta sin errores**

---

### C8: Calidad de Código (5%)
**Peso: 0.05**

#### Buenas Prácticas
1. **Nomenclatura** (peso 0.01)
   - camelCase para variables/métodos
   - PascalCase para clases
   - UPPER_SNAKE_CASE para constantes

2. **Organización** (peso 0.01)
   - Métodos < 30 líneas
   - Responsabilidades claras

3. **⚠️ v2.0: Encapsulación optimizada** (peso 0.01)
   ```java
   // ❌ Doble copia innecesaria
   return Collections.unmodifiableList(new ArrayList<>(citas));

   // ✅ Optimizado v2.0
   return Collections.unmodifiableList(citas);
   ```

4. **Manejo de excepciones** (peso 0.01)
   - Try-catch apropiados
   - Mensajes informativos

5. **⭐ Principio DRY v2.0** (peso 0.005)
   - StringValidator elimina duplicación
   - No repetir lógica de validación

---

## 🎯 Puntos Críticos de Evaluación

### ⚠️ Mandatory Fail Conditions (Nota máxima limitada)

1. **Persona no abstracta** → Nota máxima: 40%
2. **No implementa CitaService interface** → Nota máxima: 50%
3. **CitaManager no implementa CitaService** → Nota máxima: 50%

### ⚠️ Penalizaciones Acumulativas

| Problema | Penalización |
|----------|--------------|
| Main no ejecuta sin errores | -20% |
| Faltan 3+ clases de entidades | -15% |
| No implementa persistencia CSV (guardar Y cargar) | -10% |
| ⚠️ Usa compareTo() en lugar de Duration.between() | -10% |
| No valida especialidades compatibles | -10% |
| ⚠️ Código duplicado (no usa StringValidator v2.0) | -5% |
| No usa ConcurrentHashMap | -5% |
| No retorna Collections.unmodifiableList() | -5% |
| Ausencia total de manejo de excepciones | -5% |

---

## 📝 Checklist de Entrega

### Entidades Obligatorias
- [ ] Persona (abstracta) ⚠️ CRÍTICO
- [ ] Paciente extends Persona
- [ ] Medico extends Persona
- [ ] Hospital
- [ ] Departamento
- [ ] Sala
- [ ] Cita
- [ ] HistoriaClinica
- [ ] Matricula
- [ ] TipoSangre (enum)
- [ ] EspecialidadMedica (enum)
- [ ] EstadoCita (enum)

### Servicio Obligatorio
- [ ] CitaService (interface) ⚠️ CRÍTICO
- [ ] CitaManager implements CitaService ⚠️ CRÍTICO
- [ ] CitaException extends Exception

### ⭐ Utilidades v2.0
- [ ] StringValidator (constructor privado)
- [ ] StringValidator.validarNoVacio()
- [ ] StringValidator.validarDni()
- [ ] StringValidator.validarMatricula()

### ⭐ Tests v2.0
- [ ] DisponibilidadTest (6 casos)
- [ ] Todos los tests pasan (6/6)

### Validaciones Críticas
- [ ] Fecha futura en programarCita()
- [ ] Costo positivo en programarCita()
- [ ] ⚠️ Disponibilidad médico con Duration.between() (NO compareTo())
- [ ] ⚠️ Disponibilidad sala con Duration.between() (NO compareTo())
- [ ] Especialidad compatible
- [ ] ⚠️ DNI con StringValidator.validarDni()
- [ ] ⚠️ Matrícula con StringValidator.validarMatricula()

### Funcionalidades Main
- [ ] Inicialización hospital y departamentos
- [ ] Registro de médicos con especialidades
- [ ] Registro de pacientes con historias clínicas
- [ ] Programación de citas exitosas
- [ ] Consultas por paciente/médico/sala
- [ ] Persistencia: guardarCitas() y cargarCitas()
- [ ] Pruebas de validación con excepciones
- [ ] ⭐ Ejecutar DisponibilidadTest
- [ ] Estadísticas del sistema

### Patrones de Diseño
- [ ] Service Pattern (CitaService/CitaManager)
- [ ] Strategy Pattern (enums con getDescripcion())
- [ ] Template Method (Persona abstracta)
- [ ] Manager Pattern (CitaManager con indexación)
- [ ] ⭐ Utility Pattern (StringValidator v2.0)

---

## 🚀 Comandos de Compilación y Ejecución

### Compilación Completa
```bash
javac -d out src/util/*.java src/entidades/*.java src/servicio/*.java src/*.java src/test/*.java
```

### Ejecución del Main
```bash
java -cp out Main
```

### Ejecución de Tests v2.0
```bash
java -cp out test.DisponibilidadTest
# Salida esperada: "✓ TODOS LOS TESTS PASARON - Fix validado correctamente (6/6)"
```

### Limpieza
```bash
# Windows
rmdir /s /q out

# Linux/Mac
rm -rf out
```

---

## 📊 Distribución de Puntaje

| Criterio | Peso | Puntos |
|----------|------|--------|
| C1: Entidades del Dominio | 25% | 25 |
| C2: Lógica de Negocio (Service) | 20% | 20 |
| C3: Validaciones y Reglas | 20% | 20 |
| C4: Patrones de Diseño | 15% | 15 |
| C5: Relaciones entre Entidades | 10% | 10 |
| C6: Persistencia CSV | 10% | 10 |
| C7: Main - Demostración | 15% | 15 |
| C8: Calidad de Código | 5% | 5 |
| **TOTAL** | **120%*** | **120** |

*Nota: El total es 120% para permitir compensación entre criterios. La nota final se calcula sobre 100 puntos.

### Fórmula de Calificación
```
NotaFinal = (C1×0.25 + C2×0.20 + C3×0.20 + C4×0.15 + C5×0.10 + C6×0.10 + C7×0.15 + C8×0.05)
```

Luego aplicar penalizaciones multiplicativas y verificar mandatory fail conditions.

---

## 📚 Recursos de Consulta

### Documentación del Proyecto
- **README.md**: Guía de usuario con compilación y características
- **descripcion.md**: Documentación técnica detallada
- **user-stories.md**: 14 historias de usuario con criterios de aceptación
- **UmlHospital**: Diagrama de clases PlantUML v2.0
- **CLAUDE.md**: Guía para desarrollo asistido
- **REFACTORIZACION_COMPLETADA.md**: Informe de mejoras v2.0
- **rubrica_hospital_java.json**: Rúbrica detallada de evaluación

### Trazabilidad de Requisitos
Cada regla de negocio está documentada con tags:
```java
// [HU-07] RN-07.1: Validar fecha futura
if (fechaHora.isBefore(LocalDateTime.now())) {
    throw new CitaException("...");
}

// [HU-08] RN-08.1: Validar disponibilidad del médico (2 horas)
Duration diferencia = Duration.between(...);
```

---

## ⚠️ Errores Comunes a Evitar

### 1. Bug Crítico de Disponibilidad (Corregido en v2.0)
```java
// ❌ ERROR: compareTo() retorna -1/0/1, NO horas
Math.abs(fecha1.compareTo(fecha2)) < 2  // SIEMPRE FALSO

// ✅ CORRECTO: Duration calcula diferencia real
Math.abs(Duration.between(fecha1, fecha2).toMinutes()) < 120
```

### 2. Código Duplicado (Corregido en v2.0)
```java
// ❌ ERROR: Duplicar validaciones en cada clase
private String validarDni(String dni) { /* ... */ }

// ✅ CORRECTO: Usar StringValidator
StringValidator.validarDni(dni)
```

### 3. Getters Ineficientes (Corregido en v2.0)
```java
// ❌ ERROR: Doble copia innecesaria
return Collections.unmodifiableList(new ArrayList<>(citas));

// ✅ CORRECTO: Una sola envoltura
return Collections.unmodifiableList(citas);
```

### 4. Persona No Abstracta
```java
// ❌ ERROR: Clase concreta
class Persona { /* ... */ }

// ✅ CORRECTO: Clase abstracta
abstract class Persona { /* ... */ }
```

### 5. No Implementar Interface
```java
// ❌ ERROR: Sin interface
class CitaManager { /* ... */ }

// ✅ CORRECTO: Implementa interface
class CitaManager implements CitaService { /* ... */ }
```

---

## 🎓 Criterios de Aprobación

### Escala de Calificación

| Rango | Calificación | Descripción |
|-------|--------------|-------------|
| 90-100 | **Excelente** | Implementación completa v2.0. StringValidator + Duration.between() + tests pasando. Código limpio y optimizado. |
| 80-89 | **Muy Bueno** | Implementación mayormente correcta. Mayoría de mejoras v2.0 implementadas. |
| 70-79 | **Bueno** | Implementación funcional. Algunas mejoras v2.0 implementadas. |
| 60-69 | **Aprobado** | Requisitos mínimos cumplidos. Mejoras v2.0 mínimas o ausentes. |
| <60 | **Insuficiente** | Implementación incompleta. Errores graves (ej: usa compareTo() para tiempo). |

### Nota Mínima por Componente
- **Main ejecutable**: Obligatorio (penalización -20% si falla)
- **Interface CitaService**: Obligatorio (nota máx 50% si ausente)
- **Persona abstracta**: Obligatorio (nota máx 40% si no abstracta)
- **Persistencia CSV**: Requerido (penalización -10% si ausente)
- **⚠️ Duration.between()**: Requerido v2.0 (penalización -10% si usa compareTo())

---

## 📅 Cronograma de Desarrollo Sugerido

### Etapa 1: Análisis y Diseño (2-3 horas)
- Leer enunciado completo y user-stories.md
- Estudiar UmlHospital (diagrama PlantUML)
- Identificar las 14 historias de usuario
- Planificar arquitectura de paquetes

### Etapa 2: Modelo de Dominio (4-5 horas)
- Implementar Persona (abstracta)
- Implementar Paciente, Medico
- Implementar Hospital, Departamento, Sala
- Implementar Cita, HistoriaClinica, Matricula
- Implementar 3 enums con getDescripcion()
- ⭐ v2.0: Implementar StringValidator (util/)

### Etapa 3: Lógica de Negocio (3-4 horas)
- Crear CitaService (interface)
- Implementar CitaManager
  - ⚠️ Usar Duration.between() NO compareTo()
  - Indexación con ConcurrentHashMap
  - ⚠️ Usar StringValidator para validaciones
- Crear CitaException

### Etapa 4: Persistencia (2 horas)
- Implementar toCsvString() en Cita
- Implementar fromCsvString() en Cita
- Implementar guardarCitas() en CitaManager
- Implementar cargarCitas() en CitaManager

### Etapa 5: Tests v2.0 (2 horas)
- Implementar DisponibilidadTest
- 6 casos de prueba
- Verificar que todos pasen

### Etapa 6: Programa Main (2 horas)
- Demostrar los 8 casos de uso
- Ejecutar DisponibilidadTest
- Generar estadísticas

### Etapa 7: Documentación y Revisión (2 horas)
- Verificar todos los criterios del checklist
- Ejecutar compilación y tests
- Revisar código contra common issues
- Preparar entrega

**Total estimado: 15-20 horas**

---

## 🏆 Criterios de Excelencia (90-100 puntos)

Para obtener una calificación excelente, el proyecto debe:

1. ✅ Implementar las 14 historias de usuario completas
2. ✅ Usar StringValidator para eliminar duplicación (v2.0)
3. ✅ Usar Duration.between() correctamente (v2.0)
4. ✅ Tener DisponibilidadTest con 6/6 tests pasando (v2.0)
5. ✅ Getters optimizados sin doble copia (v2.0)
6. ✅ Main ejecuta sin errores mostrando todas las funcionalidades
7. ✅ Persistencia CSV funcional (guardar + cargar)
8. ✅ ConcurrentHashMap para indexación
9. ✅ Collections.unmodifiableList() en todos los getters
10. ✅ Código limpio, bien documentado y estructurado
11. ✅ Aplicación correcta de los 5 patrones de diseño
12. ✅ Todas las relaciones bidireccionales funcionando
13. ✅ Manejo robusto de excepciones
14. ✅ Trazabilidad [HU-XX] RN-XX.X en código

---

## 📞 Soporte y Consultas

### Durante el Desarrollo
- Consultar **user-stories.md** para criterios de aceptación detallados
- Revisar **CLAUDE.md** para guía de desarrollo
- Estudiar **UmlHospital** para visualizar arquitectura
- Leer **REFACTORIZACION_COMPLETADA.md** para entender mejoras v2.0

### Antes de Entregar
- Ejecutar checklist completo
- Verificar que DisponibilidadTest pase (6/6)
- Confirmar que Main ejecuta sin errores
- Validar contra rubrica_hospital_java.json

### Consultas con el Docente
- Traer código específico con la duda
- Mencionar el criterio de evaluación (C1-C8)
- Referenciar la historia de usuario (HU-01 a HU-14)

---

## 📄 Anexos

### Anexo A: Ejemplo de Ejecución Esperada
```
===== SISTEMA DE GESTIÓN HOSPITALARIA =====

1. Inicializando hospital y departamentos...
   ✓ Hospital Central creado
   ✓ 3 departamentos: Cardiología, Pediatría, Traumatología
   ✓ Salas creadas por departamento

2. Registrando médicos especialistas...
   ✓ Dr. García (Cardiólogo) → Depto. Cardiología
   ✓ Dra. López (Pediatra) → Depto. Pediatría
   ✓ Dr. Martínez (Traumatólogo) → Depto. Traumatología

3. Registrando pacientes...
   ✓ Paciente 1: HC-12345678-2025
   ✓ Paciente 2: HC-87654321-2025
   ✓ Paciente 3: HC-11223344-2025

4. Programando citas médicas...
   ✓ Cita 1: Paciente 1 → Dr. García (Cardiología) - 2025-10-15 10:00
   ✓ Cita 2: Paciente 2 → Dra. López (Pediatría) - 2025-10-15 14:00
   ✓ Cita 3: Paciente 3 → Dr. Martínez (Traumatología) - 2025-10-16 09:00

5. Guardando en CSV...
   ✓ Archivo citas_hospital.csv creado

6. Cargando desde CSV...
   ✓ 3 citas cargadas exitosamente

7. Ejecutando tests de disponibilidad...
   ✓ Test 1: Médico NO disponible (1h) - PASS
   ✓ Test 2: Médico disponible (2h exactas) - PASS
   ✓ Test 3: Médico disponible (2.5h) - PASS
   ✓ Test 4: Sala NO disponible (1.5h) - PASS
   ✓ Test 5: Sala disponible (3h) - PASS
   ✓ Test 6: Disponibilidad bidireccional - PASS

   ✓ TODOS LOS TESTS PASARON (6/6)

8. Estadísticas del sistema...
   - Total pacientes: 3
   - Total médicos: 3
   - Total citas: 3
   - Distribución tipo sangre: A+ (1), O- (1), B+ (1)
   - Distribución especialidad: Cardiología (1), Pediatría (1), Traumatología (1)

===== SISTEMA EJECUTADO EXITOSAMENTE =====
```

### Anexo B: Estructura de Archivos Entregables
```
Apellido_Nombre_Parcial_POO/
├── src/
│   ├── entidades/
│   │   ├── Persona.java
│   │   ├── Paciente.java
│   │   ├── Medico.java
│   │   ├── Hospital.java
│   │   ├── Departamento.java
│   │   ├── Sala.java
│   │   ├── Cita.java
│   │   ├── HistoriaClinica.java
│   │   ├── Matricula.java
│   │   ├── TipoSangre.java
│   │   ├── EspecialidadMedica.java
│   │   └── EstadoCita.java
│   ├── servicio/
│   │   ├── CitaService.java
│   │   ├── CitaManager.java
│   │   └── CitaException.java
│   ├── util/
│   │   └── StringValidator.java
│   ├── test/
│   │   └── DisponibilidadTest.java
│   └── Main.java
├── out/                    # Generado al compilar
├── citas_hospital.csv     # Generado al ejecutar
├── README.md              # Opcional
└── UML.png               # Opcional
```

---

## ✅ Declaración de Entendimiento

**He leído y comprendido:**
- [ ] Las 14 historias de usuario a implementar
- [ ] Los 8 criterios de evaluación (C1-C8)
- [ ] Las penalizaciones y mandatory fail conditions
- [ ] El bug crítico de Duration.between() vs compareTo()
- [ ] La necesidad de StringValidator para eliminar duplicación
- [ ] La suite de tests DisponibilidadTest (6 casos)
- [ ] Los 5 patrones de diseño obligatorios
- [ ] Los comandos de compilación y ejecución
- [ ] El checklist de entrega completo

**Fecha de inicio**: _______________
**Fecha de entrega**: _______________
**Firma del estudiante**: _______________

---

**Versión del Documento: 2.0**
**Última actualización: 2025-10-03**
**Autor: Alberto Cortez - Tecnicatura Universitaria en Programación FRSN**

---

> **NOTA FINAL**: Este parcial evalúa no solo la capacidad técnica de programación, sino también la comprensión de arquitectura de software, patrones de diseño, y buenas prácticas profesionales. El código debe ser profesional, bien estructurado, y reflejar comprensión profunda de POO avanzada.

> **⚠️ CRÍTICO v2.0**: Prestar especial atención a:
> - Usar Duration.between() NO compareTo() para calcular diferencias de tiempo
> - Implementar StringValidator para eliminar código duplicado
> - Ejecutar DisponibilidadTest para validar el fix del bug crítico
> - Optimizar getters evitando doble copia en colecciones

**¡Éxito en el parcial!** 🚀
