# Documento del proyecto: CERVEZA-HUB-2

El presente documento constituye la memoria técnica y de gestión del proyecto **Cerveza-Hub-2**, desarrollado en el marco de la asignatura Evolución y Gestión de la Configuración durante el curso académico 2025/2026. Este informe tiene como propósito principal sintetizar los aspectos fundamentales del proyecto, abarcando desde la concepción del sistema hasta la aplicación práctica de las metodologías de Gestión y Evolución de Software estudiadas.

**Cerveza-Hub-2** es una adaptación integral y refactorización del proyecto base *uvlhub*, transformándolo en una plataforma centrada en la temática cervecera.

## Indicadores del proyecto


Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item| Dificultad
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- |  ------------- | 
[Fernández Casillas, Lidia Ning](https://github.com/lidiafc8) | 63 | 54 | 3136 | 20 | 19 | WI 105 Add download counter | L |
[González Páez, Paula Rosa](https://github.com/paugonpae67) | 56 | 22 | 4034 | 14 | 19 | WI 99 Create filter comunities | M |
[Parra Moreno, Iratxe](https://github.com/Kmg3709) | 59 | 21 | 1894 | 25 | 11 | WI 82 recoger password | L |
[Partal García, Fernando](https://github.com/Fernando-Partal) | 56 | 42 |2128 | 15 | 10 | WI 75 Select dataset backup | H |
[Quintana Farnández, María Auxiliadora](https://github.com/mery16q) | 55 | 28 | 1744 | 24 | 16 | WI 77 Admin roles  | M |
[Valladolid Ortíz, Esther Rocío](https://github.com/EstherRocio012) | 56 | 37 | 1856 | 24 | 9 | WI 91 Active sessions management| H |
**TOTAL** | 352  | 204 | 14792 | 122 | 79 | 105, 99, 82, 75, 77, 91  | H (2)/M(2)/L(2) |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto.
  * Commits: commits realizados por los miembros del equipo.
  * LoC (líneas de código): líneas de código escritas por el equipo.
  * Test: test realizados por el equipo.
  * Issues: issues gestionadas por el equipo.
  * Work Item: principal WI del que se ha hecho cargo el miembro del proyecto.
  * Dificultad: señalar el grado de dificultad en cada caso. 

## Integración con otros equipos
En un primer momento decidimos integrarnos con el equipo cerveza-hub-1, pero finalmente no se llevó a cabo dicha integración conjunta.

## Resumen ejecutivo 
El proyecto **Cerveza-hub-2** se ha desarrollado con éxito como una refactorización y extensión del proyecto base *uvlhub*. El objetivo central no fue solo el cambio de temática, sino la aplicación rigurosa de las metodologías de Gestión y Evolución de Software, con la finalidad de garantizar la calidad, la trazabilidad y la escalabilidad del sistema resultante.

La evolución se centró en la transformación completa de la plataforma hacia la temática cervecera y la implementación de funcionalidades clave que mejoran la seguridad y la flexibilidad del manejo de datos.

#### 1. Origen, Metodología y Alcance del Proyecto

**Cerveza-hub-2** nació de la necesidad de adaptar la arquitectura funcional de *uvlhub* a un nuevo dominio, sustituyendo los datasets UVL por información estructurada sobre cervezas. Este proceso no fue una simple sustitución de etiquetas, sino una refactorización profunda que obligó al equipo a aplicar de manera estricta los principios de la Evolución y Gestión de la Configuración vistos en clase.

El proyecto se planteó bajo una metodología **Iterativa e Incremental**, utilizando el modelo **EGC-Workflow** para el control de versiones, donde la rama `main` se mantuvo siempre estable y lista para ser desplegada y la rama `trunk` era aquella donde se efectuaban las primeras versiones de la unificación del resto de ramas de funcionalidades. Esta estrategia minimizó la acumulación de deuda técnica y permitió integraciones de código constantes y de bajo riesgo, asegurando que el equipo pudiera abordar cambios complejos sin comprometer la estabilidad del sistema.

El alcance del proyecto abarcó desde la refactorización completa del *stack* hasta la implementación de una serie de Work Items (WI) obligatorios y de libre elección que testearon la capacidad de adaptación y evolución del código base.

#### 2. Esfuerzo Cuantificado y Rendimiento del Equipo

El equipo demostró una alta capacidad de colaboración y productividad. La gestión del trabajo fue completamente transparente, respaldada por indicadores que reflejan un desarrollo profesional y riguroso:

* **Esfuerzo Total:** El proyecto supuso un esfuerzo colectivo de **352 horas** de trabajo, con una media de dedicación por miembro de 58.6 horas.
* **Volumen de Código y Contribución:** El cambio y la extensión de la plataforma resultaron en **14.792 Líneas de Código (LoC)** añadidas al sistema. Este volumen de código fue generado a través de **204 commits** totales, lo que indica un registro de versionado granular y bien distribuido entre los miembros. La alta cifra de LoC demuestra la magnitud de la refactorización y la extensión del proyecto base.
* **Garantía de Calidad:** La estabilidad del sistema fue asegurada mediante la implementación de **122 tests** funcionales, unitarios y de integración. Este número de tests fue fundamental para evitar regresiones y asegurar la estabilidad del código tras las modificaciones estructurales.
* **Gestión de Tareas:** Se gestionaron **79 Issues** en el *backlog*. Esta cifra subraya el enfoque en la trazabilidad: cada cambio significativo en el repositorio estuvo ligado a una tarea documentada y clasificada.

#### 3. Work Items Clave y Justificación Técnica

La gestión del proyecto incluyó la implementación de dos Work Items obligatorios y la selección estratégica de seis WI de libre elección (dos H, dos M, y dos L) que permitieron enfrentar diversos retos técnicos:

* **Evolución y Adaptación:** El desafío principal fue la **Evolución de *uvlhub* a *cerveza-hub***, que requirió reestructurar el manejo de metadatos y la interfaz de usuario para centrarse en archivos CSV y la nueva temática cervecera.
* **Integración Externa (H):** La creación del **Fakenodo** fue vital. Este subsistema simula las respuestas de la API de Zenodo, permitiendo al equipo probar las funcionalidades de integración de datos sin depender de una API real, demostrando la capacidad del equipo para resolver problemas de dependencia externa.
* **Seguridad y Control (H/M):** Se implementaron funcionalidades críticas como el **Manejo de Sesiones Activas** (WI 91) y la **Administración de Roles** (WI 77), fundamentales para la seguridad y control de permisos de la plataforma.

#### 4. Arquitectura y Gestión de la Configuración (GC)

La consecución de los objetivos de calidad y escalabilidad fue posible gracias a una rigurosa aplicación de la GC:

* **Estandarización y SOPs:** Se definieron y aplicaron **Procedimientos Operativos Estándar (SOP)** para la creación de **Issues** y el formato de los **Commits**. Esto obligó a la vinculación del trabajo con una tarea asignada, logrando una trazabilidad perfecta de los requisitos.
* **Contenerización:** Se utilizó **Docker** y **Docker Compose** para homogeneizar el entorno, eliminando los problemas de "funciona en mi máquina" y asegurando que el despliegue a **Vagrant** (staging) y **Render** (producción) fuera idéntico al desarrollo local.
* **CI/CD Automatizado:** Se implementó un flujo completo de **Integración Continua (CI)** y **Despliegue Continuo (CD)** utilizando **GitHub Actions**. Este flujo no solo ejecuta automáticamente los tests, sino que también automatiza el despliegue al entorno final.

En conclusión, el desarrollo de **Cerveza-hub-2** no solo cumplió con el cambio temático y la entrega de Work Items funcionales, sino que actuó como una **demostración práctica y rigurosa** de la gestión de la configuración software, resultando en un sistema robusto, bien documentado y altamente escalable.

## Descripción del sistema 

Cerveza-hub-2 es una plataforma centrada en la temática cervecera que permite a los usuarios subir datasets relacionados con cervezas, para compartir, explorar y gestionar los conjuntos de datos (datasets) relacionados con dicha temática.

Se nos encargó el desarrollo de dos Work Items obligatorios.

 * **Evolución de uvlhub a cerveza-hub**: basado en reestructurar uvlhub para que no se centre en datasets UVL, sino en archivos CSV, ajustando la temática a cervezas.

 * **Creación de Fakenodo**: basado en crear un nuevo servicio (Fakenodo) que simule las respuestas básicas de una API de Zenodo, sin replicarla completamente, con la finalidad de integrar las funcionalidades de Zenodo sin usar la API real.

Además, tuvimos la tarea de implementar una serie de Work Items de libre elección y de distinta dificultad (dos difíciles, dos de dificultad media, y dos fáciles).

  * **Manejar sesiones activas**: como usuario, me gustaría ver y cerrar las sesiones activas en otros dispositivos para mantener el control de mi seguridad.
  * **Elegir backup database**: como usuario, me gustaría poder elegir un servicio de almacenamiento permanente y no estar obligado a usar Zenodo (poder hacer el backup en GitHub).

Así mismo, llevamos a cabo la implementación de dos Work Items de dificultad media:

  * **Administrar roles**: como administrador, necesito poder asignar roles (admin, curator, standard user, guest) a los usuarios registrados en la plataforma para el control de permisos.

  * **Explorar por comunidades**: como visitante de la web, me gustaría poder aplicar filtros de búsqueda por comunidades, para poder centrarme en datasets específicos de una categoría o institución.

Por último, también tuvimos dos Work Items fáciles:

* **Añadir contador de descargas a los datasets**: hacer seguimiento de cuántas veces un dataset ha sido descargado mediante un contador de desacargas.

* **Recuperar mi contraseña**: como usuario, me gustaría recuperar mi contraseña si la olvido, y me gustaría que se enviase un email para crear una nueva.



## Visión global del proceso de desarrollo 

El proceso de desarrollo del proyecto **Cerveza-Hub-2** se ha guiado por una metodología **Iterativa e Incremental** fuertemente anclada en los principios de la Gestión de la Configuración. El objetivo principal fue asegurar la trazabilidad de cada cambio, desde la identificación de un requisito (Issue) hasta su despliegue en producción.

### Flujo de Trabajo, Estructura y Herramientas

Adoptamos el **EGC-Workflow** para estructurar las integraciones. Este modelo se diferencia de otros *workflows* al enfatizar la rama `trunk` como punto intermedio de integración y revisión antes de que el código madure a `main`.

* **Ramas Centrales:**
    * **`main`:** Se mantuvo siempre en un estado "deployable" (lista para producción).
    * **`trunk`:** La rama de integración continua donde se fusionan las *feature branches* y se ejecutan los tests de integración antes de ser promovida a `main`.
* **Ramas de Desarrollo:** Las nuevas funcionalidades se desarrollaron en ramas de *feature* aisladas (`feature_task_xxx`).

La gestión se formalizó mediante **Procedimientos Operativos Estándar (SOP)**:

| Aspecto del Proceso | Herramientas Utilizadas | Razón de Uso |
| :--- | :--- | :--- |
| **Repositorio y Versionado** | Git, GitHub | Control de versiones distribuido y colaboración centralizada. |
| **Gestión de Tareas (SOPs)** | GitHub Issues | Trazabilidad completa de requisitos y tareas, con plantillas obligatorias de llenado. |
| **Estandarización de Commits** | Plantillas de Commit | Obligar a mantener un historial limpio y semántico. |
| **Integración Continua (CI)** | GitHub Actions | Ejecución automática de los tests y validación del código antes de la fusión en `trunk` y `main`.  |
| **Entrega Continua (CD)** | GitHub Actions, Render, Vagrant | Automatización del despliegue a entornos de *staging* y producción tras la fusión exitosa a `main`. |

### El Ciclo de Vida del Cambio (Trazabilidad)

Cada evolución en el sistema (como la adición de la funcionalidad **WI 77 Administrar Roles**) siguió un ciclo de vida estrictamente definido:

1.  **Definición del Requisito:** Creación formal del **Issue** en GitHub.
2.  **Planificación:** Asignación de la tarea y estimación de la dificultad (H/M/L) en el *backlog*.
3.  **Desarrollo Local:** Creación de la rama `feature_task_xxx` y desarrollo de la funcionalidad.
4.  **Pruebas Unitarias/Integración:** Desarrollo de tests que validen la nueva funcionalidad.
5.  **Commit Estandarizado:** Registro del cambio utilizando la plantilla de commit (`git commit -m "feat: Implementar asignación de roles"`).
6.  **Revisión (Code Review):** El desarrollador hace merge de su rama `feature_task_xxx`y la rama `trunk` y resuelve conflictos. 
7.  **CI y Fusión a `trunk`:** El CI se ejecuta automáticamente. Si los tests pasan, se hace push a `trunk`.
8.  **Fusión a `main` y CD a Producción:** Tras la validación final (en cada milestone), el código se fusiona a `main`, activando el **Despliegue Continuo (CD)** a **Render**.


### Entorno de Desarrollo

El entorno de desarrollo se diseñó para ser **homogéneo y portable** mediante la contenerización, resolviendo el problema de las dependencias de *software*.

Las dependencias se gestionan mediante el archivo requirements.txt y el equipo optó por el uso de Docker para estandarizar el entorno, lo que eliminó las diferencias operativas entre los sistemas individuales. Además, la aplicación está desplegada en render y en vagrant.

#### Pasos para la instalación del sistema completo
Para instalar y operar Cerveza-hub-2 en un entorno de desarrollo local, se requieren los siguientes pasos:

* **Requisitos previos**: asegurar que Docker y Docker Compose están instalados y en funcionamiento
* **Clonación**: clonar el repositorio y acceder al directorio raíz
```bash 
git clone https://github.com/EGC-1/cerveza-hub-2.git
cd cerveza-hub-2
```
* **Configuración del entorno**: copiar el archivo de variables de entorno y ajustarlo:
*cp .env.example .env*

Para instalar y operar **Cerveza-Hub-2**, se utilizan flujos distintos según el entorno:

**Para ejecutar en Docker (Entorno de Desarrollo Local):**

* **Levantamiento de contenedores**: Construir y arrancar todos los servicios definidos en el archivo `docker-compose.dev.yml`.

    ```bash
    docker compose -f docker/docker-compose.dev.yml up -d --build
    ```

* **Inicialización de la base de datos**: Una vez que los contenedores están activos, se ejecuta la población inicial de la DB.

    ```bash
    cd .\docker\
    docker compose -f docker-compose.dev.yml exec web rosemary db:seed
    ```

* **Acceder a localhost**: Entrar al navegador y escribir en la barra de búsqueda: `http://localhost`

**Para ejecutar en Render (Entorno de Producción/CD):**

El despliegue en Render se gestiona automáticamente a través del *pipeline* de CD configurado en GitHub Actions. No se requiere ejecución manual: el *merge* a `main` desencadena la construcción, migración y despliegue automático.

**Para ejecutar en Vagrant (Entorno de virtualización):**

Vagrant se utiliza para crear un entorno de máquina virtual que simula el servidor de producción.

* **Situarse en el directorio adecuado**: Los comandos de Vagrant han de ejecutarse en la carpeta `vagrant`.

    ```bash
    cd vagrant
    ```

* **Arranque y provisionamiento de la VM**: Se levanta la máquina virtual definida en el `Vagrantfile`.

    ```bash
    vagrant up
    ```

* **Acceder a la app**: Si todo funcionó correctamente, la última versión de Cerveza-hub-2 será accesible en la IP configurada (`http://localhost:5000`).


## Ejercicio de propuesta de cambio

El cambio propuesto consiste en la valoración de datasets por parte de los usuarios de la app.

* **Implementación del Sistema de Valoración de Datasets (1–5 Estrellas)**: Se propone la implementación de un sistema de rating que permite a los usuarios autenticados valorar cada dataset con una puntuación entre 1 y 5 estrellas. El objetivo es enriquecer la plataforma mostrando una métrica social y de calidad de los datos.

El desarrollo se realiza mediante cambios específicos en las tres capas del sistema para asegurar la integridad de los datos y la centralización de la lógica:

 * **Creación de una tabla relacional**: dataset_ratings, para almacenar las valoraciones de forma individualizada.

* **Restricción de unicidad**: (unique) en la combinación de user_id y dataset_id para garantizar que un usuario solo pueda valorar un dataset una sola vez.

* **Responsabilidad del backend**: el backend es responsable de calcular la valoración media (averageRating) y el conteo total de valoraciones (ratingsCount) del dataset antes de ser devuelto al frontend.

* **Integración de un nuevo componente**: en la vista de detalle del dataset para mostrar la media actual del dataset y proporciona un selector interactivo para que el usuario pueda enviar su propia valoración.

Este cambio aporta un diseño sólido a la aplicación implementando una nueva funcionalidad útil para el manejo de datasets.


## Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega
#### Conclusiones
El desarrollo de Cerveza-hub-2 ha sido una prueba exitosa de la aplicación de la asignatura de Evolución y Gestión de la configuración. Con 352 horas invertidas, 204 commits y 79 issues gestionadas, el equipo demostró capacidad para:
  * **Aplicar Estandarización**: las plantillas para commits e issues garantizaron que el código fuera coherente y la evolución predecible
  * **Asegurar la calidad**: los tests implementados y el uso de un CI riguroso minimizó la presencia de interrupciones en el desarrollo y de vuelta atrás a versiones anteriores.
  * **Resolver retos de integración**: la implementación del Fakenodo resolvió la dependencia externa, y los Work Items supusieron crear una gestión de integraciones continuas más eficiente.

#### Trabajo futuro
Para la evolución futura, se proponen las siguientes mejoras, que no pudieron ser desarrolladas en el sistema entregado:
  * **Sistema de notificaciones avanzado**: implementación de un sistema de mensajería asíncrona para notificar a los usuarios sobre nuevas descargas de sus datasets.
  * **Optimización de la búsqueda**: implementar un motor de búsqueda más avanzado para mejorar la velocidad y la precisión en la exploración por comunidades y metadatos de los datasets.