# Historias de Usuario - Sistema de Gestión Hospitalaria

## Índice
1. [Gestión de Hospital](#hu-01-gestión-de-hospital)
2. [Gestión de Departamentos](#hu-02-gestión-de-departamentos)
3. [Registro de Médicos](#hu-03-registro-de-médicos)
4. [Registro de Pacientes](#hu-04-registro-de-pacientes)
5. [Historia Clínica](#hu-05-historia-clínica)
6. [Gestión de Salas](#hu-06-gestión-de-salas)
7. [Programación de Citas](#hu-07-programación-de-citas)
8. [Validación de Disponibilidad](#hu-08-validación-de-disponibilidad)
9. [Validación de Especialidades](#hu-09-validación-de-especialidades)
10. [Consulta de Citas](#hu-10-consulta-de-citas)
11. [Persistencia de Datos](#hu-11-persistencia-de-datos)
12. [Gestión de Estados de Cita](#hu-12-gestión-de-estados-de-cita)

---

## HU-01: Gestión de Hospital

**Como** administrador del sistema
**Quiero** registrar y gestionar la información básica del hospital
**Para** tener un registro centralizado de la institución y sus características

### Criterios de Aceptación
- ✅ El hospital debe tener nombre, dirección y teléfono
- ✅ El nombre no puede estar vacío
- ✅ El hospital puede contener múltiples departamentos
- ✅ El hospital puede registrar múltiples pacientes
- ✅ Se debe validar que todos los campos sean no nulos

### Reglas de Negocio
- RN-01.1: El nombre del hospital es obligatorio
- RN-01.2: La dirección debe ser válida y no vacía
- RN-01.3: El teléfono debe seguir un formato específico

### Tareas Técnicas
- Crear clase Hospital con atributos finales
- Implementar validación de strings
- Gestionar lista de departamentos
- Gestionar lista de pacientes
- Implementar relaciones bidireccionales

### Prioridad: Alta
### Estimación: 5 puntos

---

## HU-02: Gestión de Departamentos

**Como** administrador del hospital
**Quiero** crear y organizar departamentos por especialidades médicas
**Para** estructurar la atención médica según áreas de especialización

### Criterios de Aceptación
- ✅ Cada departamento debe tener un nombre único
- ✅ Cada departamento debe estar asociado a una especialidad médica
- ✅ Un departamento puede tener múltiples médicos
- ✅ Un departamento puede tener múltiples salas
- ✅ Los médicos del departamento deben tener la misma especialidad

### Reglas de Negocio
- RN-02.1: La especialidad del departamento es inmutable
- RN-02.2: Solo se pueden asignar médicos con especialidad compatible
- RN-02.3: Un departamento debe tener al menos una sala

### Tareas Técnicas
- Crear clase Departamento
- Implementar enum EspecialidadMedica
- Validar coincidencia de especialidades
- Gestionar colección de médicos
- Gestionar colección de salas

### Prioridad: Alta
### Estimación: 8 puntos

---

## HU-03: Registro de Médicos

**Como** administrador de recursos humanos
**Quiero** registrar médicos con su información profesional
**Para** gestionar el personal médico del hospital

### Criterios de Aceptación
- ✅ El médico debe tener datos personales (nombre, apellido, DNI, fecha nacimiento, tipo sangre)
- ✅ El médico debe tener una matrícula profesional válida
- ✅ La matrícula debe seguir el formato MP-NNNNNN (4 a 6 dígitos)
- ✅ El médico debe tener una especialidad definida
- ✅ El DNI debe ser de 7 u 8 dígitos
- ✅ El médico debe poder asignarse a un departamento compatible

### Reglas de Negocio
- RN-03.1: La matrícula profesional es única e inmutable
- RN-03.2: La especialidad del médico debe coincidir con la del departamento
- RN-03.3: Un médico solo puede pertenecer a un departamento a la vez
- RN-03.4: El DNI es único en el sistema

### Tareas Técnicas
- Crear clase Medico que extiende Persona
- Crear clase Matricula con validación
- Implementar validación de formato de matrícula (regex)
- Implementar relación con Departamento
- Implementar colección de citas

### Prioridad: Alta
### Estimación: 8 puntos

---

## HU-04: Registro de Pacientes

**Como** recepcionista del hospital
**Quiero** registrar pacientes con su información personal y de contacto
**Para** mantener un registro actualizado de los pacientes atendidos

### Criterios de Aceptación
- ✅ El paciente debe tener datos personales completos
- ✅ El paciente debe tener teléfono y dirección de contacto
- ✅ Se debe crear automáticamente una historia clínica al registrar el paciente
- ✅ El DNI debe ser único y válido (7-8 dígitos)
- ✅ El paciente debe poder asociarse a un hospital

### Reglas de Negocio
- RN-04.1: Cada paciente tiene una única historia clínica
- RN-04.2: La historia clínica se genera automáticamente
- RN-04.3: El DNI no puede duplicarse
- RN-04.4: Los datos de contacto son obligatorios

### Tareas Técnicas
- Crear clase Paciente que extiende Persona
- Implementar creación automática de HistoriaClinica
- Validar datos de contacto
- Implementar relación con Hospital
- Implementar colección de citas

### Prioridad: Alta
### Estimación: 8 puntos

---

## HU-05: Historia Clínica

**Como** médico tratante
**Quiero** acceder y actualizar la historia clínica del paciente
**Para** registrar diagnósticos, tratamientos y alergias

### Criterios de Aceptación
- ✅ La historia clínica debe tener un número único generado automáticamente
- ✅ El formato del número debe ser HC-{DNI}-{AÑO}
- ✅ Debe permitir agregar múltiples diagnósticos
- ✅ Debe permitir agregar múltiples tratamientos
- ✅ Debe permitir agregar múltiples alergias
- ✅ Debe registrar la fecha de creación

### Reglas de Negocio
- RN-05.1: El número de historia es único e inmutable
- RN-05.2: Solo se pueden agregar registros, no eliminar
- RN-05.3: Cada registro debe ser no vacío
- RN-05.4: La fecha de creación no puede modificarse

### Tareas Técnicas
- Crear clase HistoriaClinica
- Implementar generación automática de número
- Implementar métodos para agregar diagnósticos
- Implementar métodos para agregar tratamientos
- Implementar métodos para agregar alergias
- Validar entradas no vacías

### Prioridad: Media
### Estimación: 5 puntos

---

## HU-06: Gestión de Salas

**Como** administrador de infraestructura
**Quiero** registrar y gestionar las salas del hospital
**Para** organizar los espacios físicos donde se realizan las consultas

### Criterios de Aceptación
- ✅ Cada sala debe tener un número identificador único
- ✅ Cada sala debe tener un tipo (consulta, cirugía, emergencia, etc.)
- ✅ Cada sala debe pertenecer a un departamento específico
- ✅ Una sala puede tener múltiples citas programadas
- ✅ El número de sala debe ser único dentro del hospital

### Reglas de Negocio
- RN-06.1: La sala pertenece exclusivamente a un departamento
- RN-06.2: El número de sala es inmutable
- RN-06.3: El tipo de sala es descriptivo y no afecta funcionalidad

### Tareas Técnicas
- Crear clase Sala
- Implementar relación con Departamento
- Validar unicidad de número de sala
- Implementar colección de citas
- Validar datos no vacíos

### Prioridad: Media
### Estimación: 5 puntos

---

## HU-07: Programación de Citas

**Como** recepcionista
**Quiero** programar citas médicas vinculando pacientes, médicos y salas
**Para** organizar la agenda de atención del hospital

### Criterios de Aceptación
- ✅ Una cita debe vincular un paciente, un médico y una sala
- ✅ La cita debe tener fecha y hora específica
- ✅ La cita debe tener un costo asociado
- ✅ El costo debe ser mayor que cero
- ✅ La fecha/hora debe ser futura (no en el pasado)
- ✅ Se debe crear con estado PROGRAMADA por defecto
- ✅ Se debe poder agregar observaciones

### Reglas de Negocio
- RN-07.1: No se pueden programar citas en el pasado
- RN-07.2: El costo debe ser un valor positivo
- RN-07.3: Los datos de paciente, médico y sala son inmutables
- RN-07.4: El estado inicial es siempre PROGRAMADA

### Tareas Técnicas
- Crear clase Cita con atributos finales
- Implementar validación de fecha futura
- Implementar validación de costo positivo
- Crear enum EstadoCita
- Implementar relaciones con Paciente, Medico, Sala
- Implementar métodos para observaciones

### Prioridad: Crítica
### Estimación: 13 puntos

---

## HU-08: Validación de Disponibilidad

**Como** sistema de gestión
**Quiero** validar la disponibilidad de médicos y salas al programar citas
**Para** evitar conflictos de horarios y dobles reservas

### Criterios de Aceptación
- ✅ Debe haber al menos 2 horas entre citas del mismo médico
- ✅ Debe haber al menos 2 horas entre citas en la misma sala
- ✅ El sistema debe rechazar citas que violen estas reglas
- ✅ Se debe lanzar CitaException con mensaje descriptivo
- ✅ El cálculo debe ser preciso usando `Duration.between()` (no `compareTo()`)
- ✅ La validación debe funcionar bidireccional (citas antes y después)

### Reglas de Negocio
- RN-08.1: Ventana mínima de 2 horas (120 minutos) entre citas del médico
- RN-08.2: Ventana mínima de 2 horas (120 minutos) entre citas de la sala
- RN-08.3: Se calcula el tiempo absoluto entre citas usando `Duration.between()`
- RN-08.4: La validación ocurre antes de crear la cita
- RN-08.5: **[CRÍTICO]** No usar `compareTo()` que retorna -1/0/1, usar `Duration` para calcular minutos reales

### Tareas Técnicas
- ✅ Implementar método esMedicoDisponible() con Duration.between()
- ✅ Implementar método esSalaDisponible() con Duration.between()
- ✅ Calcular diferencia de horas usando `Math.abs(Duration.between().toMinutes())`
- ✅ Crear excepción CitaException
- ✅ Validar en CitaManager.programarCita()
- ✅ **[COMPLETADO]** Bug crítico corregido (compareTo → Duration)
- ✅ **[COMPLETADO]** Suite de tests implementada (DisponibilidadTest)

### Bug Crítico Resuelto
**Problema Original (v1.0)**:
```java
// ❌ INCORRECTO: compareTo() retorna -1/0/1, no horas
if (Math.abs(citaExistente.getFechaHora().compareTo(fechaHora)) < 2) {
    return false;
}
```

**Solución Implementada (v2.0)**:
```java
// ✅ CORRECTO: Duration calcula diferencia real en minutos
Duration diferencia = Duration.between(citaExistente.getFechaHora(), fechaHora);
if (Math.abs(diferencia.toMinutes()) < 120) {  // 120 min = 2 horas
    return false;
}
```

### Suite de Tests Automatizados
**Archivo**: `src/test/DisponibilidadTest.java` (6 casos de prueba)
- ✅ Test 1: Médico NO disponible con 1 hora de diferencia
- ✅ Test 2: Médico disponible con 2 horas exactas (caso límite)
- ✅ Test 3: Médico disponible con 2.5 horas
- ✅ Test 4: Sala NO disponible con 1.5 horas
- ✅ Test 5: Sala disponible con 3 horas
- ✅ Test 6: Validación bidireccional

**Ejecutar**: `java -cp out test.DisponibilidadTest`

### Prioridad: Crítica
### Estimación: 8 puntos → **13 puntos** (incluye corrección de bug + tests)

---

## HU-09: Validación de Especialidades

**Como** sistema de gestión
**Quiero** validar que las especialidades sean compatibles al programar citas
**Para** asegurar que los pacientes sean atendidos en el departamento correcto

### Criterios de Aceptación
- ✅ La especialidad del médico debe coincidir con la especialidad del departamento de la sala
- ✅ El sistema debe rechazar citas con especialidades incompatibles
- ✅ Se debe lanzar CitaException con mensaje descriptivo

### Reglas de Negocio
- RN-09.1: Médico.especialidad == Sala.Departamento.especialidad
- RN-09.2: Esta validación es obligatoria antes de crear la cita
- RN-09.3: No se permiten excepciones a esta regla

### Tareas Técnicas
- Implementar validación de especialidad en CitaManager
- Comparar EspecialidadMedica del médico con departamento
- Lanzar CitaException si no coinciden
- Agregar mensaje de error descriptivo

### Prioridad: Alta
### Estimación: 5 puntos

---

## HU-10: Consulta de Citas

**Como** personal del hospital
**Quiero** consultar las citas programadas por paciente, médico o sala
**Para** revisar las agendas y planificar la atención

### Criterios de Aceptación
- ✅ Debe poder consultar citas por paciente
- ✅ Debe poder consultar citas por médico
- ✅ Debe poder consultar citas por sala
- ✅ Las consultas deben ser rápidas (O(1))
- ✅ Las listas retornadas deben ser inmutables

### Reglas de Negocio
- RN-10.1: Las consultas deben usar índices para eficiencia
- RN-10.2: Las listas retornadas no deben ser modificables
- RN-10.3: Se retornan todas las citas (pasadas y futuras)

### Tareas Técnicas
- Implementar indexación triple en CitaManager
- Usar ConcurrentHashMap para thread-safety
- Implementar getCitasPorPaciente()
- Implementar getCitasPorMedico()
- Implementar getCitasPorSala()
- Retornar Collections.unmodifiableList()

### Prioridad: Alta
### Estimación: 8 puntos

---

## HU-11: Persistencia de Datos

**Como** administrador del sistema
**Quiero** guardar y cargar las citas en formato CSV
**Para** mantener un respaldo de la información del sistema

### Criterios de Aceptación
- ✅ Las citas deben poder guardarse en archivo CSV
- ✅ Las citas deben poder cargarse desde archivo CSV
- ✅ El formato debe ser: DNI_Paciente,DNI_Medico,Numero_Sala,FechaHora,Costo,Estado,Observaciones
- ✅ Las comas en observaciones deben escaparse
- ✅ La carga debe resolver referencias correctamente

### Reglas de Negocio
- RN-11.1: El formato CSV es estándar y predefinido
- RN-11.2: Las comas en observaciones se reemplazan por punto y coma
- RN-11.3: La carga requiere mapas de resolución de entidades
- RN-11.4: Las fechas usan formato ISO-8601

### Tareas Técnicas
- Implementar método toCsvString() en Cita
- Implementar método fromCsvString() estático en Cita
- Implementar guardarCitas() en CitaManager
- Implementar cargarCitas() en CitaManager
- Manejar excepciones de IO
- Reconstruir índices después de cargar

### Prioridad: Media
### Estimación: 13 puntos

---

## HU-12: Gestión de Estados de Cita

**Como** personal médico
**Quiero** actualizar el estado de las citas según su progreso
**Para** llevar un registro del ciclo de vida de cada cita

### Criterios de Aceptación
- ✅ Una cita debe poder cambiar de estado
- ✅ Los estados posibles son: PROGRAMADA, EN_CURSO, COMPLETADA, CANCELADA, NO_ASISTIO
- ✅ El estado inicial siempre es PROGRAMADA
- ✅ Se debe poder consultar el estado actual

### Reglas de Negocio
- RN-12.1: El flujo típico es: PROGRAMADA → EN_CURSO → COMPLETADA
- RN-12.2: Desde PROGRAMADA se puede ir a CANCELADA o NO_ASISTIO
- RN-12.3: Los estados son descriptivos, no afectan lógica de negocio
- RN-12.4: El estado es mutable (único atributo mutable de Cita)

### Tareas Técnicas
- Crear enum EstadoCita con 5 estados
- Implementar setter para estado en Cita
- Implementar getter para estado
- Incluir estado en serialización CSV
- Validar estado no nulo

### Prioridad: Media
### Estimación: 3 puntos

---

## HU-13: Validación Centralizada de Strings

**Como** desarrollador del sistema
**Quiero** centralizar la validación de strings en una clase utilitaria
**Para** eliminar código duplicado y facilitar el mantenimiento

### Criterios de Aceptación
- ✅ Debe existir una clase StringValidator en el paquete util/
- ✅ Debe validar strings no vacíos con mensaje personalizado
- ✅ Debe validar formato de DNI (7-8 dígitos)
- ✅ Debe validar formato de matrícula (MP-NNNN a MP-NNNNNN)
- ✅ Debe eliminar duplicación en las clases de entidades
- ✅ Debe usar Objects.requireNonNull() y regex

### Reglas de Negocio
- RN-13.1: El validador debe ser una clase utilitaria (constructor privado)
- RN-13.2: Todos los métodos deben ser estáticos
- RN-13.3: DNI debe tener 7 u 8 dígitos numéricos
- RN-13.4: Matrícula debe seguir patrón MP-\d{4,6}
- RN-13.5: Las validaciones deben lanzar IllegalArgumentException con mensajes claros

### Tareas Técnicas
- ✅ Crear paquete util/
- ✅ Crear clase StringValidator con constructor privado
- ✅ Implementar validarNoVacio(String, String)
- ✅ Implementar validarDni(String)
- ✅ Implementar validarMatricula(String)
- ✅ Refactorizar Persona.java para usar StringValidator
- ✅ Refactorizar Paciente.java para usar StringValidator
- ✅ Refactorizar Medico.java para usar StringValidator
- ✅ Refactorizar Hospital.java para usar StringValidator
- ✅ Refactorizar Departamento.java para usar StringValidator
- ✅ Refactorizar Sala.java para usar StringValidator
- ✅ Refactorizar Matricula.java para usar StringValidator

### Impacto de la Refactorización
- **Líneas eliminadas**: ~50 líneas de código duplicado
- **Clases refactorizadas**: 7 (Persona, Paciente, Medico, Hospital, Departamento, Sala, Matricula)
- **Beneficio**: Mantenibilidad mejorada (DRY), punto único de cambio para validaciones

### Prioridad: Alta
### Estimación: 5 puntos

---

## HU-14: Suite de Tests de Disponibilidad

**Como** desarrollador del sistema
**Quiero** tener tests automatizados para la validación de disponibilidad
**Para** garantizar que el algoritmo funciona correctamente y prevenir regresiones

### Criterios de Aceptación
- ✅ Debe existir una clase DisponibilidadTest en el paquete test/
- ✅ Debe validar casos de médico NO disponible (< 2 horas)
- ✅ Debe validar casos de médico disponible (>= 2 horas)
- ✅ Debe validar casos de sala NO disponible (< 2 horas)
- ✅ Debe validar casos de sala disponible (>= 2 horas)
- ✅ Debe validar el caso límite (exactamente 2 horas)
- ✅ Debe validar disponibilidad bidireccional (antes y después)
- ✅ Todos los tests deben pasar exitosamente

### Reglas de Negocio
- RN-14.1: Los tests deben cubrir todos los casos límite
- RN-14.2: Los tests deben usar datos realistas (fechas futuras)
- RN-14.3: El límite de disponibilidad es 120 minutos (2 horas)
- RN-14.4: La diferencia se calcula con Math.abs() para bidireccionalidad

### Tareas Técnicas
- ✅ Crear paquete test/
- ✅ Crear clase DisponibilidadTest con método main()
- ✅ Implementar testMedicoNoDisponible1Hora()
- ✅ Implementar testMedicoDisponible2HorasExactas()
- ✅ Implementar testMedicoDisponible2HorasYMedia()
- ✅ Implementar testSalaNoDisponible1HoraYMedia()
- ✅ Implementar testSalaDisponible3Horas()
- ✅ Implementar testDisponibilidadDireccionInversa()
- ✅ Implementar contador de tests pasados/fallados
- ✅ Implementar métodos auxiliares (crearMedico, crearPaciente, etc.)

### Casos de Prueba Implementados
1. **Test 1**: Médico con cita a las 10:00, intentar 11:00 → Rechazar ✅
2. **Test 2**: Médico con cita a las 10:00, intentar 12:00 → Permitir ✅
3. **Test 3**: Médico con cita a las 10:00, intentar 12:30 → Permitir ✅
4. **Test 4**: Sala con cita a las 10:00, intentar 11:30 → Rechazar ✅
5. **Test 5**: Sala con cita a las 10:00, intentar 13:00 → Permitir ✅
6. **Test 6**: Cita a las 12:00, intentar 11:00 (antes) → Rechazar ✅

### Resultado: 6/6 tests pasados ✅

### Prioridad: Alta
### Estimación: 8 puntos

---

## Matriz de Trazabilidad

| Historia de Usuario | Clases Principales | Prioridad | Estado |
|---------------------|-------------------|-----------|---------|
| HU-01 | Hospital | Alta | ✅ Completa |
| HU-02 | Departamento, EspecialidadMedica | Alta | ✅ Completa |
| HU-03 | Medico, Matricula, Persona | Alta | ✅ Completa |
| HU-04 | Paciente, Persona | Alta | ✅ Completa |
| HU-05 | HistoriaClinica | Media | ✅ Completa |
| HU-06 | Sala | Media | ✅ Completa |
| HU-07 | Cita, CitaManager | Crítica | ✅ Completa |
| HU-08 | CitaManager, CitaException, DisponibilidadTest | Crítica | ✅ Completa + Refactorizada |
| HU-09 | CitaManager, CitaException | Alta | ✅ Completa |
| HU-10 | CitaManager, CitaService | Alta | ✅ Completa |
| HU-11 | Cita, CitaManager | Media | ✅ Completa |
| HU-12 | EstadoCita, Cita | Media | ✅ Completa |
| **HU-13** | **StringValidator (util/)** | **Alta** | **✅ Nueva - Refactorización** |
| **HU-14** | **DisponibilidadTest (test/)** | **Alta** | **✅ Nueva - Testing** |

---

## Épicas del Proyecto

### Épica 1: Gestión de Estructura Hospitalaria
- HU-01: Gestión de Hospital
- HU-02: Gestión de Departamentos
- HU-06: Gestión de Salas

### Épica 2: Gestión de Personal y Pacientes
- HU-03: Registro de Médicos
- HU-04: Registro de Pacientes
- HU-05: Historia Clínica

### Épica 3: Sistema de Citas Médicas
- HU-07: Programación de Citas
- HU-08: Validación de Disponibilidad (refactorizada con Duration)
- HU-09: Validación de Especialidades
- HU-10: Consulta de Citas
- HU-12: Gestión de Estados de Cita

### Épica 4: Persistencia y Datos
- HU-11: Persistencia de Datos

### Épica 5: Calidad y Mantenibilidad (Refactorización v2.0)
- HU-13: Validación Centralizada de Strings
- HU-14: Suite de Tests de Disponibilidad

---

## Glosario de Términos

- **DNI**: Documento Nacional de Identidad (7-8 dígitos)
- **Matrícula**: Número de registro profesional del médico (formato MP-NNNNNN)
- **Historia Clínica**: Registro médico completo del paciente
- **Especialidad**: Área específica de práctica médica
- **Cita**: Programación de atención médica vinculando paciente, médico y sala
- **Sala**: Espacio físico donde se realizan consultas médicas
- **Ventana de Tiempo**: Período mínimo entre citas (2 horas = 120 minutos)
- **Duration**: API de Java 8 para cálculo preciso de diferencias temporales
- **StringValidator**: Clase utilitaria para validación centralizada de strings
- **DisponibilidadTest**: Suite de tests automatizados para validación de disponibilidad
- **Refactorización**: Mejora de código sin cambiar funcionalidad (eliminación de duplicación, optimización)

---

## Notas de Implementación

### Patrones de Diseño Utilizados
- **Service Pattern**: CitaService/CitaManager para lógica de negocio
- **Strategy Pattern**: Enums para encapsular comportamiento
- **Template Method**: Persona como clase abstracta base
- **Manager Pattern**: CitaManager como coordinador central

### Consideraciones de Calidad
- **Inmutabilidad**: Atributos core marcados como final
- **Thread-Safety**: ConcurrentHashMap en CitaManager
- **Validación**: Fail-fast con Objects.requireNonNull()
- **Defensive Copying**: Listas retornadas como unmodifiable

### Métricas de Complejidad
- **Consultas de Citas**: O(1) gracias a indexación
- **Programar Cita**: O(n) donde n = citas existentes del médico/sala
- **Persistencia**: O(n) donde n = total de citas
- **Validación de Strings**: O(1) con StringValidator centralizado

### Mejoras de Refactorización v2.0
- **Código Duplicado Eliminado**: ~50 líneas en 7 clases
- **Bug Crítico Corregido**: Algoritmo de disponibilidad (compareTo → Duration)
- **Tests Implementados**: 6 casos de prueba automatizados
- **Getters Optimizados**: Eliminada doble copia en colecciones (3 clases)
- **Imports Optimizados**: Eliminados imports no utilizados

---

**Versión**: 2.0 (Refactorizada)
**Fecha**: 2025-10-03
**Autor**: Alberto Cortez - Universidad Tecnológica Nacional (UTN) Argentina
**Estado del Proyecto**: ✅ Todas las historias implementadas, validadas y refactorizadas
**Changelog v2.0**:
- ✅ HU-13: Validación centralizada con StringValidator
- ✅ HU-14: Suite de tests de disponibilidad
- ✅ Bug crítico de disponibilidad resuelto
- ✅ Código duplicado eliminado (principio DRY)
- ✅ Performance optimizado (getters, estructuras de datos)