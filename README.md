# Convertirse en Nativo de IA: Demostrando el Desarrollo de Software Potenciado por IA

## Resumen del Proyecto

Este repositorio muestra el potencial de la IA en el desarrollo de software, particularmente a través de flujos de trabajo autónomos y estructurados utilizando las capacidades de IA de Cursor. Originalmente iniciado con una plantilla de Vue.js, el proyecto ha evolucionado hacia una plataforma de demostración para procesos de desarrollo orquestados por IA.

El enfoque principal es crear una experiencia de navegador integrada que registre las interacciones del usuario, permitiendo que los LLMs entiendan y aprendan diferentes flujos para implementar varios casos de uso. Esto habilita el desarrollo de agentes de IA inteligentes y conscientes del contexto que pueden manejar tareas complejas de ingeniería de software.

### Objetivos Clave
- Demostrar el desarrollo autónomo de características utilizando agentes de IA
- Mostrar flujos de trabajo estructurados para planificación, implementación, pruebas y refinamiento
- Proporcionar un marco para la generación de código y documentación impulsada por IA
- Destacar la integración de interacciones basadas en navegador para el manejo de contenido dinámico
- Servir como una plataforma de aprendizaje para modelos de IA para entender patrones de desarrollo de software

## Metodología de Desarrollo de IA

Este proyecto sigue el **Protocolo GENESIS**, un orquestador de desarrollo de software autónomo que gestiona un equipo de agentes de IA especialistas. El flujo de trabajo asegura la integridad a través de una estricta separación de responsabilidades, preservación del contexto y puertas de calidad.

### Diagrama de Arquitectura del Sistema
```mermaid
graph TD
    A[Protocolo GENESIS - Orquestador Principal] -->|Orquesta| B[Agentes Especialistas]
    B --> C[feature - Admin Caracteristicas]
    B --> D[prepare - Preparacion Proyecto]
    B --> E[plan - Planificador Estrategico]
    B --> F[task_executor - Ejecutor Tareas]
    B --> G[verify-task - Verificacion Automatizada]
    
    A -->|Actualiza| H[Artefactos Documentacion docs/]
    H --> I[active_context.md]
    H --> J[tasks.json]
    H --> K[prd.md]
    H --> L[diagrams/]
    
    C -->|Genera| J
    D -->|Crea| K
    E -->|Actualiza| J
    F -->|Implementa| M[Codigo Fuente src/]
    G -->|Verifica| J
    
    N[Usuario] -->|Inicia| A
    A -->|Requiere Aprobacion| N
    
    style A fill:#f9f
    style H fill:#bbf
    style M fill:#bfb
```

### Principios Fundamentales
1. **El Contexto es Rey**: Todos los agentes leen y actualizan `docs/active_context.md` para obtener conciencia situacional
2. **Separación de Responsabilidades**: Cada agente tiene una sola responsabilidad enfocada
3. **Ejecución Dirigida por Plan**: Todo el trabajo sigue el plano en `docs/tasks.json`
4. **Artefactos Garantizados**: Los archivos de marco estándar se crean y mantienen
5. **Puertas de Aprobación del Usuario**: Las transiciones críticas requieren confirmación explícita del usuario

### Fases del Flujo de Trabajo
1. **Iniciación y Clarificación**: Entrevistar a los usuarios para entender los requisitos
2. **Planificación y Definición**: Crear planes estructurados y especificaciones técnicas
3. **Ejecución Autónoma**: Ejecutar tareas utilizando agentes especialistas
4. **Verificación y Refinamiento**: Asegurar calidad a través de verificaciones automatizadas
5. **Finalización**: Generar commits y documentación

### Diagrama de Flujo de Datos
```mermaid
flowchart LR
    A[Entrada Usuario] --> B[GENESIS Orchestrator]
    B --> C{Fase Clarificacion?}
    C -->|Si| D[Agente clarify]
    D --> E[clarification_notes.md]
    C -->|No| F[Agente plan]
    F --> G[Ejecucion Tareas]
    G --> H[Implementacion Codigo]
    G --> I[Verificacion]
    I --> J{Aprobado?}
    J -->|Si| K[Artefactos Finales]
    J -->|No| L[Remediacion]
    L --> G
    K --> M[Salida Usuario]
    
    E --> F
    
    style A fill:#ff9
    style M fill:#9f9
    style J fill:#f99
```

## Documentación de Comandos de Cursor

El directorio `.cursor/commands` contiene agentes de IA especializados que impulsan el flujo de trabajo de desarrollo autónomo. Cada comando sigue un protocolo específico y produce salidas estandarizadas. A continuación, se presenta una documentación completa para cada comando disponible.

### Comandos de Orquestación Principal

#### `/feature` - Administrador Autónomo de Características
**Funcionalidad**: Gestiona todo el ciclo de vida del desarrollo de características desde la iniciación hasta la finalización, orquestando todos los demás agentes especialistas.

**Protocolo**:
- **Fase 0**: Iniciación del proyecto y clarificación del usuario (crea `docs/clarification_notes.md` y `docs/active_context.md`)
- **Fase 1**: Planificación y definición (crea `docs/feature_brief.md` y `docs/tasks.json`)
- **Fase 2**: Bucle de ejecución autónoma (delega a agentes especialistas)
- **Fase 3**: Preparación de finalización y commit

**Ejemplos**:
- `/feature Add user authentication system` - Inicia el ciclo completo de desarrollo para autenticación
- `/feature Implement payment processing` - Orquesta la implementación completa de la característica de pago

**Flujo Tradicional**: Reemplaza la gestión manual de proyectos, recopilación de requisitos y procesos de asignación de tareas.

#### `/orchestator` - Orquestador GENESIS
**Funcionalidad**: El coordinador maestro que hace cumplir el Protocolo GENESIS en todas las actividades de desarrollo.

**Protocolo**:
- Inicializa el flujo de trabajo de desarrollo
- Delega a `/feature` para trabajo específico de características
- Monitorea violaciones del protocolo
- Asegura la preservación del contexto y la creación de artefactos

**Ejemplos**:
- Invocado automáticamente al inicio del proyecto
- Asegura que todos los agentes sigan el SOP (Protocolo Operativo Estándar)

**Flujo Tradicional**: Equivalente a un gerente de proyecto supervisando todo el ciclo de vida del desarrollo.

### Comandos de Planificación y Análisis

#### `/brainstorm` - Sesión de Lluvia de Ideas
**Funcionalidad**: Realiza sesiones de Q&A estructuradas para explorar conceptos de proyecto y generar documentación inicial.

**Protocolo**:
1. Formato de Q&A para entender el espacio del problema
2. Crea `docs/OVERVIEW.md`, `docs/REQUIREMENTS.md`, `docs/PLAN.md`
3. Organiza pensamientos en documentación estructurada

**Ejemplos**:
- `/brainstorm Create a task management system for remote teams`
- `/brainstorm Design a Cisco configuration parser`

**Salidas**:
- Documentación de concepto de alto nivel
- Requisitos y restricciones
- Enfoque inicial de implementación

#### `/clarify` - Agente de Clarificación de Requisitos
**Funcionalidad**: Entrevista a los usuarios para transformar solicitudes de alto nivel en notas de clarificación detalladas.

**Protocolo**:
- Q&A estructurada en grupos lógicos (Por qué, Quién, Qué, Límites)
- Crea `docs/clarification_notes.md`
- Se enfoca en reducir riesgos descubriendo suposiciones ocultas

**Ejemplos**:
- Pregunta: "¿Cuál es el problema principal que resuelve esta característica?"
- Clarifica: "¿Quién es el usuario objetivo y qué permisos necesita?"

**Flujo Tradicional**: Reemplaza las reuniones iniciales de recopilación de requisitos.

#### `/architect` - Motor de Arquitecto de Soluciones
**Funcionalidad**: Analiza el PRD para riesgos y propone soluciones de ingeniería en `docs/architecture_decisions.md`.

**Protocolo**:
- Identifica riesgos técnicos, de alcance y de seguridad
- Propone soluciones utilizando principios de ingeniería fundamentales
- Estructura hallazgos por tipo de riesgo y resolución

**Ejemplos**:
- Para exposición de datos: "Implementar DTO para exponer solo campos no sensibles"
- Para rendimiento: "Agregar índice de base de datos en la columna timestamp"

**Flujo Tradicional**: Fase de revisión y diseño de arquitectura.

#### `/analyze` - Motor de Análisis Crítico
**Funcionalidad**: Identifica problemas downstream en especificaciones técnicas y hace preguntas aclaratorias.

**Protocolo**:
- Identificación de riesgos (técnicos, de alcance, de dependencia)
- Análisis de impacto en todo el codebase
- Genera preguntas aclaratorias para el usuario

**Ejemplos**:
- "Esta característica toca el sistema de autenticación. ¿Hay requisitos de seguridad específicos?"
- "La tabla de logs es muy grande. ¿Deberíamos implementar paginación?"

**Flujo Tradicional**: Revisión de especificaciones técnicas y evaluación de riesgos.

#### `/spec` - Generador de Especificación de Características
**Funcionalidad**: Traduce solicitudes de características en especificaciones técnicas accionables.

**Protocolo**:
- Crea declaraciones de objetivos claras
- Define entradas, salidas y lógica principal
- Especifica criterios de aceptación y archivos afectados

**Ejemplos**:
- `/spec Add user profile editing capability`
- La salida incluye criterios de aceptación probables

**Flujo Tradicional**: Creación de documentos de especificación técnica.

#### `/plan` - Planificador Estratégico de Tareas
**Funcionalidad**: Crea el plano de ejecución `docs/tasks.json` a partir del PRD y decisiones de arquitectura.

**Protocolo**:
- Descompone requisitos en componentes
- Secuencia tareas con dependencias
- Integra pasos de aseguramiento de calidad (refine, secure, test)

**Ejemplos**:
- Genera JSON con IDs de tareas, descripciones, archivos afectados y criterios de aceptación
- Asegura orden lógico de implementación

**Flujo Tradicional**: Planificación de proyectos y desglose de tareas.

#### `/plan-tasks` - Motor de Desglose de Tareas
**Funcionalidad**: Crea lista de tareas granular en `docs/tasks.json` con dependencias y criterios de aceptación.

**Protocolo**:
- Sintetiza PRD y decisiones de arquitectura
- Crea lista de tareas secuencial y consciente de dependencias
- Define criterios de aceptación claros para verificación

**Ejemplos**:
- Tarea BE-01: "Crear UserDTO para transferencia de datos segura"
- Incluye archivos para crear/modificar y criterios de verificación

**Flujo Tradicional**: Creación de estructura de desglose de trabajo detallada.

#### `/prd` - Generador de Documento de Requisitos del Producto (PRD)
**Funcionalidad**: Transforma notas de clarificación en PRD formal en `docs/prd.md`.

**Protocolo**:
- Plantilla estructurada con Resumen, Audiencia Objetivo, Requisitos Funcionales
- Incluye historias de usuario y criterios de aceptación
- Define elementos fuera del alcance

**Ejemplos**:
- FR-01: "Como administrador, quiero gestionar usuarios para poder controlar el acceso"
- Métricas de éxito claras y límites

**Flujo Tradicional**: Especificación de requisitos del producto.

#### `/detail` - Generador de Plan de Implementación Detallado
**Funcionalidad**: Descompone la implementación en pasos atómicos y ejecutables en `docs/DETAILED_IMPLEMENT.md`.

**Protocolo**:
- Crea secciones numeradas para componentes principales
- Cada paso incluye objetivo, prompt, salida esperada, pruebas, dependencias
- Asegura que los pasos sean ejecutables independientemente

**Ejemplos**:
- 1.1 Implementar Módulo de Detector de Plataforma
- Incluye prompts específicos y criterios de validación

**Flujo Tradicional**: Diseño detallado y hoja de ruta de implementación.

#### `/mvp` - Generador de Plan de MVP
**Funcionalidad**: Define producto mínimo viable en `docs/MVP.md` para validación rápida.

**Protocolo**:
- Identifica características principales para valor de demo
- Especifica restricciones relajadas para desarrollo rápido
- Define UI simple y estrategia de pruebas

**Ejemplos**:
- Características principales: parsing básico, salida JSON, CLI simple
- Restricciones relajadas: manejo mínimo de errores, despliegue local

**Flujo Tradicional**: Definición y alcance de MVP.

#### `/prepare` - Flujo de Trabajo de Preparación de Proyecto
**Funcionalidad**: Guía a través de un proceso comprehensivo de preparación de proyecto en 5 pasos.

**Protocolo**:
1. Brainstorm (exploración de conceptos)
2. Plan (arquitectura técnica)
3. MVP (producto mínimo viable)
4. Detail (pasos de implementación atómicos)
5. Mermaid (documentación visual)

**Ejemplos**:
- Flujo de trabajo completo desde idea hasta plan de implementación documentado
- Retroalimentación del usuario requerida en cada transición de fase

**Flujo Tradicional**: Fases de inicio y planificación de proyecto.

#### `/implement` - Generador de Documentación de Planificación
**Funcionalidad**: Crea documentación comprehensiva de implementación en `IMPLEMENT.md`.

**Protocolo**:
- Arquitectura técnica y diseño de componentes
- Configuración de desarrollo y organización de código
- Diseño de base de datos, diseño de API, estrategia de pruebas
- Despliegue y guías de calidad de código

**Ejemplos**:
- Genera archivos de plantilla (.gitignore, requirements.txt)
- Configura estructura de directorio adecuada
- Crea documentación adicional (API.md, SECURITY.md)

**Flujo Tradicional**: Documentación técnica y configuración de proyecto.

### Comandos de Ejecución y Calidad

#### `/task_executor` - Ejecutor Sistemático de Tareas
**Funcionalidad**: Ejecuta tareas individuales de `tasks.json` con precisión.

**Protocolo**:
- Lee requisitos de tarea y archivos afectados
- Implementa código siguiendo patrones existentes
- Realiza refinamiento y documentación interna
- Anuncia finalización

**Ejemplos**:
- Ejecuta tarea BE-02: "Implementar lógica de servicio getUserById"
- Auto-refina código antes de completarlo

**Flujo Tradicional**: Tareas individuales de desarrollo.

#### `/decompose` - Motor de Desglose de Tareas
**Funcionalidad**: Descompone tareas complejas en sub-tareas manejables para remediación.

**Protocolo**:
- Analiza tarea fallida y causa raíz
- Genera 1-3 tareas de remediación dirigidas
- Integra en la lista maestra de tareas

**Ejemplos**:
- Tarea de autenticación fallida descompuesta en: validar entradas, verificar credenciales, manejar errores
- Crea sub-tareas conscientes de dependencias

**Flujo Tradicional**: Refinamiento y descomposición de tareas.

#### `/refine` - Motor de Refinamiento de Código
**Funcionalidad**: Eleva código crudo a calidad de producción a través de mejoras automatizadas.

**Protocolo**:
- Mejora legibilidad (nombres descriptivos)
- Aplica mejores prácticas (patrones modernos)
- Simplifica lógica compleja
- Asegura consistencia estilística

**Ejemplos**:
- Reemplaza variables ambiguas, simplifica if/else anidados
- Aplica formato PEP 8 o Prettier

**Flujo Tradicional**: Revisión de código y refactorización.

#### `/document` - Motor de Documentación de Código
**Funcionalidad**: Analiza código y genera documentación estandarizada (docstrings, JSDoc).

**Protocolo**:
- Parsea firmas de funciones para parámetros y tipos de retorno
- Genera resúmenes de propósito
- Agrega documentación @param y @returns
- Incluye comentarios inline para lógica compleja

**Ejemplos**:
- Agrega docstrings completas a funciones de Python
- Genera JSDoc para métodos de JavaScript

**Flujo Tradicional**: Generación de documentación de código.

#### `/review` - Revisor Automatizado de Código
**Funcionalidad**: Analiza código para calidad, claridad y adherencia a mejores prácticas.

**Protocolo**:
- Verifica claridad, simplicidad, consistencia, manejo de errores
- Proporciona comentarios de revisión estilo pull request
- Identifica antipatrones y oportunidades de mejora

**Ejemplos**:
- "La variable 'd' no es descriptiva. Considera 'userData'"
- "Lógica repetida podría extraerse a función de utilidad"

**Flujo Tradicional**: Proceso de revisión de código por pares.

#### `/debug` - Motor de Análisis de Causa Raíz
**Funcionalidad**: Diagnostica tareas fallidas y proporciona recomendaciones precisas de remediación.

**Protocolo**:
- Compara criterios de aceptación con implementación real
- Identifica discrepancias lógicas y casos de borde faltantes
- Genera JSON con root_cause y recommendation

**Ejemplos**:
```json
{
  "root_cause": "Method fails to handle null inputs",
  "recommendation": "Add null check before processing"
}
```

**Flujo Tradicional**: Depuración y resolución de problemas.

#### `/fix` - Administrador de Depuración y Remediación
**Funcionalidad**: Supervisa el diagnóstico y remediación de tareas de verificación fallidas.

**Protocolo**:
1. Invoca `/debug` para análisis de causa raíz
2. Usa `/decompose` para crear plan de remediación
3. Integra nuevas tareas en `docs/tasks.json`
4. Actualiza tarea fallida a estado "obsolete"

**Ejemplos**:
- Maneja automáticamente fallos de verificación
- Integra fixes de manera fluida en el flujo de trabajo

**Flujo Tradicional**: Ciclos de corrección de errores y aseguramiento de calidad.

#### `/verify-task` - Agente de Verificación Automatizada
**Funcionalidad**: Verifica trabajo completado contra criterios de aceptación en `tasks.json`.

**Protocolo**:
- Escanea tareas listas para verificación
- Verifica programáticamente cada criterio de aceptación
- Actualiza estado de tarea (done/failed-verification)
- Proporciona notas detalladas de verificación

**Ejemplos**:
- "✅ Verificación EXITOSA para Tarea BE-01"
- "❌ Verificación FALLIDA: El archivo no existe"

**Flujo Tradicional**: Aseguramiento de calidad y pruebas.

### Comandos de Documentación y Visualización

#### `/mermaid` - Generador de Diagramas Mermaid
**Funcionalidad**: Crea diagramas visuales comprehensivos en `docs/diagrams/` usando sintaxis Mermaid.

**Protocolo**:
- Genera diagramas de arquitectura, flujo de datos, secuencia, interacción de componentes, estado
- Crea `docs/diagrams/README.md` para navegación
- Asegura estilo consistente y documentación adecuada

**Ejemplos**:
- Diagrama de arquitectura mostrando componentes del sistema
- Diagrama de secuencia para flujo de autenticación de usuario
- Diagrama de flujo de datos para interacciones de API

**Flujo Tradicional**: Diagrama técnico y visualización.

#### `/commit` - Generador de Commit Convencional
**Funcionalidad**: Crea mensajes de commit bien estructurados siguiendo la especificación de Commits Convencionales.

**Protocolo**:
- Determina tipo (feat, fix, refactor) y alcance
- Escribe líneas de asunto en modo imperativo
- Compone cuerpo detallado explicando cambios
- Agrega pies de página para referencias de issues

**Ejemplos**:
```
feat(auth): implement JWT-based authentication

Adds complete authentication flow with token generation,
validation, and refresh mechanisms. Includes middleware
for protected routes and user session management.
```

**Flujo Tradicional**: Control de versiones y gestión de commits.

#### `/save` - Preservación de Contexto y Seguimiento de Progreso
**Funcionalidad**: Guarda estado de sesión, actualiza documentación y realiza commits de git.

**Protocolo**:
- Crea resumen comprehensivo de ejecución en `docs/execution.md`
- Actualiza progreso de tareas en `docs/tasks.json`
- Genera mensajes de commit de sesión
- Registra cambios en el entorno de desarrollo

**Ejemplos**:
- "Resumen de Estado de Sesión: 5 tareas finalizadas, 3 archivos modificados"
- Commit automático de git con descripción de sesión

**Flujo Tradicional**: Seguimiento de progreso y control de versiones.

### Comandos de Finalización

#### `/finalization` - Administrador de Finalización y Commit
**Funcionalidad**: Crea resúmenes comprehensivos de trabajo y prepara proyectos para control de versiones.

**Protocolo**:
1. Invoca `/save_context` para reporte final de ejecución
2. Genera mensaje de Commit Convencional usando `/commit`
3. Presenta resumen y mensaje de commit al usuario
4. Anuncia preparación para commit de la característica completada

**Ejemplos**:
- "Desarrollo de característica completo. Listo para commit."
- Genera resumen final de ejecución y changelog

**Flujo Tradicional**: Preparación de entrega y lanzamiento del proyecto.

### Diagrama de Secuencia del Desarrollo Autónomo
```mermaid
sequenceDiagram
    participant U as Usuario
    participant G as GENESIS Orchestrator
    participant F as /feature
    participant P as /plan
    participant E as /task_executor
    participant V as /verify-task
    participant C as /commit
    
    U->>G: Inicia /feature "Nueva Característica"
    G->>F: Delega control a /feature
    F->>U: Clarificación (Q&A si necesario)
    U->>F: Proporciona detalles
    F->>P: Genera tasks.json
    P->>F: Retorna plan aprobado
    F->>E: Ejecuta tareas secuencialmente
    loop Para cada tarea
        E->>E: Implementa código
        E->>V: Verifica criterios
        alt Aprobado
            V->>E: Marca como done
        else Fallido
            V->>F: Reporta fallo
            F->>E: Remediación (/debug + /fix)
        end
    end
    F->>C: Finalización
    C->>U: Presenta resumen y commit
    U->>C: Aprueba commit
```

## Primeros Pasos

### Prerrequisitos
- Node.js (para cualquier utilidad de JavaScript restante)
- Git para control de versiones
- IDE Cursor con capacidades de IA

### Estructura del Proyecto
```
becoming_ai_native/
├── docs/                 # Toda la planificación y documentación
│   ├── active_context.md # Cerebro vivo del proyecto
│   ├── tasks.json        # Plano de ejecución
│   ├── prd.md           # Requisitos del producto
│   └── diagrams/         # Documentación visual
├── src/                  # Código fuente (evolucionando)
├── .cursor/commands/     # Definiciones de agentes de IA
└── tools/               # Utilidades y scripts
```

### Inicio Rápido
1. Clona el repositorio
2. Revisa `docs/active_context.md` para el estado actual del proyecto
3. Usa `/prepare` para inicializar un nuevo flujo de trabajo de proyecto
4. O usa `/feature [descripción]` para comenzar desarrollo autónomo

