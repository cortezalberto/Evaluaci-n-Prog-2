# Sistema de Gestión Hospitalaria v2.0

## 🎓 Contexto Académico

**Materia**: Programación y Paradigmas Orientado a Objetos
**Universidad**: Universidad Tecnológica Nacional (UTN) - Argentina
**Autor**: Alberto Cortez
**Versión**: 2.0 (Actualizado: 2025-10-03)

---

## 🏥 Descripción

Sistema completo de gestión hospitalaria desarrollado en Java que implementa patrones de diseño para la administración de citas médicas, pacientes, médicos y departamentos hospitalarios. El proyecto demuestra el uso de **POO avanzada**, **patrones de diseño** y **arquitectura en capas**.

## 🚀 Características Principales

- ✅ **Gestión completa de entidades**: Hospital, Departamentos, Médicos, Pacientes, Salas, Citas
- ✅ **Patrones de diseño implementados**: Service, Strategy, Template Method
- ✅ **Validaciones robustas**: Reglas de negocio, formato de datos, disponibilidad
- ✅ **Persistencia de datos**: Serialización/deserialización CSV
- ✅ **Thread-safety**: Preparado para acceso concurrente
- ✅ **Arquitectura escalable**: Separación de responsabilidades por paquetes

## 📁 Estructura del Proyecto

```
📦 HospitalInicial-main/
├── 📂 src/
│   ├── 📂 entidades/           # Modelo de dominio
│   │   ├── 📄 Persona.java          # Clase abstracta base
│   │   ├── 📄 Paciente.java         # Hereda de Persona
│   │   ├── 📄 Medico.java           # Hereda de Persona
│   │   ├── 📄 Hospital.java         # Entidad contenedora principal
│   │   ├── 📄 Departamento.java     # Organización por especialidades
│   │   ├── 📄 Sala.java             # Espacios físicos
│   │   ├── 📄 Cita.java             # Citas médicas con serialización
│   │   ├── 📄 HistoriaClinica.java  # Registros médicos
│   │   ├── 📄 Matricula.java        # Validación de matrículas
│   │   ├── 📄 TipoSangre.java       # Enum con Strategy Pattern
│   │   ├── 📄 EspecialidadMedica.java # Enum especialidades
│   │   └── 📄 EstadoCita.java       # Enum estados de cita
│   ├── 📂 servicio/            # Lógica de negocio (Service Pattern)
│   │   ├── 📄 CitaService.java      # Interface del servicio
│   │   ├── 📄 CitaManager.java      # Implementación concreta
│   │   └── 📄 CitaException.java    # Excepción personalizada
│   ├── 📂 util/                # Utilidades y validaciones
│   │   └── 📄 StringValidator.java  # Validación centralizada de strings
│   ├── 📂 test/                # Suite de pruebas unitarias
│   │   └── 📄 DisponibilidadTest.java # Tests de disponibilidad de citas
│   ├── 📄 Main.java                 # Aplicación principal
│   ├── 📄 README.md                 # Este archivo
│   ├── 📄 descripcion.md            # Documentación técnica detallada
│   ├── 📄 enunciado.md              # Enunciado completo del ejercicio
│   ├── 📄 user-stories.md           # Historias de usuario con trazabilidad
│   └── 📄 UmlHospital               # Diagrama UML PlantUML
├── 📂 out/                          # Archivos compilados (.class)
├── 📂 .idea/                        # Configuración IntelliJ IDEA
├── 📄 CLAUDE.md                     # Instrucciones para desarrollo asistido
├── 📄 Parcial.iml                   # Módulo IntelliJ IDEA
├── 📄 integrado.java                # Versión monolítica (todas las clases)
├── 📄 rubrica_hospital_java.json    # Rúbrica de evaluación detallada
├── 📄 citas_hospital.csv            # Persistencia de citas
└── 📄 REFACTORIZACION_COMPLETADA.md # Informe de refactorización
```

## ⚡ Inicio Rápido

### Compilación y Ejecución

#### Opción 1: IntelliJ IDEA (Recomendado)
```
1. Abrir el proyecto en IntelliJ IDEA
2. El IDE detectará automáticamente el módulo Parcial.iml
3. Ejecutar Main.java desde el menú Run o presionar Shift+F10
```

#### Opción 2: Línea de Comandos
```bash
# Compilar todas las clases (incluye util/ y test/)
javac -d out src/util/*.java src/entidades/*.java src/servicio/*.java src/*.java src/test/*.java

# Ejecutar el programa principal
java -cp out Main

# Ejecutar tests de disponibilidad
java -cp out test.DisponibilidadTest
```

#### Limpiar archivos compilados
```bash
# Windows
rmdir /s /q out

# Linux/Mac
rm -rf out
```

### Requisitos del Sistema
- **Java**: JDK 8 o superior (requiere java.time.Duration API)
- **Memoria**: Mínimo 256 MB RAM
- **Espacio**: 10 MB disponibles
- **Sin dependencias externas**: Implementación Java pura

## 🏗️ Arquitectura del Sistema

### Patrones de Diseño Implementados

#### 1. **Service Pattern**
```
📦 servicio/
├── CitaService (interface)    → Define contratos
└── CitaManager (implementa)   → Lógica de negocio
```
- **Propósito**: Separar lógica de negocio de presentación
- **Beneficios**: Testabilidad, mantenibilidad, intercambiabilidad

#### 2. **Strategy Pattern** (mediante Enums)
- `TipoSangre`: Encapsula tipos sanguíneos (A+, B-, etc.)
- `EspecialidadMedica`: Define especialidades válidas
- `EstadoCita`: Gestiona ciclo de vida de citas

#### 3. **Template Method** (mediante Herencia)
```
Persona (abstracta)
├── Paciente (especialización)
└── Medico (especialización)
```

### Validaciones Implementadas

#### Validador Centralizado (util/StringValidator.java)
El sistema cuenta con una clase utilitaria que centraliza la validación de strings, eliminando duplicación de código:

- **`validarNoVacio(String, String)`**: Validación genérica con mensaje personalizado
- **`validarDni(String)`**: Formato DNI argentino `\d{7,8}` (7-8 dígitos)
- **`validarMatricula(String)`**: Formato matrícula `MP-\d{4,6}` (MP-12345)

**Beneficio**: Eliminó ~50 líneas de código duplicado en 6 clases de entidades (Persona, Paciente, Medico, Hospital, Departamento, Sala, Matricula)

#### Datos Básicos
- **DNI**: Formato `\d{7,8}` (7-8 dígitos)
- **Matrícula**: Formato `MP-\d{4,6}` (MP-12345)
- **Strings**: No nulos, no vacíos después de trim

#### Reglas de Negocio
- ❌ **Fechas pasadas**: No se permiten citas en el pasado
- ⏰ **Disponibilidad**: 2 horas mínimo entre citas del mismo médico/sala (usa `Duration.between()`)
- 🏥 **Especialidades**: Solo médicos compatibles con salas de su departamento
- 💰 **Costos**: Valores positivos mayores que cero

## 📊 Funcionalidades del Sistema

### Gestión de Entidades
- **Hospitales**: Registro con departamentos y pacientes
- **Departamentos**: Organización por especialidades médicas
- **Médicos**: Registro con validación de matrículas
- **Pacientes**: Registro con historias clínicas automáticas
- **Salas**: Asignación por departamentos
- **Citas**: Programación con validaciones completas

### Operaciones Principales
1. **Inicialización**: Crear estructura hospitalaria completa
2. **Registro**: Médicos, pacientes con validaciones
3. **Programación**: Citas con verificación de disponibilidad
4. **Consultas**: Por paciente, médico, sala
5. **Persistencia**: Guardado/carga en formato CSV
6. **Estadísticas**: Análisis de datos del sistema

## 💾 Persistencia de Datos

### Formato CSV
```csv
DNI_Paciente,DNI_Medico,Numero_Sala,FechaHora,Costo,Estado,Observaciones
12345678,87654321,CARD-101,2024-01-15T10:00:00,150000.00,COMPLETADA,Control rutinario
```

### Características
- **Serialización**: Método `toCsvString()` en clase Cita
- **Deserialización**: Método estático `fromCsvString()`
- **Resolución de referencias**: Mapas de entidades relacionadas
- **Manejo de errores**: Excepciones específicas para formato/referencias

## 🔧 Casos de Uso Demostrados

El programa principal (`Main.java`) ejecuta automáticamente:

1. **🏥 Inicialización**: Hospital Central con 3 departamentos
2. **👨‍⚕️ Personal Médico**: 3 especialistas (Cardiología, Pediatría, Traumatología)
3. **👥 Pacientes**: 3 perfiles con historias clínicas pobladas
4. **📅 Citas**: 3 citas programadas con diferentes estados
5. **📋 Consultas**: Información completa del sistema
6. **💾 Persistencia**: Guardado/carga de datos CSV
7. **✅ Validaciones**: Pruebas de casos de error
8. **📊 Estadísticas**: Análisis de distribución y contadores

### Salida Esperada
```
===== SISTEMA DE GESTIÓN HOSPITALARIA =====

Inicializando hospital y departamentos...
Hospital inicializado con 3 departamentos

Registrando médicos especialistas...
Registrados 3 médicos especialistas

Registrando pacientes...
Registrados 3 pacientes con historias clínicas

Programando citas médicas...
Programadas 3 citas médicas exitosamente

[... información detallada del sistema ...]

===== SISTEMA EJECUTADO EXITOSAMENTE =====
```

## 🧪 Pruebas y Validaciones

### Suite de Tests Automatizados
El proyecto incluye una suite de tests unitarios para validar la funcionalidad crítica del sistema:

#### **DisponibilidadTest.java** (6 casos de prueba)
- ✅ **Test 1**: Médico NO disponible con 1 hora de diferencia
- ✅ **Test 2**: Médico disponible con 2 horas exactas (caso límite)
- ✅ **Test 3**: Médico disponible con 2.5 horas de diferencia
- ✅ **Test 4**: Sala NO disponible con 1.5 horas de diferencia
- ✅ **Test 5**: Sala disponible con 3 horas de diferencia
- ✅ **Test 6**: Validación bidireccional (citas antes/después)

**Ejecutar tests**: `java -cp out test.DisponibilidadTest`

### Casos de Éxito ✅
- Creación de entidades con datos válidos
- Programación de citas con disponibilidad confirmada
- Persistencia y carga de datos CSV
- Consultas por diferentes criterios

### Casos de Error ❌
- Citas en fechas pasadas
- Costos negativos o cero
- Especialidades incompatibles
- Conflictos de disponibilidad (< 2 horas)
- Referencias inexistentes en CSV

## 📈 Rendimiento y Escalabilidad

### Estructuras de Datos Optimizadas
- **Indexación múltiple**: `ConcurrentHashMap` para consultas O(1)
- **Thread-safety**: Preparado para acceso concurrente
- **Memoria eficiente**: Listas inmutables donde apropiado

### Métricas
- **Consultas**: O(1) por paciente/médico/sala
- **Programación**: O(n) donde n = citas existentes del médico/sala
- **Persistencia**: O(n) donde n = total de citas

## 🛠️ Tecnologías Utilizadas

- **Lenguaje**: Java 8+
- **Paradigma**: Programación Orientada a Objetos
- **Patrones**: Service, Strategy, Template Method
- **Persistencia**: CSV con serialización custom
- **Concurrencia**: ConcurrentHashMap para thread-safety
- **Validaciones**: Regex, Objects.requireNonNull(), StringValidator (util)
- **Testing**: Suite de tests unitarios (DisponibilidadTest)
- **API de Tiempo**: java.time.Duration para cálculos de disponibilidad
- **IDE**: IntelliJ IDEA con configuración de módulo
- **Dependencias**: Ninguna (Java puro)

## 📚 Documentación Adicional

### Documentación Técnica
- **[descripcion.md](descripcion.md)**: Documentación técnica completa del sistema con arquitectura detallada
- **[enunciado.md](enunciado.md)**: Especificaciones originales del proyecto y requerimientos funcionales
- **[user-stories.md](user-stories.md)**: 14 historias de usuario (HU-01 a HU-14) con criterios de aceptación y trazabilidad completa

### Diagramas y Modelos
- **[UmlHospital](UmlHospital)**: Diagrama de clases UML completo v2.0 en formato PlantUML
  - Incluye paquetes: entidades, servicio, util, test
  - Relaciones, patrones de diseño y notas explicativas
  - Visualizable en http://www.plantuml.com/plantuml/uml

### Guías de Desarrollo
- **[../CLAUDE.md](../CLAUDE.md)**: Guía completa para desarrollo asistido con Claude Code
  - Comandos de compilación y ejecución
  - Arquitectura del sistema
  - Refactorizaciones v2.0 documentadas
  - Common issues y soluciones

### Informes de Calidad
- **[../REFACTORIZACION_COMPLETADA.md](../REFACTORIZACION_COMPLETADA.md)**: Informe detallado de refactorización v2.0
  - Bug crítico resuelto (Duration.between)
  - StringValidator y eliminación de código duplicado
  - Métricas de mejora y optimizaciones

- **[../rubrica_hospital_java.json](../rubrica_hospital_java.json)**: Rúbrica de evaluación detallada
  - 8 criterios con ponderación
  - Sub-criterios y penalizaciones
  - Checklist de verificación completo

## 🎯 Objetivos Educativos Cumplidos

### Técnicos
- ✅ **POO Avanzada**: Herencia, polimorfismo, encapsulación
- ✅ **Patrones de Diseño**: Implementación práctica de 3 patrones
- ✅ **Arquitectura**: Separación en capas, responsabilidades claras
- ✅ **Validaciones**: Robustez en manejo de datos con validador centralizado
- ✅ **Persistencia**: Serialización custom y manejo de archivos
- ✅ **Testing**: Suite de tests unitarios automatizados
- ✅ **Refactorización**: Eliminación de código duplicado y optimizaciones

### Profesionales
- ✅ **Análisis de Requerimientos**: Modelado de dominio complejo
- ✅ **Código Limpio**: Nomenclatura clara, estructura organizada, principio DRY
- ✅ **Documentación**: Técnica y de usuario completa con historias de usuario
- ✅ **Testing**: Casos de éxito, error y regresión validados
- ✅ **Escalabilidad**: Consideraciones de rendimiento y concurrencia
- ✅ **Mantenibilidad**: Código refactorizado y optimizado continuamente

## 👥 Contribución

Este proyecto fue desarrollado como ejercicio educativo para demostrar:
- Dominio de Java y POO
- Implementación de patrones de diseño
- Arquitectura de software escalable
- Buenas prácticas de desarrollo

## 📄 Licencia

Proyecto educativo - Libre uso para fines académicos

---

**📞 Soporte**: Para dudas sobre implementación, consultar la documentación técnica en `descripcion.md` o el enunciado completo en `enunciado.md`.

**🚀 ¡Listo para ejecutar!** Compila y ejecuta para ver el sistema en acción.