# Procedimiento Estándar Operativo para la Creación y Gestión de Issues

## 1. Propósito y Alcance

Este documento establece la metodología para la creación de **Issues** en la plataforma de gestión de código/proyectos. El cumplimiento riguroso de este procedimiento es fundamental para garantizar la eficiencia, la planificación del trabajo y la resolución oportuna de incidentes.

El alcance aplica a todo el personal que requiera documentar un trabajo pendiente, un error de software o una mejora solicitada.

## 2. Procedimiento de Creación de Issue Estándar

Todas las Issues deben crearse utilizando la plantilla **"Feature Request or Bug Report"**, siguiendo los siguientes pasos y directrices para cada campo:

### 2.1. Metadatos Iniciales Obligatorios

| Campo | Formato Requerido | Directriz de Contenido |
| :--- | :--- | :--- |
| **Título** | `[TYPE]: Título Conciso Describiendo el Problema` | El `TYPE` debe ser uno de los seleccionados en la Sección 2.2.4 (Ej: `BUG`, `FEATURE`). Debe ser descriptivo y conciso. |
| **Etiquetas (labels)** | `triage` (Aplicación Automática) | Se requiere la etiqueta para indicar la clasificación de la Issue. |
| **Asignados** | (Dejar Vacío) | La asignación se realizará después de la creación de la issue. |

### 2.2. Estructura y Contenido del Cuerpo de la Issue

A continuación, se detallan los requisitos para cada sección de la plantilla:

#### 2.2.1. Sección 1: Descripción (Mandatoria)

| Elemento | Requisito | Descripción |
| :--- | :--- | :--- |
| **Etiqueta (Description)** | **Obligatorio** | Proporcionar una descripción clara, inequívoca y concisa del problema encontrado o de la funcionalidad deseada. Responder a: ¿Cuál es el problema central o qué nueva capacidad debe ser implementada? |

#### 2.2.2. Sección 2: Detalle/Pasos para Reproducir (Opcional/Recomendado)

| Elemento | Requisito | Descripción |
| :--- | :--- | :--- |
| **Etiqueta (Further Details)** | Opcional | Utilizar este espacio para añadir contexto adicional, especificaciones técnicas. |

#### 2.2.3. Sección 3: Planning Status

* **Propósito:** Clasificar el trabajo como planificado o inesperado.
* **Acción:** Marcar la casilla `"This is UNPLANNED work"` únicamente si la Issue no forma parte del *backlog* o *sprint* actual (tarea inesperada).

#### 2.2.4. Sección 4: Core Task Type (Mandatorio)

* **Propósito:** Definir la naturaleza principal de la Issue.
* **Acción:** Seleccionar **una única opción** del menú desplegable: `feature`, `bug`, o `task`. Este valor determinará el carácter de la issue.

#### 2.2.5. Sección 5: Additional Labels

* **Propósito:** Aplicar etiquetas secundarias que refinen el contexto funcional o técnico de la Issue.

#### 2.2.6. Sección 6: Priority (Mandatorio)

* **Propósito:** Asignar una prioridad inicial basada en el impacto percibido o la urgencia.
* **Acción:** Seleccionar **una única opción**:
    * **P0: Critical:** Fallo que impide el funcionamiento principal o causa una pérdida de datos crítica. Se debe realizar con anterioridad a otras.
    * **P1: High:** Afecta a una funcionalidad clave o a la experiencia de usuario de forma significativa.
    * **P2: Medium:** Error o mejora menor con soluciones alternativas disponibles.
    * **P3: Low:** Mejora cosmética, técnica o de baja urgencia.

#### 2.2.7. Sección 7: Confirmación (Mandatorio)

* **Propósito:** Asegurar que se ha realizado una verificación inicial.
* **Acción:** Marcar la casilla `"I have searched the existing issues and this is not a duplicate."`

---

## 3. Protocolo para Issues No Previstas (UNPLANNED Work)

Las Issues no previstas son errores o incidentes que requieren una intervención inmediata o que no se identificaron en la fase de planificación del ciclo actual.

### 3.1. Identificación y Documentación

* **Priorización Inmediata:** Si la Issue es un `BUG` con impacto en producción o afecta a un flujo de negocio crítico, clasificarla como **P0: Critical** o **P1: High**.
* **Etiquetado:** Marcar obligatoriamente la casilla `"This is UNPLANNED work"` en la Sección 3.
* **Detalle:** La Sección 1 (`Description`) deben ser completadas con la mayor precisión posible, la incidencia que se está corrigiendo.

### 3.2. Pautas para la Recreación del Error (BUG)

Para garantizar un diagnóstico y mitigación rápida de un `BUG` no previsto, la documentación en la Sección 2 (`Detail`) debe incluir, de forma obligatoria, los siguientes puntos:

* **Pasos Exactos para Reproducir (PTR):** Una descripción detallada del error y cómo se produjo.
* **Datos de Entrada:** Identificar cualquier dato o configuración específica que contribuyó a la falla, esto quedará registrado en `Detail`.

### 3.3. Proceso de Escalada y de Emergencia

Para Issues clasificadas como **P0 o P1 No Previstas**, se aplica el siguiente protocolo de escalada:

* **Notificación Obligatoria:** El creador de la Issue debe notificar inmediatamente a los canales de comunicación de soporte/desarrollo tras la creación de la Issue.
* **Resolución:** El responsable asignado procederá a la mitigación/resolución.