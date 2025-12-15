# Procedimiento Estándar Operativo para la Gestión y Formato de Commits

Este documento establece la metodología y el formato estándar para la creación de mensajes de commit. El cumplimiento de esta estructura garantiza la trazabilidad histórica del código y facilita la revisión (Code Review) y la generación automática de registros de cambios (Changelogs).


## 1. Configuración de la Plantilla de Commit (Requisito Previo)

Antes de realizar commits, cada miembro del equipo debe configurar su entorno local para utilizar la plantilla estandarizada (`.gitmessage`).

### 1.1. Pasos de Configuración

1.  **Establecer la Plantilla Local:** Ejecuta el siguiente comando para indicar a Git que use el archivo `.gitmessage` como plantilla predeterminada para el repositorio actual.

    ```bash
    git config commit.template .gitmessage
    ```

2.  **Configurar el Editor por Defecto (Opcional, Recomendado):** Para asegurar que la plantilla se abra en Visual Studio Code (u otro editor de tu elección) para su edición antes de cada commit, usa:

    ```bash
    git config --global core.editor "code --wait"
    ```

## 2. Estructura del Mensaje de Commit (Commits Convencionales)

El mensaje de commit debe seguir la convención de mensajes estructurados (basada en Conventional Commits) y se compone de una línea de asunto donde se explica el cambio realizado.

### 2.1. Línea de Asunto (Subject Line - **Obligatoria**)

Esta línea es la primera y más importante, y debe ser concisa (máximo 50 caracteres).

**Formato:** `<type>(<scope>): <description>`

| Elemento | Descripción | Ejemplos Válidos de `type` |
| :--- | :--- | :--- |
| **`<type>`** | Define la naturaleza del cambio. **(Obligatorio)** | `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore` |
| **`<description>`** | Descripción breve y en modo imperativo (Ej: *Añadir* en lugar de *Añadido*). **(Obligatoria)** | |

> **Ejemplo:** `feat: add login form validation`

## 3. Guía de Tipos de Commit (`<type>`)

| Tipo | Propósito | Ejemplo de Uso |
| :--- | :--- | :--- |
| **`feat`** | Una nueva característica (correlación directa con Issues de tipo `feature`). | `feat(api): enable filtering by user role` |
| **`fix`** | Una corrección de un error (correlación directa con Issues de tipo `bug`). | `fix(auth): correct password hashing on register` |
| **`docs`** | Cambios solo en la documentación. | `docs: update SOP for issue creation` |
| **`style`** | Cambios que no afectan el significado del código (formato, puntos y comas). | `style: run prettier over all files` |
| **`refactor`** | Un cambio de código que no añade funcionalidad ni corrige un bug. | `refactor(db): migrate connection to ORM utility` |
| **`test`** | Adición o corrección de tests. | `test(suite): add unit tests for user management` |
| **`chore`** | Cambios en herramientas, configuración o tareas de mantenimiento que no afectan al código de producción (Ej: Gitignore, build scripts). | `chore(deps): update dependency lodash to 4.17.21` |