# Capítulo IV: Product Implementation & Validation

## 4. Product Implementation & Validation

La implementación de InmoNode, desarrollado por NovaCorp, comprende la Landing Page, los servicios RESTful, la aplicación Android para agentes comerciales y la aplicación Flutter, para Android y Web, del comprador y del back-office. El trabajo se organiza por Sprints, relacionando las historias seleccionadas con evidencias de desarrollo, pruebas, documentación, despliegue y validación.

Los productos distribuyen las capacidades comerciales, documentales y financieras de los bounded contexts definidos en el diseño. La aplicación Android nativa concentra la operación en campo; la aplicación Flutter, el autoservicio del comprador y el back-office; y los servicios RESTful, la consolidación e integración de la información.

Para el feature de aprendizaje autónomo se selecciona ML Kit Text Recognition, asociado con US-47 y US-09. El equipo evaluará el reconocimiento local de vouchers y la interpretación de monto, fecha y código de operación, manteniendo la revisión humana de los datos extraídos.

### 4.1. Software Configuration Management

En esta sección se establecen las decisiones comunes sobre el entorno de desarrollo, la organización del código, las convenciones y el despliegue.

#### 4.1.1. Software Development Environment Configuration

El equipo utiliza Jira para gestionar el Product Backlog y Trello para el seguimiento del Sprint 1; la URL del tablero se registra en la sección 4.2.1.3. El desarrollo utiliza Spring Boot, HTML5/CSS3/JavaScript, Android Studio con Kotlin y Jetpack Compose, y Flutter con Dart. La [Tabla 4.1](#tabla-4-1) detalla cada herramienta, su propósito y su ruta de referencia o descarga.

<a id="tabla-4-1"></a>

**Tabla 4.1**

*Herramientas del entorno de desarrollo*

| Actividad | Herramienta | Propósito en el proyecto | Referencia o descarga |
|:---|:---|:---|:---|
| Project Management y Requirements Management | Jira | Gestionar el Product Backlog y su selección por Sprint. | [atlassian.com/software/jira](https://www.atlassian.com/software/jira) |
| Seguimiento del Sprint | Trello | Registrar tareas y su evolución en To Do, In Process, To Review y Done. | [trello.com](https://trello.com/) |
| Investigación UX | UXPressia | User Personas, Empathy Maps, User Journey Maps e Impact Mapping. | [uxpressia.com](https://uxpressia.com/) |
| Exploración del dominio | Miro | Big Picture EventStorming y EventStorming del dominio. | [miro.com](https://miro.com/) |
| Product UX/UI Design | Figma | Wireframes, mock-ups y prototipos. | [figma.com](https://www.figma.com/) |
| Flujos de interacción | Lucidchart u Overflow | Wireflows y User Flows. | [lucidchart.com](https://www.lucidchart.com/) · [overflow.io](https://overflow.io/) |
| Arquitectura de software | Structurizr DSL y PlantUML | Diagramas C4 de contexto, contenedores, componentes y despliegue. | [structurizr.com](https://structurizr.com/) · [plantuml.com](https://plantuml.com/) |
| UML y diseño de datos | PlantUML | Diagramas de clases del Domain Layer y diagramas de base de datos. | [plantuml.com](https://plantuml.com/) |
| Desarrollo de la Landing Page | HTML5, CSS3 y JavaScript | Sitio estático del modelo de negocio. | [developer.mozilla.org](https://developer.mozilla.org/) |
| Desarrollo de Web Services | Spring Boot (Java 21) | Servicios RESTful internos. | [spring.io/projects/spring-boot](https://spring.io/projects/spring-boot) |
| Desarrollo multiplataforma | Flutter 3.47 (Dart 3.13), http y get_it | Aplicación del comprador e inversionista y del back-office para Android y Web. | [flutter.dev](https://flutter.dev/) · [dart.dev](https://dart.dev/) |
| Lenguaje de diseño | Material Design 3 | Referencia visual de las aplicaciones Android y Flutter. | [m3.material.io](https://m3.material.io/) |
| Desarrollo Android | Android Studio, Kotlin y Jetpack Compose | Aplicación nativa e interfaces. | [developer.android.com/studio](https://developer.android.com/studio) · [kotlinlang.org](https://kotlinlang.org/) |
| Aprendizaje autónomo | ML Kit Text Recognition v2 | Reconocimiento local de texto de vouchers. | [developers.google.com/ml-kit](https://developers.google.com/ml-kit/vision/text-recognition/v2/android) |
| Especificación de pruebas | Gherkin | Escenarios de aceptación de las historias. | [cucumber.io/docs/gherkin](https://cucumber.io/docs/gherkin/reference/) |
| Software Testing | JUnit Jupiter, Mockito, Spring Boot Test, Testcontainers y flutter_test | Pruebas unitarias, de controladores y de integración con PostgreSQL; la suite con contenedores requiere Docker. En Flutter, pruebas unitarias y de widgets. | [docs.spring.io/spring-boot](https://docs.spring.io/spring-boot/reference/testing/index.html) |
| Documentación de servicios | OpenAPI / Swagger (springdoc-openapi) | Contratos de los endpoints RESTful. | [openapis.org](https://www.openapis.org/) · [swagger.io](https://swagger.io/) |
| Control de versiones | Git y GitHub | Historial, ramas y pull requests de todos los productos. | [git-scm.com](https://git-scm.com/) · [github.com](https://github.com/) |
| Software Deployment | GitHub Pages, Render, Supabase, CloudAMQP, Vercel, Firebase App Distribution y Docker | Publicación de la Landing Page, de los Web Services, de la versión web de la aplicación Flutter y de los APK. | [pages.github.com](https://pages.github.com/) · [render.com](https://render.com/) · [supabase.com](https://supabase.com/) · [vercel.com](https://vercel.com/) · [firebase.google.com/docs/app-distribution](https://firebase.google.com/docs/app-distribution) |
| Software Documentation | GitHub y Markdown | Elaboración y versionamiento del informe. | [github.com](https://github.com/) · [markdownguide.org](https://www.markdownguide.org/) |

#### 4.1.2. Source Code Management

Git registra las modificaciones y GitHub aloja los repositorios de la organización del equipo. El repositorio de los Web Services conserva el código y las pruebas unitarias y de integración. La [Tabla 4.2](#tabla-4-2) identifica el repositorio de cada producto.

<a id="tabla-4-2"></a>

**Tabla 4.2**

*Repositorios de los productos de la solución*

| Producto | Repositorio | Contenido relevante |
|:---|:---|:---|
| Landing Page | [InmoNode-Landing-Page](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Landing-Page) | HTML, CSS, JavaScript y recursos gráficos. |
| Web Services | [InmoNode-Backend](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend) | Spring Boot, configuración, Dockerfile y pruebas. |
| Aplicación Android | [InmoNode-Mobile](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile) | Kotlin, Jetpack Compose, recursos y configuración de compilación. |
| Aplicación Flutter | [InmoNode-Flutter](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter) | Dart y Flutter para Android y Web; un feature por bounded context en `lib/features/`, inyección de dependencias y cliente HTTP de los Web Services. |

El equipo aplica GitFlow (Driessen, 2010). La [Tabla 4.3](#tabla-4-3) define las ramas, su origen, su integración y la convención de nombres.

<a id="tabla-4-3"></a>

**Tabla 4.3**

*Ramas de GitFlow y convenciones de nombre*

<div style="font-size: 12px; line-height: 1.45;">

| Rama | Propósito | Origen | Integración | Convención de nombre |
|:---|:---|:---|:---|:---|
| main | Versiones publicadas | Inicialización | Recibe release y hotfix | `main` |
| develop | Integración del desarrollo | main | Recibe feature y correcciones | `develop` |
| feature | Una funcionalidad por rama | develop | develop | `feature/<story-id>-<short-description>` |
| release | Preparación de una versión | develop | main y develop | `release/<MAJOR.MINOR.PATCH>` |
| hotfix | Corrección de una versión publicada | main | main y develop | `hotfix/<MAJOR.MINOR.PATCH>` |

</div>

Si existe una release activa, el hotfix se incorpora también a ella y se conserva en develop al cerrarla. Por ejemplo, la Landing Page publicó las versiones 1.0.0, 1.1.0 y 1.2.0 mediante las ramas `release/1.0.0`, `release/1.1.0` y `release/1.2.0`.

Los mensajes de commit siguen Conventional Commits con la estructura `<type>[optional scope][!]: <description>`, por ejemplo `feat(prospects): add offline prospect registration` y `fix(reservations): reject unavailable lots`. Las versiones siguen Semantic Versioning con el formato `MAJOR.MINOR.PATCH`, que distingue cambios incompatibles, funcionalidades compatibles y correcciones compatibles.

#### 4.1.3. Source Code Style Guide & Conventions

La nomenclatura del código se mantiene en inglés. La [Tabla 4.4](#tabla-4-4) resume la guía de referencia y las convenciones adoptadas para cada lenguaje.

<a id="tabla-4-4"></a>

**Tabla 4.4**

*Guías de estilo y convenciones por lenguaje*

| Lenguaje | Guía de referencia | Convenciones principales |
|:---|:---|:---|
| Kotlin | Kotlin Coding Conventions / Android Kotlin Style Guide | Clases e interfaces en UpperCamelCase; funciones y variables en lowerCamelCase; constantes en UPPER\_SNAKE\_CASE; paquetes en minúsculas y archivos descriptivos. Las funciones Composable conservan su convención específica (UpperCamelCase). |
| Java | Google Java Style Guide | Clases e interfaces en UpperCamelCase; métodos y variables en lowerCamelCase; constantes en UPPER\_SNAKE\_CASE; paquetes en minúsculas y archivo con el nombre de la clase. |
| Dart | Effective Dart | Clases, enums y typedefs en UpperCamelCase; variables, funciones y constantes en lowerCamelCase; archivos, carpetas y paquetes en lowercase\_with\_underscores. Los widgets siguen la convención de clases (UpperCamelCase). |
| HTML y CSS | Google HTML/CSS Style Guide | HTML semántico, elementos en minúsculas, clases CSS descriptivas separadas por guiones y archivos en inglés. |
| JavaScript | Google JavaScript Style Guide | Clases en UpperCamelCase; funciones y variables en lowerCamelCase; constantes globales en UPPER\_SNAKE\_CASE y archivos descriptivos. |
| Gherkin | Cucumber Gherkin Reference | Archivos, títulos y pasos en inglés; precondición, acción y resultado separados con Given/When/Then; resultados observables y sin detalles irrelevantes. |

En Android, los bounded contexts presentes en la aplicación se organizan en `features/`, con las capas presentation, application, domain e infrastructure. Domain y Application contienen Kotlin puro, sin SDK de Android ni bibliotecas de persistencia o red. Las reglas de negocio residen en Domain; los ViewModels y estados, en Presentation; y los repositorios concretos y mappers, en Infrastructure. Los DTO y las entidades de persistencia permanecen aislados del dominio.

En Flutter se aplica la misma organización: cada bounded context presente en la aplicación es un feature dentro de `lib/features/`, con las capas domain, application, infrastructure y presentation. Domain y Application contienen Dart puro, sin Flutter ni bibliotecas de red. Infrastructure implementa los repositorios, las APIs remotas con `http`, los DTO y los mappers; Presentation contiene las páginas, los widgets y los ViewModels (`ChangeNotifier`). Las dependencias se registran con `get_it` en `lib/core/di/dependency_injection.dart`.

#### 4.1.4. Software Deployment Configuration

La configuración de despliegue de InmoNode toma como referencia la sección 2.5.3.3 y su [Figura 2.39](Chapter-02.md#figura-2-39). La arquitectura contempla GitHub Pages para la Landing Page, Render para los Web Services, Supabase para la base de datos y el almacenamiento de archivos, Vercel para la versión web de la aplicación Flutter y Firebase App Distribution para distribuir los APK. La [Tabla 4.5](#tabla-4-5) describe los pasos para desplegar cada producto a partir de su repositorio.

<a id="tabla-4-5"></a>

**Tabla 4.5**

*Configuración de despliegue por producto*

| Producto | Configuración y procedimiento | Destino |
|:---|:---|:---|
| Landing Page | Repositorio `InmoNode-Landing-Page` con HTML, CSS y JavaScript sin dependencias. Se integra la rama `release/<versión>` en `main` y GitHub Pages publica el sitio estático; luego se comprueban los recursos y la navegación en la URL pública. | [GitHub Pages](https://1acc0238-2620-13981-novacorp-inmonode.github.io/InmoNode-Landing-Page/) |
| Web Services | Dockerfile multietapa con Maven/Temurin 21 para compilar y JRE 21 para ejecutar. El servicio de Render está conectado a la rama `main` con Auto-Deploy On Commit; tras cada despliegue se comprueba `GET /health`. | [Render](https://inmonode-backend.onrender.com) |
| Aplicación Android | Se obtiene el código, se compila el proyecto Kotlin/Compose, se genera el APK firmado, se distribuye mediante Firebase App Distribution y se instala en un dispositivo físico para verificar los flujos del Sprint. | APK en dispositivo Android |
| Aplicación Flutter | Se obtiene el código y se ejecutan `flutter pub get`, `flutter analyze` y `flutter test`. Para la web, `flutter build web` genera el sitio estático que Vercel publica desde `build/web`, y su origen se registra en la variable `CORS_ALLOWED_ORIGINS` de los Web Services. Para Android, `flutter build apk` genera el APK que se distribuye mediante Firebase App Distribution. En ambos casos se verifica la integración con los Web Services. | Vercel y APK en dispositivo Android |

Los Web Services se conectan con PostgreSQL y Storage de Supabase, con RabbitMQ en CloudAMQP y con los servicios externos Stripe y DocuSeal Cloud, ambos en modo de prueba, y Brevo. Caffeine y el consumidor de documentos PDF se ejecutan dentro del proceso del backend. En el repositorio del backend, GitHub Actions compila y ejecuta las pruebas en cada pull request y push a `main` y `develop`.

La [Figura 4.1](#figura-4-1) presenta el Deployment Diagram de C4 Model: la aplicación y su base local en el dispositivo Android, la Landing Page en GitHub Pages, la versión web de la aplicación Flutter en Vercel, el backend en Render, PostgreSQL y el almacenamiento en Supabase, y el broker de mensajería en CloudAMQP. Firebase App Distribution corresponde al canal de distribución del APK.

<a id="figura-4-1"></a>

**Figura 4.1**

*Deployment Diagram de InmoNode (servicios con plan gratuito)*

![Deployment Diagram de InmoNode con servicios de plan gratuito](../assets/C4-Deployment-Diagram.png)

### 4.2. Landing Page & Mobile Application Implementation

La implementación se organiza a partir del Product Backlog. Cada Sprint relaciona sus historias con las evidencias de desarrollo, pruebas, documentación y despliegue de la Landing Page, las aplicaciones y los Web Services.

#### 4.2.1. Sprint 1

El Sprint 1 reúne el alta de proyectos, el registro de lotes, la publicación del catálogo, la presentación de InmoNode en la Landing Page, la exploración de proyectos y el registro local de prospectos. Su valor es preparar una oferta inmobiliaria publicable y conservar las oportunidades comerciales captadas en campo sin conexión.

##### 4.2.1.1. Sprint Planning 1

En el Sprint Planning 1 el equipo seleccionó del Product Backlog ([Tabla 2.63](Chapter-02.md#tabla-2-63)) seis historias que suman 21 Story Points: US-51, US-52, US-53, US-P01, US-15 y US-04. US-05 y US-06 se asignaron inicialmente al Sprint 2; en el Sprint Planning 2, ambas pasaron al Sprint 3. La [Tabla 4.6](#tabla-4-6) resume la reunión.

<a id="tabla-4-6"></a>

**Tabla 4.6**

*Resumen del Sprint Planning 1*

| Campo | Contenido |
|:---|:---|
| **Sprint #** | Sprint 1 |
| **Sprint Planning Background** | |
| Date | 2026-10-05 |
| Time | 08:00 PM |
| Location | Reunión virtual |
| Prepared By | Perez Encarnacion, Breithner Rodolfo |
| Attendees (to planning meeting) | Caisahuana Osores, Becker Junior / Capillo Lema, Mía Valentina / Nuñez Soto, Andy Arturo / Rocca Mariaca, Angel Mathias |
| Sprint n – 1 Review Summary | No aplica: el Sprint 1 es el primer Sprint del proyecto. El punto de partida es el Product Backlog priorizado y el diseño de los capítulos II y III. |
| Sprint n – 1 Retrospective Summary | No aplica: la primera retrospectiva se realiza al cierre del Sprint 1 y se registra en el Sprint Planning 2. |
| **Sprint Goal & User Stories** | US-51, US-52, US-53, US-P01, US-15 y US-04 |
| Sprint 1 Goal | *Our focus is on* preparing a publishable real estate catalog, presenting InmoNode through its Landing Page and letting field sales agents register prospects without connectivity. *We believe it delivers* a first verifiable offer of projects and lots to buyers and investors, and no lost sales opportunities to field sales agents. *This will be confirmed when* a catalog administrator publishes a project with its lots, a visitor reaches the published projects from the Landing Page, and an agent saves a prospect offline that remains on the device after restarting the app. |
| Sprint 1 Velocity | 21 Story Points |
| Sum of Story Points | 21 Story Points (3 + 5 + 2 + 3 + 3 + 5) |

##### 4.2.1.2. Aspect Leaders and Collaborators

La Leadership-and-Collaboration Matrix (LACX) del Sprint 1 considera cinco aspectos: la Landing Page (US-P01), los bounded contexts del backend para el alta, la publicación y la exploración del catálogo (US-51, US-52, US-53 y US-15), la interfaz de la aplicación móvil para el registro de prospectos (US-04), el testing y el deployment. La [Tabla 4.7](#tabla-4-7) indica el líder (L), que coordina contratos, revisión y entrega del aspecto, y los colaboradores (C).

<a id="tabla-4-7"></a>

**Tabla 4.7**

*Leadership-and-Collaboration Matrix del Sprint 1*

<div style="font-size: 11px; line-height: 1.45;">

| Team Member | GitHub Username | Landing Page | Backend Bounded Contexts | Mobile App UI | Testing | Deployment |
|:---|:---|:---:|:---:|:---:|:---:|:---:|
| Caisahuana Osores, Becker Junior | <span style="white-space: nowrap;">becker693</span> | C | L | C | C | C |
| Capillo Lema, Mía Valentina | <span style="white-space: nowrap;">MiaCL-5</span> | C | C | C | L | C |
| Nuñez Soto, Andy Arturo | <span style="white-space: nowrap;">arturo-ns</span> | C | C | C | C | L |
| Perez Encarnacion, Breithner Rodolfo | <span style="white-space: nowrap;">Breithner1</span> | L | C | C | C | C |
| Rocca Mariaca, Angel Mathias | <span style="white-space: nowrap;">MRMpro13</span> | C | C | L | C | C |

</div>

Las tareas del Sprint Backlog se asignan según esta matriz. US-01, US-02 y US-14 son dependencias de las historias del Sprint cuando corresponde; US-05, US-06 y el prototipo de US-47 no forman parte de las entregas del Sprint 1.

##### 4.2.1.3. Sprint Backlog 1

El objetivo del Sprint 1 es dejar publicable el catálogo inmobiliario, presentar InmoNode en la Landing Page y permitir el registro de prospectos sin conexión. El Sprint Backlog descompone las seis historias en 23 tareas, todas estimadas entre 4 y 8 horas, con un total de 122 horas. El tablero está disponible en [Trello: NovaCorp-InmoNode Sprint 1](https://trello.com/b/zF1oDRW8/novacorp-inmonode-sprint-1) y la [Figura 4.2](#figura-4-2) muestra su estado al 2026-10-09.

<a id="figura-4-2"></a>

**Figura 4.2**

*Tablero del Sprint 1 en Trello al 2026-10-09*

<p align="center">
<img src="../assets/sprint1.png" alt="Tablero del Sprint 1 en Trello con las columnas Sprint Info, To Do, In Process, To Review y Done" width="1000" style="max-width: 100%; height: auto;"/>
</p>

El tablero contiene el objetivo y la Definition of Done, las seis historias con sus criterios de aceptación y las 23 tareas con su descripción, estimación y responsable. A la fecha de la captura se registran 12 tareas en To Do y 11 en To Review. La [Tabla 4.8](#tabla-4-8) presenta el control de estado de cada tarea.

<a id="tabla-4-8"></a>

**Tabla 4.8**

*Sprint Backlog 1*

<div style="font-size: 11px; line-height: 1.45;">

| User Story | Work-Item / Task | Description | Estimation (Hours) | Assigned To | Status |
|:---|:---|:---|:---:|:---|:---|
| **Sprint #** | **Sprint 1** | | | | |
| US-51 Alta de proyecto inmobiliario | T01 Construir formulario de alta de proyecto | Capturar nombre, ubicación y etapas; mostrar campos requeridos y resultado del alta. | 6 | Breithner Perez | To Do |
| US-51 Alta de proyecto inmobiliario | T02 Revisar creación de proyecto DRAFT | Revisar POST /api/v1/catalog/projects, validaciones, etapas y persistencia en RealEstateCatalogController. | 6 | Becker Caisahuana (colabora Angel Rocca) | To Review |
| US-51 Alta de proyecto inmobiliario | T03 Validar alta y rechazo de proyecto | Revisar ProjectTest, etapas obligatorias o duplicadas y flujo con PostgreSQL; adjuntar la aceptación del formulario. | 4 | Mía Capillo (colabora Becker Caisahuana) | To Review |
| US-52 Alta de lote con ficha técnica y polígono catastral | T04 Construir formulario de ficha y polígono | Capturar código, etapa, área, dimensiones, precio y polígono; presentar errores de geometría. | 6 | Breithner Perez | To Do |
| US-52 Alta de lote con ficha técnica y polígono catastral | T05 Revisar registro de lote no publicado | Revisar el alta de lotes y la consulta administrativa; guardar DRAFT y rechazar etapa ajena o código duplicado. | 8 | Becker Caisahuana (colabora Angel Rocca) | To Review |
| US-52 Alta de lote con ficha técnica y polígono catastral | T06 Validar ficha técnica y geometría | Ejecutar pruebas de Polygon, coordenadas, lote DRAFT y rechazo HTTP de polígono inválido. | 4 | Mía Capillo (colabora Becker Caisahuana) | To Review |
| US-53 Publicación de lote al catálogo | T07 Construir flujo de publicación de lote | Permitir confirmar la publicación en el back-office y mostrar errores por datos incompletos. | 6 | Breithner Perez | To Do |
| US-53 Publicación de lote al catálogo | T08 Revisar publicación y autorización | Revisar la publicación de proyecto y lote, la transición a AVAILABLE, el rol de administrador de catálogo y la idempotencia sin reiniciar lotes bloqueados. | 4 | Becker Caisahuana (colabora Mía Capillo) | To Review |
| US-P01 Landing Page informativa | T09 Presentar propuesta de valor y proyectos | Construir la vista pública con propuesta de valor, proyectos destacados y llamadas a la acción. | 6 | Breithner Perez | To Do |
| US-P01 Landing Page informativa | T10 Conectar navegación hacia catálogo | Verificar los botones de proyecto y Cotizar; documentar la dependencia de US-14 para el acceso. | 4 | Breithner Perez | To Do |
| US-P01 Landing Page informativa | T11 Validar y evidenciar la Landing Page | Revisar la vista sin sesión, la navegación y la adaptación a móvil; adjuntar capturas y resultado de aceptación. | 4 | Mía Capillo (colabora Becker Caisahuana) | To Do |
| US-15 Exploración del catálogo de proyectos inmobiliarios | T12 Revisar contrato de catálogo publicado | Verificar listado y detalle, rango de precios, disponibilidad y exclusión de borradores. | 6 | Becker Caisahuana (colabora Angel Rocca) | To Review |
| US-15 Exploración del catálogo de proyectos inmobiliarios | T13 Implementar tarjetas y estado Sold Out | Consumir el catálogo con miniatura, precios y disponibilidad; mantener visibles los proyectos vendidos con su etiqueta. | 6 | Breithner Perez | To Do |
| US-15 Exploración del catálogo de proyectos inmobiliarios | T14 Validar exploración del catálogo | Revisar ProjectCatalogIntegrationTest y validar tarjetas con y sin stock en el cliente. | 4 | Mía Capillo (colabora Becker Caisahuana) | To Review |
| US-04 Registro de prospectos offline | T15 Construir formulario y validación local | Capturar nombre, documento y teléfono; impedir el guardado sin documento obligatorio. | 6 | Angel Rocca | To Do |
| US-04 Registro de prospectos offline | T16 Persistir prospecto y operación para sincronización | Guardar el registro y la cola local; comprobar su permanencia después de cerrar y abrir la app sin red. | 8 | Angel Rocca | To Do |
| US-04 Registro de prospectos offline | T17 Revisar recepción de prospectos en backend | Revisar Prospect, ProspectCommandServiceImpl y la persistencia idempotente como soporte a la sincronización. | 4 | Becker Caisahuana (colabora Angel Rocca) | To Review |
| US-04 Registro de prospectos offline | T18 Probar registro de prospectos | Revisar ProspectTest y la integración; documentar la aceptación offline y el rechazo sin documento en Android. | 4 | Mía Capillo (colabora Becker Caisahuana) | To Review |
| Transversal: Testing | T19 Completar aceptación automatizada BDD | Implementar los archivos .feature, los Steps y el runner para las seis historias; ejecutar y adjuntar resultados. | 8 | Mía Capillo (colabora el equipo) | To Do |
| Transversal: Documentation | T20 Revisar y capturar OpenAPI | Verificar esquemas, roles y respuestas del catálogo administrativo y público y de prospectos; capturar Swagger. | 4 | Becker Caisahuana | To Review |
| Transversal: Deployment | T21 Publicar y verificar Landing Page | Registrar proveedor, configuración y URL; comprobar el acceso público y adjuntar evidencia. | 4 | Andy Nuñez (colabora Breithner Perez) | To Do |
| Transversal: Deployment | T22 Verificar entorno backend y automatización | Revisar Dockerfile, Compose y CI; ejecutar en el entorno disponible y registrar health y resultados. | 6 | Andy Nuñez (colabora Becker Caisahuana) | To Review |
| Transversal: Deployment | T23 Instalar y demostrar registro offline Android | Registrar APK, versión y dispositivo; demostrar US-04 sin conexión y adjuntar capturas y video. | 4 | Andy Nuñez (colabora Angel Rocca) | To Do |

</div>

##### 4.2.1.4. Development Evidence for Sprint Review

Durante el Sprint se implementaron las operaciones del catálogo en el backend y el registro local de prospectos en la aplicación Android. Esta sección relaciona los commits de cada producto con las historias del Sprint.

**Backend**

La revisión del backend corresponde a la rama `develop` en el commit [207b208](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/207b20820d5f2e12e4bd1ab09e95a4378751c6fe). Implementa el alta de proyectos con etapas (US-51), el registro individual de lotes DRAFT (US-52), la publicación como AVAILABLE (US-53), la consulta pública del catálogo (US-15) y la recepción de prospectos en el servidor como soporte a US-04. RealEstateCatalogController, incorporado en el commit 2b213d2, expone las operaciones administrativas; el catálogo reside todavía en el paquete `financial`, por lo que la separación completa en bounded contexts queda pendiente. La [Tabla 4.9](#tabla-4-9) lista los commits de implementación.

<a id="tabla-4-9"></a>

**Tabla 4.9**

*Commits de implementación del backend en el Sprint 1*

<div style="font-size: 11px; line-height: 1.45;">

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|:---|:---|:---|:---|:---|:---|
| <span style="white-space: nowrap;">InmoNode-Backend</span> | feature/FINANCIAL → develop | <span style="white-space: nowrap;">[d4099d1](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/d4099d1c07b35f9a57f5c60d37b245c8ceabb468)</span> | feat(financial): import project lots from a GeoJSON plan | — | <span style="white-space: nowrap;">2026-10-07</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | feature/FINANCIAL → develop | <span style="white-space: nowrap;">[b3ce1f6](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/b3ce1f6da2e2567b40324ebc67507b928e96f8d5)</span> | feat(financial): expose the published project catalog | — | <span style="white-space: nowrap;">2026-10-07</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | feature/FIELD-SYNC → develop | <span style="white-space: nowrap;">[6d30f26](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/6d30f2699e6f7a4e98c121f5ea7254553ebf5a55)</span> | feat(catalog): register field prospects | — | <span style="white-space: nowrap;">2026-10-07</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | feature/FIELD-SYNC → develop | <span style="white-space: nowrap;">[167d5f6](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/167d5f6d2495640357f3bce18968d2ef3b17a065)</span> | feat(financial): consolidate field reservations | — | <span style="white-space: nowrap;">2026-10-07</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | feature/FIELD-SYNC → develop | <span style="white-space: nowrap;">[211bdb0](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/211bdb05868ec0685e9ef9e3e6f676f6127f9f81)</span> | feat(catalog): sync offline records from the field app | — | <span style="white-space: nowrap;">2026-10-07</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | feature/health-check-and-api-docs → develop | <span style="white-space: nowrap;">[2b213d2](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/2b213d2f77c90f2effdfc55846625cf0e1bd2ff4)</span> | feat(initial):fixed | — | <span style="white-space: nowrap;">2026-10-09</span> |

</div>

Las ramas de procedencia se identifican por los merges de los pull requests [#3](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/3), [#4](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/4) y [#9](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/9). Las fechas corresponden al autor del commit en la zona horaria GMT-5. Los commits del Sprint no registran cuerpo de mensaje (—).

**Aplicación móvil Android**

La revisión de la aplicación corresponde a la rama `develop` en el commit [8335b96](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/tree/8335b964730bc15c768b158a862ff8daf3b7ec8d). Se desarrolla en Kotlin con Jetpack Compose, Hilt y Room. El avance de US-04 comprende el formulario de registro de prospectos, la validación de datos, su almacenamiento local y el seguimiento de los registros por sincronizar. El cliente utiliza `https://inmonode-backend.onrender.com/api/v1/` como dirección base de los servicios.

El flujo utiliza `ProspectFormScreen`, `ProspectsViewModel` y `RegisterProspectUseCase`. El repositorio `ProspectRepositoryImpl` exige una sesión de agente, valida un documento de 8 a 12 caracteres alfanuméricos y un nombre de hasta 150 caracteres, y valida el teléfono cuando se proporciona. El guardado genera un UUID y registra el prospecto en una transacción local, sin llamada de red. `ProspectEntity` conserva el propietario, los datos de contacto, la fecha y el indicador `synced = false`; `ProspectDao` e `InmoNodeDatabase` proporcionan la persistencia con Room. El ViewModel observa los registros locales, informa la conectividad y conserva los campos del formulario mediante `SavedStateHandle`.

Como soporte para la sincronización (US-11, Sprint 3), `FieldSyncRepositoryImpl` selecciona los prospectos sin sincronizar, los envía en lotes al backend y actualiza su estado local después de validar la respuesta; si la solicitud falla, los registros conservan su estado para un nuevo intento. `PortfolioRepositoryImpl` descarga y almacena localmente proyectos y lotes, con manejo de ETag y respuesta 304. La [Tabla 4.10](#tabla-4-10) lista los commits de la aplicación.

<a id="tabla-4-10"></a>

**Tabla 4.10**

*Commits de implementación de la aplicación Android en el Sprint 1*

<div style="font-size: 11px; line-height: 1.45;">

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|:---|:---|:---|:---|:---|:---|
| <span style="white-space: nowrap;">InmoNode-Mobile</span> | feature/US-01-login → develop | <span style="white-space: nowrap;">[79af30f](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/79af30f5559f480473fde8f526674f42f511e065)</span> | feat(fieldsales): update ProspectFormScreen.kt | — | <span style="white-space: nowrap;">2026-10-09</span> |
| <span style="white-space: nowrap;">InmoNode-Mobile</span> | feature/US-01-login → develop | <span style="white-space: nowrap;">[c0bce40](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/c0bce4034a47f5a8ed0b509c7ce1205d364f12c5)</span> | feat(fieldsales): update ProspectsViewModel.kt | — | <span style="white-space: nowrap;">2026-10-09</span> |
| <span style="white-space: nowrap;">InmoNode-Mobile</span> | feature/US-01-login → develop | <span style="white-space: nowrap;">[848150d](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/848150d800cfff7b5f374d2ec68fa25bac6fa825)</span> | feat(fieldsales): update ProspectRepositoryImpl.kt | — | <span style="white-space: nowrap;">2026-10-09</span> |
| <span style="white-space: nowrap;">InmoNode-Mobile</span> | feature/US-01-login → develop | <span style="white-space: nowrap;">[ddd40a7](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/ddd40a7f11e21c92c714f290712b9a71e7c0b5ee)</span> | feat(fieldsales): update ProspectEntity.kt | — | <span style="white-space: nowrap;">2026-10-09</span> |
| <span style="white-space: nowrap;">InmoNode-Mobile</span> | feature/US-01-login → develop | <span style="white-space: nowrap;">[7c8b606](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/7c8b606e5bfe27332b68beb6bd5dbc076711da2a)</span> | feat(fieldsales): update ProspectDao.kt | — | <span style="white-space: nowrap;">2026-10-09</span> |
| <span style="white-space: nowrap;">InmoNode-Mobile</span> | feature/US-01-login → develop | <span style="white-space: nowrap;">[0dd7707](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/0dd7707932e5b62758f9c05ddb1f2e0634818f06)</span> | feat(database): update InmoNodeDatabase.kt | — | <span style="white-space: nowrap;">2026-10-09</span> |
| <span style="white-space: nowrap;">InmoNode-Mobile</span> | feature/US-01-login → develop | <span style="white-space: nowrap;">[c1b6e5c](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/c1b6e5c8f3a4485eaffc66a1b1dce097fd7d3cf6)</span> | feat(fieldsales): update FieldSyncRepositoryImpl.kt | — | <span style="white-space: nowrap;">2026-10-09</span> |
| <span style="white-space: nowrap;">InmoNode-Mobile</span> | feature/US-01-login → develop | <span style="white-space: nowrap;">[c752de2](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/c752de24b3ffc0a09d18404a7f96cd45c4ffb753)</span> | feat(fieldsales): update PortfolioRepositoryImpl.kt | — | <span style="white-space: nowrap;">2026-10-09</span> |
| <span style="white-space: nowrap;">InmoNode-Mobile</span> | feature/US-01-login → develop | <span style="white-space: nowrap;">[03d510e](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/03d510e545e5eee930979d66420f6f9a9074eaef)</span> | fix(iam): update AuthRepositoryImpl.kt | — | <span style="white-space: nowrap;">2026-10-09</span> |
| <span style="white-space: nowrap;">InmoNode-Mobile</span> | feature/US-01-login → develop | <span style="white-space: nowrap;">[7a6a32f](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/7a6a32f2d66cff8ec4bb8e07a9b6732d65c4c693)</span> | feat(di): update NetworkModule.kt | — | <span style="white-space: nowrap;">2026-10-09</span> |
| <span style="white-space: nowrap;">InmoNode-Mobile</span> | feature/US-01-login → develop | <span style="white-space: nowrap;">[8335b96](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/8335b964730bc15c768b158a862ff8daf3b7ec8d)</span> | Merge pull request #4 from 1ACC0238-2620-13981-NovaCorp-InmoNode/feature/US-01-login | Feature/us 01 login | <span style="white-space: nowrap;">2026-10-09</span> |

</div>

Los commits forman parte del historial integrado mediante el [pull request #4](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/pull/4). Aunque la rama de origen se denomina `feature/US-01-login`, también contiene los cambios de `fieldsales`, persistencia y red. Las fechas se expresan en GMT-5. La ejecución de estos flujos en el dispositivo se presenta en la sección 4.2.1.6.

##### 4.2.1.5. Testing Suite Evidence for Sprint Review

Se ejecutaron 53 pruebas de dominio y de controladores y, por separado, tres pruebas de integración contra PostgreSQL 18.6 en la base aislada `inmonode_jpa_validation`: **56 pruebas sin fallos, errores ni omisiones**. Para las historias de alta y publicación se ejecutaron además siete pruebas de alta, publicación y autorización, con lo que se comprobaron **63 casos sin fallos, errores ni omisiones**. Maven compiló fuentes y pruebas con release 21 usando JetBrains Runtime 25.0.3. La selección incluye reglas de soporte y casos técnicos adicionales, por lo que no equivale a 63 pruebas de aceptación de las seis historias. Las tres pruebas de integración locales simulan ObjectStorage. La suite completa con Testcontainers no se ejecutó en esta revisión porque Docker Engine no estaba disponible.

La [Tabla 4.11](#tabla-4-11) relaciona cada prueba con su historia, la clase y el comportamiento comprobado. Los archivos se encuentran en [src/test/java/com/novacorp/inmonode/inmonodebackend](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/tree/207b20820d5f2e12e4bd1ab09e95a4378751c6fe/src/test/java/com/novacorp/inmonode/inmonodebackend), dentro de los paquetes `catalog`, `financial` y `shared`.

<a id="tabla-4-11"></a>

**Tabla 4.11**

*Pruebas automatizadas del backend en el Sprint 1*

<div style="font-size: 11px; line-height: 1.45;">

| Test Id | Type | User Story | Class and behavior | Test file | Result |
|:---|:---|:---|:---|:---|:---|
| <span style="white-space: nowrap;">TS01</span> | Unit | US-04 (reglas de soporte) | Prospect: normalización, documento obligatorio, teléfono y actualización de contacto. | Prospect<wbr>Test.<wbr>java | 4 casos aprobados. |
| <span style="white-space: nowrap;">TS02</span> | Unit | US-52 | LotBoundary y GeoPoint: validez del polígono y de las coordenadas. | Lot<wbr>Boundary<wbr>Test.<wbr>java, Geo<wbr>Point<wbr>Test.<wbr>java | 5 + 2 casos aprobados. |
| <span style="white-space: nowrap;">TS03</span> | Unit | US-52, US-53 | Lot: dimensiones, estado y bloqueo. | LotTest.java | 12 casos aprobados. |
| <span style="white-space: nowrap;">TS04</span> | Unit | US-15 | Project y LotStatistics: publicación y cálculo de disponibilidad. | Project<wbr>Test.<wbr>java, Lot<wbr>Statistics<wbr>Test.<wbr>java | 4 + 2 casos aprobados. |
| <span style="white-space: nowrap;">TS05</span> | Unit | Soporte de reservas (Sprint 3) | Reservation: identificadores de campo, estados y vigencia. | Reservation<wbr>Test.<wbr>java | 17 casos aprobados. |
| <span style="white-space: nowrap;">TS06</span> | Unit / MVC slice | Soporte de consulta (filtros de US-16) | Validación de rangos y viewport con colaboradores simulados. | Project<wbr>Lots<wbr>Filters<wbr>Test.<wbr>java | 3 casos aprobados. |
| <span style="white-space: nowrap;">TS07</span> | Unit / MVC slice | Transversal | Health<wbr>Controller: 200 con base disponible y 503 ante fallo de la base. | Health<wbr>Controller<wbr>Test.<wbr>java | 4 casos aprobados. |
| <span style="white-space: nowrap;">TS08</span> | Integration | US-51, US-52, US-53; soporte de US-04 | Flujo persistente web, rechazo y sustitución de evidencia, y validación y rollback de la sincronización de campo. | Local<wbr>Postgres<wbr>Flow<wbr>Integration<wbr>Test.<wbr>java | 3 casos aprobados con PostgreSQL real y ObjectStorage simulado. |
| <span style="white-space: nowrap;">TS09</span> | Integration | US-15 | Catálogo publicado, borradores ocultos, Sold Out y GeoJSON por código. | Project<wbr>Catalog<wbr>Integration<wbr>Test.<wbr>java | No ejecutada: requiere Docker para Testcontainers. |
| <span style="white-space: nowrap;">TS10</span> | Integration | US-04 (recepción en servidor) | Alta y actualización de prospectos por UUID. | Prospect<wbr>Registration<wbr>Integration<wbr>Test.<wbr>java | No ejecutada: requiere Docker para Testcontainers. |
| <span style="white-space: nowrap;">TS11</span> | Integration | Soporte de US-11 y US-12 (Sprint 3) | Consolidación, conflictos, duplicados y autorización del lote sincronizado. | Reservation<wbr>Consolidation<wbr>Integration<wbr>Test.<wbr>java, Field<wbr>Records<wbr>Controller<wbr>Integration<wbr>Test.<wbr>java | No ejecutada: requiere Docker para Testcontainers. |
| <span style="white-space: nowrap;">TS12</span> | Unit | US-51, US-52, US-53 | Etapas normalizadas y únicas; alta de lote DRAFT; bloqueo de etapa ajena y de código duplicado; la publicación requiere proyecto publicado y no reinicia BLOCKED. | Individual<wbr>Lot<wbr>Publication<wbr>Test.<wbr>java | 4 casos aprobados con repositorios simulados. |
| <span style="white-space: nowrap;">TS13</span> | Unit / MVC slice | US-51, US-52, US-53 | Rechazo 400 por etapas ausentes o duplicadas y polígono cruzado; BUYER recibe 403 en el inventario y la publicación administrativos. | Individual<wbr>Catalog<wbr>Authorization<wbr>Test.<wbr>java | 3 casos aprobados con servicios simulados. |

</div>

Las pruebas se reproducen desde el backend con un JDK 21 o posterior:

```powershell
.\mvnw.cmd --batch-mode --no-transfer-progress '-Dtest=ProspectTest,LotTest,LotBoundaryTest,GeoPointTest,ProjectTest,LotStatisticsTest,ReservationTest,HealthControllerTest,ProjectLotsFiltersTest' test

# Solo contra la base aislada de pruebas previamente disponible.
$env:INMONODE_VALIDATION_DB_URL='jdbc:postgresql://127.0.0.1:55432/inmonode_jpa_validation'
$env:INMONODE_VALIDATION_DB_USER='inmonode_test'
.\mvnw.cmd --batch-mode --no-transfer-progress '-Dtest=LocalPostgresFlowIntegrationTest' test

.\mvnw.cmd --batch-mode --no-transfer-progress '-Dtest=IndividualLotPublicationTest,IndividualCatalogAuthorizationTest' test

# Suite completa: requiere Docker operativo.
.\mvnw.cmd --batch-mode --no-transfer-progress verify
```

**Especificaciones de aceptación.** Los escenarios Gherkin siguientes describen el comportamiento esperado de las historias del Sprint y son la base de los archivos `.feature` de la tarea T19:

```gherkin
@US-P01
Feature: Informative landing page
  Scenario: Show the public value proposition
    Given a visitor has not signed in
    When the visitor opens the landing page
    Then the value proposition and featured projects are visible
    And the visitor can navigate to the catalog or registration flow

  Scenario: Navigate from a featured project
    Given a visitor is viewing a featured project on the landing page
    When the visitor selects the project or the "Cotizar" action
    Then the catalog exploration flow is opened
    And registration is requested if the visitor has not signed in

@US-15
Feature: Explore real estate projects
  Scenario: Show active project information
    Given the buyer has signed in
    When the buyer opens the project catalog
    Then active projects display a representative thumbnail
    And each project shows its price range and availability percentage

  Scenario: Keep a sold out project visible
    Given the buyer has signed in
    And all lots of a published project are sold
    When the buyer opens the project catalog
    Then the project remains visible
    And its availability is zero and its card shows "Sold Out"

@US-04
Feature: Register prospects offline
  Scenario: Keep a prospect after restarting without connectivity
    Given the field app is offline
    When the agent saves a prospect with name, document and phone
    And restarts the app while still offline
    Then the prospect remains in the local database
    And its synchronization operation is pending

  Scenario: Reject a prospect without its document
    Given the field app is offline
    When the agent tries to save a prospect without a document
    Then no prospect is saved and a required document message is shown

@US-51
Feature: Register a real estate project
  Scenario: Create a draft project
    Given the catalog administrator provides a valid name, location and stages
    When the administrator registers the project
    Then the project is created as DRAFT and allows lot registration

  Scenario: Reject incomplete project data
    Given a catalog administrator omits the required location
    When the administrator tries to register the project
    Then no project is created and the missing field is reported

@US-52
Feature: Register an unpublished lot
  Scenario: Create a complete lot in an existing project
    Given an existing project and a valid stage
    When the administrator submits code, dimensions, area, price and polygon
    Then the lot is stored as DRAFT and linked to the project
    And the lot is not offered for separation

  Scenario: Reject an invalid polygon
    Given the lot coordinates do not form a valid closed polygon
    When the administrator tries to register the lot
    Then no lot is stored and a polygon validation message is shown

@US-53
Feature: Publish a complete lot
  Scenario: Expose a complete lot as available
    Given a draft lot has a valid project, price and polygon
    And its project is published
    When the administrator publishes the lot
    Then the lot becomes AVAILABLE and appears in the public catalog

  Scenario: Reject incomplete publication
    Given a lot is missing the required polygon or price
    When the administrator tries to publish the lot
    Then publication is blocked and the missing data is reported
```

La [Tabla 4.12](#tabla-4-12) lista los commits que incorporaron las pruebas.

<a id="tabla-4-12"></a>

**Tabla 4.12**

*Commits relacionados con pruebas en el Sprint 1*

<div style="font-size: 11px; line-height: 1.45;">

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|:---|:---|:---|:---|:---|:---|
| <span style="white-space: nowrap;">InmoNode-Backend</span> | feature/<wbr>FINANCIAL → develop | <span style="white-space: nowrap;">[b3ce1f6](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/b3ce1f6da2e2567b40324ebc67507b928e96f8d5)</span> | feat(<wbr>financial): expose the published project catalog | — (incluye Project<wbr>Catalog<wbr>Integration<wbr>Test y Lot<wbr>Statistics<wbr>Test) | <span style="white-space: nowrap;">2026-10-07</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | feature/<wbr>FINANCIAL → develop | <span style="white-space: nowrap;">[d4099d1](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/d4099d1c07b35f9a57f5c60d37b245c8ceabb468)</span> | feat(<wbr>financial): import project lots from a GeoJSON plan | — (incluye LotTest y Lot<wbr>Boundary<wbr>Test) | <span style="white-space: nowrap;">2026-10-07</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | feature/<wbr>FIELD-<wbr>SYNC → develop | <span style="white-space: nowrap;">[6d30f26](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/6d30f2699e6f7a4e98c121f5ea7254553ebf5a55)</span> | feat(catalog): register field prospects | — (incluye ProspectTest y Prospect<wbr>Registration<wbr>Integration<wbr>Test) | <span style="white-space: nowrap;">2026-10-07</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | feature/<wbr>FIELD-<wbr>SYNC → develop | <span style="white-space: nowrap;">[167d5f6](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/167d5f6d2495640357f3bce18968d2ef3b17a065)</span> | feat(<wbr>financial): consolidate field reservations | — (incluye Reservation<wbr>Consolidation<wbr>Integration<wbr>Test) | <span style="white-space: nowrap;">2026-10-07</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | feature/<wbr>health-<wbr>check-<wbr>and-<wbr>api-<wbr>docs → develop | <span style="white-space: nowrap;">[2b213d2](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/2b213d2f77c90f2effdfc55846625cf0e1bd2ff4)</span> | feat(<wbr>initial):<wbr>fixed | — (agrega pruebas de catálogo individual, autorización, health, filtros y flujo PostgreSQL local) | <span style="white-space: nowrap;">2026-10-09</span> |

</div>

Los archivos incluidos en cada commit se anotan entre paréntesis porque los commits no registran cuerpo de mensaje. Los resultados de ejecución local no se versionan en el repositorio; su resumen se presenta en esta sección.

##### 4.2.1.6. Execution Evidence for Sprint Review

En el Sprint 1 se implementaron las operaciones del catálogo inmobiliario en los Web Services y el registro offline de prospectos en la aplicación Android. El 2026-10-09 se comprobaron respuestas HTTP 200 en el entorno local de validación (puerto 8081, revisión 207b208) para `GET /health`, el catálogo de proyectos, el detalle del proyecto 1, sus lotes y la especificación OpenAPI. La [Tabla 4.13](#tabla-4-13) resume la ejecución de los Web Services.

<a id="tabla-4-13"></a>

**Tabla 4.13**

*Evidencia de ejecución de los Web Services*

<div style="font-size: 12px; line-height: 1.45;">

| Producto | Historia | Flujo | Resultado | Evidencia |
|:---|:---|:---|:---|:---|
| Web Services | US-15 | Listado y detalle de proyectos | La consulta devuelve el proyecto de prueba con rango de PEN 45 000, un lote y 0 % de disponibilidad. El detalle del proyecto 1 devuelve PUBLISHED y las etapas Norte y Sur; el lote BLOCKED mantiene `soldOut=false`. | Ejemplo A de la sección 4.2.1.7. |
| Web Services | US-52, US-15 | Consulta de lotes en GeoJSON | La consulta devuelve un FeatureCollection con el lote N-01, un Polygon cerrado, área de 120 m² y estado BLOCKED. | Ejemplo B de la sección 4.2.1.7. |
| Web Services | US-51, US-52, US-53 | Alta y publicación | LocalPostgresFlowIntegrationTest comprueba la creación DRAFT, las etapas, los lotes y la publicación con PostgreSQL; las pruebas adicionales cubren validaciones y autorización. | Tabla 4.11. |
| Web Services | Transversal | Disponibilidad pública | `GET /health` en Render devuelve HTTP 200 con status, API y base de datos UP. | Figura 4.31. |

</div>

Las figuras 4.3 a 4.10 muestran las vistas de la aplicación Android ejecutada en un dispositivo físico, en el orden del flujo de acceso, registro de prospectos y consulta de su estado. El formulario, la validación, el guardado sin conexión y la lista posterior corresponden a US-04; el mapa, la preparación de la jornada y el perfil son capacidades de soporte para los siguientes Sprints.

Acceso del agente a la aplicación con sus credenciales.

<a id="figura-4-3"></a>

**Figura 4.3**

*Inicio de sesión*

<p align="center">
  <img src="../assets/android-login.jpeg" alt="Vista de inicio de sesión de la aplicación Android" width="300" style="max-width: 100%; height: auto;" />
</p>

Mapa catastral con los filtros de lotes y la acción para descargar el portafolio cuando todavía no hay datos locales.

<a id="figura-4-4"></a>

**Figura 4.4**

*Mapa catastral*

<p align="center">
  <img src="../assets/android-map.jpeg" alt="Vista del mapa catastral de la aplicación Android" width="300" style="max-width: 100%; height: auto;" />
</p>

Lista de los prospectos registrados por el agente (US-04).

<a id="figura-4-5"></a>

**Figura 4.5**

*Lista de prospectos (US-04)*

<p align="center">
  <img src="../assets/android-prospects-list.jpeg" alt="Lista de prospectos en la aplicación Android" width="300" style="max-width: 100%; height: auto;" />
</p>

Formulario con los datos del prospecto y el banner de «Modo sin conexión» (US-04).

<a id="figura-4-6"></a>

**Figura 4.6**

*Formulario de registro de prospecto (US-04)*

<p align="center">
  <img src="../assets/android-prospect-form.jpeg" alt="Formulario de registro de prospecto con banner de modo sin conexión" width="300" style="max-width: 100%; height: auto;" />
</p>

Mensaje de validación al intentar guardar un prospecto sin documento de identidad (US-04, escenario 2).

<a id="figura-4-7"></a>

**Figura 4.7**

*Validación del documento obligatorio (US-04)*

<p align="center">
  <img src="../assets/android-prospect-validation.jpeg" alt="Mensaje de validación del documento obligatorio" width="300" style="max-width: 100%; height: auto;" />
</p>

Lista de prospectos después de guardar el registro sin conexión (US-04, escenario 1).

<a id="figura-4-8"></a>

**Figura 4.8**

*Prospecto guardado sin conexión (US-04)*

<p align="center">
  <img src="../assets/android-prospect-offline.jpeg" alt="Prospecto guardado sin conexión en la lista" width="300" style="max-width: 100%; height: auto;" />
</p>

Preparación de la jornada: descarga del catálogo para trabajar sin conexión. En esa versión el agente aún no tenía proyectos asignados (0 proyectos y 0 lotes).

<a id="figura-4-9"></a>

**Figura 4.9**

*Preparación de la jornada*

<p align="center">
  <img src="../assets/android-sync-queue.jpeg" alt="Pantalla Preparando jornada con el catálogo de lotes vacío" width="300" style="max-width: 100%; height: auto;" />
</p>

Información de la sesión del agente y opción de cierre de sesión.

<a id="figura-4-10"></a>

**Figura 4.10**

*Perfil del agente*

<p align="center">
  <img src="../assets/android-profile.jpeg" alt="Vista del perfil del agente" width="300" style="max-width: 100%; height: auto;" />
</p>

##### 4.2.1.7. Services Documentation Evidence for Sprint Review

La documentación OpenAPI 3.1 de los Web Services se genera con springdoc-openapi 3.0.3 a partir de las anotaciones de los controladores y está publicada en Swagger UI del servicio desplegado: [inmonode-backend.onrender.com/swagger-ui/index.html](https://inmonode-backend.onrender.com/swagger-ui/index.html). En el Sprint 1 se documentaron el alta y la publicación de proyectos y lotes (US-51, US-52 y US-53), el catálogo público (US-15) y los servicios de soporte para la sincronización de prospectos y la disponibilidad del servicio. Los endpoints se invocan sobre la URL base `https://inmonode-backend.onrender.com`; los endpoints administrativos y de campo requieren un token JWT (`Authorization: Bearer <token>`), y `OpenApiConfiguration` declara el esquema `bearerAuth`. La [Tabla 4.14](#tabla-4-14) presenta las acciones implementadas.

<a id="tabla-4-14"></a>

**Tabla 4.14**

*Endpoints documentados con OpenAPI en el Sprint 1*

<div style="font-size: 12px; line-height: 1.45;">

| Verbo | Endpoint | Acción implementada | Parámetros | Response y explicación |
|:---|:---|:---|:---|:---|
| <span style="white-space: nowrap;">POST</span> | /<wbr>api/<wbr>v1/<wbr>catalog/<wbr>projects | Crear proyecto en borrador (US-51) | Token con rol CATALOG_ADMIN; `name`, `location`, `stages` y `financingRules` obligatorios; coordenadas e imagen de portada opcionales (ejemplo E). | 201 con `id`, `status=DRAFT`, etapas y reglas. El proyecto no se publica; datos incompletos o etapas inválidas producen 400. |
| <span style="white-space: nowrap;">POST</span> | /<wbr>api/<wbr>v1/<wbr>catalog/<wbr>projects/<wbr>{projectId}/<wbr>lots | Registrar lote no publicado (US-52) | Token CATALOG_ADMIN; `projectId` en la ruta; `code`, `stageName`, `area`, `price` y `polygon`; `front` y `depth` opcionales (ejemplo F). | 201 con `id`, `projectId`, `status=DRAFT` y geometría. La etapa debe pertenecer al proyecto, el precio y el área deben ser positivos y el polígono válido; un código duplicado produce 409. |
| <span style="white-space: nowrap;">GET</span> | /<wbr>api/<wbr>v1/<wbr>catalog/<wbr>projects/<wbr>{projectId}/<wbr>lots | Consultar inventario administrativo (soporte de US-52) | Token CATALOG_ADMIN; `projectId` en la ruta. | 200 con la lista de lotes, incluidos los DRAFT, para verificarlos antes de publicar. |
| <span style="white-space: nowrap;">PUT</span> | /<wbr>api/<wbr>v1/<wbr>catalog/<wbr>projects/<wbr>{projectId}/<wbr>publish | Publicar proyecto (prerrequisito de US-53) | Token CATALOG_ADMIN; `projectId`; sin body. | 200 con <code>status=<wbr>PUBLISHED</code>. Un proyecto sin lotes produce 422. |
| <span style="white-space: nowrap;">PUT</span> | /<wbr>api/<wbr>v1/<wbr>catalog/<wbr>lots/<wbr>{lotId}/<wbr>publish | Publicar lote (US-53) | Token CATALOG_ADMIN; `lotId`; sin body. | 200 con <code>status=<wbr>AVAILABLE</code> para un lote DRAFT válido. Si el proyecto no está publicado produce 422; repetir la operación no reinicia lotes BLOCKED, RESERVED ni SOLD. |
| <span style="white-space: nowrap;">GET</span> | /<wbr>api/<wbr>v1/<wbr>projects | Listar proyectos publicados (US-15) | Sin parámetros obligatorios; acceso público. | 200 con id, nombre, ubicación, miniatura, `priceRange`, `totalLots`, <code>availability<wbr>Percentage</code> y `soldOut` (ejemplo A). Puede devolver una lista vacía. |
| <span style="white-space: nowrap;">GET</span> | /<wbr>api/<wbr>v1/<wbr>projects/<wbr>{projectId} | Consultar detalle de proyecto (US-15) | `projectId` en la ruta; público para proyectos publicados y restringido a CATALOG_ADMIN para borradores. | 200 con estado, etapas y reglas financieras (por ejemplo, <code>status=<wbr>PUBLISHED</code>, etapas Norte y Sur, TEA 12 %). Un proyecto inexistente o un borrador no autorizado produce 404. |
| <span style="white-space: nowrap;">GET</span> | /<wbr>api/<wbr>v1/<wbr>projects/<wbr>{projectId}/<wbr>lots | Consultar plano de lotes (US-52, US-15) | `projectId`; filtros opcionales `minArea`, `maxArea`, `minPrice`, `maxPrice`, `status` y viewport (`west`, `south`, `east`, `north` juntos). | 200 con GeoJSON de coordenadas [longitud, latitud], propiedades comerciales y estado (ejemplo B). Sin coincidencias devuelve `features=[]`; rangos inválidos, 400; proyecto no visible, 404. |
| <span style="white-space: nowrap;">GET</span> | /<wbr>api/<wbr>v1/<wbr>field-<wbr>sync/<wbr>portfolio | Descargar el portafolio para el cliente offline (dependencia de US-02) | Token con rol FIELD_AGENT; `If-None-Match` opcional. | 200 con proyectos, reglas y lotes en GeoJSON, y ETag en el header; 304 sin cuerpo cuando el ETag coincide; 401 sin token (Figura 4.25). |
| <span style="white-space: nowrap;">POST</span> | /<wbr>api/<wbr>v1/<wbr>field-<wbr>sync | Recibir prospectos y reservas desde campo (US-32; soporte de US-04 y, en el Sprint 3, de US-11 y US-12) | Token FIELD_AGENT y body JSON con hasta 500 prospectos y 200 reservas (ejemplos C y D). | 201 con <code>prospects<wbr>Synced</code> y el resultado por reserva: SYNCED, CONFLICT o DUPLICATE. Un payload inválido produce 400 sin guardar datos. |
| <span style="white-space: nowrap;">GET</span> | /health | Comprobar disponibilidad (transversal) | Sin autenticación. | 200 con <code>{"status":<wbr>"UP",<wbr>"services":<wbr>{"database":<wbr>"UP",<wbr>"api":<wbr>"UP"}}</code>; 503 si falla PostgreSQL. |

</div>

Los ejemplos A y B son respuestas reales obtenidas en el entorno local de validación con datos de prueba. Los ejemplos C a F son requests de referencia para invocar los endpoints de escritura.

**A. Response del catálogo de proyectos:**

```json
[{"id":1,"name":"Validación de etapas","location":"Lima - datos de prueba",
  "latitude":null,"longitude":null,"coverImageUrl":null,
  "priceRange":{"min":45000.00,"max":45000.00,"currency":"PEN"},
  "totalLots":1,"availabilityPercentage":0.00,"soldOut":false}]
```

**B. Response del plano de lotes:**

```json
{"type":"FeatureCollection","features":[{"type":"Feature","id":1,
  "geometry":{"type":"Polygon","coordinates":[[[-76.7,-12.5],[-76.69,-12.5],
    [-76.69,-12.49],[-76.7,-12.49],[-76.7,-12.5]]]},
  "properties":{"code":"N-01","area":120.00,"front":10.00,"depth":12.00,
    "price":45000.00,"currency":"PEN","status":"BLOCKED"}}]}
```

**C. Request de recepción de un prospecto.** `registeredAt` puede omitirse; el documento acepta de 8 a 12 caracteres alfanuméricos, el nombre hasta 150 y el teléfono hasta 20:

```json
{"prospects":[{"id":"11111111-1111-4111-8111-111111111111",
  "document":"12345678","fullName":"Ana Quispe",
  "phone":"+51 987654321","registeredAt":"2026-10-09T08:00:00Z"}],
 "reservations":[]}
```

**D. Registro de reserva dentro del body de sincronización.** Se añade al arreglo `reservations` del ejemplo C con el id de un lote disponible:

```json
{"id":"22222222-2222-4222-8222-222222222222","lotId":2,
 "prospectId":"11111111-1111-4111-8111-111111111111",
 "initialAmount":1500.00,"reservedAt":"2026-10-09T08:05:00Z"}
```

`id` y `prospectId` son UUID generados en el dispositivo; `lotId` y `reservedAt` son obligatorios e `initialAmount` debe ser positivo. Un reintento conserva el mismo UUID. Un resultado SYNCED incluye `reservationStatus` y `blockedUntil`; CONFLICT aporta `conflictReason`; y DUPLICATE informa `originalResult`.

**E. Request de alta de proyecto (US-51):**

```json
{
  "name": "Proyecto de prueba",
  "location": "Lima - datos de prueba",
  "stages": ["Norte", "Sur"],
  "financingRules": {
    "minDownPaymentPercentage": 20,
    "annualInterestRate": 12,
    "maxTermMonths": 120,
    "lateFeeRate": 1.5
  }
}
```

**F. Request de alta de lote (US-52):**

```json
{
  "code": "A-01",
  "stageName": "Norte",
  "area": 120,
  "front": 10,
  "depth": 12,
  "price": 45000,
  "polygon": [[[-76.7, -12.5], [-76.69, -12.5], [-76.69, -12.49], [-76.7, -12.49], [-76.7, -12.5]]]
}
```

En el dominio, DRAFT equivale a «Borrador» para un proyecto y a «No publicado» para un lote; AVAILABLE expresa un lote publicado y disponible para separación.

**Capturas de la documentación en Swagger UI.** Las figuras 4.11 a 4.25 muestran los contratos OpenAPI de alta y publicación del catálogo, las consultas públicas, la sincronización de campo y la disponibilidad del servicio.

Vista general de la documentación: InmoNode-Backend, versión 0.0.1-SNAPSHOT, especificación OAS 3.1 y los grupos de operaciones.

<a id="figura-4-11"></a>

**Figura 4.11**

*Vista general de la documentación OpenAPI*

<p align="center">
  <img src="../assets/swagger-overview.png" alt="Vista general de la documentación OpenAPI en Swagger UI" width="1000" style="max-width: 100%; height: auto;" />
</p>

`POST /api/v1/catalog/projects` con el ejemplo de request y la respuesta 201 documentada.

<a id="figura-4-12"></a>

**Figura 4.12**

*Contrato de alta de proyecto (US-51)*

<p align="center">
  <img src="../assets/swagger-project-create.png" alt="Contrato de alta de proyecto en Swagger UI" width="1000" style="max-width: 100%; height: auto;" />
</p>

`POST /api/v1/catalog/projects/{projectId}/lots` con los parámetros, los campos de ficha técnica y polígono, y la respuesta 201 documentada.

<a id="figura-4-13"></a>

**Figura 4.13**

*Contrato de alta de lote (US-52)*

<p align="center">
  <img src="../assets/swagger-lot-create.png" alt="Contrato de alta de lote en Swagger UI" width="1000" style="max-width: 100%; height: auto;" />
</p>

`PUT /api/v1/catalog/projects/{projectId}/publish` con la respuesta 200 documentada.

<a id="figura-4-14"></a>

**Figura 4.14**

*Contrato de publicación de proyecto (prerrequisito de US-53)*

<p align="center">
  <img src="../assets/swagger-project-publish.png" alt="Contrato de publicación de proyecto en Swagger UI" width="1000" style="max-width: 100%; height: auto;" />
</p>

`PUT /api/v1/catalog/lots/{lotId}/publish` con la descripción de la transición a AVAILABLE.

<a id="figura-4-15"></a>

**Figura 4.15**

*Contrato de publicación de lote (US-53)*

<p align="center">
  <img src="../assets/swagger-lot-publish.png" alt="Contrato de publicación de lote en Swagger UI" width="1000" style="max-width: 100%; height: auto;" />
</p>

`GET /api/v1/projects` con el esquema de `priceRange`, `totalLots`, `availabilityPercentage` y `soldOut`.

<a id="figura-4-16"></a>

**Figura 4.16**

*Contrato del catálogo público (US-15)*

<p align="center">
  <img src="../assets/swagger-projects.png" alt="Contrato del catálogo público en Swagger UI" width="1000" style="max-width: 100%; height: auto;" />
</p>

`GET /api/v1/projects/{projectId}/lots` con los filtros de área, precio, estado y viewport.

<a id="figura-4-17"></a>

**Figura 4.17**

*Contrato de consulta de lotes y filtros (US-52, US-15)*

<p align="center">
  <img src="../assets/swagger-lots.png" alt="Contrato de consulta de lotes y filtros en Swagger UI" width="1000" style="max-width: 100%; height: auto;" />
</p>

`GET /health` con las respuestas 200 y 503 documentadas.

<a id="figura-4-18"></a>

**Figura 4.18**

*Contrato de disponibilidad del servicio*

<p align="center">
  <img src="../assets/health.png" alt="Contrato de disponibilidad del servicio en Swagger UI" width="1000" style="max-width: 100%; height: auto;" />
</p>

Ejemplo de request del alta de proyecto y su respuesta documentada.

<a id="figura-4-19"></a>

**Figura 4.19**

*Ejemplo de request del alta de proyecto (US-51)*

<p align="center">
  <img src="../assets/swagger-project-validation.png" alt="Ejemplo de request del alta de proyecto en Swagger UI" width="1000" style="max-width: 100%; height: auto;" />
</p>

Ejemplo de alta de lote y descripción del rechazo 400 ante polígonos inválidos.

<a id="figura-4-20"></a>

**Figura 4.20**

*Validación de la geometría del lote (US-52)*

<p align="center">
  <img src="../assets/swagger-lot-validation.png" alt="Validación de la geometría del lote en Swagger UI" width="1000" style="max-width: 100%; height: auto;" />
</p>

Respuestas documentadas de la publicación de un lote.

<a id="figura-4-21"></a>

**Figura 4.21**

*Respuestas documentadas de la publicación de lote (US-53)*

<p align="center">
  <img src="../assets/swagger-publication-rejected.png" alt="Respuestas documentadas de la publicación de lote en Swagger UI" width="1000" style="max-width: 100%; height: auto;" />
</p>

`GET /api/v1/catalog/projects/{projectId}/lots` marcado con el candado de seguridad `bearerAuth` y su respuesta 200 documentada.

<a id="figura-4-22"></a>

**Figura 4.22**

*Contrato de consulta administrativa protegida (US-51, US-52, US-53)*

<p align="center">
  <img src="../assets/swagger-catalog-forbidden.png" alt="Contrato de consulta administrativa protegida en Swagger UI" width="1000" style="max-width: 100%; height: auto;" />
</p>

`POST /api/v1/field-sync` con ejemplos de `prospects` y `reservations` y la respuesta 201 documentada.

<a id="figura-4-23"></a>

**Figura 4.23**

*Contrato de recepción de registros de campo (soporte de US-04)*

<p align="center">
  <img src="../assets/swagger-field-sync.png" alt="Contrato de recepción de registros de campo en Swagger UI" width="1000" style="max-width: 100%; height: auto;" />
</p>

`GET /api/v1/field-sync/portfolio` con el ejemplo de proyectos, reglas y lotes; la descripción documenta el uso de ETag y la respuesta condicional 304.

<a id="figura-4-24"></a>

**Figura 4.24**

*Contrato de descarga del portafolio (US-02)*

<p align="center">
  <img src="../assets/swagger-portfolio.png" alt="Contrato de descarga del portafolio en Swagger UI" width="1000" style="max-width: 100%; height: auto;" />
</p>

Ejecución real en el servicio desplegado: `GET https://inmonode-backend.onrender.com/api/v1/field-sync/portfolio` sin token devuelve 401 con `code=UNAUTHORIZED` y el mensaje *Authentication is required or the token is invalid or expired*, lo que evidencia la protección por token del endpoint.

<a id="figura-4-25"></a>

**Figura 4.25**

*Rechazo por falta de token en el servicio desplegado*

<p align="center">
  <img src="../assets/swagger-portfolio-not-modified.png" alt="Respuesta 401 del portafolio sin token en el servicio desplegado" width="1000" style="max-width: 100%; height: auto;" />
</p>

La [Tabla 4.15](#tabla-4-15) lista los commits relacionados con la documentación de los servicios.

<a id="tabla-4-15"></a>

**Tabla 4.15**

*Commits relacionados con la documentación de los Web Services*

| Repository | Commit Id | Documentation change |
|:---|:---|:---|
| [InmoNode-Backend](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend) | [b3ce1f6](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/b3ce1f6da2e2567b40324ebc67507b928e96f8d5) | Anotaciones del listado, el detalle y el plano publicado en ProjectsController y ProjectLotsController. |
| [InmoNode-Backend](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend) | [211bdb0](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/211bdb05868ec0685e9ef9e3e6f676f6127f9f81) | Contrato y anotaciones de la recepción de registros en FieldRecordsController. |
| [InmoNode-Backend](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend) | [2b213d2](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/2b213d2f77c90f2effdfc55846625cf0e1bd2ff4) | RealEstateCatalogController con las operaciones de US-51, US-52 y US-53, health, actualización de field-sync y filtros, y configuración de la documentación. |

##### 4.2.1.8. Software Deployment Evidence for Sprint Review

En el Sprint 1 el equipo publicó la Landing Page en GitHub Pages y desplegó los Web Services en Render. Para el backend se creó el Web Service Docker en Render conectado a la rama `main` del repositorio, se configuró Auto-Deploy On Commit y se verificó el endpoint `/health`; además se preparó la imagen Docker local y el workflow de CI en GitHub Actions. La [Tabla 4.16](#tabla-4-16) resume los pasos realizados.

<a id="tabla-4-16"></a>

**Tabla 4.16**

*Pasos de despliegue del Sprint 1*

<div style="font-size: 12px; line-height: 1.45;">

| Producto | Paso | Proveedor y recurso | Configuración y automatización | Resultado verificado |
|:---|:---|:---|:---|:---|
| Landing Page | Publicar el sitio estático | GitHub Pages, repositorio InmoNode-Landing-Page | Versiones 1.0.0, 1.1.0 y 1.2.0 integradas mediante ramas `release/` el 2026-10-09 y el 2026-10-10. | Sitio público en [GitHub Pages](https://1acc0238-2620-13981-novacorp-inmonode.github.io/InmoNode-Landing-Page/). |
| Web Services | Construir la imagen local del backend | Docker Desktop (entorno local) | Imagen `inmonode-backend:0.0.1`, ID 20c1e8c55158, 622.72 MB. | Imagen disponible para pruebas locales (Figura 4.26). |
| Web Services | Configurar la integración continua | GitHub Actions, runner ubuntu-latest | `ci.yml` con Java 21, Maven verify, Docker/Testcontainers y artefactos de Surefire en cada pull request y push a `main` y `develop`, y ejecución manual. | Workflow versionado en el repositorio InmoNode-Backend. |
| Web Services | Publicar y verificar el backend | Render, Web Service Docker, plan Free, entorno Production | Rama `main`, commit cac4444, Auto-Deploy On Commit; Tomcat en el puerto 10000. | Deploy succeeded / Live el 2026-10-09 a las 04:47:24 (GMT-5) en 4 min 02 s; `GET /health` devuelve HTTP 200 con API y base de datos UP (figuras 4.27 a 4.31). |

</div>

Docker Desktop muestra la imagen `inmonode-backend:0.0.1` junto con las imágenes de soporte postgres:18, axllent/mailpit:v1.31.3, rustfs/rustfs:1.0.0, testcontainers/ryuk:0.14.0 y httpd:2.4-alpine.

<a id="figura-4-26"></a>

**Figura 4.26**

*Imagen local del backend en Docker Desktop*

<p align="center">
  <img src="../assets/docker-config.jpeg" alt="Imagen local del backend en Docker Desktop" width="1000" style="max-width: 100%; height: auto;" />
</p>

El panel de Render identifica InmoNode-Backend como Web Service Docker, plan Free, entorno Production, conectado al repositorio InmoNode-Backend, rama `main`, commit cac4444 y estado Live, con la URL pública [inmonode-backend.onrender.com](https://inmonode-backend.onrender.com). El historial incluye dos intentos fallidos y dos despliegues exitosos.

<a id="figura-4-27"></a>

**Figura 4.27**

*Servicio InmoNode-Backend publicado en Render*

<p align="center">
  <img src="../assets/render-service.jpeg" alt="Servicio Docker InmoNode-Backend publicado en Render" width="1000" style="max-width: 100%; height: auto;" />
</p>

La configuración del servicio tiene Auto-Deploy On Commit, de modo que cada integración en `main` dispara un nuevo despliegue; el despliegue de la Figura 4.29 se disparó manualmente desde el Dashboard.

<a id="figura-4-28"></a>

**Figura 4.28**

*Configuración de Auto-Deploy en Render*

<p align="center">
  <img src="../assets/render-service-config.jpeg" alt="Configuración de Auto-Deploy del servicio en Render" width="1000" style="max-width: 100%; height: auto;" />
</p>

El despliegue del 2026-10-09 a las 04:47:24 (GMT-5) terminó en 4 min 02 s con estado Deploy succeeded / Live a partir del commit cac4444 (merge del pull request #11 de `develop`). Los logs muestran Tomcat iniciado en el puerto 10000, el arranque de InmoNodeBackendApplication y el mensaje *Your service is live*.

<a id="figura-4-29"></a>

**Figura 4.29**

*Despliegue exitoso y logs de arranque en Render*

<p align="center">
  <img src="../assets/render-deploy-logs.jpeg" alt="Despliegue exitoso en Render y logs de arranque" width="1000" style="max-width: 100%; height: auto;" />
</p>

La vista Settings / Health Checks de Render permite configurar la ruta de comprobación automática del servicio; en la captura el campo Health Check Path aún no tiene valor, por lo que la comprobación de `/health` se realizó de forma manual (Figura 4.31).

<a id="figura-4-30"></a>

**Figura 4.30**

*Configuración de Health Checks en Render*

<p align="center">
  <img src="../assets/render-startup-logs.jpeg" alt="Configuración de Health Checks en Render" width="1000" style="max-width: 100%; height: auto;" />
</p>

Swagger UI ejecuta `GET https://inmonode-backend.onrender.com/health` y recibe HTTP 200 con `status=UP`, `services.api=UP`, `services.database=UP` y el mensaje *All services are available*.

<a id="figura-4-31"></a>

**Figura 4.31**

*Disponibilidad del backend desplegado en Render*

<p align="center">
  <img src="../assets/render-health.jpeg" alt="GET health ejecutado en Render con HTTP 200 y API y base de datos UP" width="1000" style="max-width: 100%; height: auto;" />
</p>

##### 4.2.1.9. Team Collaboration Insights during Sprint

La implementación del Sprint 1 se integró mediante ramas `feature/` y pull requests en cada repositorio. La [Tabla 4.17](#tabla-4-17) presenta los commits por integrante entre el 5 y el 9 de octubre de 2026 (GMT-5), excluyendo merges, en las revisiones indicadas.

<a id="tabla-4-17"></a>

**Tabla 4.17**

*Commits por integrante durante el Sprint 1*

| Repositorio y revisión | Integrante (autor Git) | Commits | Interpretación |
|:---|:---|:---:|:---|
| InmoNode-Backend, develop en 207b208 | Rocca Mariaca, Angel Mathias (AngelRocca) | 50 | Implementación de catálogo, prospectos y reservas en commits por funcionalidad; incluye soporte para historias de Sprints posteriores. |
| InmoNode-Backend, develop en 207b208 | Caisahuana Osores, Becker Junior (becker693) | 1 | Commit amplio con correcciones, pruebas, health y documentación OpenAPI. |
| InmoNode-Project-Report, feature/chapter-04 en 357f3ec | Caisahuana Osores, Becker Junior (becker693) | 6 | Estructura del capítulo IV, LACX y Sprint Backlog. |
| InmoNode-Project-Report, feature/chapter-04 en 357f3ec | Nuñez Soto, Andy Arturo (Arturo NS) | 1 | Configuración de la gestión del software y planificación inicial. |
| InmoNode-Project-Report, feature/chapter-04 en 357f3ec | Rocca Mariaca, Angel Mathias (AngelRocca) | 1 | Estructura inicial del capítulo IV. |

La implementación del backend se concentró en un integrante, mientras que la LACX asigna su liderazgo a Caisahuana Osores, Becker Junior. Como acción de mejora para el Sprint 2, las tareas de implementación se asignarán según la LACX y cada integrante trabajará en su propia rama `feature/`, de modo que el historial de cada repositorio refleje la participación de todo el equipo. La [Tabla 4.18](#tabla-4-18) resume las demás evidencias de colaboración.

<a id="tabla-4-18"></a>

**Tabla 4.18**

*Evidencias de colaboración del Sprint 1*

| Evidencia | Datos observados | Interpretación |
|:---|:---|:---|
| GitHub Pulse del backend (2 al 9 de octubre) | 11 pull requests fusionados, 0 abiertos, 2 autores y 52 commits excluyendo merges. | Integración continua de cambios mediante pull requests. |
| GitHub Pulse de la aplicación móvil (2 al 9 de octubre) | 5 pull requests fusionados, 2 autores y 202 commits excluyendo merges. | Desarrollo activo de la aplicación concentrado en dos autores. |
| GitHub Pulse de la Landing Page (3 al 10 de octubre) | 2 pull requests fusionados, 2 autores y 29 commits excluyendo merges. | Publicación de la Landing Page mediante ramas `feature/` y `release/`. |
| Tablero del Sprint 1 (2026-10-09) | 12 tareas en To Do y 11 en To Review. | Estado de las tareas al cierre de la captura. |

Las figuras 4.32 a 4.35 muestran los analíticos de colaboración de cada repositorio.

<a id="figura-4-32"></a>

**Figura 4.32**

*Actividad del repositorio InmoNode-Backend en GitHub Pulse*

<p align="center">
  <img src="../assets/Team-Collaboration-Insights-during-Sprint-Backend.png" alt="Actividad del backend en GitHub Pulse" width="1000" style="max-width: 100%; height: auto;" />
</p>

<a id="figura-4-33"></a>

**Figura 4.33**

*Actividad del repositorio InmoNode-Mobile en GitHub Pulse*

<p align="center">
  <img src="../assets/Team-Collaboration-Insights-during-Sprint-Mobile.png" alt="Actividad de colaboración en InmoNode-Mobile durante el Sprint" width="1000" style="max-width: 100%; height: auto;" />
</p>

<a id="figura-4-34"></a>

**Figura 4.34**

*Contribuciones al repositorio InmoNode-Project-Report*

<p align="center">
  <img src="../assets/Team-Collaboration-Insights-during-Sprint-Report.png" alt="Contribuciones de los integrantes al repositorio del informe" width="1000" style="max-width: 100%; height: auto;" />
</p>

<a id="figura-4-35"></a>

**Figura 4.35**

*Actividad del repositorio InmoNode-Landing-Page en GitHub Pulse*

<p align="center">
  <img src="../assets/Team-Collaboration-Insights-during-Sprint-Landing.png" alt="Actividad de colaboración en InmoNode-Landing-Page durante el Sprint" width="1000" style="max-width: 100%; height: auto;" />
</p>

#### 4.2.2. Sprint 2

El Sprint 2 lleva a la aplicación Flutter de InmoNode, para Android y Web, el autoservicio del comprador e inversionista y el back-office del catálogo: registro de cuenta, exploración de proyectos, simulación de financiamiento y alta y publicación de proyectos y lotes. Su valor es que el comprador evalúe una compra sin contactar a un agente y que el back-office administre la oferta desde una interfaz gráfica, sobre los Web Services ya desplegados en Render.

##### 4.2.2.1. Sprint Planning 2

En el Sprint Planning 2 el equipo seleccionó del Product Backlog ([Tabla 2.63](Chapter-02.md#tabla-2-63)) seis historias que suman 23 Story Points: US-51, US-52, US-53, US-15, US-17 y US-14. El Sprint se desarrolla en el repositorio [InmoNode-Flutter](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter), que consume los Web Services desplegados en `https://inmonode-backend.onrender.com/api/v1`. US-51, US-52, US-53 y US-15 continúan desde el Sprint 1: sus Web Services se entregaron, pero los formularios del back-office y las tarjetas del catálogo quedaron en To Do ([Tabla 4.8](#tabla-4-8)). US-14 y US-17 se incorporan porque el registro de cuenta habilita el acceso del comprador y los Web Services ya exponen el registro, la verificación de correo, el inicio de sesión y la simulación de financiamiento. Como el curso comprende tres Sprints, las historias de campo de la aplicación Android, de US-03 a US-13 salvo US-04, se agrupan en el Sprint 3, que integrará y validará el código que el repositorio [InmoNode-Mobile](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile) ya contiene para ellas. Tras la reunión se creó el proyecto base (T24) y el avance de las historias comenzó el 2026-11-10. La [Tabla 4.19](#tabla-4-19) resume la reunión.

<a id="tabla-4-19"></a>

**Tabla 4.19**

*Resumen del Sprint Planning 2*

| Campo | Contenido |
|:---|:---|
| **Sprint #** | Sprint 2 |
| **Sprint Planning Background** | |
| Date | 2026-11-09 |
| Time | 08:00 PM |
| Location | Reunión virtual |
| Prepared By | Perez Encarnacion, Breithner Rodolfo |
| Attendees (to planning meeting) | Caisahuana Osores, Becker Junior / Capillo Lema, Mía Valentina / Nuñez Soto, Andy Arturo / Rocca Mariaca, Angel Mathias |
| Sprint 1 Review Summary | Se presentaron los Web Services del catálogo, que permiten dar de alta proyectos con etapas, registrar lotes con polígono catastral, publicarlos y consultarlos en el catálogo público (US-51, US-52, US-53 y US-15). Están desplegados en Render, documentados con OpenAPI y verificados con 63 casos de prueba sin fallos. También se presentaron la Landing Page publicada en GitHub Pages (US-P01) y el registro offline de prospectos en Android (US-04), ejecutado en un dispositivo físico. El repositorio InmoNode-Mobile incorporó además, fuera del alcance del Sprint y sin validación en el dispositivo, el código del resto del flujo de campo: mapa catastral, separación offline, captura y OCR del voucher, cola de sincronización, resolución de conflictos y vista previa del contrato. Quedaron pendientes las interfaces del back-office y del catálogo (T01, T04, T07 y T13), la aceptación automatizada BDD (T19) y la suite de integración con Testcontainers. |
| Sprint 1 Retrospective Summary | La integración mediante ramas `feature/` y pull requests permitió publicar la Landing Page y los Web Services dentro del Sprint. Como aspectos por mejorar, la implementación del backend se concentró en un integrante (50 de 51 commits) y las tareas de interfaz web no se iniciaron. Para el Sprint 2 se acordó asignar las tareas según la LACX, trabajar cada historia en su propia rama `feature/US-<id>-<descripción>` y concentrar la interfaz del comprador y del back-office en una sola aplicación Flutter. |
| **Sprint Goal & User Stories** | US-51, US-52, US-53, US-15, US-17 y US-14 |
| Sprint 2 Goal | *Our focus is on* bringing the buyer self-service and the catalog back-office to the InmoNode Flutter application for Android and Web, on top of the Web Services deployed on Render. *We believe it delivers* an account from which buyers and investors explore published projects and simulate the financing of a lot without contacting a sales agent, and a graphical interface for catalog administrators to register and publish projects and lots. *This will be confirmed when* a buyer creates and verifies an account, signs in, browses the published projects and obtains the payment schedule of an available lot, and a catalog administrator registers a project with its lots and publishes it so that it appears in the buyer catalog, both on Android and in Chrome against the deployed backend. |
| Sprint 2 Velocity | 23 Story Points |
| Sum of Story Points | 23 Story Points (3 + 5 + 2 + 3 + 5 + 5) |

##### 4.2.2.2. Aspect Leaders and Collaborators

La Leadership-and-Collaboration Matrix (LACX) del Sprint 2 considera cinco aspectos de la aplicación Flutter y de su entrega:
- la base de la aplicación, con la cuenta y la sesión del usuario (US-14);
- el autoservicio del comprador, con la exploración del catálogo y la simulación de financiamiento (US-15 y US-17);
- el back-office del catálogo, para el alta y la publicación de proyectos y lotes (US-51, US-52 y US-53);
- el testing;
- el deployment.

Según lo acordado en la retrospectiva del Sprint 1, cada integrante lidera un aspecto y todos participan en la aplicación Flutter. La [Tabla 4.20](#tabla-4-20) indica el líder (L), que coordina contratos, revisión y entrega del aspecto, y los colaboradores (C).

<a id="tabla-4-20"></a>

**Tabla 4.20**

*Leadership-and-Collaboration Matrix del Sprint 2*

<div style="font-size: 11px; line-height: 1.45;">

| Team Member | GitHub Username | Flutter App Base & IAM | Buyer Self-Service | Catalog Back-office | Testing | Deployment |
|:---|:---|:---:|:---:|:---:|:---:|:---:|
| Caisahuana Osores, Becker Junior | <span style="white-space: nowrap;">becker693</span> | C | L | C | C | C |
| Capillo Lema, Mía Valentina | <span style="white-space: nowrap;">MiaCL-5</span> | C | C | C | L | C |
| Nuñez Soto, Andy Arturo | <span style="white-space: nowrap;">arturo-ns</span> | C | C | C | C | L |
| Perez Encarnacion, Breithner Rodolfo | <span style="white-space: nowrap;">Breithner1</span> | C | C | L | C | C |
| Rocca Mariaca, Angel Mathias | <span style="white-space: nowrap;">MRMpro13</span> | L | C | C | C | C |

</div>

Las tareas del Sprint Backlog ([Tabla 4.21](#tabla-4-21)) se asignan según esta matriz. El líder de cada aspecto asume sus tareas principales, y los colaboradores figuran entre paréntesis en la columna Assigned To:
- **Angel Rocca** configura la base de la aplicación y el registro, la verificación, el inicio de sesión y la navegación por rol (T24 a T27).
- **Becker Caisahuana** integra el catálogo publicado y la simulación de financiamiento con los Web Services (T29, T30 y T32). Además, conserva las tareas de los Web Services que consume el Sprint: la suite de integración con Testcontainers (T43) y la documentación OpenAPI (T44).
- **Breithner Perez** construye los formularios del back-office del catálogo (T35, T37, T38 y T40).
- **Mía Capillo** conduce las pruebas de cada historia y la aceptación automatizada BDD (T28, T31, T34, T36, T39 y T42).
- **Andy Nuñez** construye el simulador y el cronograma de cuotas (T33), valida la publicación en el catálogo del comprador (T41) y entrega la aplicación en Vercel y como APK (T45 y T46).

La carga resultante es de 24 horas para Angel Rocca, 26 para Becker Caisahuana y Breithner Perez, 28 para Mía Capillo y 22 para Andy Nuñez, con un total de 126 horas.

##### 4.2.2.3. Sprint Backlog 2

El objetivo del Sprint 2 es llevar a la aplicación Flutter el autoservicio del comprador e inversionista, con el registro de cuenta, la exploración del catálogo y la simulación de financiamiento, y el back-office del catálogo, con el alta y la publicación de proyectos y lotes. El Sprint Backlog descompone las seis historias en 23 tareas, numeradas de T24 a T46 a continuación de las del Sprint 1 y estimadas entre 4 y 8 horas, con un total de 126 horas. Las tareas de interfaz de US-51, US-52, US-53 y US-15 reemplazan a T01, T04, T07 y T13 del Sprint 1, que quedaron en To Do, y T42 continúa la aceptación automatizada BDD de T19. Según lo acordado en la retrospectiva, la carga se reparte entre 22 y 28 horas por integrante y todos participan en la aplicación Flutter.

El tablero está disponible en [Trello: NovaCorp-InmoNode Sprint 2](https://trello.com/b/ypAZHG4h/novacorp-inmonode-sprint-2) y la [Figura 4.36](#figura-4-36) muestra su estado al cierre del Sprint, el 2026-11-12.

<a id="figura-4-36"></a>

**Figura 4.36**

*Tablero del Sprint 2 en Trello al 2026-11-12*

<p align="center">
<img src="../assets/sprint2.jpg" alt="Tablero del Sprint 2 en Trello con las columnas Sprint Info, To Do, In Process, To Review y Done" width="1000" style="max-width: 100%; height: auto;"/>
</p>

El tablero contiene el objetivo y la Definition of Done, las seis historias con sus criterios de aceptación y las 23 tareas con su descripción, estimación y responsable. A la fecha de la captura las 23 tareas se encuentran en Done, y la tarjeta del objetivo y las seis historias están marcadas como completas, cada historia con sus dos criterios de aceptación cumplidos (2/2). La [Tabla 4.21](#tabla-4-21) presenta el estado de cada tarea según la evidencia disponible. Por eso, aunque el tablero muestra T46 en Done, la tabla distingue publicación de recepción: el APK se publicó en Firebase App Distribution, pero no hay evidencia de que un tester lo recibiera ([sección 4.2.2.8](#4228-software-deployment-evidence-for-sprint-review)).

<a id="tabla-4-21"></a>

**Tabla 4.21**

*Sprint Backlog 2*

<div style="font-size: 11px; line-height: 1.45;">

| User Story | Work-Item / Task | Description | Estimation (Hours) | Assigned To | Status |
|:---|:---|:---|:---:|:---|:---|
| **Sprint #** | **Sprint 2** | | | | |
| Transversal: Flutter App | T24 Configurar proyecto base Flutter | Crear el proyecto para Android y Web, la estructura de features por bounded context, el tema InmoNode, la inyección de dependencias con get_it y la URL base de los Web Services. | 6 | Angel Rocca | Done |
| US-14 Registro de cuenta de usuario web | T25 Construir formulario de registro | Capturar correo y contraseña de al menos 8 caracteres; validar los campos y, ante un correo ya registrado, mostrar el rechazo con el acceso a la recuperación de contraseña. | 6 | Angel Rocca | Done |
| US-14 Registro de cuenta de usuario web | T26 Integrar registro, verificación e inicio de sesión | Consumir POST /auth/register, /auth/verify-email y /auth/login; leer el token de la ruta /verify-email en Web y conservar el JWT y el refresh token de la sesión. | 8 | Angel Rocca (colabora Becker Caisahuana) | Done |
| US-14 Registro de cuenta de usuario web | T27 Implementar navegación por rol | Dirigir el rol BUYER a Proyectos y Simulador y el rol CATALOG_ADMIN al Catálogo del back-office; cerrar sesión con POST /auth/logout. | 4 | Angel Rocca (colabora Breithner Perez) | Done |
| US-14 Registro de cuenta de usuario web | T28 Probar registro y sesión | Probar los casos de uso y el ViewModel con flutter_test; validar la cuenta en estado Inactivo, el rechazo de correo duplicado y la activación con el enlace. | 4 | Mía Capillo (colabora Angel Rocca) | Done |
| US-15 Exploración del catálogo de proyectos inmobiliarios | T29 Integrar catálogo publicado | Implementar Project, Lot y ProjectRepository; consumir GET /projects, /projects/{projectId} y /projects/{projectId}/lots con sus DTOs y mappers. | 6 | Becker Caisahuana | Done |
| US-15 Exploración del catálogo de proyectos inmobiliarios | T30 Construir tarjetas y detalle de proyecto | Mostrar miniatura, rango de precios y porcentaje de disponibilidad; mantener visibles los proyectos vendidos con la etiqueta Vendido Totalmente (Sold Out). | 6 | Becker Caisahuana (colabora Breithner Perez) | Done |
| US-15 Exploración del catálogo de proyectos inmobiliarios | T31 Validar exploración del catálogo | Probar las tarjetas con y sin stock mediante pruebas de widgets y validar el catálogo contra los Web Services desplegados en Android y Chrome. | 4 | Mía Capillo (colabora Becker Caisahuana) | Done |
| US-17 Simulación de financiamiento autónoma | T32 Integrar simulación de financiamiento | Implementar Quotation e Installment; consumir POST /lots/{lotId}/quotations con el rol BUYER y presentar las respuestas 400 VALIDATION_ERROR, con la cuota inicial mínima, y 409 LOT_CONFLICT. | 6 | Becker Caisahuana (colabora Andy Nuñez) | Done |
| US-17 Simulación de financiamiento autónoma | T33 Construir simulador y cronograma | Capturar cuota inicial y plazo desde el lote; mostrar cuota mensual, tasa anual, intereses, total a pagar, vigencia y el cronograma de cuotas. | 8 | Andy Nuñez (colabora Angel Rocca) | Done |
| US-17 Simulación de financiamiento autónoma | T34 Validar simulación y cuota inicial mínima | Probar el ViewModel del simulador; validar el cronograma con la tasa del proyecto y el rechazo de una cuota inicial inferior al mínimo. | 4 | Mía Capillo (colabora Andy Nuñez) | Done |
| US-51 Alta de proyecto inmobiliario | T35 Construir formulario de alta de proyecto | Capturar nombre, ubicación y etapas; consumir POST /catalog/projects, señalar el campo faltante y mostrar el proyecto creado en Borrador. | 6 | Breithner Perez | Done |
| US-51 Alta de proyecto inmobiliario | T36 Validar alta y rechazo de proyecto | Probar el formulario y su ViewModel; validar el alta en DRAFT y el rechazo cuando se omite la ubicación. | 4 | Mía Capillo (colabora Breithner Perez) | Done |
| US-52 Alta de lote con ficha técnica y polígono catastral | T37 Construir formulario de ficha técnica | Capturar código, etapa, área, frente, fondo y precio base; consumir POST y GET /catalog/projects/{projectId}/lots y listar los lotes del proyecto. | 6 | Breithner Perez | Done |
| US-52 Alta de lote con ficha técnica y polígono catastral | T38 Capturar polígono catastral | Registrar los vértices del polígono, verificar que la figura esté cerrada y mostrar los errores de geometría que devuelven los Web Services. | 8 | Breithner Perez (colabora Becker Caisahuana) | Done |
| US-52 Alta de lote con ficha técnica y polígono catastral | T39 Validar registro de lote | Probar la ficha y el polígono; validar el lote No publicado y el rechazo de un polígono inválido, de un código duplicado y de una etapa ajena. | 4 | Mía Capillo (colabora Breithner Perez) | Done |
| US-53 Publicación de lote al catálogo | T40 Construir flujo de publicación | Confirmar la publicación del proyecto y de cada lote con PUT /catalog/projects/{projectId}/publish y /catalog/lots/{lotId}/publish; indicar el dato faltante. | 6 | Breithner Perez | Done |
| US-53 Publicación de lote al catálogo | T41 Validar publicación en el catálogo del comprador | Comprobar en Android y Chrome que el lote publicado aparece como disponible en el catálogo (US-15) y que un lote incompleto no se publica. | 4 | Andy Nuñez (colabora Breithner Perez) | Done |
| Transversal: Testing | T42 Completar aceptación automatizada BDD | Implementar los archivos .feature, los Steps y el runner de las seis historias, continuando T19; ejecutar y adjuntar resultados. | 8 | Mía Capillo (colabora el equipo) | Done |
| Transversal: Testing | T43 Ejecutar suite de integración con Testcontainers | Ejecutar en CI las pruebas de integración de los Web Services que consume el Sprint con PostgreSQL en Testcontainers y registrar los resultados. | 4 | Becker Caisahuana (colabora Mía Capillo) | Done |
| Transversal: Documentation | T44 Revisar y capturar OpenAPI de IAM y cotizaciones | Verificar esquemas, roles y respuestas de /auth y /lots/{lotId}/quotations; capturar Swagger. | 4 | Becker Caisahuana | Done |
| Transversal: Deployment | T45 Publicar Flutter Web en Vercel | Desplegar build/web; registrar su origen en CORS_ALLOWED_ORIGINS y su ruta /verify-email en VERIFICATION_URL de Render; comprobar el acceso público. | 6 | Andy Nuñez (colabora Becker Caisahuana) | Done |
| Transversal: Deployment | T46 Distribuir APK y demostrar flujos | Generar el APK con flutter build apk, distribuirlo con Firebase App Distribution, registrar versión y dispositivo y demostrar los flujos del comprador y del back-office. | 4 | Andy Nuñez (colabora Angel Rocca) | APK 0.2.0 (2) publicado; recepción no acreditada |

</div>

##### 4.2.2.4. Development Evidence for Sprint Review

Durante el Sprint 2 se implementaron en el backend la recuperación de contraseña, la emisión del certificado de no adeudo, la admisión de Flutter Web en CORS y la documentación OpenAPI de las operaciones de autenticación, cotización y consulta pública del catálogo. En la aplicación se implementaron el flujo de cuenta de comprador, el catálogo de proyectos y lotes, el simulador de financiamiento y la publicación administrativa de proyectos y lotes, junto con la automatización de pruebas de aceptación y el despliegue de versiones. Esta sección relaciona los commits de cada producto con las ramas y los pull requests del Sprint.

**Backend**

La revisión del backend corresponde a la rama `main` en el commit [c763c8b](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/c763c8b), que integra `develop`. Los pull requests integrados en el Sprint son [#15](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/15), para la recuperación de contraseña mediante un enlace enviado por correo; [#12](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/12), para la emisión del certificado de no adeudo, que adelanta el backend de US-26, planificada en el Sprint 3, y queda fuera del Sprint Backlog 2; [#13](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/13), para la admisión de orígenes de Flutter Web en CORS; [#17](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/17) (T43), para las pruebas de los servicios web de administración del catálogo contra PostgreSQL; y [#18](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/18) (T44) y [#19](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/19), para la documentación OpenAPI de autenticación, cotizaciones y lecturas públicas del catálogo. Los pull requests [#14](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/14), [#16](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/16) y [#20](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/20) incorporan los cambios de la rama `develop`. La [Tabla 4.22](#tabla-4-22) lista los commits de implementación.

<a id="tabla-4-22"></a>

**Tabla 4.22**

*Commits de implementación del backend en el Sprint 2*

<div style="font-size: 11px; line-height: 1.45;">

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|:---|:---|:---|:---|:---|:---|
| <span style="white-space: nowrap;">InmoNode-Backend</span> | fix/cors-flutter-web → develop | <span style="white-space: nowrap;">[af92522](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/af92522af7f4c1a5447b71d17009722fd0b60a7e)</span> | fix(security): admit Flutter Web origins in CORS | — | <span style="white-space: nowrap;">2026-11-10</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | feature/NO-DEBT-CERTIFICATE → develop | <span style="white-space: nowrap;">[6ff06b8](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/6ff06b8cf0ba8cd04cab8be184ec4328f521dea5)</span> | feat(financial): issue the no-debt certificate of a paid-off account statement | — | <span style="white-space: nowrap;">2026-11-10</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | feature/NO-DEBT-CERTIFICATE → develop | <span style="white-space: nowrap;">[1dbba29](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/1dbba290a2b557a1a2227051be2d6320984b4216)</span> | Merge pull request #12 from 1ACC0238-2620-13981-NovaCorp-InmoNode/feature/NO-DEBT-CERTIFICATE | feat(financial): issue the no-debt certificate of a paid-off account statement | <span style="white-space: nowrap;">2026-11-10</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | fix/cors-flutter-web → develop | <span style="white-space: nowrap;">[3e23fa4](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/3e23fa4e6c4d748a386ac5fe9714a8dc13059c09)</span> | Merge pull request #13 from 1ACC0238-2620-13981-NovaCorp-InmoNode/fix/cors-flutter-web | fix(security): admit Flutter Web origins in CORS | <span style="white-space: nowrap;">2026-11-10</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | develop → main | <span style="white-space: nowrap;">[e612ea1](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/e612ea1d93fd416303d27b13675b8bf208075dae)</span> | Merge pull request #14 from 1ACC0238-2620-13981-NovaCorp-InmoNode/develop | Develop | <span style="white-space: nowrap;">2026-11-10</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | feature/PASSWORD-RECOVERY → develop | <span style="white-space: nowrap;">[ec185eb](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/ec185ebbfd1ab3b2e872be078e1576ec2c869090)</span> | feat(iam): reset a forgotten password through an emailed link | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | feature/PASSWORD-RECOVERY → develop | <span style="white-space: nowrap;">[ed2a5bc](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/ed2a5bc4aea24779f8ede1d89d0815fefa4383ac)</span> | docs(iam): document the 204 answers of the auth endpoints | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | feature/PASSWORD-RECOVERY → develop | <span style="white-space: nowrap;">[89b48c3](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/89b48c3ec2a690325a7636f5d71bdb65190cb208)</span> | Merge pull request #15 from 1ACC0238-2620-13981-NovaCorp-InmoNode/feature/PASSWORD-RECOVERY | Feature/password recovery | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | develop → main | <span style="white-space: nowrap;">[e2aafaf](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/e2aafaf0e34ea4395cef51aafd049e1fcafc381d)</span> | Merge pull request #16 from 1ACC0238-2620-13981-NovaCorp-InmoNode/develop | Develop | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | test/T43-catalog-administration-integration → develop | <span style="white-space: nowrap;">[b3ded28](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/b3ded28c7f6ce17308f0ab8cb084cba05933a352)</span> | test(catalog): cover the catalog back-office web services against PostgreSQL | Registers projects with stages and their lots, rejects crossing polygons, repeated codes and foreign stages, enforces the publication order and checks that a published lot reaches the buyer catalog. | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | test/T43-catalog-administration-integration → develop | <span style="white-space: nowrap;">[58fc5e4](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/58fc5e46e243d5f122ec7a3e774aa5ba1bef0243)</span> | Merge pull request #17 from 1ACC0238-2620-13981-NovaCorp-InmoNode/test/T43-catalog-administration-integration | T43: integration tests for the catalog back-office web services | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | docs/T44-openapi-iam-quotations → develop | <span style="white-space: nowrap;">[2586436](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/2586436869d9bbe931b9e6f2e1885f3b8dbc88cd)</span> | docs(api): document the answers and access of the auth and quotation operations | The auth operations are public, so they no longer show the bearer lock. Register and the quotation simulation document 201 instead of an inferred 200, every operation documents its body schema and its error codes, and password recovery is labeled US-14 instead of US-52. | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | docs/T44-openapi-iam-quotations → develop | <span style="white-space: nowrap;">[889ef84](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/889ef84e1cdb3af5fff4311e4925736ae5fd64fc)</span> | test(api): check the OpenAPI contract of the auth and quotation operations | — | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | docs/T44-openapi-iam-quotations → develop | <span style="white-space: nowrap;">[aeaaa79](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/aeaaa79059fe427eff74fba48b5bbde5c9af7e9a)</span> | Merge pull request #18 from 1ACC0238-2620-13981-NovaCorp-InmoNode/docs/T44-openapi-iam-quotations | T44: document the answers and access of the auth and quotation operations | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | docs/openapi-public-catalog → develop | <span style="white-space: nowrap;">[cd29852](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/cd29852e274416a85c211e2cebde037bcd2d31b0)</span> | docs(api): document the catalog reads as public instead of token-only | GET /api/v1/projects inherited the global bearerAuth requirement, so Swagger UI showed it as protected although anyone can call it. It now declares no security. | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | docs/openapi-public-catalog → develop | <span style="white-space: nowrap;">[d152629](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/d152629219b9d0a91fe08db5a798b44ad5fcfa64)</span> | test(api): check the security of the catalog reads in the OpenAPI document | — | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | docs/openapi-public-catalog → develop | <span style="white-space: nowrap;">[4f99ecf](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/4f99ecf5e9730cc52917dcea2e1765e7b8b12796)</span> | Merge pull request #19 from 1ACC0238-2620-13981-NovaCorp-InmoNode/docs/openapi-public-catalog | Document the public catalog reads without the token requirement | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | develop → main | <span style="white-space: nowrap;">[c763c8b](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/c763c8b7a8580dee7f4f8a16bb3ce1f4d2c82022)</span> | Merge pull request #20 from 1ACC0238-2620-13981-NovaCorp-InmoNode/develop | Release the OpenAPI corrections and catalog integration tests to main | <span style="white-space: nowrap;">2026-11-12</span> |

</div>

La rama de cada commit corresponde al pull request que lo integró, según el historial de Git. La columna Commit Message Body reproduce el primer párrafo del cuerpo del commit; en los merges de GitHub es el título del pull request, y los commits sin cuerpo aparecen con (—). Las fechas son las de commit en GMT-5.

**Aplicación móvil y web (Flutter)**

La revisión de la aplicación corresponde a la rama `develop` del repositorio [InmoNode-Flutter](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter) en el commit [d7648a3](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/d7648a31b10fa2a124972d96a25f6c657e73364a). La aplicación se desarrolla en Flutter para Android y Web. El proyecto se inicializó el 9 de noviembre con la estructura base, el tema de InmoNode, las dependencias de red e inyección de dependencias, y los directorios de funcionalidades organizados por contexto acotado. La configuración permite además usar una URL de backend local durante el desarrollo.

Durante el Sprint se integraron los pull requests de las historias y tareas: [#1](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/pull/1) para la cuenta de comprador (US-14), [#2](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/pull/2) para el catálogo de proyectos (US-15), [#3](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/pull/3) para el simulador de financiamiento (US-17), [#4](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/pull/4) para el alta y la publicación de proyectos y lotes (US-51, US-52 y US-53), [#5](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/pull/5) para el despliegue (T45 y T46) y [#6](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/pull/6) para la aceptación automatizada BDD (T42).

El flujo de cuenta de comprador (US-14) comprende el registro con verificación de correo electrónico, el inicio de sesión, la conservación de la sesión, la navegación según el rol del usuario y la recuperación de contraseña, ofrecida tras un inicio de sesión fallido y mediante un enlace enviado por correo. El catálogo de proyectos y lotes publicados (US-15) permite explorar proyectos y lotes, mostrar el catálogo con y sin lotes disponibles, y abrir el simulador desde un lote disponible. El simulador de financiamiento (US-17) calcula el financiamiento de un lote según las reglas de su proyecto, incluido el pago inicial mínimo y el calendario de pagos, y da formato a tasas, fechas y montos.

El alta y la publicación administrativa de proyectos y lotes (US-51, US-52 y US-53) incorporan los formularios de registro de proyectos y lotes, la validación de polígonos de lote, la lista de borradores, las solicitudes al backend y los comandos de publicación. Cada acción muestra su respuesta junto a ella y en español, y la capa de administración se reorganizó para seguir la misma estructura del resto de la aplicación.

Las pruebas de aceptación se automatizaron a partir de los criterios de aceptación de las historias del Sprint 2. Se generan desde escenarios Gherkin con bdd_widget_test y se ejecutan sobre la aplicación real con servicios web en memoria. El flujo de integración continua ejecuta análisis, pruebas unitarias y de aceptación en cada pull request. Para el despliegue, la versión web se publica en Vercel con rutas que sirven la aplicación completa, y los builds de Android se firman con la llave de carga del equipo. La versión 0.2.0+2 corresponde a los builds del Sprint 2: su APK se publicó en Firebase App Distribution el 12 de noviembre de 2026, aunque el proyecto de Firebase no registra testers que lo hayan recibido, como detalla la [sección 4.2.2.8](#4228-software-deployment-evidence-for-sprint-review).

La planificación de la aplicación se documentó en el README el 10 de noviembre: las historias se repartieron entre el Sprint 2 y el Sprint 3, las restantes pasaron a Release 2 y el backlog del Sprint 2 se alineó con el alcance de Release 2. La [Tabla 4.23](#tabla-4-23) lista los commits de la aplicación.

<a id="tabla-4-23"></a>

**Tabla 4.23**

*Commits de implementación de la aplicación Flutter en el Sprint 2*

<div style="font-size: 11px; line-height: 1.45;">

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|:---|:---|:---|:---|:---|:---|
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | develop | <span style="white-space: nowrap;">[1dc46c3](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/1dc46c3ef6693941b8002bb65494402cd25e2d05)</span> | Initial commit | — | <span style="white-space: nowrap;">2026-11-09</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | develop | <span style="white-space: nowrap;">[b1d8460](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/b1d846078588161479f2fb874785324d30d1487e)</span> | chore: initialize Flutter project for android and web | — | <span style="white-space: nowrap;">2026-11-09</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | develop | <span style="white-space: nowrap;">[5af8024](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/5af8024e56e7201ff4ece32c365010c8441c6f51)</span> | chore: add base dependencies for networking and DI | — | <span style="white-space: nowrap;">2026-11-09</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | develop | <span style="white-space: nowrap;">[3f27551](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/3f27551022620b005d9b57b83c65ab7f7a5d052b)</span> | feat(core): add InmoNode theme, dependency injection and API constants | — | <span style="white-space: nowrap;">2026-11-09</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | develop | <span style="white-space: nowrap;">[e238455](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/e238455e433c1d58c07fcfd6746e13e0a2f1a18d)</span> | chore: scaffold feature directories by bounded context | — | <span style="white-space: nowrap;">2026-11-09</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | develop | <span style="white-space: nowrap;">[b2ddc7c](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/b2ddc7c9b38d587917762534fa0bc02b4becc128)</span> | docs: describe features, architecture and branching strategy | — | <span style="white-space: nowrap;">2026-11-09</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | develop | <span style="white-space: nowrap;">[d8ee68f](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/d8ee68f42d188ae09e97e0d7d421c89a67aca66d)</span> | docs(readme): plan Sprint 2 and move remaining stories to Release 2 | — | <span style="white-space: nowrap;">2026-11-10</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | develop | <span style="white-space: nowrap;">[ffcdbd7](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/ffcdbd7161103ce855c4285d5ccbac1467d9bbb5)</span> | docs(readme): plan every app story within Sprint 2 | — | <span style="white-space: nowrap;">2026-11-10</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | develop | <span style="white-space: nowrap;">[da03e76](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/da03e76648324f3e99880bd13af9e6066680062b)</span> | docs(readme): split the app stories between Sprints 2 and 3 | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | develop | <span style="white-space: nowrap;">[68fa848](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/68fa848107e4fad6e35e0f6139bb4ba9ed798ce1)</span> | docs(readme): align planning with Sprint Backlog 2 and the Release 2 scope | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-14-buyer-account → develop | <span style="white-space: nowrap;">[8f562a9](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/8f562a9cee1e829b1a32c2a1fd8ed36a26463c9b)</span> | feat(core): add API errors and an authorized HTTP client | AuthorizedClient sends the session's JWT, asks for Spanish error messages and renews the session once when the Web Services answer 401. Shared message banner, loading button and section placeholder widgets. | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-14-buyer-account → develop | <span style="white-space: nowrap;">[d503fdb](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/d503fdb2922beb4f2a67abecfc19ebc46fc63bc6)</span> | feat(iam): add account and session domain with auth use cases | Register, verify the email, resend the link, sign in, renew, restore and sign out. Refresh tokens are single-use, so concurrent renewals share one request. | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-14-buyer-account → develop | <span style="white-space: nowrap;">[d7ab641](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/d7ab6419ae3967d0ed4c3427eaa1c96e3a4ae2ac)</span> | feat(iam): consume auth web services and keep the session | Consume POST /auth/register, /verify-email, /resend-verification, /login, /refresh and /logout. The session is built from the JWT claims and kept with flutter_secure_storage. | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-14-buyer-account → develop | <span style="white-space: nowrap;">[40488e3](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/40488e397aec36af7ef9442a89181fa6e23fdc73)</span> | feat(iam): add sign-up, email verification and sign-in pages | Reject an already registered email with access to sign-in and password recovery, read the token of the /verify-email link and offer a new link to inactive accounts. | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-14-buyer-account → develop | <span style="white-space: nowrap;">[3ccef9a](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/3ccef9a50ca76302028b976b951c3db34a4948e7)</span> | feat(main): route each role to its navigation | BUYER gets Proyectos, Simulador and Perfil; CATALOG_ADMIN gets Catálogo and Perfil. Sections not yet integrated show a placeholder. Web uses path URLs so the verification link opens the app. | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-14-buyer-account → develop | <span style="white-space: nowrap;">[632f0d2](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/632f0d2d7b7d5d30e0128441d09669e6875223ea)</span> | test(iam): cover auth use cases, repository and view models | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-14-buyer-account → develop | <span style="white-space: nowrap;">[299af37](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/299af37ad3d3f7bab1dcda0d6c6721927d3a0adc)</span> | docs(readme): run web on port 5173 for email verification | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-14-buyer-account → develop | <span style="white-space: nowrap;">[82548f6](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/82548f6128b908be30e0558af415eaa8bb41f886)</span> | feat(iam): recover a forgotten password through an emailed link | "¿Olvidaste tu contraseña?" on sign-in and on the registered-email rejection now asks for the account email and calls POST /auth/forgot-password. The /reset-password?token= link of the email opens a form that sets the new password with POST /auth/reset-password, and an expired or used link offers to request a new one. | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-14-buyer-account → develop | <span style="white-space: nowrap;">[b5ed32a](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/b5ed32ae88c143df1e5efdd8e0c8296ed6cde556)</span> | test(iam): cover the password recovery flow | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-14-buyer-account → develop | <span style="white-space: nowrap;">[36a7840](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/36a784062a9cffdbd361cbcb0adf5d3f6aab1347)</span> | docs(readme): note the password reset link and its endpoints | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-14-buyer-account → develop | <span style="white-space: nowrap;">[490fd89](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/490fd89a88bd39397f020354e454850205ea8751)</span> | feat(iam): offer password recovery after a failed sign-in | Wrong credentials or an account locked by failed sign-ins show the recovery next to the error. For a locked account it says that a new password also unlocks it. | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-14-buyer-account → develop | <span style="white-space: nowrap;">[dc8fbfd](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/dc8fbfd5ea5a6bd6df931a9cb6fba7bee2fb7787)</span> | Merge pull request #1 from 1ACC0238-2620-13981-NovaCorp-InmoNode/feature/US-14-buyer-account | feat(iam): add buyer sign-up, email verification, password recovery and role navigation | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-15-project-catalog → develop | <span style="white-space: nowrap;">[4c81a96](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/4c81a9608c7e5446de8f66867b627c0e960fdca4)</span> | feat(core): format soles and allow a local backend URL | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-15-project-catalog → develop | <span style="white-space: nowrap;">[10b82e2](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/10b82e242f480f72c7db76f8bcbe8bbaa2246830)</span> | feat(catalog): explore published projects and their lots | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-15-project-catalog → develop | <span style="white-space: nowrap;">[514699e](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/514699e557f57fddb5a35afa06cccd8056097f7c)</span> | test(catalog): cover the catalog with and without stock | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-15-project-catalog → develop | <span style="white-space: nowrap;">[6b21c33](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/6b21c33f2cc66e33e86b6407c34152af72a9c25d)</span> | docs(readme): run the app against the local backend | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-15-project-catalog → develop | <span style="white-space: nowrap;">[03cfb03](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/03cfb03578aedbfe173ad56bc8c425c8c90326a9)</span> | Merge pull request #2 from 1ACC0238-2620-13981-NovaCorp-InmoNode/feature/US-15-project-catalog | feat(catalog): explore published projects with their financing terms and lots | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-17-financing-simulation → develop | <span style="white-space: nowrap;">[2e4a6b2](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/2e4a6b220a21978e852b740bc6cc0a391d43ed98)</span> | feat(core): format interest rates, dates and typed amounts | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-17-financing-simulation → develop | <span style="white-space: nowrap;">[8e46fd6](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/8e46fd64014ea1c7d5dc31f5c7a358043da16e16)</span> | feat(quotations): simulate the financing of a lot under its project's rules | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-17-financing-simulation → develop | <span style="white-space: nowrap;">[bd497af](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/bd497af6757b5f9f4aaf3ef361d40f52f7725afc)</span> | feat(catalog): open the simulator from an available lot | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-17-financing-simulation → develop | <span style="white-space: nowrap;">[bdecd56](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/bdecd56e32e30d9b6c0ff45b678e6901f8d56d69)</span> | test(quotations): cover the simulator, the minimum down payment and the schedule | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-17-financing-simulation → develop | <span style="white-space: nowrap;">[43b7dcc](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/43b7dccac1ca76b933e9de717c6813f44916b3a4)</span> | docs(readme): note the rates and dates in formatting | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-17-financing-simulation → develop | <span style="white-space: nowrap;">[bbf52c2](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/bbf52c2c4b749cb8593bfc23b0c0b5405879fc90)</span> | Merge pull request #3 from 1ACC0238-2620-13981-NovaCorp-InmoNode/feature/US-17-financing-simulation | feat(quotations): simulate the financing of an available lot | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-53-lot-publication → develop | <span style="white-space: nowrap;">[a45c9a5](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/a45c9a534e121a472c16a0eb39bd1a7225b46c74)</span> | feat(catalog_admin): define project registration contracts | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-53-lot-publication → develop | <span style="white-space: nowrap;">[5e12007](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/5e12007d601c70b9af9a491f9a1f1d26c2886cfc)</span> | feat(catalog_admin): connect project creation to backend | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-53-lot-publication → develop | <span style="white-space: nowrap;">[052203d](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/052203da7231045963db2ba6d8f4e9d253d1dab5)</span> | feat(catalog_admin): add project registration screen and test | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-53-lot-publication → develop | <span style="white-space: nowrap;">[fa34099](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/fa34099091be5db2487fd7e50e360db6b510b797)</span> | feat(catalog_admin): define lot registration contract and polygon validation | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-53-lot-publication → develop | <span style="white-space: nowrap;">[d0a24d9](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/d0a24d94e1cfd859e30d6a972a924d7f9525e1b6)</span> | feat(catalog_admin): send lot registration and list requests | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-53-lot-publication → develop | <span style="white-space: nowrap;">[45a586a](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/45a586a929538398271b9bdcb9e302d32c780130)</span> | feat(catalog_admin): add lot form and draft list | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-53-lot-publication → develop | <span style="white-space: nowrap;">[9e426b3](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/9e426b3a1bd1858497f887fafdb0363929df3288)</span> | feat(catalog_admin): define project and lot publication commands | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-53-lot-publication → develop | <span style="white-space: nowrap;">[bdb27fa](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/bdb27fadbd115a38f3e72fc6277f0be255829b80)</span> | feat(catalog_admin): call project and lot publication endpoints | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-53-lot-publication → develop | <span style="white-space: nowrap;">[b3d50a6](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/b3d50a6f63c6817aa454c49ff4a1a0e9b3589820)</span> | feat(catalog_admin): expose publication actions with coverage | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-53-lot-publication → develop | <span style="white-space: nowrap;">[390ce9d](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/390ce9d0fd0f8066c63a29cb3bf549dcd74f4791)</span> | docs(catalog_admin): describe project and lot publication flow | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-53-lot-publication → develop | <span style="white-space: nowrap;">[413a969](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/413a969b978777e482cb9436a9096faeb0da7a3a)</span> | test(quotations): accept disposed notifier error across Flutter versions | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-53-lot-publication → develop | <span style="white-space: nowrap;">[e1a8845](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/e1a8845708ba94994c7332903f2bc8c1c4392444)</span> | fix(catalog_admin): answer each action next to it and in Spanish | - Show errors and confirmations above the button that asked for them, with the error or info banner, instead of at the top of the list. - Check names, coordinates, financing rules, stages, prices and the polygon before sending them, naming the field to correct. - Read prices as soles, so 38,000 is no longer sent as 38. - Translate the rejections of the Web Services (duplicate lot code, crossed polygon, project without lots) instead of appending their English details. - Name project and lot statuses in Spanish. - Clear the project and lot forms after saving, keep the chosen stage and ignore a second tap while an action runs. | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-53-lot-publication → develop | <span style="white-space: nowrap;">[69ee0d6](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/69ee0d6820465b83ea72e22f87504a29f787f16f)</span> | test(catalog_admin): cover the catalog page, its checks and its messages | — | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-53-lot-publication → develop | <span style="white-space: nowrap;">[3ee1735](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/3ee1735ab527895213546d6e81aeb23684d5f463)</span> | refactor(catalog_admin): layer the back-office like the rest of the app | Split the catalog back-office into domain, application, infrastructure and presentation, following the structure described in the README: | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/US-53-lot-publication → develop | <span style="white-space: nowrap;">[761ce2f](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/761ce2fc4e859902c2af688217250d5c873c8480)</span> | Merge pull request #4 from 1ACC0238-2620-13981-NovaCorp-InmoNode/feature/US-53-lot-publication | feat(catalog_admin): create, register and publish projects and lots | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | chore/T45-T46-deploy → develop | <span style="white-space: nowrap;">[5b9647d](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/5b9647d94bc3d87c87955354194b68f39737a0f2)</span> | fix(android): let release builds reach the Web Services | The INTERNET permission was only declared in the debug and profile manifests, so a release APK could not call Render. | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | chore/T45-T46-deploy → develop | <span style="white-space: nowrap;">[8d914d8](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/8d914d8c56c80e127963111031f652874c9b01ec)</span> | build(android): sign release builds with the team upload keystore | android/key.properties points to the keystore; neither is committed. Without that file, release builds keep using the debug key. | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | chore/T45-T46-deploy → develop | <span style="white-space: nowrap;">[9ab1797](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/9ab1797939f723a0a7ae7dc3ca853bb707bb8241)</span> | build(web): serve the app on every Vercel route | Paths that are not files fall back to index.html, so the /verify-email and /reset-password links in the emails open the app. | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | chore/T45-T46-deploy → develop | <span style="white-space: nowrap;">[3615e0b](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/3615e0b50e6e17d69ae4b586ee31afd1fd518cf7)</span> | chore(release): set version 0.2.0+2 for the Sprint 2 builds | — | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | chore/T45-T46-deploy → develop | <span style="white-space: nowrap;">[32d1bb7](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/32d1bb7a4c8f2f3cb78eac77bef8f0785eb0420b)</span> | docs(readme): describe the Vercel and Firebase App Distribution deploys | — | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | chore/T45-T46-deploy → develop | <span style="white-space: nowrap;">[4dd67d1](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/4dd67d1738ed20408417766c0a56f6054070c254)</span> | Merge pull request #5 from 1ACC0238-2620-13981-NovaCorp-InmoNode/chore/T45-T46-deploy | chore(release): deploy Flutter Web to Vercel and the APK to Firebase App Distribution | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | test/T42-bdd-acceptance → develop | <span style="white-space: nowrap;">[ea13d49](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/ea13d49b39b0421cf5f527aa38b583cb0cbdeeb1)</span> | build(test): generate acceptance tests from Gherkin with bdd_widget_test | — | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | test/T42-bdd-acceptance → develop | <span style="white-space: nowrap;">[cf12ead](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/cf12ead26d7731605f9da264ffe3c62c8b7d0eb5)</span> | test(acceptance): add in-memory Web Services and drive the real app | — | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | test/T42-bdd-acceptance → develop | <span style="white-space: nowrap;">[09ddc93](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/09ddc936cf9b00b515243770b0c4a3fddafc4ce1)</span> | test(acceptance): automate the acceptance criteria of the Sprint 2 stories | — | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | test/T42-bdd-acceptance → develop | <span style="white-space: nowrap;">[3115007](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/3115007362be79eb705a374701d9e5841f28bb4f)</span> | ci: run analysis, unit and acceptance tests on pull requests | — | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | test/T42-bdd-acceptance → develop | <span style="white-space: nowrap;">[94bc473](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/94bc4737d8536e41394bad5549230b1348a5f5d1)</span> | docs(readme): describe the acceptance tests and the CI workflow | — | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | test/T42-bdd-acceptance → develop | <span style="white-space: nowrap;">[d7648a3](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/d7648a31b10fa2a124972d96a25f6c657e73364a)</span> | Merge pull request #6 from 1ACC0238-2620-13981-NovaCorp-InmoNode/test/T42-bdd-acceptance | T42: Automate the BDD acceptance tests of the Sprint 2 stories | <span style="white-space: nowrap;">2026-11-12</span> |

</div>

La rama de cada commit corresponde al pull request que lo integró; la configuración inicial y la planificación se registraron directamente en `develop`. La columna Commit Message Body reproduce el primer párrafo del cuerpo del commit; en los merges de GitHub es el título del pull request, y los commits sin cuerpo aparecen con (—). Las fechas son las de commit en GMT-5.

##### 4.2.2.5. Testing Suite Evidence for Sprint Review

En el Sprint 2 las pruebas automatizadas cubren dos niveles: la aplicación Flutter y los Web Services que esta consume.

**Aplicación Flutter.** En [InmoNode-Flutter](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/tree/d7648a31b10fa2a124972d96a25f6c657e73364a/test) se ejecutaron con Flutter 3.47.9 **196 pruebas sin fallos**:
- **182 pruebas unitarias y de widgets** con flutter_test. Reemplazan los Web Services con dobles escritos a mano y con el `MockClient` del paquete `http`.
- **14 casos de aceptación BDD (T42)**, escritos en Gherkin a partir de los criterios de aceptación de las seis historias. Los ejecuta el runner que genera bdd_widget_test. Cada escenario conduce la aplicación real, con sus pantallas, ViewModels y casos de uso, sobre Web Services en memoria.

El workflow `Flutter CI` de GitHub Actions corre en cada pull request: ejecuta el análisis estático y las pruebas unitarias y de aceptación, publica la tabla de escenarios en el resumen del job y adjunta los resultados como el artefacto `acceptance-results`. Su ejecución sobre el pull request [#6](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/actions/runs/43291773080) terminó sin fallos.

**Web Services.** En el backend (T43), el workflow `Backend CI` ejecuta la suite completa con PostgreSQL 18 en Testcontainers, que en el Sprint 1 no pudo ejecutarse por falta de Docker. Sobre `main`, la [ejecución 43293803355](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/actions/runs/43293803355) dio 442 pruebas sin fallos.

El back-office del catálogo (`/api/v1/catalog/**`) solo tenía una prueba de controlador sin base de datos (TS13). Por eso se agregó `CatalogAdministrationIntegrationTest`, con 12 casos contra PostgreSQL. La [ejecución sobre el pull request #17](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/actions/runs/43296002293) terminó con **454 pruebas: sin fallos ni errores y con 3 omitidas**. Las omitidas son las de `LocalPostgresFlowIntegrationTest` (TS08), que solo corren contra la base local de validación del Sprint 1. De esas pruebas, 66 de integración cubren los Web Services que consume el Sprint.

La [Tabla 4.24](#tabla-4-24) relaciona cada grupo de pruebas con su historia, las clases o archivos y el comportamiento comprobado; la numeración continúa la de la [Tabla 4.11](#tabla-4-11).

<a id="tabla-4-24"></a>

**Tabla 4.24**

*Pruebas automatizadas del Sprint 2*

<div style="font-size: 11px; line-height: 1.45;">

| Test Id | Type | User Story | Class and behavior | Test file | Result |
|:---|:---|:---|:---|:---|:---|
| <span style="white-space: nowrap;">TS14</span> | Unit | US-14 | Casos de uso de sesión: el inicio guarda la sesión, el cierre la limpia aunque falle la red y la restauración refresca un token vencido; el proveedor de tokens avisa cuando el refresh falla. | session_<wbr>use_<wbr>cases_<wbr>test.<wbr>dart, session_<wbr>token_<wbr>provider_<wbr>test.<wbr>dart | 12 + 6 casos aprobados. |
| <span style="white-space: nowrap;">TS15</span> | Unit | US-14 | AuthRepositoryImpl contra respuestas simuladas: cuenta Inactiva, 409 USER_CONFLICT, verificación y recuperación; claims del JWT; almacenamiento seguro de la sesión; AuthorizedClient agrega el Bearer y reintenta tras refrescar ante un 401. | auth_<wbr>repository_<wbr>impl_<wbr>test.<wbr>dart, jwt_<wbr>claims_<wbr>test.<wbr>dart, session_<wbr>repository_<wbr>impl_<wbr>test.<wbr>dart, authorized_<wbr>client_<wbr>test.<wbr>dart | 10 + 2 + 3 + 4 casos aprobados. |
| <span style="white-space: nowrap;">TS16</span> | Unit / Widget | US-14 | ViewModels de registro, verificación, inicio de sesión y recuperación; validación de correo y contraseña; lectura de los enlaces de correo; página de inicio de sesión. | auth_<wbr>view_<wbr>models_<wbr>test.<wbr>dart, auth_<wbr>validators_<wbr>test.<wbr>dart, email_<wbr>link_<wbr>test.<wbr>dart, login_<wbr>page_<wbr>test.<wbr>dart | 20 + 7 + 3 + 4 casos aprobados. |
| <span style="white-space: nowrap;">TS17</span> | Unit / Widget | US-15 | ProjectRepositoryImpl, ViewModels del catálogo, tarjetas con y sin stock (Vendido Totalmente), página de proyectos y formato de montos en soles. | project_<wbr>repository_<wbr>impl_<wbr>test.<wbr>dart, catalog_<wbr>view_<wbr>models_<wbr>test.<wbr>dart, project_<wbr>card_<wbr>test.<wbr>dart, projects_<wbr>page_<wbr>test.<wbr>dart, formats_<wbr>test.<wbr>dart | 5 + 6 + 4 + 7 + 6 casos aprobados. |
| <span style="white-space: nowrap;">TS18</span> | Unit / Widget | US-17 | Cuota inicial mínima del lote, QuotationRepositoryImpl con los rechazos del backend, ViewModels del simulador, panel de resultados y página del Simulador. | quotable_<wbr>lot_<wbr>test.<wbr>dart, quotation_<wbr>repository_<wbr>impl_<wbr>test.<wbr>dart, simulation_<wbr>view_<wbr>model_<wbr>test.<wbr>dart, simulator_<wbr>view_<wbr>model_<wbr>test.<wbr>dart, simulation_<wbr>panel_<wbr>test.<wbr>dart, simulator_<wbr>page_<wbr>test.<wbr>dart | 6 + 7 + 11 + 6 + 5 + 3 casos aprobados. |
| <span style="white-space: nowrap;">TS19</span> | Unit / Widget | US-51, US-52, US-53 | Polígono cerrado y sin cruces; casos de uso, repositorio con rechazos tipados, validación de campos, etiquetas en español, ViewModel y página del back-office. | lot_<wbr>boundary_<wbr>test.<wbr>dart, catalog_<wbr>admin_<wbr>use_<wbr>cases_<wbr>test.<wbr>dart, admin_<wbr>catalog_<wbr>repository_<wbr>impl_<wbr>test.<wbr>dart, admin_<wbr>catalog_<wbr>validators_<wbr>test.<wbr>dart, admin_<wbr>catalog_<wbr>labels_<wbr>test.<wbr>dart, admin_<wbr>catalog_<wbr>view_<wbr>model_<wbr>test.<wbr>dart, admin_<wbr>catalog_<wbr>page_<wbr>test.<wbr>dart | 4 + 3 + 7 + 10 + 4 + 7 + 10 casos aprobados. |
| <span style="white-space: nowrap;">TS20</span> | Acceptance (BDD) | US-14, US-15, US-17, US-51, US-52, US-53 | Doce escenarios Gherkin, que con los ejemplos de los Scenario Outline suman 14 casos, ejecutados sobre la aplicación real ([Tabla 4.25](#tabla-4-25)). | test/<wbr>acceptance/<wbr>us*.<wbr>feature | 14 casos aprobados. |
| <span style="white-space: nowrap;">TS21</span> | Integration | US-14 | Registro, verificación, inicio de sesión, rotación del refresh token, cierre de sesión, bloqueo y recuperación de contraseña por HTTP; reglas de acceso por rol y CORS; persistencia de los refresh tokens. | Auth<wbr>Controller<wbr>Integration<wbr>Test.<wbr>java, Web<wbr>Security<wbr>Configuration<wbr>Integration<wbr>Test.<wbr>java, Refresh<wbr>Token<wbr>Repository<wbr>Impl<wbr>Integration<wbr>Test.<wbr>java | 16 + 10 + 3 casos aprobados con PostgreSQL en Testcontainers. |
| <span style="white-space: nowrap;">TS22</span> | Integration | US-15 | Catálogo público con rango de precios y disponibilidad, proyectos vendidos visibles, borradores ocultos, lotes en GeoJSON y filtros; alta y publicación de proyectos e importación de lotes. | Project<wbr>Catalog<wbr>Integration<wbr>Test.<wbr>java, Projects<wbr>Controller<wbr>Integration<wbr>Test.<wbr>java, Project<wbr>Lots<wbr>Controller<wbr>Integration<wbr>Test.<wbr>java | 8 + 6 + 4 casos aprobados con PostgreSQL en Testcontainers. |
| <span style="white-space: nowrap;">TS23</span> | Integration | US-17 | Simulación con las reglas del proyecto, rechazo de la cuota inicial menor al mínimo y del plazo mayor al máximo, lotes no disponibles o de proyectos en borrador y acceso solo para BUYER. | Quotations<wbr>Integration<wbr>Test.<wbr>java | 7 casos aprobados con PostgreSQL en Testcontainers. |
| <span style="white-space: nowrap;">TS24</span> | Integration | US-51, US-52, US-53 | Alta de proyecto en DRAFT con sus etapas y rechazo sin ubicación; alta de lote en DRAFT y rechazo de polígono cruzado, código repetido, etapa ajena y proyecto inexistente; publicación del proyecto solo con lotes y del lote solo con su proyecto publicado; el lote publicado aparece como AVAILABLE en el catálogo del comprador; 403 para BUYER y 401 sin sesión. | Catalog<wbr>Administration<wbr>Integration<wbr>Test.<wbr>java | 12 casos aprobados con PostgreSQL en Testcontainers. |

</div>

La [Tabla 4.25](#tabla-4-25) presenta el resultado de cada escenario de aceptación, tomado del resumen de `Flutter CI` que muestra la [Figura 4.37](#figura-4-37). Los archivos `.feature` se encuentran en [test/acceptance](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/tree/d7648a31b10fa2a124972d96a25f6c657e73364a/test/acceptance).

<a id="tabla-4-25"></a>

**Tabla 4.25**

*Resultados de los escenarios de aceptación del Sprint 2*

<div style="font-size: 12px; line-height: 1.45;">

| User Story | Feature | Scenario | Cases | Result |
|:---|:---|:---|:---:|:---|
| US-14 | Web account registration | Account creation and validation | 1 | Passed |
| US-14 | Web account registration | Email already registered | 1 | Passed |
| US-15 | Real estate project catalog | Overview of the active projects | 1 | Passed |
| US-15 | Real estate project catalog | Sold-out project indicator | 1 | Passed |
| US-17 | Self-service financing simulation | Calculation with the standard rate | 1 | Passed |
| US-17 | Self-service financing simulation | Minimum down payment validation | 1 | Passed |
| US-51 | Real estate project registration | Project created successfully | 1 | Passed |
| US-51 | Real estate project registration | Registration rejected for missing data | 1 | Passed |
| US-52 | Lot registration with its technical sheet and cadastral polygon | Lot registered in an existing project | 1 | Passed |
| US-52 | Lot registration with its technical sheet and cadastral polygon | Invalid polygon rejected (polígono cruzado y polígono de dos vértices) | 2 | Passed |
| US-53 | Lot publication to the catalog | Successful publication | 1 | Passed |
| US-53 | Lot publication to the catalog | Publication blocked by missing data (sin precio y sin polígono) | 2 | Passed |

</div>

<a id="figura-4-37"></a>

**Figura 4.37**

*Resultados de aceptación BDD en Flutter CI*

<p align="center">
<img src="../assets/sprint2-acceptance-results.jpg" alt="Resumen del job de Flutter CI con 14 escenarios de aceptación aprobados y su historia, feature, escenario, resultado y tiempo" width="1000" style="max-width: 100%; height: auto;"/>
</p>

La [Figura 4.38](#figura-4-38) muestra el cierre de la ejecución de `Backend CI` sobre el pull request #17.

<a id="figura-4-38"></a>

**Figura 4.38**

*Suite del backend con Testcontainers en Backend CI*

<p align="center">
<img src="../assets/sprint2-backend-ci-tests.jpg" alt="Log de Backend CI con 454 pruebas ejecutadas, sin fallos ni errores, 3 omitidas y BUILD SUCCESS" width="1000" style="max-width: 100%; height: auto;"/>
</p>

Las pruebas se reproducen con los siguientes comandos:

```powershell
# InmoNode-Flutter
flutter test --exclude-tags acceptance
flutter test --tags acceptance --file-reporter json:build/acceptance/results.json
dart run tool/acceptance_report.dart build/acceptance/results.json

# InmoNode-Backend: requiere Docker para Testcontainers
.\mvnw.cmd --batch-mode --no-transfer-progress '-Dtest=CatalogAdministrationIntegrationTest' test
.\mvnw.cmd --batch-mode --no-transfer-progress verify
```

La [Tabla 4.26](#tabla-4-26) lista los commits que incorporaron las pruebas.

<a id="tabla-4-26"></a>

**Tabla 4.26**

*Commits relacionados con pruebas en el Sprint 2*

<div style="font-size: 11px; line-height: 1.45;">

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|:---|:---|:---|:---|:---|:---|
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/<wbr>US-14-<wbr>buyer-<wbr>account → develop | <span style="white-space: nowrap;">[632f0d2](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/632f0d2d7b7d5d30e0128441d09669e6875223ea)</span> | test(iam): cover auth use cases, repository and view models | — (pruebas de TS14 a TS16) | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/<wbr>US-14-<wbr>buyer-<wbr>account → develop | <span style="white-space: nowrap;">[b5ed32a](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/b5ed32ae88c143df1e5efdd8e0c8296ed6cde556)</span> | test(iam): cover the password recovery flow | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/<wbr>US-15-<wbr>project-<wbr>catalog → develop | <span style="white-space: nowrap;">[514699e](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/514699e557f57fddb5a35afa06cccd8056097f7c)</span> | test(catalog): cover the catalog with and without stock | — (TS17, salvo formats_<wbr>test.<wbr>dart, que llegó con el commit [4c81a96](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/4c81a9608c7e5446de8f66867b627c0e960fdca4) del formato de montos) | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/<wbr>US-17-<wbr>financing-<wbr>simulation → develop | <span style="white-space: nowrap;">[bdecd56](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/bdecd56e32e30d9b6c0ff45b678e6901f8d56d69)</span> | test(quotations): cover the simulator, the minimum down payment and the schedule | — (TS18) | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/<wbr>US-53-<wbr>lot-<wbr>publication → develop | <span style="white-space: nowrap;">[413a969](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/413a969b978777e482cb9436a9096faeb0da7a3a)</span> | test(quotations): accept disposed notifier error across Flutter versions | — | <span style="white-space: nowrap;">2026-11-11</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/<wbr>US-53-<wbr>lot-<wbr>publication → develop | <span style="white-space: nowrap;">[69ee0d6](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/69ee0d6820465b83ea72e22f87504a29f787f16f)</span> | test(catalog_admin): cover the catalog page, its checks and its messages | — (pruebas de etiquetas y de página de TS19) | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | feature/<wbr>US-53-<wbr>lot-<wbr>publication → develop | <span style="white-space: nowrap;">[3ee1735](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/3ee1735ab527895213546d6e81aeb23684d5f463)</span> | refactor(catalog_admin): layer the back-office like the rest of the app | Separa el back-office en dominio, aplicación, infraestructura y presentación (agrega las pruebas de polígono, casos de uso, repositorio, validación y ViewModel de TS19) | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | test/<wbr>T42-<wbr>bdd-<wbr>acceptance → develop | <span style="white-space: nowrap;">[cf12ead](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/cf12ead26d7731605f9da264ffe3c62c8b7d0eb5)</span> | test(acceptance): add in-memory Web Services and drive the real app | — (soporte de TS20) | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | test/<wbr>T42-<wbr>bdd-<wbr>acceptance → develop | <span style="white-space: nowrap;">[09ddc93](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/09ddc936cf9b00b515243770b0c4a3fddafc4ce1)</span> | test(acceptance): automate the acceptance criteria of the Sprint 2 stories | — (TS20) | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Flutter</span> | test/<wbr>T42-<wbr>bdd-<wbr>acceptance → develop | <span style="white-space: nowrap;">[3115007](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/3115007362be79eb705a374701d9e5841f28bb4f)</span> | ci: run analysis, unit and acceptance tests on pull requests | — (workflow Flutter CI) | <span style="white-space: nowrap;">2026-11-12</span> |
| <span style="white-space: nowrap;">InmoNode-Backend</span> | test/<wbr>T43-<wbr>catalog-<wbr>administration-<wbr>integration → develop | <span style="white-space: nowrap;">[b3ded28](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/b3ded28c7f6ce17308f0ab8cb084cba05933a352)</span> | test(catalog): cover the catalog back-office web services against PostgreSQL | Registers projects with stages and their lots, rejects crossing polygons, repeated codes and foreign stages, enforces the publication order and checks that a published lot reaches the buyer catalog. (TS24) | <span style="white-space: nowrap;">2026-11-12</span> |

</div>

Las pruebas de integración TS21 a TS23 ya formaban parte del backend; T43 las ejecutó en CI y agregó TS24. Los resultados de cada ejecución quedan como artefactos de GitHub Actions: `acceptance-results` en Flutter y `test-reports` en el backend.

##### 4.2.2.6. Execution Evidence for Sprint Review

Durante el Sprint 2 la aplicación Flutter se ejecutó con dos roles: el comprador, que consulta proyectos y simula el financiamiento de un lote, y el administrador de catálogo, que registra proyectos y lotes como borradores y los publica. Las capturas corresponden al 12 de noviembre de 2026 y muestran los flujos sobre el proyecto Residencial Las Lomas de Lurín. La [Tabla 4.27](#tabla-4-27) resume los flujos ejecutados y las figuras que los respaldan.

<a id="tabla-4-27"></a>

**Tabla 4.27**

*Evidencia de ejecución de la aplicación Flutter en el Sprint 2*

<div style="font-size: 12px; line-height: 1.45;">

| Producto | Historia | Flujo | Resultado | Evidencia           |
|:---|:---|:---|:---|:--------------------|
| Aplicación Flutter | US-14 | Registro e inicio de sesión | El formulario de creación de cuenta exige una contraseña de al menos 8 caracteres y su confirmación; la pantalla de inicio de sesión da acceso a la recuperación de contraseña. | Figuras 4.39 y 4.40 |
| Aplicación Flutter | US-14 | Recuperación de contraseña | Desde el inicio de sesión se accede a la solicitud de un enlace para elegir una nueva contraseña. | Figura 4.41         |
| Aplicación Flutter | US-14 | Navegación por rol | El comprador ve Proyectos y Simulador; el administrador de catálogo ve Catálogo y Perfil. | Figuras 4.42, 4.50 y 4.56 |
| Aplicación Flutter | US-15 | Catálogo de proyectos y lotes | La lista muestra el rango de precios y la disponibilidad; el detalle presenta las condiciones de financiamiento, las etapas y los lotes disponibles. | Figuras 4.42 a 4.44 |
| Aplicación Flutter | US-17 | Simulación de financiamiento | Con una cuota inicial de S/ 4,000.00 el sistema exige el mínimo de S/ 4,500.00; con la cuota mínima calcula una cuota mensual de S/ 897.55 y un cronograma de 60 cuotas. | Figuras 4.45 a 4.51 |
| Aplicación Flutter | US-51, US-52, US-53 | Alta y publicación en la administración del catálogo | Se registra un proyecto borrador, se carga por su ID, se registran lotes y se publican; el botón Publicar proyecto aparece deshabilitado cuando el proyecto ya está publicado. | Figuras 4.52 a 4.55 |

</div>

Acceso de los usuarios con sus credenciales, creación de cuenta y recuperación de contraseña (US-14).

<a id="figura-4-39"></a>

**Figura 4.39**

*Inicio de sesión*

<p align="center">
  <img src="../assets/sprint2/flutter-login.jpeg" alt="Pantalla de inicio de sesión de la aplicación Flutter" width="300" style="max-width: 100%; height: auto;" />
</p>

Creación de cuenta con confirmación de contraseña; el sistema envía un enlace al correo para activarla (US-14).

<a id="figura-4-40"></a>

**Figura 4.40**

*Creación de cuenta*

<p align="center">
  <img src="../assets/sprint2/flutter-sign-up.jpeg" alt="Formulario de creación de cuenta con confirmación de contraseña" width="300" style="max-width: 100%; height: auto;" />
</p>

Solicitud de un enlace para elegir una nueva contraseña a partir del correo de la cuenta (US-14).

<a id="figura-4-41"></a>

**Figura 4.41**

*Recuperación de contraseña*

<p align="center">
  <img src="../assets/sprint2/flutter-password-recovery.jpeg" alt="Pantalla de recuperación de contraseña" width="300" style="max-width: 100%; height: auto;" />
</p>

Flujo del comprador: proyectos publicados, detalle de financiamiento, lotes disponibles y simulación (US-15 y US-17).

<a id="figura-4-42"></a>

**Figura 4.42**

*Proyectos publicados (US-15)*

<p align="center">
  <img src="../assets/sprint2/flutter-projects-list.jpeg" alt="Lista de proyectos publicados en la aplicación Flutter" width="300" style="max-width: 100%; height: auto;" />
</p>

Detalle del proyecto con sus condiciones de financiamiento y sus etapas (US-15).

<a id="figura-4-43"></a>

**Figura 4.43**

*Condiciones de financiamiento y etapas (US-15)*

<p align="center">
  <img src="../assets/sprint2/flutter-project-detail.jpeg" alt="Detalle del proyecto con condiciones de financiamiento y etapas" width="300" style="max-width: 100%; height: auto;" />
</p>

Lotes disponibles del proyecto, con su área, sus dimensiones, su precio y el acceso al simulador (US-15 y US-17).

<a id="figura-4-44"></a>

**Figura 4.44**

*Lotes disponibles (US-15)*

<p align="center">
  <img src="../assets/sprint2/flutter-project-lots.jpeg" alt="Lista de lotes disponibles del proyecto" width="300" style="max-width: 100%; height: auto;" />
</p>

Simulación del lote N-01 con la cuota inicial mínima de S/ 4,500.00 y el plazo máximo de 60 meses (US-17).

<a id="figura-4-45"></a>

**Figura 4.45**

*Formulario de simulación (US-17)*

<p align="center">
  <img src="../assets/sprint2/flutter-simulator-form.jpeg" alt="Formulario de simulación de financiamiento del lote N-01" width="300" style="max-width: 100%; height: auto;" />
</p>

Validación de la cuota inicial: con S/ 4,000.00 la pantalla indica el mínimo permitido (US-17).

<a id="figura-4-46"></a>

**Figura 4.46**

*Validación de la cuota inicial mínima (US-17)*

<p align="center">
  <img src="../assets/sprint2/flutter-simulator-validation.jpeg" alt="Mensaje de validación de la cuota inicial mínima" width="300" style="max-width: 100%; height: auto;" />
</p>

Resultado de la simulación: cuota mensual de S/ 897.55, precio del lote, cuota inicial y monto financiado (US-17).

<a id="figura-4-47"></a>

**Figura 4.47**

*Cuota mensual y desglose (US-17)*

<p align="center">
  <img src="../assets/sprint2/flutter-simulator-result.jpeg" alt="Resultado de la simulación con la cuota mensual y el desglose" width="300" style="max-width: 100%; height: auto;" />
</p>

Intereses de S/ 13,353.29, total a pagar de S/ 58,353.29, vigencia de la simulación y primeras cuotas del cronograma (US-17).

<a id="figura-4-48"></a>

**Figura 4.48**

*Totales y cronograma de cuotas (US-17)*

<p align="center">
  <img src="../assets/sprint2/flutter-simulator-totals.jpeg" alt="Totales de la simulación y primeras cuotas del cronograma" width="300" style="max-width: 100%; height: auto;" />
</p>

Últimas cuotas del cronograma: la cuota 60 es de S/ 897.84 por redondeo y deja un saldo de cero (US-17).

<a id="figura-4-49"></a>

**Figura 4.49**

*Cierre del cronograma (US-17)*

<p align="center">
  <img src="../assets/sprint2/flutter-simulator-schedule-end.jpeg" alt="Últimas cuotas del cronograma con saldo cero" width="300" style="max-width: 100%; height: auto;" />
</p>

Pestaña Simulador del comprador, donde se elige primero el proyecto y después el lote (US-17).

<a id="figura-4-50"></a>

**Figura 4.50**

*Selección de proyecto en el simulador (US-17)*

<p align="center">
  <img src="../assets/sprint2/flutter-simulator-project.jpeg" alt="Pestaña Simulador con el proyecto seleccionado" width="300" style="max-width: 100%; height: auto;" />
</p>

Lista de lotes disponibles del proyecto en el simulador, con su área y su precio (US-17).

<a id="figura-4-51"></a>

**Figura 4.51**

*Selección de lote (US-17)*

<p align="center">
  <img src="../assets/sprint2/flutter-simulator-lot.jpeg" alt="Lista desplegable con los lotes disponibles del proyecto" width="300" style="max-width: 100%; height: auto;" />
</p>

Flujo del administrador de catálogo: alta, carga y publicación de proyectos y lotes (US-51, US-52 y US-53).

<a id="figura-4-52"></a>

**Figura 4.52**

*Alta de proyecto borrador (US-51)*

<p align="center">
  <img src="../assets/sprint2/flutter-catalog-project-form.jpeg" alt="Formulario de alta de proyecto borrador" width="300" style="max-width: 100%; height: auto;" />
</p>

Carga de un proyecto existente por su ID para continuar su registro (US-51).

<a id="figura-4-53"></a>

**Figura 4.53**

*Continuar con un proyecto (US-51)*

<p align="center">
  <img src="../assets/sprint2/flutter-catalog-load-project.jpeg" alt="Campo para cargar un proyecto por su ID" width="300" style="max-width: 100%; height: auto;" />
</p>

Proyecto cargado con estado Publicado, botón Publicar proyecto deshabilitado y formulario para registrar un lote (US-52 y US-53).

<a id="figura-4-54"></a>

**Figura 4.54**

*Registro de lote y estado del proyecto (US-52, US-53)*

<p align="center">
  <img src="../assets/sprint2/flutter-catalog-lot-form.jpeg" alt="Proyecto publicado con el formulario de registro de lote" width="300" style="max-width: 100%; height: auto;" />
</p>

Lista de lotes del proyecto: N-01 y N-02 disponibles, y S-01 en borrador con la acción Publicar lote (US-52 y US-53).

<a id="figura-4-55"></a>

**Figura 4.55**

*Lotes y publicación (US-53)*

<p align="center">
  <img src="../assets/sprint2/flutter-catalog-lots.jpeg" alt="Lista de lotes con estados Disponible y Borrador" width="300" style="max-width: 100%; height: auto;" />
</p>

Perfil del administrador de catálogo; la barra inferior muestra solo Catálogo y Perfil (US-14).

<a id="figura-4-56"></a>

**Figura 4.56**

*Perfil del administrador de catálogo (US-14)*

<p align="center">
  <img src="../assets/sprint2/flutter-admin-profile.jpeg" alt="Perfil del administrador de catálogo con opción de cerrar sesión" width="300" style="max-width: 100%; height: auto;" />
</p>

##### 4.2.2.7. Services Documentation Evidence for Sprint Review

En el Sprint 2 la aplicación Flutter consume tres grupos de Web Services:
- los de identidad y acceso (`/api/v1/auth`), para registrar la cuenta e iniciar sesión (US-14);
- el de cotizaciones (`/api/v1/lots/{lotId}/quotations`), para simular el financiamiento (US-17);
- los del catálogo y el back-office, documentados en el Sprint 1 ([Tabla 4.14](#tabla-4-14)).

La documentación OpenAPI 3.1 se genera con springdoc-openapi 3.0.3 a partir de las anotaciones de los controladores y se publica en el Swagger UI del servicio desplegado: [inmonode-backend.onrender.com/swagger-ui/index.html](https://inmonode-backend.onrender.com/swagger-ui/index.html).

**Revisión del contrato (T44).** Se contrastó el documento que publicaba Render con la implementación y con las pruebas de integración de `/auth` y de cotizaciones. La revisión encontró estas diferencias:
- **Códigos de éxito:** el registro y la simulación documentaban 200, aunque responden 201.
- **Esquemas:** ninguna respuesta exponía su esquema. Swagger mostraba un `object` genérico en lugar de `UserResource`, `TokenResource` o `QuotationResource`.
- **Errores:** no se documentaban los códigos de error.
- **Acceso:** las operaciones públicas de `/auth` y las lecturas del catálogo (`GET /api/v1/projects/**`) aparecían con el candado de `bearerAuth`, como si exigieran token.
- **Restablecimiento:** el 204 de `reset-password` declaraba un cuerpo.
- **Historias:** la recuperación de contraseña aparecía etiquetada como US-52, que en este informe es el alta de lote.

Los pull requests [#18](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/18) y [#19](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/19) corrigen las anotaciones sin cambiar el comportamiento de los servicios:
- cada operación de `/auth` y de cotizaciones documenta su esquema de éxito y sus errores con `ErrorResource` (`code`, `message`, `details`);
- las operaciones de `/auth` y el listado de proyectos se declaran públicos;
- el detalle de un proyecto y sus lotes declaran el token como opcional, porque con el de CATALOG_ADMIN también devuelven los borradores;
- tres pruebas de integración leen `/v3/api-docs` y fallan si el contrato vuelve a desviarse.

La [Tabla 4.28](#tabla-4-28) presenta las acciones documentadas.

<a id="tabla-4-28"></a>

**Tabla 4.28**

*Endpoints de identidad y cotizaciones documentados con OpenAPI en el Sprint 2*

<div style="font-size: 12px; line-height: 1.45;">

| Verbo | Endpoint | Acción implementada | Parámetros | Response y explicación |
|:---|:---|:---|:---|:---|
| <span style="white-space: nowrap;">POST</span> | /<wbr>api/<wbr>v1/<wbr>auth/<wbr>register | Registrar cuenta de comprador (US-14) | Público; `email` válido y `password` de 8 a 72 caracteres (ejemplo A). | 201 con `id`, `email`, `role=BUYER` y `status=INACTIVE`, y envío del enlace de verificación. 400 VALIDATION_ERROR por datos inválidos; 409 USER_CONFLICT si el correo ya está registrado. |
| <span style="white-space: nowrap;">POST</span> | /<wbr>api/<wbr>v1/<wbr>auth/<wbr>verify-<wbr>email | Activar la cuenta (US-14) | Público; `token` del enlace del correo. | 200 con la cuenta en `status=ACTIVE`. 400 VALIDATION_ERROR si el token no existe, venció o ya se usó. |
| <span style="white-space: nowrap;">POST</span> | /<wbr>api/<wbr>v1/<wbr>auth/<wbr>resend-<wbr>verification | Reenviar el enlace de verificación (US-14) | Público; `email`. | 204 siempre, para no revelar si la cuenta existe. Solo una cuenta pendiente recibe el correo, con 60 s de espera entre envíos. |
| <span style="white-space: nowrap;">POST</span> | /<wbr>api/<wbr>v1/<wbr>auth/<wbr>login | Iniciar sesión (US-14; también US-01 del agente de campo) | Público; `email` y `password` (ejemplo B). | 200 con `token` (JWT con el claim `role`), `tokenType`, `expiresIn` y `refreshToken`. 401 INVALID_CREDENTIALS; 403 ACCOUNT_INACTIVE si el correo no está verificado; 423 ACCOUNT_LOCKED tras el quinto intento fallido. |
| <span style="white-space: nowrap;">POST</span> | /<wbr>api/<wbr>v1/<wbr>auth/<wbr>refresh | Renovar la sesión (US-14) | Público; `refreshToken`. | 200 con un nuevo par de tokens; el refresh token presentado deja de servir. 401 INVALID_REFRESH_TOKEN; reutilizar uno ya usado revoca todas las sesiones de la cuenta. |
| <span style="white-space: nowrap;">POST</span> | /<wbr>api/<wbr>v1/<wbr>auth/<wbr>logout | Cerrar sesión (US-14) | Público; `refreshToken`. | 204 siempre, con el refresh token revocado. El JWT sigue vigente hasta vencer, por lo que el cliente lo descarta. |
| <span style="white-space: nowrap;">POST</span> | /<wbr>api/<wbr>v1/<wbr>auth/<wbr>forgot-<wbr>password | Solicitar la recuperación de contraseña (US-14) | Público; `email`. | 204 siempre. Solo una cuenta activa recibe el enlace, que funciona una vez durante 30 minutos. |
| <span style="white-space: nowrap;">POST</span> | /<wbr>api/<wbr>v1/<wbr>auth/<wbr>reset-<wbr>password | Restablecer la contraseña (US-14) | Público; `token` y `newPassword` de 8 a 72 caracteres. | 204 sin cuerpo; la cuenta se desbloquea y todas sus sesiones se cierran. 400 INVALID_RESET_TOKEN o VALIDATION_ERROR. |
| <span style="white-space: nowrap;">POST</span> | /<wbr>api/<wbr>v1/<wbr>lots/<wbr>{lotId}/<wbr>quotations | Simular el financiamiento de un lote (US-17) | Token con rol BUYER; `lotId` en la ruta; `initialPayment` y `termMonths` (ejemplo C). | 201 con la cotización: monto financiado, tasa anual, cuota mensual, intereses, total, vigencia de 7 días y cronograma de cuotas por el sistema francés. 400 VALIDATION_ERROR si la cuota inicial es menor al mínimo o cubre todo el precio, o si el plazo supera el máximo; 401 sin token; 403 con otro rol; 404 LOT_NOT_FOUND; 409 LOT_CONFLICT si el lote no está disponible. |
| <span style="white-space: nowrap;">GET</span> | /<wbr>api/<wbr>v1/<wbr>quotations/<wbr>{quotationId} | Consultar una cotización propia (soporte de US-17) | Token con rol BUYER; `quotationId` en la ruta. | 200 con la cotización y su cronograma. 404 QUOTATION_NOT_FOUND si no existe o pertenece a otro comprador. |

</div>

Los ejemplos A a C son requests de referencia para invocar los endpoints.

**A. Request de registro de cuenta (US-14):**

```json
{"email": "compradora@example.com", "password": "Pinos-2026"}
```

**B. Request de inicio de sesión.** La respuesta 200 trae `tokenType` `Bearer` y `expiresIn` 3600 segundos. El `token` se envía como `Authorization: Bearer <token>` y el `refreshToken` se guarda para `POST /api/v1/auth/refresh`:

```json
{"email": "compradora@example.com", "password": "Pinos-2026"}
```

**C. Request de simulación de financiamiento (US-17).** Para el lote N-01 de S/ 45,000 del proyecto de prueba en Render, con 10 % de cuota inicial mínima y 12.5 % de tasa anual, la respuesta 201 registró una cuota mensual de S/ 897.55 y un total de S/ 58,353.29 en 60 cuotas:

```json
{"initialPayment": 4500, "termMonths": 60}
```

**Capturas de la documentación en Swagger UI.** Las figuras 4.57 a 4.60 muestran el contrato corregido, tomado del Swagger UI de la rama `develop`, con los pull requests #18 y #19, ejecutada con Docker Compose. Ese mismo contrato está publicado en Render desde el 12 de noviembre de 2026, cuando el pull request [#20](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/20) pasó `develop` a `main`.

Las operaciones de identidad y el listado de proyectos aparecen sin el candado de `bearerAuth`, que sí llevan las escrituras del catálogo. Swagger UI también lo muestra en el detalle y los lotes de un proyecto, porque aceptan un token opcional.

<a id="figura-4-57"></a>

**Figura 4.57**

*Acceso de las operaciones de identidad y del catálogo de proyectos*

<p align="center">
  <img src="../assets/swagger-auth-operations.jpg" alt="Grupos Authentication y Projects de Swagger UI: operaciones públicas sin candado y escrituras del catálogo con candado" width="1000" style="max-width: 100%; height: auto;" />
</p>

`POST /api/v1/auth/register` con el request y las respuestas 201, 400 y 409.

<a id="figura-4-58"></a>

**Figura 4.58**

*Contrato de registro de cuenta (US-14)*

<p align="center">
  <img src="../assets/swagger-auth-register.jpg" alt="Contrato de registro de cuenta en Swagger UI con las respuestas 201, 400 y 409" width="1000" style="max-width: 100%; height: auto;" />
</p>

`POST /api/v1/auth/login` con el request y las respuestas 200, 400, 401, 403 y 423.

<a id="figura-4-59"></a>

**Figura 4.59**

*Contrato de inicio de sesión (US-14)*

<p align="center">
  <img src="../assets/swagger-auth-login.jpg" alt="Contrato de inicio de sesión en Swagger UI con las respuestas 200, 400, 401, 403 y 423" width="1000" style="max-width: 100%; height: auto;" />
</p>

`POST /api/v1/lots/{lotId}/quotations`, protegido para BUYER, con el request, el esquema de la cotización y las respuestas 201, 400, 401, 403, 404 y 409.

<a id="figura-4-60"></a>

**Figura 4.60**

*Contrato de simulación de financiamiento (US-17)*

<p align="center">
  <img src="../assets/swagger-quotation-simulate.jpg" alt="Contrato de simulación de financiamiento en Swagger UI con el esquema de la cotización y sus respuestas" width="1000" style="max-width: 100%; height: auto;" />
</p>

La [Tabla 4.29](#tabla-4-29) lista los commits relacionados con la documentación de los servicios.

<a id="tabla-4-29"></a>

**Tabla 4.29**

*Commits relacionados con la documentación de los Web Services en el Sprint 2*

| Repository | Commit Id | Documentation change |
|:---|:---|:---|
| [InmoNode-Backend](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend) | [2586436](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/2586436869d9bbe931b9e6f2e1885f3b8dbc88cd) | Anotaciones de AuthController y QuotationsController: acceso público de `/auth`, códigos de éxito, esquemas de respuesta, errores y etiquetas de historia. |
| [InmoNode-Backend](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend) | [889ef84](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/889ef84e1cdb3af5fff4311e4925736ae5fd64fc) | Pruebas que verifican el contrato OpenAPI de `/auth` y de cotizaciones. |
| [InmoNode-Backend](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend) | [cd29852](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/cd29852e274416a85c211e2cebde037bcd2d31b0) | Lecturas del catálogo: listado de proyectos público, y token opcional en el detalle y los lotes (`@OptionalAuthentication`). |
| [InmoNode-Backend](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend) | [d152629](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/d152629219b9d0a91fe08db5a798b44ad5fcfa64) | Prueba que verifica la seguridad de las lecturas del catálogo en el documento OpenAPI. |

##### 4.2.2.8. Software Deployment Evidence for Sprint Review

En el Sprint 2 se publicó la versión web de Flutter en Vercel, se integró el backend corregido en la rama `main` para su despliegue en Render y se publicó el APK de Android en Firebase App Distribution. La comprobación distingue entre la configuración versionada, la respuesta pública observada y la recepción de cada entrega. La [Tabla 4.30](#tabla-4-30) reúne estas evidencias.

<a id="tabla-4-30"></a>

**Tabla 4.30**

*Publicación y verificación de los productos del Sprint 2*

| Producto | Configuración y entrega | Comprobación | Alcance de la evidencia |
|:---|:---|:---|:---|
| Flutter Web | El [pull request #5 de InmoNode-Flutter](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/pull/5) incorporó la configuración de Vercel y las instrucciones del README: `flutter build web --release`, publicación de `build/web` y reescritura de rutas hacia `index.html`. | El 12 de noviembre de 2026, [inmonode-swart.vercel.app](https://inmonode-swart.vercel.app/) cargó la pantalla de inicio de sesión; las rutas `/`, `/verify-email`, `/reset-password` y el recurso `/main.dart.js` respondieron HTTP 200 (Figura 4.61). | Confirma la disponibilidad de la aplicación web y sus rutas; la captura no demuestra por sí sola los flujos privados ni la configuración del panel de Vercel. |
| Web Services | El [pull request #20 de InmoNode-Backend](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/20) integró `develop` en `main`, la rama conectada al servicio Docker de Render descrito en la [sección 4.2.1.8](#4218-software-deployment-evidence-for-sprint-review). | El 12 de noviembre de 2026, [`GET /health`](https://inmonode-backend.onrender.com/health) respondió HTTP 200 con `status: UP`, `api: UP` y `database: UP` (Figura 4.62). | Verifica la disponibilidad de la API y de la conexión de base de datos en ese momento. El primer acceso esperó el arranque del servicio Free de Render. |
| Flutter Android | El [README de InmoNode-Flutter](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/blob/develop/README.md) documenta la compilación del APK de release firmado y su entrega al grupo `novacorp` del proyecto Firebase `inmonode`, cuya aplicación Android es `com.novacorp.inmonode`. | El 26 de noviembre de 2026 se consultó en modo de solo lectura la API de Firebase App Distribution del proyecto `inmonode`. Registra una sola release, `46j5pd19i7220`: el APK de la versión 0.2.0 (build 2), cargado el 12 de noviembre de 2026 a las 13:53 (GMT-5) para el grupo NovaCorp, con la nota «Sprint 2 (0.2.0)». El proyecto no tiene testers registrados. | Acredita la publicación de la versión 0.2.0 (2), su fecha y su grupo de destino, pero no su recepción: como el proyecto no tiene testers registrados, no hay evidencia de que alguien recibiera la invitación o instalara el APK desde Firebase. La evidencia acredita publicación, sin recepción documentada por testers. |

Para permitir que la versión web consulte la API, la configuración del backend incluye el origen de Vercel en `CORS_ALLOWED_ORIGINS`; el README de Flutter también documenta las URL públicas de verificación de correo y recuperación de contraseña. La respuesta de `/health` y la carga de la pantalla de acceso confirman que ambos servicios están disponibles, mientras que las pruebas funcionales y de aceptación se presentan en la [sección 4.2.2.5](#4225-testing-suite-evidence-for-sprint-review).

<a id="figura-4-61"></a>

**Figura 4.61**

*Versión web de Flutter publicada en Vercel*

<p align="center">
  <img src="../assets/sprint2/deployment-vercel-login.png" alt="Pantalla de inicio de sesión de InmoNode cargada desde el dominio público de Vercel" width="1000" style="max-width: 100%; height: auto;" />
</p>

<a id="figura-4-62"></a>

**Figura 4.62**

*Estado de la API y de la base de datos en Render*

<p align="center">
  <img src="../assets/sprint2/deployment-render-health.png" alt="Respuesta pública de health con API y base de datos en estado UP" width="1000" style="max-width: 100%; height: auto;" />
</p>

##### 4.2.2.9. Team Collaboration Insights during Sprint

El equipo organizó las responsabilidades en la matriz LACX ([Tabla 4.20](#tabla-4-20)) y las tareas en el Sprint Backlog ([Tabla 4.21](#tabla-4-21)). Para contrastar ese plan con la integración efectiva, se revisaron las ramas de entrega y las listas de pull requests de GitHub el 12 de noviembre de 2026. La [Tabla 4.31](#tabla-4-31) resume los cambios integrados y los autores de commits sin contar los merges, entre el 10 y el 12 de noviembre de 2026 (GMT-5).

<a id="tabla-4-31"></a>

**Tabla 4.31**

*Integración y autoría Git observadas durante el Sprint 2*

| Repositorio y revisión | Integración observada | Commits sin merges en el período | Evidencia |
|:---|:---|:---|:---|
| [InmoNode-Flutter](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter), `develop` en `d7648a3` | Se fusionaron seis pull requests para la aplicación, la administración del catálogo, el despliegue web y la suite de aceptación; la [lista de PR](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/pulls?q=is%3Apr+is%3Aclosed) muestra las integraciones recientes #3 a #6. | AngelRocca: 37; becker693: 11. | Figura 4.63 y commits de las tablas [4.23](#tabla-4-23) y [4.26](#tabla-4-26). |
| [InmoNode-Backend](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend), `main` en `c763c8b` | Las [PR #17 a #20](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pulls?q=is%3Apr+is%3Aclosed) integraron pruebas de catálogo, contrato OpenAPI y la entrega de `develop` a `main`. | AngelRocca: 9. | Figura 4.64 y tablas [4.22](#tabla-4-22), [4.26](#tabla-4-26) y [4.29](#tabla-4-29). |
| [InmoNode-Project-Report](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Project-Report), `feature/sprint-2` hasta el commit `86d9265` | Se redactaron las evidencias de planificación, desarrollo, pruebas, ejecución, documentación, despliegue y colaboración del Sprint 2 y las Validation Interviews en la rama del informe. | AngelRocca: 14; breithner1911: 2; becker693: 1; MiaCL-5: 1. | Historial Git de la rama `feature/sprint-2`. |

Los conteos corresponden al campo *author* de Git en esas revisiones y fechas: no miden horas, participación en revisión ni aportes realizados fuera de los repositorios. La lista de PR muestra la integración de cambios, pero tampoco atribuye por sí sola cada tarea de la LACX. En Flutter, los commits de dos autores reflejan colaboración directa en código; en el backend, la autoría observada se concentra en un autor pese al reparto de responsabilidades de la [Tabla 4.20](#tabla-4-20). Conviene mantener las revisiones de PR y el traspaso de conocimiento entre responsables para que esa concentración no deje trabajo dependiente de una sola persona.

<a id="figura-4-63"></a>

**Figura 4.63**

*Pull requests recientes integrados en InmoNode-Flutter*

<p align="center">
  <img src="../assets/sprint2/collaboration-flutter-prs.png" alt="Lista de pull requests cerrados de Flutter con las integraciones recientes del Sprint 2" width="1000" style="max-width: 100%; height: auto;" />
</p>

<a id="figura-4-64"></a>

**Figura 4.64**

*Pull requests recientes integrados en InmoNode-Backend*

<p align="center">
  <img src="../assets/sprint2/collaboration-backend-prs.png" alt="Lista de pull requests cerrados del backend con pruebas, documentación y entrega a main" width="1000" style="max-width: 100%; height: auto;" />
</p>

**Aportes por integrante.** La distribución planificada de la [Tabla 4.21](#tabla-4-21) reparte las tareas entre los cinco integrantes, pero la autoría del código se concentra en dos autores en Flutter y en uno en el backend. Para respaldar el aporte de cada integrante, se revisaron el 26 de noviembre de 2026 los commits, los pull requests, sus revisiones y los entregables del informe asociados a sus tareas. Ninguno de los doce pull requests de implementación del Sprint tuvo revisiones ni comentarios: los #1 a #6 de InmoNode-Flutter y los #12, #13, #15, #17, #18 y #19 de InmoNode-Backend fueron abiertos e integrados por la cuenta MRMpro13. Por eso, la evidencia disponible se limita a los commits y a los entregables, como muestra la [Tabla 4.32](#tabla-4-32).

<a id="tabla-4-32"></a>

**Tabla 4.32**

*Tareas asignadas y evidencias verificables por integrante en el Sprint 2*

| Integrante | Tareas asignadas | Evidencias verificables | Relación con las tareas asignadas |
|:---|:---|:---|:---|
| Caisahuana Osores, Becker Junior | T29, T30, T32, T43 y T44 | Autor de 11 commits del back-office del catálogo en la rama `feature/US-53-lot-publication`, integrada con el pull request #4 de InmoNode-Flutter el 2026-11-11: contratos, formularios, validación del polígono, publicación y una prueba de la pantalla de registro. Autor del commit `a493c25` del informe, con las evidencias de despliegue y de colaboración (figuras 4.61 a 4.64). | Diez de sus commits de código corresponden a T35, T37, T38 y T40, asignadas a Breithner Perez. El restante, `413a969`, ajusta una línea de la prueba del simulador de cuotas. Sus tareas asignadas no registran commits de implementación suyos. |
| Capillo Lema, Mía Valentina | T28, T31, T34, T36, T39 y T42 | Los videos de las seis Validation Interviews están en su OneDrive institucional. Es autora del commit `86d9265` del informe, con la [sección 4.3](#43-validation-interviews) y la evaluación según heurísticas. | Las pruebas automatizadas de sus tareas tienen como autores a Angel Rocca y Becker Caisahuana. Su aporte verificable es la validación con usuarios. |
| Nuñez Soto, Andy Arturo | T33, T41, T45 y T46 | No registra commits, pull requests ni revisiones en InmoNode-Flutter, en InmoNode-Backend ni en el informe durante el Sprint. | El simulador (T33) y el despliegue (T45 y T46) tienen como autor a Angel Rocca. T41 no tiene evidencia propia. |
| Perez Encarnacion, Breithner Rodolfo | T35, T37, T38 y T40 | Figura como responsable del Sprint Planning 2 ([Tabla 4.19](#tabla-4-19)). Es autor de dos commits del informe: `6193cf7`, con las tablas de commits del backend y de Flutter ([tablas 4.22](#tabla-4-22) y [4.23](#tabla-4-23)), y `04474f7`, con la evidencia de ejecución: las 18 capturas de las figuras 4.39 a 4.56 y la [Tabla 4.27](#tabla-4-27). | El código del back-office del catálogo tiene como autores a Becker Caisahuana y Angel Rocca. Su aporte verificable es la documentación del desarrollo y de la ejecución de la aplicación. |
| Rocca Mariaca, Angel Mathias | T24 a T27 | Autor de los commits de T24 a T27 (pull request #1 de InmoNode-Flutter) y de 18 commits del informe entre el 9 y el 12 de noviembre de 2026. | También es autor de los commits de US-15, US-17, la aceptación BDD, el despliegue y los Web Services (pull requests #2, #3, #5 y #6 de InmoNode-Flutter y #12 a #19 de InmoNode-Backend), que corresponden a tareas asignadas a otros integrantes. |

La tabla muestra que el plan de la LACX no se cumplió en la autoría del código. Un integrante es autor de sus tareas y también de la mayor parte de las tareas de los demás. Otros tres tienen aportes verificables, pero en entregables distintos de sus tareas asignadas. El quinto no registra aportes en los repositorios. Los aportes realizados fuera de los repositorios, como el trabajo en pareja o la revisión verbal, no quedan acreditados por esta revisión. Por eso, en la retrospectiva del Sprint 2 se acordó que, en el Sprint 3, cada integrante integre su trabajo desde su propia rama mediante pull request y que otro integrante lo revise ([Tabla 4.33](#tabla-4-33)), de modo que cada aporte deje un registro verificable.

#### 4.2.3. Sprint 3

El Sprint 3 completa las funcionalidades del Product Backlog. Lleva a la aplicación Android de InmoNode el flujo de campo del agente comercial: la detección de conectividad, la consulta del plano, la separación offline, la captura, compresión y extracción OCR del voucher, su corrección manual, la sincronización con los Web Services, la resolución de conflictos de disponibilidad y la previsualización del contrato preliminar. Lleva a la aplicación Flutter el autoservicio web del comprador, con la separación, los comprobantes, los contratos y el seguimiento financiero, y completa en los Web Services la verificación de comprobantes, las integraciones de pago y de firma electrónica y las historias técnicas pendientes. Además, atiende los problemas de la evaluación según heurísticas del Sprint 2. Su valor es que el agente cierre en el terreno, sin conexión ni formularios en papel, la separación de un lote con su comprobante, y que el comprador separe, pague y siga su compra desde la plataforma, sin acudir a una oficina de ventas.

##### 4.2.3.1. Sprint Planning 3

En el Sprint Planning 3 el equipo seleccionó del Product Backlog ([Tabla 2.63](Chapter-02.md#tabla-2-63)) las 35 historias pendientes, que suman 184 Story Points. Como el TB2 exige presentar la aplicación con todas las funcionalidades del Product Backlog, el Sprint incorpora, además del flujo de campo, las historias antes agrupadas en el Release 2. También incorpora las correcciones de la evaluación según heurísticas del Sprint 2 ([Tabla 4.45](#tabla-4-45)): las nuevas historias US-57, US-58 y US-59 atienden los problemas #1, #4 y #5, y los escenarios añadidos a US-19 y US-05 atienden los problemas #2 y #3, de severidad 3.

El trabajo se reparte entre tres repositorios, que consumen o exponen los Web Services desplegados en `https://inmonode-backend.onrender.com/api/v1`:
- En [InmoNode-Mobile](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile), el código del flujo de campo se incorporó durante el Sprint 1, fuera de su alcance y sin validación en el dispositivo. El Sprint lo integra con los Web Services, completa sus pruebas, lo valida en un dispositivo Android físico y agrega las condiciones de negociación y el documento de identidad en la separación (US-58 y US-59).
- En [InmoNode-Flutter](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter) se construye el autoservicio web del comprador. Los Web Services ya exponen operaciones para varias de sus historias, como la descarga de la cotización, la solicitud de separación, el estado de cuenta, el certificado de no adeudo y la verificación de comprobantes.
- En [InmoNode-Backend](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend) se implementan las integraciones de pago y de firma electrónica con sus spikes, las historias técnicas pendientes y los cambios que requieren las correcciones, como el almacenamiento de las fotografías del proyecto (US-57).

Por ese código previo, la velocidad comprometida, de 184 Story Points, supera ampliamente la de los Sprints 1 y 2 (21 y 23). US-09 incorpora el feature de aprendizaje autónomo: la extracción de los datos del voucher con ML Kit Text Recognition. El avance de las historias comienza el 2026-11-19. La [Tabla 4.33](#tabla-4-33) resume la reunión.

<a id="tabla-4-33"></a>

**Tabla 4.33**

*Resumen del Sprint Planning 3*

| Campo | Contenido |
|:---|:---|
| **Sprint #** | Sprint 3 |
| **Sprint Planning Background** | |
| Date | 2026-11-18 |
| Time | 08:00 PM |
| Location | Reunión virtual |
| Prepared By | Rocca Mariaca, Angel Mathias |
| Attendees (to planning meeting) | Caisahuana Osores, Becker Junior / Capillo Lema, Mía Valentina / Nuñez Soto, Andy Arturo / Perez Encarnacion, Breithner Rodolfo |
| Sprint 2 Review Summary | Se presentó la aplicación Flutter para Android y Web, que consume los Web Services desplegados en Render. El comprador crea y verifica su cuenta, inicia sesión, explora los proyectos publicados y simula el financiamiento de un lote con su cronograma de cuotas (US-14, US-15 y US-17). El administrador de catálogo registra y publica proyectos y lotes desde el back-office (US-51, US-52 y US-53). Se cerraron 22 de las 23 tareas del Sprint Backlog 2; la recepción de T46 no quedó acreditada, porque el APK 0.2.0 (2) se publicó en Firebase App Distribution sin evidencia de recepción por testers. Las 196 pruebas de la aplicación, entre ellas 14 casos de aceptación BDD, y las 454 del backend, ejecutadas con PostgreSQL en Testcontainers, terminaron sin fallos. La versión web se publicó en Vercel. En las Validation Interviews, los compradores comprendieron el simulador sin ayuda de un agente y pidieron una acción de reserva y la descarga del cronograma; los agentes valoraron el mapa con estados por color y pidieron geometrías reales en el plano. Quedaron pendientes la recepción del APK por testers registrados en Firebase App Distribution, y la internacionalización, los términos y condiciones y la accesibilidad de la aplicación Flutter. |
| Sprint 2 Retrospective Summary | Concentrar el trabajo en una sola aplicación Flutter, con una rama `feature/US-<id>` por historia y un workflow de GitHub Actions que ejecuta el análisis estático y las pruebas en cada pull request, permitió integrar el Sprint en seis pull requests sin fallos en las pruebas. Como aspectos por mejorar, la autoría del código siguió concentrada pese al reparto de la LACX: los commits de Flutter corresponden a dos integrantes y los del backend a uno, y el informe se redactó en una rama compartida. Para el Sprint 3 se acordó que cada integrante abra su propia rama `feature/` desde `develop` y la integre mediante pull request, en cada repositorio y en el informe; que otro integrante revise cada pull request, para que el conocimiento del código no dependa de una sola persona; y que cada historia de campo se valide en un dispositivo Android físico antes de cerrarse. |
| **Sprint Goal & User Stories** | US-03, de US-05 a US-13, US-16, de US-18 a US-30, US-37, US-42, US-45, US-46, US-48 y de US-54 a US-59 |
| Sprint 3 Goal | *Our focus is on* completing every feature of the InmoNode Product Backlog: integrating and validating the field flow of the Android application on a physical device, bringing the web reservation, documents and financial follow-up of buyers and investors to the Flutter application, and closing the payment, e-signature and technical stories of the Web Services, together with the fixes found in the Sprint 2 validation. *We believe it delivers* field sales agents the ability to close a lot reservation on site without connectivity or paper forms, and buyers and investors the ability to reserve, pay and follow their purchase from the platform without visiting a sales office. *This will be confirmed when* an agent, on a physical Android device without connectivity, registers a reservation with its voucher and the buyer's ID document, confirms or corrects the data extracted by ML Kit and sees the reservation synchronized with the deployed backend once the connection returns; and a buyer reserves a lot from the financing simulation, attaches the payment voucher, reviews and acknowledges the contract, and checks the account statement after the back-office approves the voucher. |
| Sprint 3 Velocity | 184 Story Points |
| Sum of Story Points | 184 Story Points: 64 del flujo de campo (US-03, de US-05 a US-13, US-58 y US-59), 60 del autoservicio del comprador (US-16, de US-18 a US-28 y US-57), 5 de la verificación de comprobantes (US-54) y 55 de las integraciones y las historias técnicas (US-29, US-30, US-37, US-42, US-45, US-46, US-48, US-55 y US-56) |

##### 4.2.3.2. Aspect Leaders and Collaborators

La Leadership-and-Collaboration Matrix (LACX) del Sprint 3 considera cinco aspectos. Los tres primeros reparten las 35 historias del Sprint entre las aplicaciones y los Web Services con una carga similar:
- la aplicación de campo en Android, con el flujo offline, la captura y el OCR del voucher y la sincronización (US-03, de US-05 a US-13, US-58 y US-59; 64 Story Points);
- el autoservicio web del comprador en Flutter, con la separación, los comprobantes, los contratos y el seguimiento financiero (US-16, de US-18 a US-28 y US-57; 60 Story Points);
- el control financiero y las integraciones de los Web Services, con la verificación de comprobantes, la pasarela de pagos, la firma electrónica y las historias técnicas (US-29, US-30, US-37, US-42, US-45, US-46, US-48 y de US-54 a US-56; 60 Story Points);
- el testing;
- el deployment.

Según lo acordado en la retrospectiva del Sprint 2, cada aspecto de producto lo lidera un integrante distinto del autor de la mayor parte de su código, y ese autor colabora en él, para que el conocimiento no dependa de una sola persona. La [Tabla 4.34](#tabla-4-34) indica el líder (L), que coordina contratos, revisión y entrega del aspecto, y los colaboradores (C).

<a id="tabla-4-34"></a>

**Tabla 4.34**

*Leadership-and-Collaboration Matrix del Sprint 3*

<div style="font-size: 11px; line-height: 1.45;">

| Team Member | GitHub Username | Field App (Android) | Buyer Self-Service (Flutter) | Financial Control & Integrations | Testing | Deployment |
|:---|:---|:---:|:---:|:---:|:---:|:---:|
| Caisahuana Osores, Becker Junior | <span style="white-space: nowrap;">becker693</span> | C | L | C | C | C |
| Capillo Lema, Mía Valentina | <span style="white-space: nowrap;">MiaCL-5</span> | C | C | C | L | C |
| Nuñez Soto, Andy Arturo | <span style="white-space: nowrap;">arturo-ns</span> | C | C | C | C | L |
| Perez Encarnacion, Breithner Rodolfo | <span style="white-space: nowrap;">Breithner1</span> | C | C | L | C | C |
| Rocca Mariaca, Angel Mathias | <span style="white-space: nowrap;">MRMpro13</span> | L | C | C | C | C |

</div>

Las tareas del Sprint Backlog 3 se asignan según esta matriz. El líder de cada aspecto coordina sus historias, y los colaboradores participan en su implementación y en la revisión de sus pull requests:
- **Angel Rocca** integra el flujo de campo de InmoNode-Mobile con los Web Services y lo valida en un dispositivo físico, con Becker Caisahuana, autor de ese código, como colaborador principal. El aspecto incluye el feature de aprendizaje autónomo (US-09), el dibujo de los polígonos catastrales reales en el plano (US-05, Problema #3) y las condiciones de negociación y el documento de identidad en la separación (US-58 y US-59). Becker Caisahuana implementa la captura del documento de identidad, y Breithner Perez, el soporte de ambas correcciones en los Web Services.
- **Becker Caisahuana** coordina en InmoNode-Flutter el autoservicio del comprador, con Angel Rocca como colaborador principal. Construye la separación web con sus acciones al cerrar la simulación (Problema #2), la descarga del cronograma, el comprobante, el contrato y su conformidad, el estado de cuenta, la vista consolidada de lotes, el co-propietario y la galería del proyecto (US-57). Andy Nuñez colabora con los filtros de lotes, las alertas de cuotas, el historial de recibos y el certificado de no adeudo. Becker evalúa además el cifrado de la base local de la aplicación de campo (US-29).
- **Breithner Perez** completa en InmoNode-Backend la verificación de comprobantes (US-54), la pasarela de pagos y la firma electrónica con sus spikes (US-48, US-55, US-30 y US-56), la generación asíncrona de documentos (US-45), el canal en tiempo real (US-42) y los cambios de los Web Services que requieren US-57, US-58 y US-59, con Angel Rocca como colaborador principal. Andy Nuñez colabora con la evaluación de las colas de mensajes (US-37), la paginación de los registros financieros (US-46) y el pago de cuotas desde la aplicación.
- **Mía Capillo** conduce las pruebas de cada historia y su aceptación automatizada BDD en las tres aplicaciones.
- **Andy Nuñez** distribuye las aplicaciones Android con Firebase App Distribution y mantiene los despliegues de Flutter Web en Vercel y de los Web Services en Render, donde registra las credenciales de las integraciones.

##### 4.2.3.3. Sprint Backlog 3

El objetivo del Sprint 3 es completar las funcionalidades del Product Backlog: integrar y validar en un dispositivo físico el flujo de campo de la aplicación Android, llevar a la aplicación Flutter el autoservicio web del comprador y completar en los Web Services el control financiero y las integraciones de pago y de firma, junto con las correcciones de la evaluación según heurísticas del Sprint 2. El Sprint Backlog descompone las 35 historias en 50 tareas, numeradas de T47 a T96 a continuación de las del Sprint 2 y estimadas entre 3 y 8 horas, con un total de 272 horas.

Como el código del flujo de campo ya existe en InmoNode-Mobile, la mayoría de sus tareas validan cada historia en el dispositivo contra los Web Services desplegados, y las de US-58 y US-59 implementan las correcciones de la separación en campo. Las tareas del autoservicio web consumen las operaciones que los Web Services ya exponen. En el backend, las tareas nuevas corresponden a las fotografías del proyecto, las integraciones de pago y de firma, la generación asíncrona de documentos y la paginación.

Las tareas se asignan según la LACX ([Tabla 4.34](#tabla-4-34)): el líder de cada aspecto asume sus tareas principales, y los colaboradores figuran entre paréntesis en la columna Assigned To. La carga es de 61 horas para Breithner Perez, 60 para Angel Rocca, 58 para Becker Caisahuana, 47 para Andy Nuñez y 46 para Mía Capillo. La [Tabla 4.35](#tabla-4-35) presenta el Sprint Backlog con el estado de cada tarea al cierre del Sprint, el 2026-11-29.

<a id="tabla-4-35"></a>

**Tabla 4.35**

*Sprint Backlog 3*

<div style="font-size: 11px; line-height: 1.45;">

| User Story | Work-Item / Task | Description | Estimation (Hours) | Assigned To | Status |
|:---|:---|:---|:---:|:---|:---|
| **Sprint #** | **Sprint 3** | | | | |
| Transversal: Field App | T47 Configurar la aplicación de campo contra los Web Services | Apuntar InmoNode-Mobile a `https://inmonode-backend.onrender.com/api/v1`, crear cuentas FIELD_AGENT de prueba, firmar el APK de release y verificar en un dispositivo físico el inicio de sesión y la descarga del portafolio (US-01 y US-02). | 6 | Angel Rocca (colabora Becker Caisahuana) | Done |
| US-03 Detección automática de conectividad | T48 Validar detección de conectividad | Comprobar en el dispositivo que `ConnectivityMonitor` pasa al modo offline al cortar la red, sin interrumpir el formulario en curso, y que vuelve al modo en línea al recuperarla. | 4 | Angel Rocca | Done |
| US-05 Consulta del plano maestro catastral in situ | T49 Validar el plano con geometrías reales | Registrar en el backend una etapa con lotes de polígonos irregulares; verificar que `CadastralMapCanvas` los dibuja con sus vértices reales desde la caché offline y que la selección muestra área y estado (Problema #3). | 6 | Angel Rocca (colabora Breithner Perez) | Done |
| US-06 Registro de separación de lote offline con validación | T50 Validar separación offline | Ejecutar sin conexión el asistente de separación: selección de un lote disponible, datos del prospecto, bloqueo local del lote y rechazo de un lote ya separado. | 5 | Angel Rocca (colabora Becker Caisahuana) | Done |
| US-58 Registro de condiciones de negociación especial | T51 Agregar condiciones de negociación al asistente | Añadir los campos opcionales de descuento autorizado, bono y observaciones; persistirlos en Room con su migración, mostrar el precio final y rechazar descuentos negativos o mayores o iguales al precio del lote. | 6 | Angel Rocca | Done |
| US-58 Registro de condiciones de negociación especial | T52 Sincronizar condiciones de negociación | Extender el payload de POST /field-sync y la reserva del backend con las condiciones de negociación, con su migración Flyway y su documentación OpenAPI. | 5 | Breithner Perez (colabora Angel Rocca) | Done |
| US-07 Captura fotográfica del voucher de pago | T53 Validar captura del voucher | Probar en el dispositivo la solicitud del permiso de cámara, el rechazo sin permiso, la captura, la confirmación y la asociación de la imagen con la separación. | 4 | Angel Rocca (colabora Becker Caisahuana) | Done |
| US-59 Captura del documento de identidad en la separación | T54 Capturar documento de identidad | Añadir al flujo de separación la captura opcional del documento de identidad con la cámara y `ImageCompressor`; asociarla a la separación y marcar el expediente como «Documento de identidad pendiente» si se omite. | 6 | Becker Caisahuana (colabora Angel Rocca) | Done |
| US-59 Captura del documento de identidad en la separación | T55 Recibir documento de identidad en el backend | Generar la URL de carga y registrar la imagen del documento de identidad de la reserva sincronizada en el almacenamiento compatible con S3 (US-33). | 4 | Breithner Perez (colabora Becker Caisahuana) | Done |
| US-08 Compresión de imagen antes de sincronización | T56 Medir compresión de imágenes | Comparar el tamaño de una muestra de fotografías de vouchers antes y después de `ImageCompressor` y comprobar que siguen siendo legibles para el OCR. | 3 | Angel Rocca | Done |
| US-09 Extracción automatizada de datos mediante OCR | T57 Validar extracción OCR con ML Kit | Ejecutar `MlKitOcrEngine` y `VoucherTextParser` sobre vouchers reales de distintos bancos, medir la precisión de monto, fecha y código de operación y registrar los resultados como cierre del spike US-47. | 8 | Angel Rocca (colabora Becker Caisahuana) | Done |
| US-10 Corrección manual de datos del voucher (Fallback) | T58 Validar corrección manual | Probar en `OcrReviewScreen` la edición de los campos pre-rellenados, la validación del formato de monto y fecha y el guardado de los datos corregidos. | 3 | Angel Rocca | Done |
| US-11 Sincronización automática de registros pendientes | T59 Integrar sincronización con los Web Services desplegados | Ejecutar la sincronización contra POST /field-sync, /vouchers/upload-url y /vouchers en Render; verificar el envío automático al recuperar la conexión y el reintento ante fallos. | 6 | Angel Rocca (colabora Becker Caisahuana) | Done |
| US-12 Manejo de conflictos de concurrencia de lotes | T60 Validar conflictos de disponibilidad | Separar offline un lote que otro agente vende en línea; verificar la respuesta CONFLICT de /field-sync, el aviso en `ConflictScreen` y la reubicación del prospecto. | 5 | Angel Rocca (colabora Breithner Perez) | Done |
| US-13 Visualización de borrador de contrato in situ | T61 Validar vista previa del contrato | Comprobar que el paso de vista previa del asistente proyecta cláusulas, precio, separación y datos del comprador antes de confirmar, también sin conexión. | 4 | Angel Rocca | Done |
| US-29 Spike: Estrategia de encriptación de base de datos local SQLite | T62 Evaluar cifrado de la base local | Evaluar SQLCipher con Room en InmoNode-Mobile, su impacto en tamaño y rendimiento y la gestión de la clave con Android Keystore; documentar la decisión. | 5 | Becker Caisahuana (colabora Angel Rocca) | Done |
| US-16 Filtrado interactivo de lotes en mapa | T63 Construir filtros de lotes | Filtrar los lotes del proyecto por área, precio y estado con los parámetros de GET /projects/{projectId}/lots y mostrar el resultado en la lista y en el plano. | 6 | Andy Nuñez (colabora Becker Caisahuana) | Done |
| US-57 Galería de fotografías del proyecto | T64 Almacenar fotografías del proyecto | Exponer la carga y la consulta de imágenes del proyecto en el almacenamiento compatible con S3; aceptar solo JPG o PNG de hasta 5 MB. | 6 | Breithner Perez (colabora Becker Caisahuana) | Done |
| US-57 Galería de fotografías del proyecto | T65 Mostrar galería del proyecto | Cargar las imágenes desde el back-office y mostrarlas en la cabecera de la ficha del proyecto, con una imagen de respaldo si no tiene fotografías (Problema #1). | 6 | Becker Caisahuana | Done |
| US-18 Descarga de cotización de financiamiento PDF | T66 Descargar cronograma en PDF | Agregar al cierre de la simulación la acción secundaria «Descargar cronograma en PDF», que consume GET /quotations/{quotationId}/download en Android y Web (Problema #2). | 4 | Becker Caisahuana | Done |
| US-19 Solicitud formal de separación de lote desde web | T67 Construir solicitud de separación web | Agregar al cierre de la simulación la acción principal «Separar lote» (Problema #2); consumir POST /lots/{lotId}/separation-requests, pedir los datos del comprador en su primera separación y mostrar el bloqueo de una hora o el rechazo por concurrencia. | 8 | Becker Caisahuana (colabora Angel Rocca) | Done |
| US-20 Carga manual de comprobante de pago web | T68 Adjuntar comprobante web | Seleccionar la imagen del comprobante, cargarla con POST /vouchers/upload-url, registrarla con POST /vouchers y mostrar su estado de verificación. | 6 | Becker Caisahuana | Done |
| US-21 Visualización centralizada de contratos | T69 Consultar contrato digital | Mostrar el contrato y sus anexos con GET /reservations/{transactionId}/contract. | 4 | Becker Caisahuana | Done |
| US-22 Conformidad digital de términos contractuales | T70 Registrar conformidad contractual | Registrar la conformidad preliminar del comprador con POST /contracts/{contractId}/acknowledgment y reflejarla en el contrato. | 3 | Becker Caisahuana | Done |
| US-23 Visualización del estado de cuenta consolidado | T71 Mostrar estado de cuenta | Presentar el saldo pendiente y las cuotas pagadas, próximas y vencidas con GET /reservations/{transactionId}/account-statement. | 6 | Becker Caisahuana (colabora Angel Rocca) | Done |
| US-24 Notificaciones de vencimiento de cuotas | T72 Mostrar alertas de cuotas | Verificar el recordatorio diario por correo de las cuotas próximas a vencer y mostrar en la aplicación las cuotas próximas y vencidas. | 5 | Andy Nuñez (colabora Breithner Perez) | Done |
| US-25 Historial de recibos financieros validados | T73 Mostrar historial de recibos | Listar los comprobantes validados con GET /reservations/{transactionId}/payment-evidences, con su fecha, monto y estado. | 4 | Andy Nuñez (colabora Becker Caisahuana) | Done |
| US-26 Generación del certificado de no adeudo | T74 Descargar certificado de no adeudo | Habilitar la descarga con GET /account-statements/{accountStatementId}/no-debt-certificate cuando todas las cuotas estén pagadas. | 3 | Andy Nuñez | Done |
| US-27 Consolidación de múltiples activos (Dashboard) | T75 Construir vista consolidada de lotes | Reunir los lotes del comprador con GET /account-statements en una vista con el saldo total y el avance de pago de cada lote. | 6 | Becker Caisahuana | Done |
| US-28 Designación de co-propietario o cónyuge | T76 Registrar co-propietario | Registrar los datos del co-titular con POST /reservations/{transactionId}/co-owner, validar su documento y reflejarlo en el contrato. | 4 | Becker Caisahuana | Done |
| US-54 Verificación financiera de comprobantes de pago | T77 Construir bandeja de verificación | Crear en el back-office la bandeja del control financiero: listar GET /verifications/pending y aprobar o rechazar con motivo mediante /verifications/{evidenceId}/approve y /reject. | 6 | Breithner Perez (colabora Becker Caisahuana) | Done |
| US-48 Spike: Integración de pasarela de pagos web (Stripe) | T78 Evaluar pasarela Stripe | Prototipar en el modo de prueba de Stripe un cobro con tarjeta tokenizada y la recepción de su webhook; documentar el flujo y las credenciales. | 5 | Breithner Perez (colabora Angel Rocca) | Done |
| US-55 Integración de la pasarela de pagos para el cobro de cuotas | T79 Integrar cobro de cuotas con Stripe | Implementar el cobro de la cuota con PaymentIntents, el webhook con verificación de firma, la correlación con la cuota y la idempotencia, para acreditar el pago solo cuando Stripe lo confirma. | 8 | Breithner Perez (colabora Angel Rocca) | Done |
| US-55 Integración de la pasarela de pagos para el cobro de cuotas | T80 Pagar cuota desde la aplicación | Agregar en el estado de cuenta el pago de una cuota pendiente con el formulario de pago de Stripe y mostrar su resultado. | 5 | Andy Nuñez (colabora Breithner Perez) | Done |
| US-30 Spike: Evaluación de proveedores de firma electrónica cualificada | T81 Evaluar proveedores de firma electrónica | Probar con DocuSeal el envío de un contrato y el callback de firma, compararlo con DocuSign, Firma Perú y otras opciones y documentar la decisión. | 5 | Breithner Perez (colabora Angel Rocca) | Done |
| US-56 Integración del proveedor de firma electrónica para contratos | T82 Integrar firma electrónica | Enviar el contrato emitido al proveedor, procesar el callback con correlación e idempotencia, reintentar con espera creciente y marcar el lote como vendido al confirmarse la firma. | 8 | Breithner Perez (colabora Angel Rocca) | Done |
| US-37 Spike: Arquitectura de colas de mensajes (RabbitMQ) | T83 Evaluar colas de mensajes | Prototipar con CloudAMQP un productor y un consumidor de Spring AMQP y documentar la configuración y los límites del plan gratuito. | 4 | Andy Nuñez (colabora Breithner Perez) | Done |
| US-45 Generación asíncrona de documentos PDF | T84 Generar documentos PDF de forma asíncrona | Publicar en la cola las solicitudes de contrato y de cotización en PDF, generarlas en un consumidor con PDFBox y avisar cuando el documento esté listo. | 8 | Breithner Perez (colabora Andy Nuñez) | Done |
| US-42 Sincronización de estados en tiempo real (WebSockets) | T85 Actualizar disponibilidad en tiempo real | Verificar el canal WebSocket /projects/{projectId}/events y suscribir la ficha del proyecto para actualizar el estado de los lotes sin recargar. | 6 | Breithner Perez (colabora Becker Caisahuana) | Done |
| US-46 Paginación optimizada de registros financieros | T86 Paginar registros financieros | Paginar GET /verifications/pending y GET /reservations/{transactionId}/payment-evidences con el formato de página y límite de GET /vouchers, y documentarlo en OpenAPI. | 4 | Andy Nuñez (colabora Breithner Perez) | Done |
| Transversal: Testing | T87 Probar el flujo de campo en el dispositivo | Ejecutar en un dispositivo físico los criterios de aceptación de US-03 a US-13, US-58 y US-59 y registrar la versión, el dispositivo y el resultado de cada escenario. | 8 | Mía Capillo (colabora Angel Rocca) | Done |
| Transversal: Testing | T88 Automatizar pruebas del flujo de campo | Agregar pruebas unitarias de los casos de uso de separación, sincronización, conflictos y negociación, y una prueba instrumentada de las migraciones de Room. | 8 | Mía Capillo (colabora Becker Caisahuana) | Done |
| Transversal: Testing | T89 Probar el autoservicio web | Probar con flutter_test los ViewModels y casos de uso de US-16, de US-18 a US-28 y de US-57, con dobles de los Web Services. | 8 | Mía Capillo (colabora Becker Caisahuana) | Done |
| Transversal: Testing | T90 Completar aceptación BDD del comprador | Escribir en Gherkin y automatizar con bdd_widget_test los escenarios de separación, comprobante, contrato y estado de cuenta, incluido el escenario 4 de US-19. | 8 | Mía Capillo (colabora Becker Caisahuana) | Done |
| Transversal: Testing | T91 Probar integraciones de pago, firma y verificación | Agregar pruebas de integración con PostgreSQL en Testcontainers para el webhook repetido, el callback de firma repetido y la aprobación y el rechazo de comprobantes. | 8 | Mía Capillo (colabora Breithner Perez) | Done |
| Transversal: Testing | T92 Ejecutar prueba de extremo a extremo | Recorrer contra los Web Services desplegados la separación en campo, la sincronización, la verificación del comprobante, el contrato, la conformidad y el pago de una cuota, y registrar la evidencia. | 6 | Mía Capillo (colabora el equipo) | Done |
| Transversal: Deployment | T93 Distribuir la aplicación de campo | Generar el APK de release de InmoNode-Mobile, distribuirlo con Firebase App Distribution y registrar la versión, los testers y la captura de la consola. | 5 | Andy Nuñez (colabora Angel Rocca) | Done |
| Transversal: Deployment | T94 Configurar credenciales de integraciones | Registrar en Render las credenciales de Stripe, DocuSeal y CloudAMQP como variables de entorno, sin exponerlas en el repositorio (US-44), y verificar GET /health. | 4 | Andy Nuñez (colabora Breithner Perez) | Done |
| Transversal: Deployment | T95 Publicar la versión final de Flutter Web | Desplegar en Vercel la aplicación con el autoservicio completo y verificar las rutas nuevas y los orígenes CORS. | 4 | Andy Nuñez (colabora Becker Caisahuana) | Done |
| Transversal: Deployment | T96 Distribuir la aplicación Flutter para Android | Generar el APK de InmoNode-Flutter con las historias del Sprint 3 y distribuirlo con Firebase App Distribution. | 3 | Andy Nuñez (colabora Becker Caisahuana) | Done |

</div>

El tablero está disponible en [Trello: NovaCorp-InmoNode Sprint 3](https://trello.com/b/R3loQAcz/novacorp-inmonode-sprint-3) y la [Figura 4.65](#figura-4-65) muestra su estado al 2026-11-29.

<a id="figura-4-65"></a>

**Figura 4.65**

*Tablero del Sprint 3 en Trello al 2026-11-29*

<p align="center">
<img src="../assets/sprint3.jpg" alt="Tablero del Sprint 3 en Trello con las columnas Sprint Info, To Do, In Process, To Review y Done; las 50 tareas están en Done" width="1000" style="max-width: 100%; height: auto;"/>
</p>

El tablero contiene la tarjeta del objetivo, con el alcance y la Definition of Done, las 35 historias con sus Story Points y su lista de criterios de aceptación, y las 50 tareas con su descripción y su estimación en horas. A la fecha de la captura las 50 tareas se encuentran en Done, el mismo estado que registra la [Tabla 4.35](#tabla-4-35), y los criterios de aceptación de las 35 historias están marcados como cumplidos.

##### 4.2.3.4. Development Evidence for Sprint Review

Durante el Sprint 3 se implementaron nuevas funcionalidades en la aplicación Flutter y en los Web Services de InmoNode, y se integró con ellos el flujo de campo de la aplicación Android. En la aplicación Flutter se desarrollaron los flujos de autoservicio del comprador, la separación de lotes, la consulta y actualización de datos personales, la visualización de contratos, los comprobantes y el seguimiento financiero. También se incorporaron mejoras de interfaz, soporte para iOS, validaciones de documentos y pruebas de aceptación. En el backend se implementaron mejoras en el control financiero, la gestión de fotografías de proyectos, la paginación de registros, los pagos mediante Stripe y la firma electrónica de contratos. Esta sección relaciona los commits y pull requests de los tres repositorios con las funcionalidades desarrolladas durante el Sprint.

**Aplicación móvil y web (Flutter)**

La revisión de la aplicación corresponde a la rama `main` del repositorio [InmoNode-Flutter](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter), cuyo último commit visible en las evidencias es [a1821ef](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/a1821ef), correspondiente a la integración del pull request #12, realizada el 28 de noviembre de 2026.

Durante el Sprint se integraron los pull requests [#7](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/pull/7), [#8](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/pull/8), [#9](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/pull/9), [#10](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/pull/10), [#11](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/pull/11) y [#12](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/pull/12). Estas integraciones incorporaron las funcionalidades del autoservicio del comprador, las mejoras del flujo de separación, las correcciones identificadas durante la validación y las versiones de compilación correspondientes al Sprint 3.

En el autoservicio del comprador se implementó la visualización de los datos registrados desde el back-office y la posibilidad de corregirlos desde el perfil. También se añadió la solicitud de los datos del comprador antes de realizar su primera separación. En el simulador de financiamiento se convirtió la acción «Separar lote» en la acción principal, incorporando mensajes para explicar los rechazos de separación y el periodo de bloqueo de una hora. Asimismo, se mejoró la actualización de la sección Mis lotes después de realizar operaciones sobre un lote.

En el apartado financiero se incorporaron la visualización del avance de los pagos, el saldo pendiente, las cuotas canceladas y las cifras correspondientes a cada lote. También se desarrollaron filtros por rango de área para los lotes y una galería de fotografías en la cabecera de los proyectos.

En la gestión documental se implementó la lectura completa del contrato antes de registrar la conformidad, la visualización de los contratos y la apertura de los archivos de comprobantes desde la bandeja de verificación. Se añadieron validaciones para los archivos adjuntos, permitiendo imágenes JPG, PNG y documentos PDF de hasta 5 MB. También se incorporaron mejoras para explicar los errores durante las cargas y facilitar la apertura de documentos locales en el entorno de desarrollo.

La interfaz recibió ajustes para dispositivos móviles, incorporación de la tipografía Josefin Sans, integración del logotipo de InmoNode y traducción al español de los textos propios de Material. Finalmente, se incorporó la plataforma iOS, junto con la configuración de compilación sin firma para CI, los selectores de fotografías y comprobantes, y el retorno a la aplicación después de realizar una operación bancaria.

Para los builds del Sprint 3 se registraron las versiones `0.3.0+3` y `0.3.1+4`, correspondientes a los commits [2c068ec](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/2c068ec) y [05cc0d8](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/05cc0d8).

La [Tabla 4.36](#tabla-4-36) presenta las principales integraciones registradas en el repositorio Flutter.

<a id="tabla-4-36"></a>

**Tabla 4.36**

*Commits de integración de la aplicación Flutter en el Sprint 3*

| Repository | Branch | Commit Id | Commit Message | Committed on (Date) |
|:---|:---|:---|:---|:---|
| InmoNode-Flutter | feature/sprint-3 → develop | [61e2206](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/61e2206) | Merge pull request #7 | 2026-11-28 |
| InmoNode-Flutter | develop → main | [d314221](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/d314221) | Merge pull request #8 | 2026-11-28 |
| InmoNode-Flutter | chore/release-0.3.0 → develop | [69e423d](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/69e423d) | Merge pull request #9 | 2026-11-28 |
| InmoNode-Flutter | develop → main | [a2b1aca](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/a2b1aca) | Merge pull request #10 | 2026-11-28 |
| InmoNode-Flutter | fix/sprint-3-feedback → develop | [31d545e](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/31d545e) | Merge pull request #11 | 2026-11-28 |
| InmoNode-Flutter | develop → main | [a1821ef](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/a1821ef) | Merge pull request #12 | 2026-11-28 |

La [Figura 4.66](#figura-4-66) muestra en GitHub los seis pull requests integrados durante el Sprint, cada uno con sus verificaciones de GitHub Actions aprobadas.

<a id="figura-4-66"></a>

**Figura 4.66**

*Pull requests integrados en InmoNode-Flutter del 18 al 29 de noviembre de 2026*

<p align="center">
  <img src="../assets/sprint3/dev-flutter-prs.png" alt="Lista de GitHub con los pull requests #7 a #12 de InmoNode-Flutter integrados y sus verificaciones aprobadas" width="1000" style="max-width: 100%; height: auto;" />
</p>

**Backend**

La revisión del backend corresponde a la rama `main` del repositorio [InmoNode-Backend](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend), cuyo último commit visible en las evidencias es [493dbbc](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/493dbbc), correspondiente a la integración del pull request #49, realizada el 28 de noviembre de 2026.

Durante el Sprint se integraron los pull requests #21 al #49: 16 en `develop`, con las funcionalidades y las correcciones, y 13 de `develop` a `main`, que publican cada entrega en Render. Los primeros corrigen las cuentas de producción del agente de campo (#21 y #23, T47) y agregan las condiciones de negociación de la separación de campo (#25, T52), el documento de identidad del comprador (#27, T55), la generación asíncrona de los PDF de cotizaciones y contratos (#29, T84) y el cronograma legible de la cotización (#31). Los siguientes incorporan las funcionalidades relacionadas con las fotografías de los proyectos, la paginación de los registros financieros, los pagos de cuotas, la firma electrónica y la verificación de comprobantes.

En la gestión de proyectos se implementó la carga, almacenamiento y registro de fotografías, permitiendo posteriormente consultar las imágenes para mostrarlas en la galería de cada proyecto. También se incorporó la paginación de los comprobantes de pago y de la bandeja de verificación financiera, además de una implementación compartida para responder las consultas paginadas.

En el componente financiero se implementó la vinculación del archivo del comprobante con la bandeja de verificación y la visualización de los contratos que el personal administrativo debe emitir. Se incorporaron mejoras para que el personal financiero pueda iniciar sesión con una cuenta de producción y acceder a las operaciones correspondientes a su función.

También se desarrolló la integración del cobro de cuotas mediante Stripe, incluyendo el procesamiento del webhook para acreditar el pago una vez recibida la confirmación de la pasarela. Para los contratos se implementó el envío al proveedor de firma electrónica, la incorporación de la cláusula de firma electrónica y la actualización del estado del lote cuando se confirma la firma.

Adicionalmente, se implementaron ajustes para ejecutar la revisión diaria de cuotas cuando el backend vuelve a estar disponible después de su horario programado. Se incorporaron cambios para identificar al comprador mediante los datos registrados y solicitar su información antes de realizar su primera separación.

Los pull requests integrados incluyen el [#33](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/33), para la cuenta de acceso del personal financiero; el [#35](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/35), para la paginación de registros financieros; el [#36](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/36), para las fotografías de los proyectos; el [#38](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/38), para los pagos de cuotas; el [#39](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/39), para la firma electrónica; el [#40](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/40), para las pruebas de integración financieras; el [#44](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/44), para la cláusula de firma electrónica; el [#46](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/46), para las mejoras del back-office financiero; y el [#48](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/48), para los datos del comprador.

La [Tabla 4.37](#tabla-4-37) presenta las integraciones registradas en el repositorio backend.

<a id="tabla-4-37"></a>

**Tabla 4.37**

*Commits de integración del backend en el Sprint 3*

| Repository | Branch | Commit Id | Commit Message | Committed on (Date) |
|:---|:---|:---|:---|:---|
| InmoNode-Backend | fix/T47-prod-field-agent-account → develop | [8012bb5](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/8012bb5) | Merge pull request #21 | 2026-11-18 |
| InmoNode-Backend | develop → main | [c081981](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/c081981) | Merge pull request #22 | 2026-11-18 |
| InmoNode-Backend | fix/T47-prod-field-agent-password → develop | [894d75f](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/894d75f) | Merge pull request #23 | 2026-11-18 |
| InmoNode-Backend | develop → main | [588cf88](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/588cf88) | Merge pull request #24 | 2026-11-18 |
| InmoNode-Backend | feature/T52-negotiation-terms → develop | [93476c5](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/93476c5) | Merge pull request #25 | 2026-11-21 |
| InmoNode-Backend | develop → main | [d16c26f](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/d16c26f) | Merge pull request #26 | 2026-11-21 |
| InmoNode-Backend | feature/T55-identity-document → develop | [94247e3](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/94247e3) | Merge pull request #27 | 2026-11-21 |
| InmoNode-Backend | develop → main | [00545ef](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/00545ef) | Merge pull request #28 | 2026-11-21 |
| InmoNode-Backend | feature/T84-async-documents → develop | [e6c7b62](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/e6c7b62) | Merge pull request #29 | 2026-11-21 |
| InmoNode-Backend | develop → main | [27618b4](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/27618b4) | Merge pull request #30 | 2026-11-21 |
| InmoNode-Backend | fix/quotation-pdf-table → develop | [989e567](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/989e567) | Merge pull request #31 | 2026-11-21 |
| InmoNode-Backend | develop → main | [a68ee69](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/a68ee69) | Merge pull request #32 | 2026-11-21 |
| InmoNode-Backend | fix/prod-finance-staff-account → develop | [aa28c73](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/aa28c73) | Merge pull request #33 | 2026-11-21 |
| InmoNode-Backend | develop → main | [9dab364](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/9dab364) | Merge pull request #34 | 2026-11-21 |
| InmoNode-Backend | feature/T86-paginate-financial-records → develop | [627334f](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/627334f) | Merge pull request #35 | 2026-11-22 |
| InmoNode-Backend | feature/T64-project-images → develop | [65286b3](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/65286b3) | Merge pull request #36 | 2026-11-22 |
| InmoNode-Backend | develop → main | [f75973f](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/f75973f) | Merge pull request #37 | 2026-11-22 |
| InmoNode-Backend | feature/T79-installment-payments → develop | [da3b7e4](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/da3b7e4) | Merge pull request #38 | 2026-11-25 |
| InmoNode-Backend | feature/T82-contract-signature → develop | [0e8272f](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/0e8272f) | Merge pull request #39 | 2026-11-25 |
| InmoNode-Backend | feature/T91-integration-tests → develop | [a34ca7b](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/a34ca7b) | Merge pull request #40 | 2026-11-25 |
| InmoNode-Backend | develop → main | [69b83f5](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/69b83f5) | Merge pull request #41 | 2026-11-25 |
| InmoNode-Backend | develop → main | [70262c5](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/70262c5) | Merge pull request #43 | 2026-11-25 |
| InmoNode-Backend | feature/e-signature-clause → develop | [dec608e](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/dec608e) | Merge pull request #44 | 2026-11-25 |
| InmoNode-Backend | develop → main | [8554c1d](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/8554c1d) | Merge pull request #45 | 2026-11-25 |
| InmoNode-Backend | fix/finance-back-office-gaps → develop | [dbef357](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/dbef357) | Merge pull request #46 | 2026-11-27 |
| InmoNode-Backend | develop → main | [cbd4e98](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/cbd4e98) | Merge pull request #47 | 2026-11-27 |
| InmoNode-Backend | feature/US-19-buyer-profile → develop | [b953865](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/b953865) | Merge pull request #48 | 2026-11-28 |
| InmoNode-Backend | develop → main | [493dbbc](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/493dbbc) | Merge pull request #49 | 2026-11-28 |

Los commits individuales que complementan estas integraciones incluyen [90485c5](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/90485c5), para subir y registrar las fotografías de los proyectos; [89c3379](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/89c3379), para mostrar la galería en la página del proyecto; [92c954c](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/92c954c), para paginar los comprobantes de pago; [6520bcc](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/6520bcc), para paginar la bandeja de verificación; [eb721ee](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/eb721ee), para cobrar cuotas mediante Stripe; [d4cb581](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/d4cb581), para enviar contratos a firma y vender el lote una vez firmado; y [f7d8902](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/f7d8902), para agregar la cláusula de firma electrónica.

El historial también registra el pull request #42 como una corrección relacionada con la revisión diaria de cuotas, mediante el commit [3d452bf](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/commit/3d452bf).

La [Figura 4.67](#figura-4-67) muestra los 16 pull requests integrados en `develop`, cada uno con la verificación `Build and tests` de GitHub Actions aprobada (1/1).

<a id="figura-4-67"></a>

**Figura 4.67**

*Pull requests integrados en la rama develop de InmoNode-Backend del 18 al 29 de noviembre de 2026*

<p align="center">
  <img src="../assets/sprint3/dev-backend-prs.png" alt="Lista de GitHub con los 16 pull requests de InmoNode-Backend integrados en develop, del #21 al #48, con la verificación Build and tests aprobada" width="640" style="max-width: 100%; height: auto;" />
</p>

**Aplicación Android de campo (InmoNode-Mobile)**

La revisión de la aplicación corresponde a la rama `main` del repositorio [InmoNode-Mobile](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile), en el commit [e40ac57](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/e40ac57), que integró el pull request #30 con la versión 1.2.1 el 30 de noviembre de 2026. El código del flujo de campo se incorporó durante el Sprint 1. En el Sprint 3 se integraron los pull requests #6 al #30: 23 en `develop`, con las funcionalidades, las correcciones y las pruebas, y 2 de `develop` a `main`, que publican las versiones 1.2.0 (#27) y 1.2.1 (#30).

Las integraciones preparan la compilación de release firmada (#6, T47); mantienen el aviso de modo sin conexión y la sesión del agente tras expirar el token de acceso (#7 y #10, US-03); descartan el voucher de un borrador cancelado (#8, US-06); agregan a la separación las condiciones de negociación (#9, US-58) y la captura del documento de identidad del comprador (#22, T54); envían los registros de campo en segundo plano con reintentos (#11, US-11) y avisan al agente de los conflictos de disponibilidad (#12, US-12); miden la compresión del voucher en el dispositivo (#13, US-08), leen los campos del voucher por fila y con los formatos peruanos más comunes (#14, US-09) y señalan el campo por corregir (#15, US-10); y generan sin conexión el contrato preliminar en PDF (#16, US-13). Además, dibujan en el plano los lotes de polígonos irregulares (#20, T49), descartan el voucher ilegible una vez confirmado su reemplazo (#21, T58), automatizan las pruebas del flujo de campo (#23, T88), documentan el spike de SQLCipher para la base de datos de campo (#24, T62) y alinean la interfaz con la guía de estilos y los mockups (#25). La versión 1.2.1 solo cambia el ícono de la aplicación (#28 y #29).

La [Tabla 4.38](#tabla-4-38) presenta las integraciones registradas en el repositorio de la aplicación Android.

<a id="tabla-4-38"></a>

**Tabla 4.38**

*Commits de integración de la aplicación Android en el Sprint 3*

| Repository | Branch | Commit Id | Commit Message | Committed on (Date) |
|:---|:---|:---|:---|:---|
| InmoNode-Mobile | chore/T47-release-setup → develop | [a5dfb28](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/a5dfb28) | Merge pull request #6 | 2026-11-18 |
| InmoNode-Mobile | fix/US-03-connectivity-state → develop | [f3f7ec6](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/f3f7ec6) | Merge pull request #7 | 2026-11-18 |
| InmoNode-Mobile | fix/US-06-discard-draft-voucher → develop | [5e9dbad](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/5e9dbad) | Merge pull request #8 | 2026-11-18 |
| InmoNode-Mobile | feature/US-58-negotiation-terms → develop | [1aef209](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/1aef209) | Merge pull request #9 | 2026-11-18 |
| InmoNode-Mobile | fix/US-03-session-expiry → develop | [bd06dda](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/bd06dda) | Merge pull request #10 | 2026-11-18 |
| InmoNode-Mobile | feature/US-11-background-sync → develop | [5559551](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/5559551) | Merge pull request #11 | 2026-11-18 |
| InmoNode-Mobile | feature/US-12-lot-conflicts → develop | [1a35874](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/1a35874) | Merge pull request #12 | 2026-11-19 |
| InmoNode-Mobile | feature/US-08-compression-check → develop | [5b3c976](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/5b3c976) | Merge pull request #13 | 2026-11-19 |
| InmoNode-Mobile | feature/US-09-ocr-precision → develop | [c85ff03](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/c85ff03) | Merge pull request #14 | 2026-11-19 |
| InmoNode-Mobile | feature/US-10-manual-correction → develop | [f15310b](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/f15310b) | Merge pull request #15 | 2026-11-19 |
| InmoNode-Mobile | feature/US-13-contract-preview → develop | [e7f8ac3](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/e7f8ac3) | Merge pull request #16 | 2026-11-19 |
| InmoNode-Mobile | fix/field-app-follow-ups → develop | [6b511e3](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/6b511e3) | Merge pull request #17 | 2026-11-19 |
| InmoNode-Mobile | fix/field-app-ui-nits → develop | [87e1382](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/87e1382) | Merge pull request #18 | 2026-11-20 |
| InmoNode-Mobile | fix/sync-summary-and-hold-dates → develop | [eb39b75](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/eb39b75) | Merge pull request #19 | 2026-11-20 |
| InmoNode-Mobile | fix/T49-irregular-plan-lots → develop | [a42045f](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/a42045f) | Merge pull request #20 | 2026-11-21 |
| InmoNode-Mobile | fix/T58-superseded-voucher → develop | [3b89b2e](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/3b89b2e) | Merge pull request #21 | 2026-11-21 |
| InmoNode-Mobile | feature/T54-identity-document → develop | [9f34175](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/9f34175) | Merge pull request #22 | 2026-11-21 |
| InmoNode-Mobile | feature/T88-field-flow-tests → develop | [90f5ee3](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/90f5ee3) | Merge pull request #23 | 2026-11-21 |
| InmoNode-Mobile | spike/T62-sqlcipher → develop | [e5158be](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/e5158be) | Merge pull request #24 | 2026-11-21 |
| InmoNode-Mobile | fix/ui-ux-review → develop | [966be2f](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/966be2f) | Merge pull request #25 | 2026-11-21 |
| InmoNode-Mobile | chore/release-1.2.0 → develop | [81d990a](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/81d990a) | Merge pull request #26 | 2026-11-21 |
| InmoNode-Mobile | develop → main | [ef41327](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/ef41327) | Merge pull request #27 | 2026-11-21 |
| InmoNode-Mobile | fix/field-app-launcher-icon → develop | [9979029](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/9979029) | Merge pull request #28 | 2026-11-30 |
| InmoNode-Mobile | chore/release-1.2.1 → develop | [006578a](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/006578a) | Merge pull request #29 | 2026-11-30 |
| InmoNode-Mobile | develop → main | [e40ac57](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/e40ac57) | Merge pull request #30 | 2026-11-30 |

La [Figura 4.68](#figura-4-68) muestra los 21 pull requests integrados en `develop` hasta la versión 1.2.0.

<a id="figura-4-68"></a>

**Figura 4.68**

*Pull requests integrados en la rama develop de InmoNode-Mobile del 18 al 29 de noviembre de 2026*

<p align="center">
  <img src="../assets/sprint3/dev-mobile-prs.png" alt="Lista de GitHub con los 21 pull requests de InmoNode-Mobile integrados en develop, del #6 al #26" width="640" style="max-width: 100%; height: auto;" />
</p>


##### 4.2.3.5. Testing Suite Evidence for Sprint Review

Durante el Sprint 3 se ampliaron las pruebas automatizadas para verificar las funcionalidades del autoservicio del comprador y las operaciones financieras de InmoNode. Las pruebas de la aplicación Flutter cubren la separación de lotes, los mensajes y estados del comprador, la descarga del cronograma en PDF, las fechas de vencimiento, los comprobantes, los co-propietarios, las fotografías de los proyectos y la gestión de contratos. En el backend se ejecutaron pruebas de integración relacionadas con los pagos, la firma electrónica y la verificación de comprobantes, y en la aplicación Android, las pruebas unitarias del flujo de campo. Esta sección presenta los resultados obtenidos en los workflows de integración continua de Flutter y del backend y en la ejecución local de la suite de la aplicación Android.

**Aplicación Flutter.** En [InmoNode-Flutter](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter) se ejecutaron las pruebas automatizadas mediante el workflow `Analysis and tests` de GitHub Actions.

El workflow comprende tres etapas principales: la comprobación de que los escenarios de aceptación coincidan con sus archivos `.feature`, el análisis estático del código y la ejecución de las pruebas unitarias y de widgets. En la ejecución mostrada, las tres etapas finalizaron correctamente. La suite de pruebas unitarias y de widgets, ejecutada mediante `flutter test --exclude-tags acceptance`, registró **304 pruebas aprobadas**, sin fallos visibles en el resultado.

También se ejecutó la etapa `Acceptance scenarios (BDD)`, que comprueba los escenarios de aceptación definidos para las funcionalidades del comprador y del back-office del catálogo. En la ejecución [46210304051](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/actions/runs/46210304051), sobre el commit `a1821ef` de `main`, se aprobaron los **28 escenarios**, sin fallos, de las historias US-14, US-15, US-17, de US-19 a US-23 y de US-51 a US-53.

La [Figura 4.69](#figura-4-69) muestra el resultado del workflow de Flutter CI, incluyendo el análisis estático, la ejecución de las pruebas unitarias y de widgets y la etapa de aceptación BDD.

<a id="figura-4-69"></a>

**Figura 4.69**

*Resultados de análisis y pruebas automatizadas de InmoNode-Flutter en el Sprint 3*

<p align="center">
<img src="../assets/sprint3/sprint3-flutter-ci-tests.jpeg" alt="Ejecución de Analysis and tests de Flutter CI con 304 pruebas unitarias y de widgets aprobadas y las etapas de análisis y BDD satisfactorias" width="1000" style="max-width: 100%; height: auto;"/>
</p>

La [Figura 4.70](#figura-4-70) muestra el resumen de la etapa de aceptación, con la historia, el feature, el escenario, el resultado y el tiempo de cada escenario.

<a id="figura-4-70"></a>

**Figura 4.70**

*Resultados de los escenarios de aceptación BDD de InmoNode-Flutter en el Sprint 3*

<p align="center">
  <img src="../assets/sprint3/testing-flutter-ci-acceptance.png" alt="Resumen Acceptance results (BDD) de Flutter CI con 28 escenarios aprobados y ninguno fallido" width="1000" style="max-width: 100%; height: auto;" />
</p>

**Web Services (Backend).** En [InmoNode-Backend](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend) se ejecutó el workflow `Build and tests` de GitHub Actions, encargado de compilar el proyecto y ejecutar su suite automatizada.

La ejecución finalizada el 28 de noviembre de 2026 registró **649 pruebas ejecutadas, 0 fallos, 0 errores y 4 pruebas omitidas**. El proceso terminó con el mensaje `BUILD SUCCESS`, confirmando que la compilación y las pruebas del backend finalizaron correctamente.

Dentro de las pruebas ejecutadas se encuentran las relacionadas con la configuración de seguridad, autenticación JWT y el contexto principal de la aplicación. El resultado permite comprobar que los Web Services mantienen su funcionamiento durante la incorporación de las nuevas funcionalidades financieras y las integraciones desarrolladas en el Sprint 3.

La [Figura 4.71](#figura-4-71) presenta el resultado de la ejecución del backend, donde se observa el resumen de las pruebas y la finalización exitosa de la compilación.

<a id="figura-4-71"></a>

**Figura 4.71**

*Resultados de compilación y pruebas automatizadas de InmoNode-Backend en el Sprint 3*

<p align="center">
<img src="../assets/sprint3/sprint3-backend-ci-tests.jpeg" alt="Ejecución de Backend CI con 649 pruebas, cero fallos, cero errores, cuatro omitidas y BUILD SUCCESS" width="1000" style="max-width: 100%; height: auto;"/>
</p>

**Aplicación Android de campo.** En [InmoNode-Mobile](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile) se ejecutó localmente la suite de pruebas unitarias con la tarea `:app:testDebugUnitTest` de Gradle. El reporte se generó el 29 de noviembre de 2026, cuando la última revisión del repositorio era la de la versión 1.2.0 ([ef41327](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/ef41327)), y registra **203 pruebas, 0 fallos y 0 omitidas**. Las pruebas cubren la detección de conectividad, la separación y su cancelación, la sincronización y sus conflictos, las condiciones de negociación, el contrato preliminar, el inicio de sesión y la sesión del agente, y la lectura OCR, la corrección y el documento de identidad del voucher. La versión 1.2.1 solo cambia el ícono de la aplicación, por lo que no modifica estas pruebas.

<a id="figura-4-72"></a>

**Figura 4.72**

*Resultados de las pruebas unitarias de InmoNode-Mobile en el Sprint 3*

<p align="center">
  <img src="../assets/sprint3/testing-mobile-unit.png" alt="Reporte de Gradle de app:testDebugUnitTest con 203 pruebas, 0 fallos, 0 omitidas y 100 por ciento de éxito" width="800" style="max-width: 100%; height: auto;" />
</p>

**Relación de las pruebas con el Sprint Backlog 3**

El Sprint Backlog 3 contempla las tareas de testing T87 a T92, distribuidas entre las aplicaciones y los Web Services. Estas tareas permiten verificar el comportamiento de las funcionalidades implementadas y la integración entre los diferentes componentes de InmoNode.

La [Tabla 4.39](#tabla-4-39) relaciona las tareas de testing con las evidencias obtenidas durante la ejecución del Sprint.

<a id="tabla-4-39"></a>

**Tabla 4.39**

*Resultados y evidencias de testing del Sprint 3*

| Repository | Work Item | Type | Behavior Covered | Result |
|:---|:---|:---|:---|:---|
| InmoNode-Mobile | T87 | Physical Device Testing | Validación del flujo de campo, conectividad, separación y sincronización en Android. | Ejecución de la versión 1.2.0 en un HONOR RKY-LX3 con Android 14 (sección 4.2.3.6, Figuras 4.73 a 4.81). En esa ejecución no se envió la separación a producción. |
| InmoNode-Mobile | T88 | Unit / Instrumented | Pruebas de separación, sincronización, conflictos y migraciones de Room. | 203 pruebas unitarias, 0 fallos y 0 omitidas en la ejecución local de `:app:testDebugUnitTest` ([Figura 4.72](#figura-4-72)). Las pruebas instrumentadas no tienen evidencia de ejecución. |
| InmoNode-Flutter | T89 | Unit / Widget | ViewModels y casos de uso del autoservicio web del comprador. | 304 pruebas aprobadas. |
| InmoNode-Flutter | T90 | Acceptance (BDD) | Escenarios de separación, comprobantes, contratos y estado de cuenta. | 28 escenarios BDD aprobados y 0 fallidos ([Figura 4.70](#figura-4-70)). |
| InmoNode-Backend | T91 | Integration | Webhooks de pago, callbacks de firma electrónica y aprobación y rechazo de comprobantes. | 649 pruebas, 0 fallos, 0 errores y 4 omitidas en la suite completa. |
| InmoNode-Mobile / InmoNode-Flutter / InmoNode-Backend | T92 | End-to-End | Recorrido completo de separación, sincronización, verificación, contrato, conformidad y pago de una cuota. | Recorrido web ejecutado con Flutter 0.3.1 en el HONOR RKY-LX3 contra Render: separación, comprobante, verificación, emisión del contrato, conformidad y estado de cuenta (sección 4.2.3.6, Figuras 4.82 a 4.99). No incluye la sincronización de campo ni el pago de una cuota. |

Los resultados muestran que las suites de las tres aplicaciones terminaron sin fallos en las ejecuciones presentadas. En Flutter se aprobaron las 304 pruebas unitarias y de widgets y los 28 escenarios BDD; en el backend se obtuvo una compilación exitosa con 649 pruebas registradas, sin fallos ni errores y con cuatro omitidas; y en la aplicación Android se aprobaron las 203 pruebas unitarias. Las figuras [4.69](#figura-4-69) a [4.72](#figura-4-72) respaldan estos resultados.

##### 4.2.3.6. Execution Evidence for Sprint Review

En el Sprint 3 se completaron las funcionalidades del Product Backlog de InmoNode. En la aplicación Android de campo (InmoNode-Mobile 1.2.0), ejecutada en un dispositivo físico HONOR RKY-LX3 con Android 14, se recorrió el flujo del agente comercial: descarga del portafolio, consulta del plano catastral con los lotes coloreados según su estado, separación de un lote sin conexión con condiciones de negociación, extracción de los datos del voucher con ML Kit Text Recognition (feature de aprendizaje autónomo, US-09) y su revisión, captura opcional del documento de identidad, vista previa del contrato preliminar y cola de sincronización. La sincronización con los Web Services desplegados en Render y el aviso de conflicto cuando otro comprador toma el lote se validaron antes en el mismo dispositivo (tareas T50, T59 y T60). La aplicación Flutter (InmoNode-Flutter 0.3.1), que implementa para Android y Web el autoservicio del comprador e inversionista y el back-office financiero, se ejecutó en el mismo dispositivo contra los Web Services desplegados en Render y siguió el recorrido del objetivo del Sprint: el comprador explora el proyecto, simula el financiamiento, descarga el cronograma en PDF, separa el lote EXPO-A05 y adjunta el comprobante de la inicial; el administrador de finanzas aprueba el comprobante y emite el contrato; y el comprador lee el contrato, registra su conformidad y consulta su estado de cuenta.


| Producto | Flujo ejecutado | Historias | Resultado |
|---|---|---|---|
| Android (dispositivo físico) | Descarga del portafolio para trabajar sin conexión | US-02 | Se descargan 2 proyectos y 6 lotes con sus estados (Figura 4.73). |
| Android (dispositivo físico) | Consulta del plano catastral con estados por color | US-03, US-05 | El plano de DEMO Expo – Jardines de Lurin muestra EXPO-A01 a EXPO-A03 como separados y EXPO-A04 y EXPO-A05 como disponibles. Sin conexión, el detalle del lote se consulta con los datos guardados en el dispositivo (Figuras 4.74 y 4.75). |
| Android (dispositivo físico) | Separación de un lote sin conexión con condiciones de negociación | US-06, US-58 | Con el modo avión activo se registra la separación de EXPO-A04 con un monto inicial de S/ 500.00 y un descuento autorizado de S/ 2,000.00 (precio final de S/ 73,000.00), además de un bono y observaciones (Figuras 4.76 y 4.77). |
| Android (dispositivo físico) | Extracción y revisión de los datos del voucher con ML Kit | US-09, US-10 | Sin conexión, ML Kit extrae del voucher de prueba el monto, la moneda, la fecha y el código de operación con una confianza de 84 %. Los campos quedan editables para que el agente los corrija (Figura 4.78). |
| Android (dispositivo físico) | Captura opcional del documento de identidad | US-59 | El paso 4 del asistente permite fotografiar el documento del comprador u omitirlo (Figura 4.79). |
| Android (dispositivo físico) | Vista previa del contrato preliminar | US-13, US-58 | El contrato se genera sin conexión con el precio de lista, el descuento, el precio final, el bono, las observaciones y el monto de separación (Figura 4.80). |
| Android (dispositivo físico) | Cola de sincronización | US-11 | Sin conexión, la separación queda como borrador, su voucher figura pendiente de sincronizar y Sincronizar ahora queda deshabilitado (Figura 4.81). El borrador se descartó sin enviarlo para no crear datos en producción. El envío al recuperar la conexión se validó en el mismo dispositivo el 18 y el 19 de noviembre de 2026 (T50 y T59). |
| Android (dispositivo físico) | Conflicto de disponibilidad | US-12 | Se validó en el mismo dispositivo el 19 de noviembre de 2026 (T60): la aplicación informa el lote perdido y permite reasignar la separación. No se volvió a capturar porque exige que otro comprador tome el lote en producción. |
| Flutter en Android, comprador | Galería del proyecto y filtro de lotes | US-57, US-16 | La cabecera de DEMO Expo – Jardines de Lurin muestra la galería de 2 imágenes del proyecto en lugar del icono genérico. Con el filtro Estado: Disponible, la lista deja EXPO-A04 y EXPO-A05 y el plano marca los demás lotes como fuera del filtro (Figuras 4.82 y 4.83). |
| Flutter en Android, comprador | Simulación, cronograma en PDF y separación del lote | US-17, US-18, US-19 | Con una cuota inicial de S/ 8,000.00 y 60 meses, la cuota mensual de EXPO-A05 es de S/ 1,579.37. Separar lote y Descargar cronograma en PDF aparecen antes del cronograma, y el PDF se guarda en el dispositivo. La solicitud reutiliza los datos del comprador registrados en su separación anterior y el lote queda bloqueado una hora con el código 71B7EBEC (Figuras 4.84 a 4.86). |
| Flutter en Android, comprador | Carga del comprobante de la inicial | US-20 | Se registran el monto de S/ 8,000.00, el código y la fecha de operación y una imagen PNG; la separación pasa a Comprobante en verificación (Figuras 4.87 y 4.88). |
| Flutter en Android, finanzas | Verificación del comprobante | US-54 | La cola muestra el comprobante sincronizado por un agente de campo y el enviado desde el portal web, este último con los datos del comprador. Se aprueba el de EXPO-A05 y la cola queda con 1 pendiente (Figuras 4.89 y 4.90). |
| Flutter en Android, finanzas | Generación y emisión del contrato | US-21 | EXPO-A05 entra en Contratos por emitir con su inicial verificada. Se genera el PDF (4 KB), se revisa y se emite; la aplicación confirma que el contrato se enviará a firma electrónica (Figuras 4.91 a 4.93). |
| Flutter en Android, comprador | Lectura del contrato y conformidad | US-21, US-22, US-25 | La separación figura como Pago verificado, con el comprobante Aprobado y el contrato emitido. El contrato se lee dentro de la aplicación y la casilla de conformidad se habilita al llegar al final; la conformidad queda registrada a las 22:56 (Figuras 4.94 a 4.96). |
| Flutter en Android, comprador | Estado de cuenta, consolidación de lotes y certificado de no adeudo | US-23, US-26, US-27 | Mis lotes consolida los 2 lotes de la cuenta (S/ 18,000.00 invertidos y S/ 150,907.22 de saldo). El estado de cuenta de EXPO-A05 muestra 0 % pagado, un saldo de S/ 94,762.24 y 60 cuotas de S/ 1,579.37 desde el 30/12/2026. El certificado de no adeudo se rechaza e indica el monto que falta pagar (Figuras 4.97 a 4.99). |

Las figuras 4.73 a 4.81 muestran la aplicación Android de campo en el orden del flujo del agente: preparación de la jornada, consulta del plano, separación sin conexión, revisión del voucher, contrato preliminar y cola de sincronización.

Preparación de la jornada: la aplicación descarga el portafolio asignado al agente para trabajar sin conexión (US-02).

<a id="figura-4-73"></a>

**Figura 4.73**

*Descarga del portafolio (US-02)*

<p align="center">
  <img src="../assets/sprint3/android-portfolio.jpeg" alt="Pantalla Preparando jornada con 2 proyectos asignados y 6 lotes descargados" width="300" style="max-width: 100%; height: auto;" />
</p>

Plano del proyecto DEMO Expo – Jardines de Lurin con los lotes coloreados según su estado y la leyenda Disponible, Separado y Vendido (US-05).

<a id="figura-4-74"></a>

**Figura 4.74**

*Plano catastral con estados por color (US-05)*

<p align="center">
  <img src="../assets/sprint3/android-map.jpeg" alt="Mapa catastral con tres lotes separados en amarillo y dos disponibles en verde" width="300" style="max-width: 100%; height: auto;" />
</p>

Con el modo avión activo, el banner «Modo sin conexión · Guardando en el dispositivo» indica que la aplicación trabaja con los datos locales. El detalle de EXPO-A04 muestra su área, sus medidas, su precio y las acciones Simular financiamiento y Separar lote (US-03 y US-05).

<a id="figura-4-75"></a>

**Figura 4.75**

*Detalle del lote sin conexión (US-03, US-05)*

<p align="center">
  <img src="../assets/sprint3/android-lot-offline.jpeg" alt="Detalle del lote EXPO-A04 disponible con el banner de modo sin conexión" width="300" style="max-width: 100%; height: auto;" />
</p>

Paso 1 del asistente de separación: lote, prospecto registrado, monto inicial y descuento autorizado, con el precio final recalculado (US-06 y US-58).

<a id="figura-4-76"></a>

**Figura 4.76**

*Separación sin conexión: prospecto, monto inicial y descuento (US-06, US-58)*

<p align="center">
  <img src="../assets/sprint3/android-separation-step1.jpeg" alt="Paso 1 de la separación del lote EXPO-A04 con monto inicial de 500 y precio final de S/ 73,000.00" width="300" style="max-width: 100%; height: auto;" />
</p>

Bono o beneficio y observaciones de la negociación, que se guardan con el borrador en el dispositivo (US-58).

<a id="figura-4-77"></a>

**Figura 4.77**

*Condiciones de negociación (US-58)*

<p align="center">
  <img src="../assets/sprint3/android-negotiation-terms.jpeg" alt="Condiciones de negociación con descuento autorizado, bono y observaciones" width="300" style="max-width: 100%; height: auto;" />
</p>

El voucher de prueba, cargado desde la galería, se procesa en el dispositivo sin conexión. El agente revisa y puede corregir el monto, la moneda, la fecha y el código de operación (US-09 y US-10).

<a id="figura-4-78"></a>

**Figura 4.78**

*Datos del voucher extraídos con ML Kit (US-09, US-10)*

<p align="center">
  <img src="../assets/sprint3/android-voucher-ocr.jpeg" alt="Datos OCR del voucher de prueba con confianza de 84 por ciento y campos editables" width="300" style="max-width: 100%; height: auto;" />
</p>

Paso opcional para fotografiar el documento de identidad del comprador o continuar con Omitir (US-59).

<a id="figura-4-79"></a>

**Figura 4.79**

*Documento de identidad del comprador (US-59)*

<p align="center">
  <img src="../assets/sprint3/android-identity-document.jpeg" alt="Paso 4 de 5 opcional para capturar el documento de identidad del comprador" width="300" style="max-width: 100%; height: auto;" />
</p>

Contrato preliminar generado en el dispositivo con el precio de lista, el descuento, el precio final, el bono, las observaciones y el monto de separación (US-13 y US-58).

<a id="figura-4-80"></a>

**Figura 4.80**

*Contrato preliminar sin conexión (US-13)*

<p align="center">
  <img src="../assets/sprint3/android-contract-preview.jpeg" alt="Contrato preliminar de separación del lote EXPO-A04 generado sin conexión" width="300" style="max-width: 100%; height: auto;" />
</p>

Recorte de la pestaña Sincronizar: la separación de EXPO-A04 queda como borrador, su voucher figura pendiente de sincronizar y el botón Sincronizar ahora se deshabilita mientras no hay conexión (US-11).

<a id="figura-4-81"></a>

**Figura 4.81**

*Cola de sincronización sin conexión (US-11)*

<p align="center">
  <img src="../assets/sprint3/android-sync-queue.jpeg" alt="Separación en borrador con voucher pendiente de sincronizar y botón Sincronizar ahora deshabilitado" width="300" style="max-width: 100%; height: auto;" />
</p>

Las figuras 4.82 a 4.99 muestran la aplicación Flutter en el mismo dispositivo, en el orden del recorrido: exploración y simulación, separación y comprobante del comprador, verificación y emisión del contrato en el back-office financiero, y conformidad y estado de cuenta del comprador.

Cabecera del detalle de DEMO Expo – Jardines de Lurin con la galería de imágenes del proyecto (1 de 2), sus condiciones de financiamiento y su disponibilidad (US-57).

<a id="figura-4-82"></a>

**Figura 4.82**

*Galería de imágenes del proyecto (US-57)*

<p align="center">
  <img src="../assets/sprint3/flutter-project-gallery.jpeg" alt="Detalle del proyecto DEMO Expo con la primera de dos imágenes de la galería en la cabecera" width="300" style="max-width: 100%; height: auto;" />
</p>

Filtro de lotes por estado: con Disponible, la lista muestra EXPO-A04 y EXPO-A05 y el plano pinta en blanco los lotes que quedan fuera del filtro (US-16).

<a id="figura-4-83"></a>

**Figura 4.83**

*Filtro de lotes del proyecto (US-16)*

<p align="center">
  <img src="../assets/sprint3/flutter-lot-filter.jpeg" alt="Filtro Estado Disponible con EXPO-A04 y EXPO-A05 en la lista y tres lotes fuera del filtro en el plano" width="300" style="max-width: 100%; height: auto;" />
</p>

Resultado de la simulación de EXPO-A05, con una cuota mensual de S/ 1,579.37. Las acciones Separar lote y Descargar cronograma en PDF aparecen antes del cronograma; al descargarlo, la aplicación confirma que guardó el PDF en el dispositivo (US-17, US-18 y US-19).

<a id="figura-4-84"></a>

**Figura 4.84**

*Acciones de la simulación y cronograma guardado en PDF (US-18, US-19)*

<p align="center">
  <img src="../assets/sprint3/flutter-schedule-pdf.jpeg" alt="Resultado de la simulación con los botones Separar lote y Descargar cronograma en PDF y el aviso Cronograma guardado en PDF" width="300" style="max-width: 100%; height: auto;" />
</p>

Solicitud de separación de EXPO-A05 con la inicial de S/ 8,000.00 y el bloqueo de una hora. La aplicación precarga los datos del comprador y la foto de su documento, registrados en su separación anterior (US-19).

<a id="figura-4-85"></a>

**Figura 4.85**

*Solicitud de separación con los datos del comprador (US-19)*

<p align="center">
  <img src="../assets/sprint3/flutter-separation-request.jpeg" alt="Pantalla Separar lote EXPO-A05 con RUC, razón social, teléfono y foto del documento ya registrados" width="300" style="max-width: 100%; height: auto;" />
</p>

Separación registrada con el código 71B7EBEC: el lote queda bloqueado y el comprador debe adjuntar el comprobante antes de las 23:44 (US-19).

<a id="figura-4-86"></a>

**Figura 4.86**

*Lote separado a la espera del comprobante (US-19)*

<p align="center">
  <img src="../assets/sprint3/flutter-separation-blocked.jpeg" alt="Mi separación con el estado Lote separado adjunta tu comprobante y el plazo de una hora" width="300" style="max-width: 100%; height: auto;" />
</p>

Carga del comprobante de la inicial: monto pagado, código y fecha de operación, y el archivo, que admite JPG, PNG o PDF de hasta 5 MB (US-20).

<a id="figura-4-87"></a>

**Figura 4.87**

*Carga del comprobante de pago (US-20)*

<p align="center">
  <img src="../assets/sprint3/flutter-voucher-form.jpeg" alt="Formulario Adjuntar comprobante con S/ 8,000.00, el código de operación, la fecha y el archivo voucher-prueba.png" width="300" style="max-width: 100%; height: auto;" />
</p>

Tras el envío, la separación pasa a Comprobante en verificación y el comprobante figura En verificación (US-20).

<a id="figura-4-88"></a>

**Figura 4.88**

*Comprobante en verificación (US-20)*

<p align="center">
  <img src="../assets/sprint3/flutter-voucher-in-verification.jpeg" alt="Mi separación con el comprobante de S/ 8,000.00 en verificación y el aviso Comprobante enviado a verificación" width="300" style="max-width: 100%; height: auto;" />
</p>

Cola de verificación del administrador de finanzas con dos comprobantes pendientes: uno sincronizado por un agente de campo, con las condiciones de la negociación, y otro enviado desde el portal web (US-54).

<a id="figura-4-89"></a>

**Figura 4.89**

*Cola de verificación de comprobantes (US-54)*

<p align="center">
  <img src="../assets/sprint3/flutter-verification-queue.jpeg" alt="Verificación de comprobantes con dos pendientes, el primero de EXPO-A03 registrado por un agente de campo" width="300" style="max-width: 100%; height: auto;" />
</p>

Comprobante de EXPO-A05 enviado desde el portal web, con los datos del comprador, la operación, la inicial de la separación y las acciones Ver comprobante, Ver documento de identidad, Aprobar y Rechazar (US-54).

<a id="figura-4-90"></a>

**Figura 4.90**

*Comprobante del portal web con los datos del comprador (US-54)*

<p align="center">
  <img src="../assets/sprint3/flutter-verification-web-voucher.jpeg" alt="Tarjeta del comprobante de EXPO-A05 con comprador, RUC, teléfono, operación y botones Aprobar y Rechazar" width="300" style="max-width: 100%; height: auto;" />
</p>

Tras la aprobación, EXPO-A05 entra en Contratos por emitir con su inicial verificada a las 22:51 (US-21).

<a id="figura-4-91"></a>

**Figura 4.91**

*Contratos por emitir (US-21)*

<p align="center">
  <img src="../assets/sprint3/flutter-contracts-queue.jpeg" alt="Contratos por emitir con EXPO-A02 y EXPO-A05 y el botón Generar contrato" width="300" style="max-width: 100%; height: auto;" />
</p>

El PDF del contrato queda listo para revisarlo con Ver PDF antes de emitirlo (US-21).

<a id="figura-4-92"></a>

**Figura 4.92**

*Contrato generado antes de su emisión (US-21)*

<p align="center">
  <img src="../assets/sprint3/flutter-contract-pdf-ready.jpeg" alt="Tarjeta de EXPO-A05 con el PDF listo de 4 KB y los botones Ver PDF, Emitir contrato y Generar de nuevo" width="300" style="max-width: 100%; height: auto;" />
</p>

Contrato emitido: la cola queda con un contrato por emitir y la aplicación informa que el contrato de EXPO-A05 se enviará a firma electrónica (US-21).

<a id="figura-4-93"></a>

**Figura 4.93**

*Emisión del contrato (US-21)*

<p align="center">
  <img src="../assets/sprint3/flutter-contract-issued.jpeg" alt="Contratos por emitir con un pendiente y el aviso Contrato del lote EXPO-A05 emitido" width="300" style="max-width: 100%; height: auto;" />
</p>

Vista del comprador: la separación figura como Pago verificado, el comprobante como Aprobado y el contrato como emitido y pendiente de firma electrónica (US-21 y US-25).

<a id="figura-4-94"></a>

**Figura 4.94**

*Pago verificado y contrato emitido (US-21, US-25)*

<p align="center">
  <img src="../assets/sprint3/flutter-reservation-verified.jpeg" alt="Mi separación con Pago verificado, el comprobante Aprobado y el contrato emitido el 30/11/2026 a las 22:53" width="300" style="max-width: 100%; height: auto;" />
</p>

El contrato preliminar se lee dentro de la aplicación, con las partes, el lote, el precio, la separación, el financiamiento según la cotización N.° 13 y la cláusula de firma electrónica. La casilla de conformidad permanece deshabilitada hasta recorrer el contrato completo (US-21 y US-22).

<a id="figura-4-95"></a>

**Figura 4.95**

*Lectura del contrato dentro de la aplicación (US-21, US-22)*

<p align="center">
  <img src="../assets/sprint3/flutter-contract-reading.jpeg" alt="Contrato preliminar de compraventa de EXPO-A05 con la casilla de conformidad deshabilitada" width="300" style="max-width: 100%; height: auto;" />
</p>

Conformidad preliminar registrada el 30/11/2026 a las 22:56; la acción Leer y dar conformidad deja de mostrarse (US-22).

<a id="figura-4-96"></a>

**Figura 4.96**

*Conformidad registrada (US-22)*

<p align="center">
  <img src="../assets/sprint3/flutter-contract-acknowledged.jpeg" alt="Mi separación con la conformidad registrada el 30/11/2026 a las 22:56" width="300" style="max-width: 100%; height: auto;" />
</p>

Mis lotes consolida los dos lotes de la cuenta: S/ 18,000.00 invertidos, S/ 150,907.22 de saldo pendiente y el avance global de pago (US-27).

<a id="figura-4-97"></a>

**Figura 4.97**

*Consolidación de los lotes del comprador (US-27)*

<p align="center">
  <img src="../assets/sprint3/flutter-my-lots.jpeg" alt="Mis lotes con el anillo de avance de 10.7 por ciento y los totales de los 2 lotes" width="300" style="max-width: 100%; height: auto;" />
</p>

Estado de cuenta de EXPO-A05, abierto al emitirse el contrato: 0 % pagado, saldo de S/ 94,762.24 y cuotas de S/ 1,579.37 desde el 30/12/2026, cada una con su acción de pago (US-23).

<a id="figura-4-98"></a>

**Figura 4.98**

*Estado de cuenta y cuotas (US-23)*

<p align="center">
  <img src="../assets/sprint3/flutter-account-statement.jpeg" alt="Estado de cuenta con 0 por ciento pagado, saldo de S/ 94,762.24 y las primeras cuatro cuotas pendientes" width="300" style="max-width: 100%; height: auto;" />
</p>

El certificado de no adeudo de EXPO-A05 se rechaza mientras quede saldo e indica el monto exacto que falta pagar (US-26).

<a id="figura-4-99"></a>

**Figura 4.99**

*Certificado de no adeudo con saldo pendiente (US-26)*

<p align="center">
  <img src="../assets/sprint3/flutter-no-debt-refusal.jpeg" alt="Aviso Te falta pagar S/ 94,762.24, moras incluidas, para obtener el certificado de no adeudo" width="300" style="max-width: 100%; height: auto;" />
</p>

**Condiciones de ejecución.** Los Web Services corresponden al commit de la rama main desplegada en Render (https://inmonode-backend.onrender.com/api/v1). La aplicación Flutter corresponde a InmoNode-Flutter 0.3.1 (versionCode 4), compilada en modo release desde el commit [05cc0d8](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/05cc0d8), integrado en `main` con los pull requests #11 y #12. La aplicación Android corresponde a InmoNode-Mobile 1.2.0 (versionCode 3), compilada en modo release desde la rama `main` en el commit [ef41327](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/ef41327). Se instaló el 30 de noviembre de 2026 en un HONOR RKY-LX3 con Android 14 y se usó con la cuenta de agente de campo de producción. Las figuras 4.73 a 4.81 se capturaron ese día entre las 22:11 y las 22:17. El voucher es una imagen de prueba marcada «sin validez» y el borrador de la separación se descartó sin sincronizarlo. La aplicación Flutter se instaló el mismo día en ese dispositivo, y las figuras 4.82 a 4.99 se capturaron entre las 22:41 y las 22:57 con la cuenta de comprador de prueba y la cuenta de finanzas de producción. El comprobante de EXPO-A05 también es una imagen de prueba marcada «sin validez»; la separación, el comprobante, el contrato y la conformidad quedaron registrados en producción como datos de prueba, y no se pagó ninguna cuota. Los datos mostrados son datos de prueba.


##### 4.2.3.7. Services Documentation Evidence for Sprint Review

En el Sprint 3 se documentaron con OpenAPI 3.1 los endpoints de los Web Services relacionados con el alcance del Sprint: la sincronización de campo con las condiciones de negociación y el documento de identidad del comprador, el perfil del comprador y la separación web, la verificación de comprobantes, el ciclo del contrato (generación del PDF, emisión, co-propietario, conformidad y firma electrónica), el estado de cuenta, el pago en línea de cuotas, el certificado de no adeudo y las fotografías de los proyectos. La documentación se genera con springdoc-openapi a partir de las anotaciones de los controladores y está publicada en el Swagger UI del servicio desplegado en Render: https://inmonode-backend.onrender.com/swagger-ui/index.html. El documento OpenAPI, disponible en `/v3/api-docs`, reúne 52 rutas en 15 grupos. Cada operación declara sus parámetros y el esquema del body, y su descripción precisa el acceso requerido y las respuestas de éxito y de error. Las operaciones protegidas utilizan el esquema bearerAuth, por lo que se invocan con la cabecera `Authorization: Bearer <token>`, obtenida en `POST /api/v1/auth/login`, y con el rol correspondiente (BUYER, FIELD_AGENT, CATALOG_ADMIN o FINANCE_ADMIN).

La URL base es https://inmonode-backend.onrender.com. Las rutas de negocio comienzan con `/api/v1` y la verificación de disponibilidad está en `/health`. Por usar el plan gratuito de Render, la primera solicitud puede tardar mientras arranca el servicio.

La [Figura 4.100](#figura-4-100) y la [Figura 4.101](#figura-4-101) muestran en Swagger UI los grupos de operaciones del Sprint, con el resumen de cada operación y la historia de usuario que cita. El candado indica que la operación requiere el token bearerAuth.

<a id="figura-4-100"></a>

**Figura 4.100**

*Operaciones de sincronización de campo y de verificación en el Swagger UI desplegado en Render*

<p align="center">
  <img src="../assets/sprint3/swagger-field-sync-verifications.png" alt="Swagger UI de InmoNode-Backend 0.0.1-SNAPSHOT con OAS 3.1 y los grupos Field sync y Verifications con sus siete operaciones protegidas" width="1000" style="max-width: 100%; height: auto;" />
</p>

<a id="figura-4-101"></a>

**Figura 4.101**

*Operaciones de separación web y de contratos en el Swagger UI desplegado en Render*

<p align="center">
  <img src="../assets/sprint3/swagger-separation-contracts.png" alt="Swagger UI con los grupos Separation requests y Contracts y sus doce operaciones protegidas" width="1000" style="max-width: 100%; height: auto;" />
</p>

En la [Figura 4.100](#figura-4-100), el resumen del rechazo de evidencias cita US-25, la historia del historial de recibos, mientras que la [Tabla 4.40](#tabla-4-40) lo asocia con US-54, la historia de la verificación financiera en el Product Backlog. La tabla presenta los endpoints documentados para el alcance del Sprint, con el acceso, los parámetros y las respuestas que declara cada operación.

<a id="tabla-4-40"></a>

**Tabla 4.40**

*Endpoints de los Web Services documentados para el Sprint 3*

| Verbo | Endpoint | Acción implementada | Parámetros | Response y explicación | Documentación |
|---|---|---|---|---|---|
| POST | /api/v1/field-sync | Sincronizar los prospectos y las separaciones registrados sin conexión, con las condiciones de negociación (US-11, US-12, US-32, US-58) | Token FIELD_AGENT. Body JSON con `prospects` y `reservations`; cada reserva admite `discountAmount`, `bonus` y `negotiationNotes`. | 201 con un resultado por reserva: SYNCED (lote bloqueado por 24 horas), CONFLICT (otra operación tomó el lote antes) o DUPLICATE (reenvío ya procesado). Un payload inválido, incluido un descuento que alcanza el precio del lote, produce 400 y no guarda nada (ejemplo A). | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Field%20sync/sync) |
| GET | /api/v1/field-sync/portfolio | Descargar el portafolio para el trabajo sin conexión (US-02, US-39) | Token FIELD_AGENT. Cabecera opcional `If-None-Match` con el ETag recibido. | 200 con los proyectos publicados, sus reglas de financiamiento y sus lotes en GeoJSON. Si el portafolio no cambió, 304 sin cuerpo. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Field%20sync/getPortfolio) |
| POST | /api/v1/field-sync/reservations/{transactionId}/identity-document | Registrar la foto del documento de identidad del comprador en una separación de campo (US-59) | Token FIELD_AGENT. `transactionId` en la ruta. Body con `documentId`, `contentType` y `sizeBytes`, los mismos usados al pedir la URL de carga en `.../identity-document/upload-url`. | 201 con RECEIVED, o DUPLICATE si la foto ya estaba registrada. 400 IDENTITY_DOCUMENT_FILE_NOT_UPLOADED si el archivo no está en el repositorio. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Field%20sync/register_1) |
| PUT | /api/v1/buyer-profile | Registrar o corregir los datos del comprador antes de su primera separación web (US-19) | Token BUYER. Body con `documentType` (DNI o RUC), `documentNumber`, `fullName`, `phone` e `identityDocument`, obligatorio la primera vez. | 200 con los datos guardados. 400 VALIDATION_ERROR sin la foto del documento en el primer registro. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Separation%20requests/save) |
| POST | /api/v1/lots/{lotId}/separation-requests | Solicitar la separación web de un lote (US-19) | Token BUYER. `lotId` en la ruta. Body con `quotationId`, una cotización vigente del mismo lote. | 201 con estado BLOCKED: el lote queda retenido por una hora. 409 LOT_CONFLICT si otra operación tomó el lote; 422 BUYER_PROFILE_REQUIRED sin los datos del comprador. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Separation%20requests/requestSeparation) |
| GET | /api/v1/verifications/pending | Listar la cola de verificación financiera con paginación (US-54, US-46) | Token FINANCE_ADMIN. Query `page` (desde 1) y `limit` (20 por defecto, máximo 100). | 200 con las evidencias pendientes, la más antigua primero, y el total en `totalCount` y en la cabecera `Total-Count`. 400 con valores no positivos; 401 sin token ([Figura 4.103](#figura-4-103)). | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Verifications/getPending) |
| POST | /api/v1/verifications/{evidenceId}/approve | Aprobar una evidencia de pago (US-54) | Token FINANCE_ADMIN. `evidenceId` en la ruta. Body opcional con `note`. | 200: la reserva pasa a VERIFIED y el lote a RESERVED (ejemplo B). 422 si la evidencia llegó tarde, no cubre la inicial o está en otra moneda; 409 si ya fue decidida. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Verifications/approve) |
| POST | /api/v1/verifications/{evidenceId}/reject | Rechazar una evidencia de pago con su motivo (US-54) | Token FINANCE_ADMIN. `evidenceId` en la ruta. Body con `reason`. | 200: el solicitante ve el motivo. Si era la única evidencia en revisión, la reserva vuelve a BLOCKED y el lote se retiene por una nueva ventana (24 horas en campo, 1 hora en web) para el comprobante sustituto. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Verifications/reject) |
| GET | /api/v1/reservations/{transactionId}/payment-evidences | Consultar el historial de evidencias de pago de una reserva (US-25, US-46) | Token del comprador web o del agente de campo que hizo la reserva. `transactionId` en la ruta; query `page` y `limit`. | 200 con las evidencias: las aprobadas, con un enlace al voucher válido por 10 minutos; las rechazadas, con el motivo (ejemplo C). 404 RESERVATION_NOT_FOUND si la reserva es de otra persona. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Reservations/getPaymentEvidences) |
| GET | /api/v1/contracts/to-issue | Listar los contratos por emitir (US-21) | Token FINANCE_ADMIN. Query `page` y `limit`. | 200 con las reservas web verificadas que aún no tienen contrato, cada una con su comprador, proyecto, lote y co-propietario. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Contracts/getToIssue) |
| POST | /api/v1/reservations/{transactionId}/contract/document-requests | Generar en segundo plano el PDF del contrato (US-45) | Token FINANCE_ADMIN. `transactionId` en la ruta. | 202 con la solicitud PROCESSING y su `statusUrl`; `GET /api/v1/document-requests/{requestId}` responde READY con el enlace de descarga o FAILED con el motivo. 409 CONTRACT_CONFLICT si el contrato ya fue emitido. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Contracts/requestDocument) |
| POST | /api/v1/reservations/{transactionId}/contract | Emitir el contrato con el PDF generado o subido (US-21) | Token FINANCE_ADMIN. `transactionId` en la ruta. Body con `documentId` y `sizeBytes`. | 201: el comprador puede leer y descargar el contrato. 400 CONTRACT_FILE_NOT_UPLOADED si el PDF no está en el repositorio o su tamaño difiere. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Contracts/issue) |
| POST | /api/v1/reservations/{transactionId}/co-owner | Designar o actualizar el co-propietario antes de la emisión (US-28) | Token BUYER, en su propia reserva web. Body con `fullName`, `documentType` (DNI, RUC, CE o PASSPORT) y `documentNumber`. | 200 al registrar al co-propietario. Después de la emisión responde 409, porque el cambio requiere una adenda legal. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Contracts/add) |
| POST | /api/v1/contracts/{contractId}/acknowledgment | Registrar la conformidad preliminar del comprador (US-22) | Token BUYER. `contractId` en la ruta. | 200: registra la fecha de la conformidad; repetirla conserva la primera fecha. 404 CONTRACT_NOT_FOUND si el contrato es de otra persona. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Contracts/acknowledge) |
| POST | /api/v1/contracts/{contractId}/signature-request | Reenviar un contrato a firma electrónica (US-56) | Token FINANCE_ADMIN. `contractId` en la ruta. | 202 con la solicitud PENDING. El primer envío a DocuSeal es automático tras la emisión, con 8 intentos de espera creciente; esta operación se usa cuando se agotan o el comprador rechaza la firma. 409 SIGNATURE_CONFLICT si ya está firmado. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Contracts/requestSignature) |
| POST | /api/v1/webhooks/docuseal | Recibir las notificaciones de firma de DocuSeal (US-56) | Sin token. Cabecera `X-Docuseal-Signature` con un HMAC-SHA256 del cuerpo; se rechaza pasados 5 minutos. | 200 para toda notificación auténtica: tras confirmar la firma con DocuSeal, guarda la hoja firmada y el lote pasa a SOLD. 400 INVALID_WEBHOOK_SIGNATURE si no está firmada por DocuSeal. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Webhooks/receiveDocuSeal) |
| GET | /api/v1/reservations/{transactionId}/account-statement | Consultar el estado de cuenta de una reserva (US-23, US-24) | Token BUYER. `transactionId` en la ruta. | 200 con la inicial, las cuotas mensuales (amortización francesa), lo pagado, el saldo, el avance y `dueSoon` para una cuota que vence en 5 días o ya venció. 404 antes de la emisión del contrato. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Reservations/getAccountStatement) |
| GET | /api/v1/account-statements | Consolidar los lotes del comprador (US-27) | Token BUYER. | 200 con el total invertido, la deuda y el avance por moneda, y cada lote con su saldo, sus cuotas vencidas y su próxima cuota. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Account%20statements/getMine) |
| POST | /api/v1/account-statements/{accountStatementId}/installments/{installmentNumber}/payment-intents | Iniciar el pago en línea de una cuota con Stripe (US-55) | Token BUYER. Ruta con `accountStatementId` e `installmentNumber`; cabecera `Idempotency-Key`. | 201 con el `clientSecret` y la `publishableKey` del formulario de Stripe; 200 si el cobro ya estaba abierto o se repite la clave. No marca la cuota como pagada: el resultado se consulta con `GET .../payment-intents/{paymentIntentId}`. 409 si la cuota ya está pagada. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Installment%20payments/start) |
| POST | /api/v1/webhooks/stripe | Recibir las notificaciones de cobro de Stripe (US-55) | Sin token. Cabecera `Stripe-Signature`; se rechaza pasados 5 minutos. | 200 para toda notificación auténtica: `payment_intent.succeeded` acredita la cuota una sola vez, tras confirmar el cobro con Stripe. 400 INVALID_WEBHOOK_SIGNATURE si no está firmada por Stripe. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Webhooks/receiveStripe) |
| GET | /api/v1/account-statements/{accountStatementId}/no-debt-certificate | Descargar el certificado de no adeudo (US-26) | Token BUYER. `accountStatementId` en la ruta. | 200 con el PDF cuando la cuenta no debe nada, incluidas las moras. Mientras haya deuda, 422 BUSINESS_RULE_VIOLATION con el saldo exacto. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Account%20statements/downloadNoDebtCertificate) |
| POST | /api/v1/projects/{projectId}/images | Registrar una fotografía en la galería del proyecto (US-57) | Token CATALOG_ADMIN. Body con `imageId`, `contentType` y `sizeBytes`, los mismos usados al pedir la URL de carga en `.../images/upload-url`. | 201 con RECEIVED, o DUPLICATE si la imagen ya estaba registrada; desde entonces aparece en `GET /api/v1/projects/{projectId}`. 400 PROJECT_IMAGE_FILE_NOT_UPLOADED si el archivo no está en el repositorio. | [Swagger UI](https://inmonode-backend.onrender.com/swagger-ui/index.html#/Projects/register) |

**Sintaxis de llamada y ejemplos de response.** Los ejemplos A a C usan datos de muestra y siguen el contrato documentado en Swagger UI.

A. Sincronización de una separación de campo con condiciones de negociación (US-11, US-58):

```bash
curl -X POST "https://inmonode-backend.onrender.com/api/v1/field-sync" \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"prospects":[{"id":"11111111-1111-4111-8111-111111111111","document":"12345678","fullName":"Ana Quispe","phone":"+51987654321","registeredAt":"2026-11-24T08:00:00Z"}],
       "reservations":[{"id":"22222222-2222-4222-8222-222222222222","lotId":2,"prospectId":"11111111-1111-4111-8111-111111111111","initialAmount":1500.00,"reservedAt":"2026-11-24T08:05:00Z","discountAmount":2000.00,"bonus":"Cerco perimétrico","negotiationNotes":"Descuento autorizado por la gerencia comercial"}]}'
```

La respuesta 201 trae un resultado por reserva. SYNCED indica que la reserva quedó registrada con sus condiciones de negociación y que el lote se bloqueó por 24 horas; CONFLICT, que otra operación tomó el lote antes, para que la aplicación revierta el lote y avise al agente; y DUPLICATE, que el mismo id ya se había procesado. Las reservas aceptadas se conservan aunque otras del mismo envío tengan conflicto. Un payload estructuralmente inválido, o un descuento que alcanza el precio del lote, produce 400 y no guarda ningún registro.

B. Aprobación de una evidencia de pago (US-54):

```bash
curl -X POST "https://inmonode-backend.onrender.com/api/v1/verifications/<evidenceId>/approve" \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"note":"Monto y código de operación conformes"}'
```

La respuesta 200 confirma la aprobación: la reserva pasa a VERIFIED y el lote a RESERVED, y una reserva web entra en la cola de `GET /api/v1/contracts/to-issue`. Si la evidencia llegó fuera de plazo, no cubre la inicial o está en otra moneda, la respuesta es 422 BUSINESS_RULE_VIOLATION y la evidencia debe rechazarse; si ya fue decidida, la respuesta es 409 PAYMENT_EVIDENCE_CONFLICT.

C. Consulta del historial de evidencias de pago de una reserva (US-25):

```bash
curl -X GET "https://inmonode-backend.onrender.com/api/v1/reservations/<transactionId>/payment-evidences?page=1&limit=20" \
  -H "Authorization: Bearer <token>"
```

La respuesta 200 lista las evidencias de la reserva, la más antigua primero, con el total en `totalCount` y en la cabecera `Total-Count`. Las aprobadas incluyen un enlace al voucher válido por 10 minutos y las rechazadas, el motivo; tras un rechazo, `waitingUntil` indica el plazo para enviar un comprobante sustituto con el mismo `reservationId`.

**Respuestas del servicio desplegado.** La [Figura 4.102](#figura-4-102) y la [Figura 4.103](#figura-4-103) muestran respuestas reales obtenidas el 1 de diciembre de 2026 con la opción *Try it out* de Swagger UI. `GET /health`, una operación pública, responde 200 con la API y la base de datos disponibles. `GET /api/v1/verifications/pending`, invocada sin token, responde 401 UNAUTHORIZED, lo que comprueba que las operaciones protegidas exigen autenticación. Las operaciones con datos de compradores o del back-office no se ejecutaron con credenciales sobre el entorno de producción, por lo que sus respuestas se describen con el contrato documentado y los ejemplos A a C.

<a id="figura-4-102"></a>

**Figura 4.102**

*Respuesta 200 de GET /health en el Swagger UI desplegado en Render*

<p align="center">
  <img src="../assets/sprint3/swagger-health-200.png" alt="Try it out de GET /health con el comando curl, la URL de la solicitud y la respuesta 200 con status UP y la base de datos y la API disponibles" width="1000" style="max-width: 100%; height: auto;" />
</p>

<a id="figura-4-103"></a>

**Figura 4.103**

*Respuesta 401 de GET /api/v1/verifications/pending sin token en el Swagger UI desplegado en Render*

<p align="center">
  <img src="../assets/sprint3/swagger-verifications-401.png" alt="Try it out de GET /api/v1/verifications/pending con page 1 y limit 20, sin token, y la respuesta 401 UNAUTHORIZED" width="1000" style="max-width: 100%; height: auto;" />
</p>


##### 4.2.3.8. Software Deployment Evidence for Sprint Review

En el Sprint 3 se distribuyeron con Firebase App Distribution las dos aplicaciones Android del proyecto Firebase `inmonode`: la aplicación de campo del repositorio InmoNode-Mobile, registrada como «InmoNode Campo (Android)» (`com.novacorp.inmonode_app`), y la aplicación Flutter del comprador y del back-office, registrada como «InmoNode Portal (Flutter)» (`com.novacorp.inmonode`). Las releases se entregaron al grupo de testers NovaCorp, el mismo que recibió la versión 0.2.0 del Sprint 2 ([sección 4.2.2.8](#4228-software-deployment-evidence-for-sprint-review)). El 1 de diciembre de 2026 se consultó en modo de solo lectura la API de Firebase App Distribution del proyecto. La [Tabla 4.41](#tabla-4-41) resume las releases registradas y la evidencia disponible de las demás entregas del Sprint.

**Compilación local de Flutter Web.** Se tiene un [registro local de compilación web de release exitosa](../assets/sprint3/flutter-web-build-summary.txt). El resultado `build/web` es un artefacto local.

<a id="tabla-4-41"></a>

**Tabla 4.41**

*Entregas de despliegue del Sprint 3*

| Entrega | Evidencia disponible |
|:---|:---|
| Aplicación de campo Android, T93 | Release `18uvcfage3gio` de InmoNode Campo: versión 1.2.1 (versionCode 4), compilada desde el commit [e40ac57](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/e40ac57) de `main`, que integra los pull requests [#28](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/pull/28), [#29](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/pull/29) y [#30](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/pull/30). Se cargó el 30 de noviembre de 2026 a las 23:35 (GMT-5) para el grupo NovaCorp. |
| Flutter Android, T96 | Release `5gkmlhdcpcco0` de InmoNode Portal, versión 0.3.0 (build 3), cargada el 28 de noviembre de 2026 a las 18:32 (GMT-5), y release `10mcea6ul3rog`, versión 0.3.1 (build 4), cargada ese día a las 20:16, ambas para el grupo NovaCorp. La revisión incluye la configuración de FlutterFragmentActivity y los temas AppCompat que requiere Stripe. |
| Flutter Web, T95 | Código de `feature/sprint-3` publicado en GitHub y compilación local exitosa. |
| Integraciones, T94 | La interfaz utiliza los datos que devuelve el backend para pagos, firma y almacenamiento. |

**Contenido de las releases.** Según sus notas, la versión 0.3.0 de InmoNode Portal incorpora, para el comprador, la separación de lotes con sus datos y la foto de su documento, la carga de comprobantes, la lectura y aceptación del contrato, el estado de cuenta, las alertas de cuotas, los recibos validados, el certificado de no adeudo, Mis lotes y el co-propietario; para el back-office, la verificación de comprobantes y los contratos por emitir. La versión 0.3.1 espera por sí sola la confirmación de la pasarela al pagar una cuota y deja de ofrecer un segundo pago; en la web, permite descargar contratos, comprobantes y fotos de documentos. La versión 1.2.1 de InmoNode Campo cambia el ícono de lanzador por uno oscuro, para distinguir la aplicación de campo del portal del comprador, y se instala sobre la 1.2.0 conservando la sesión y los datos sin conexión.

La [Figura 4.104](#figura-4-104) muestra en la consola de Firebase la release 1.2.1 (4) de InmoNode Campo con su grupo de verificadores NovaCorp, y la [Figura 4.105](#figura-4-105) muestra las tres releases de InmoNode Portal. Ambas capturas se tomaron el 1 de diciembre de 2026; el correo de contacto del proyecto aparece difuminado.

<a id="figura-4-104"></a>

**Figura 4.104**

*Release 1.2.1 de la aplicación de campo en Firebase App Distribution*

<p align="center">
  <img src="../assets/sprint3/firebase-campo-release.jpeg" alt="Consola de Firebase App Distribution con la release 1.2.1 (4) de InmoNode Campo del 30 de noviembre de 2026, invitada, aceptada y descargada por el único verificador del grupo NovaCorp" width="1000" style="max-width: 100%; height: auto;" />
</p>

<a id="figura-4-105"></a>

**Figura 4.105**

*Releases de la aplicación Flutter en Firebase App Distribution*

<p align="center">
  <img src="../assets/sprint3/firebase-portal-releases.jpeg" alt="Consola de Firebase App Distribution con las releases 0.3.1 (4), 0.3.0 (3) y 0.2.0 (2) de InmoNode Portal y sus contadores de invitación, aceptación y descarga" width="1000" style="max-width: 100%; height: auto;" />
</p>

**Alcance de la evidencia.** La consulta a la API acredita la publicación de cada release, su versión, su fecha de carga y su grupo de destino. El grupo NovaCorp tiene un verificador registrado y cuatro releases asignadas: la 0.2.0 del Sprint 2 y las tres de este Sprint. Según los contadores de la consola, ese verificador aceptó la invitación de las cuatro releases y descargó la 1.2.1 de InmoNode Campo y la 0.3.1 de InmoNode Portal; la 0.3.0 y la 0.2.0 no registran descargas. La recepción queda acreditada para un solo verificador. La versión 0.3.1 (build 4) de Flutter es la misma que se ejecutó en la [sección 4.2.3.6](#4236-execution-evidence-for-sprint-review). Las capturas de la aplicación de campo de esa sección se tomaron con la versión 1.2.0 (versionCode 3), que no figura en Firebase, porque la 1.2.1 se cargó después. Entre ambas versiones solo cambian el ícono de lanzador y el número de versión: la [comparación de los commits ef41327 y e40ac57](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/compare/ef41327...e40ac57) modifica únicamente los recursos del ícono, agrega un color para su fondo y actualiza `versionCode` y `versionName`. Por eso las pantallas de la sección 4.2.3.6 son las mismas en la versión 1.2.1.


##### 4.2.3.9. Team Collaboration Insights during Sprint

El equipo organizó las responsabilidades del Sprint en la LACX ([Tabla 4.34](#tabla-4-34)) y las tareas en el Sprint Backlog ([Tabla 4.35](#tabla-4-35)). Para contrastar ese plan con la integración efectiva, el 1 de diciembre de 2026 se revisaron las ramas de entrega, las listas de pull requests y los gráficos de contribuidores de GitHub. La [Tabla 4.42](#tabla-4-42) resume los cambios integrados y los autores de commits sin contar los merges, entre el 18 y el 30 de noviembre de 2026 (GMT-5).

<a id="tabla-4-42"></a>

**Tabla 4.42**

*Integración y autoría Git observadas durante el Sprint 3*

| Repositorio y revisión | Integración observada | Commits sin merges en el período | Evidencia |
|:---|:---|:---|:---|
| [InmoNode-Mobile](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile), `main` en `e40ac57` | Se fusionaron los [pull requests #6 a #30](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/pulls?q=is%3Apr+is%3Aclosed): 23 en `develop`, con la integración del flujo de campo con los Web Services, las condiciones de negociación, el documento de identidad y las pruebas, y 2 de `develop` a `main`, con las versiones 1.2.0 y 1.2.1. | AngelRocca: 86. | [Figura 4.68](#figura-4-68) y [Tabla 4.38](#tabla-4-38). |
| [InmoNode-Flutter](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter), `main` en `a1821ef` | Se fusionaron los [pull requests #7 a #12](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/pulls?q=is%3Apr+is%3Aclosed): 3 en `develop`, con el autoservicio del comprador, la versión 0.3.0 y las correcciones de la revisión, y 3 de `develop` a `main`. | AngelRocca: 46; becker693: 1. | [Figura 4.66](#figura-4-66) y [Tabla 4.36](#tabla-4-36). |
| [InmoNode-Backend](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend), `main` en `493dbbc` | Se fusionaron los [pull requests #21 a #49](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pulls?q=is%3Apr+is%3Aclosed): 16 en `develop`, con las funcionalidades y las correcciones, y 13 de `develop` a `main`. | AngelRocca: 34, uno de ellos con el nombre de autor «Angel» (el squash del pull request #42). | [Figura 4.67](#figura-4-67) y [Tabla 4.37](#tabla-4-37). |
| [InmoNode-Project-Report](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Project-Report), `feature/sprint-3` hasta el commit `1bbe86b` | Se redactaron la planificación y las evidencias del Sprint 3, las correcciones de la AV2 y los registros de los videos. | AngelRocca: 16; becker693: 13; MiaCL-5: 3; breithner1911: 2; Arturo NS: 1. | Historial Git de la rama `feature/sprint-3`. |

Los conteos corresponden al campo *author* de Git en esas revisiones y fechas: no miden horas, participación en revisión ni aportes realizados fuera de los repositorios. No incluyen los commits del informe del 1 de diciembre de 2026, que cierran la redacción de la entrega.

La [Figura 4.106](#figura-4-106), la [Figura 4.107](#figura-4-107) y la [Figura 4.108](#figura-4-108) muestran los gráficos de contribuidores de GitHub de los tres repositorios de código, con su período por defecto de los últimos tres meses. GitHub cuenta solo los commits de la rama por defecto, `main`, y los atribuye a la cuenta vinculada al correo del autor. Por eso los gráficos abarcan también los Sprints 1 y 2 y no coinciden con los conteos de la [Tabla 4.42](#tabla-4-42), que se limitan al Sprint 3. En InmoNode-Mobile, los commits de becker693 se concentran en octubre, cuando se escribió el código del flujo de campo, y los de MRMpro13, la cuenta de Angel Rocca, en las semanas del Sprint 3. En InmoNode-Flutter e InmoNode-Backend, la mayor parte de los commits corresponde a MRMpro13.

<a id="figura-4-106"></a>

**Figura 4.106**

*Contribuidores de InmoNode-Mobile en los últimos tres meses*

<p align="center">
  <img src="../assets/sprint3/collaboration-mobile-contributors.png" alt="Gráfico de contribuidores de GitHub de InmoNode-Mobile con los commits de becker693 concentrados en octubre y los de MRMpro13 en noviembre" width="1000" style="max-width: 100%; height: auto;" />
</p>

<a id="figura-4-107"></a>

**Figura 4.107**

*Contribuidores de InmoNode-Flutter en los últimos tres meses*

<p align="center">
  <img src="../assets/sprint3/collaboration-flutter-contributors.png" alt="Gráfico de contribuidores de GitHub de InmoNode-Flutter con los commits de MRMpro13 y de becker693" width="1000" style="max-width: 100%; height: auto;" />
</p>

<a id="figura-4-108"></a>

**Figura 4.108**

*Contribuidores de InmoNode-Backend en los últimos tres meses*

<p align="center">
  <img src="../assets/sprint3/collaboration-backend-contributors.png" alt="Gráfico de contribuidores de GitHub de InmoNode-Backend con los commits de MRMpro13 y uno de becker693" width="1000" style="max-width: 100%; height: auto;" />
</p>

**Aportes por integrante.** La LACX del Sprint 3 asignó cada aspecto de producto a un líder distinto del autor de la mayor parte de su código. Además, en la retrospectiva del Sprint 2 se acordó que cada integrante integrara su trabajo desde su propia rama mediante pull request y que otro integrante lo revisara ([Tabla 4.33](#tabla-4-33)). Los 60 pull requests del Sprint, 25 de InmoNode-Mobile, 6 de InmoNode-Flutter y 29 de InmoNode-Backend, fueron abiertos e integrados por la cuenta MRMpro13, y ninguno registra revisiones. Los únicos comentarios, en los pull requests #20 y #21 de InmoNode-Mobile, son de la misma cuenta y documentan la verificación en el dispositivo. La [Tabla 4.43](#tabla-4-43) contrasta las tareas asignadas con la evidencia verificable de cada integrante.

<a id="tabla-4-43"></a>

**Tabla 4.43**

*Tareas asignadas y evidencias verificables por integrante en el Sprint 3*

| Integrante | Rol en la LACX y tareas asignadas | Evidencias verificables | Relación con las tareas asignadas |
|:---|:---|:---|:---|
| Caisahuana Osores, Becker Junior | Líder del autoservicio del comprador en Flutter; T54, T62, T65 a T71, T75 y T76. | Autor del commit [266aaff](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/266aaff6d7378b99d81e75d5b8c23e9c28a3d856) de InmoNode-Flutter, del 2026-11-27, integrado con el pull request #7: 33 archivos y 1921 líneas agregadas con la separación web, la carga del comprobante, la vista consolidada de lotes, el pago de cuotas, la bandeja de verificación, la carga de fotografías del proyecto y el plano de lotes. Autor de 13 commits del informe del 29 de noviembre, con correcciones de las hipótesis, la validación y las evidencias del Sprint 3. | El commit corresponde a su aspecto y a tareas suyas como T65, T67, T68 y T75; también incluye pantallas de T77 y T80, asignadas a Breithner Perez y Andy Nuñez. Los commits posteriores de la rama, hasta `a1821ef`, tienen como autor a Angel Rocca, igual que T54 y T62 de InmoNode-Mobile. |
| Capillo Lema, Mía Valentina | Líder de testing; T87 a T92. | Autora de 3 commits del informe, del 29 y el 30 de noviembre, con los registros de los videos App Validation y About-the-Product y la corrección de sus enlaces. | Las pruebas automatizadas de T88 (InmoNode-Mobile), T89 y T90 (InmoNode-Flutter) y T91 (InmoNode-Backend) tienen como autor a Angel Rocca. No registra commits ni revisiones en los repositorios de código. |
| Nuñez Soto, Andy Arturo | Líder de deployment; T63, T72 a T74, T80, T83, T86 y T93 a T96. | Autor del commit `609b77c` del informe, del 30 de noviembre, con evidencias de ejecución y de documentación de servicios del Sprint 3. | No registra commits ni revisiones en los repositorios de código. Los despliegues en Render y Vercel y las releases de Firebase App Distribution no identifican en los repositorios a quien los ejecutó. |
| Perez Encarnacion, Breithner Rodolfo | Líder del control financiero y las integraciones; T52, T55, T64, T77 a T79, T81, T82, T84 y T85. | Autor de 2 commits del informe, del 30 de noviembre: `15cc14c`, con la evidencia de desarrollo de Flutter y del backend, y `8c8c2ec`, con la evidencia de pruebas. | Los 34 commits del backend en el Sprint, incluidos los de las ramas de sus tareas (`feature/T52-negotiation-terms`, `feature/T55-identity-document`, `feature/T64-project-images`, `feature/T79-installment-payments`, `feature/T82-contract-signature` y `feature/T84-async-documents`), tienen como autor a Angel Rocca. No registra commits ni revisiones en los repositorios de código. |
| Rocca Mariaca, Angel Mathias | Líder de la aplicación de campo; T47 a T51, T53 y T56 a T61. | Autor de los 86 commits de InmoNode-Mobile, de 46 de los 47 de InmoNode-Flutter, de los 34 de InmoNode-Backend y de 16 commits del informe en el período. Su cuenta MRMpro13 abrió e integró los 60 pull requests. | Además de sus tareas, es autor del código de tareas asignadas a los otros cuatro integrantes en los tres repositorios. |

La tabla muestra que el acuerdo de la retrospectiva del Sprint 2 no se cumplió. La LACX cambió los líderes de cada aspecto, pero la autoría del código siguió concentrada: un integrante es autor de 166 de los 167 commits de código del Sprint y de la integración de todos los pull requests, sin revisión de otro integrante. Becker Caisahuana es el único otro autor de código, con un commit que reúne pantallas de su aspecto. Los demás integrantes tienen aportes verificables en el informe y en los videos, no en el código ni en la revisión. Los aportes realizados fuera de los repositorios, como el trabajo en pareja, la revisión verbal o la ejecución de los despliegues, no quedan acreditados por esta revisión. Exigir en GitHub la aprobación de otro integrante antes de integrar cada pull request dejaría un registro verificable de la colaboración y reduciría la dependencia de una sola persona.


### 4.3. Validation Interviews

En esta sección se describen las entrevistas de validación desarrolladas con usuarios de los segmentos objetivo 1 y 2. Los agentes comerciales de campo (Segmento 1) evaluaron la aplicación Android nativa de campo, del repositorio InmoNode-Mobile, y los compradores e inversionistas (Segmento 2) evaluaron la aplicación Flutter del Sprint 2. Cada sesión se registró en video y sus hallazgos se analizan con el formato de evaluación según heurísticas del Anexo E del enunciado. Las entrevistas evalúan la comprensión, la aceptación y la facilidad de uso de los flujos mostrados; no miden los indicadores de éxito de la [Tabla 1.7](Chapter-01.md#tabla-1-7).

#### 4.3.1. Diseño de Entrevistas

**Preguntas Demográficas y Contextuales:**
1. ¿Cuál es su nombre completo, edad, ocupación y distrito de residencia?

**Segmento 1: Agentes Comerciales de Campo:**
1. Al usar la aplicación móvil en el mapa interactivo, ¿qué tan claro le resulta identificar si un lote está disponible, separado o vendido?
2. ¿Qué tan claro te resultó el proceso para registrar una separación?
3. Al registrar un nuevo cliente o interesado directamente desde la aplicación móvil durante la visita al terreno, ¿qué tan ágil le pareció el formulario de ingreso de datos?
4. ¿Qué dificultades o mejoras identifica en el flujo de captura y guardado de separaciones en campo?

**Segmento 2: Compradores e Inversionistas:**
1. Al ingresar a la sección Proyectos, ¿qué tan clara y transparente te parece la información general de los precios y la disponibilidad de los lotes?
2. Al revisar el detalle de un proyecto y seleccionar un lote específico, ¿qué tan intuitivo te resulta identificar sus medidas y condiciones de financiamiento?
3. Al utilizar el Simulador de financiamiento y mover la barra de plazos o ajustar la cuota inicial, ¿qué tan fácil de entender es el resultado y el cronograma de cuotas generado?
4. ¿Qué mejoras o elementos adicionales considerarías necesarios en la interfaz para decidirte a apartar o comprar un lote desde la plataforma?

**User flows evaluados:**
- **Segmento 1:** consulta de la disponibilidad de lotes en el mapa catastral (US-05), registro de un prospecto en campo (US-04) y registro de una separación con la captura del voucher (US-06 y US-07) en la aplicación Android de InmoNode-Mobile.
- **Segmento 2:** exploración de los proyectos publicados y de sus lotes (US-15) y simulación de financiamiento con su cronograma de cuotas (US-17) en la aplicación Flutter.

**Condiciones de ejecución.** La [Tabla 4.44](#tabla-4-44) identifica la versión de cada aplicación, el dispositivo y el origen de los datos mostrados en las sesiones. También distingue los datos locales o demostrativos de las operaciones que se persistieron en el backend desplegado. Las entrevistas con los agentes se realizaron con InmoNode-Mobile porque, en ese plazo, el equipo construía la versión Flutter del Sprint 2, cuyo alcance cubre el autoservicio del comprador y el back-office del catálogo, pero no el flujo de campo. Esa aplicación Android corresponde al código incorporado durante el Sprint 1 fuera de su alcance. El Sprint 3 la integra con los Web Services y la valida en el dispositivo (tareas T47 a T61).

<a id="tabla-4-44"></a>

**Tabla 4.44**

*Condiciones de ejecución de las Validation Interviews*

**Grado de certeza de la reconstrucción.** Las revisiones indicadas a continuación se obtuvieron del historial de los repositorios y de la configuración del código; no identifican por sí solas el binario instalado ni prueban qué servidor recibió las operaciones de cada entrevista. La ausencia de acceso de una cuenta de producción tampoco permite descartar otros usuarios o entornos. El origen local de los datos y la persistencia de cotizaciones que describe la tabla deben confirmarse por sesión con el responsable, el video y, cuando corresponda, registros del backend. Hasta reunir esa evidencia, se consideran condiciones reconstruidas, no una trazabilidad de ejecución cerrada.

| Aspecto | Segmento 1: Agentes Comerciales de Campo | Segmento 2: Compradores e Inversionistas |
|:---|:---|:---|
| Aplicación y revisión | Aplicación Android de campo, repositorio [InmoNode-Mobile](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile), commit [efc7678](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile/commit/efc7678) de `main` (2026-10-10), versión 1.0 (versionCode 1). Es el último commit del repositorio antes de las sesiones: no hubo commits entre el 10 de octubre y el 18 de noviembre de 2026. | Aplicación Flutter, repositorio [InmoNode-Flutter](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter), rama `develop` del Sprint 2, cuya revisión de cierre es [d7648a3](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/d7648a31b10fa2a124972d96a25f6c657e73364a), versión 0.2.0+2. Las sesiones no registraron el commit exacto. |
| Fecha de las sesiones | No registrado en la evidencia disponible | No registrado en la evidencia disponible |
| Dispositivo y forma de ejecución | APK instalado en un dispositivo Android físico No registrado en la evidencia disponible. | No registrado en la evidencia disponible |
| Origen de los datos mostrados | Datos demostrativos guardados en la base local (Room) del dispositivo. En esta versión, el plano se llena con el portafolio que descarga `GET /field-sync/portfolio` tras iniciar sesión como agente. Hasta el 18 de noviembre de 2026, la cuenta de agente de producción no podía iniciar sesión, lo que corrigieron los pull requests [#21](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/21) y [#23](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend/pull/23) de InmoNode-Backend. Ese antecedente no basta para determinar el entorno de la entrevista; falta verificar la cuenta utilizada y el origen del portafolio. No registrado en la evidencia disponible. | Web Services desplegados en Render, a los que la aplicación apunta por defecto. El catálogo, los lotes y las condiciones de financiamiento son los del proyecto de prueba publicado en producción, Residencial Las Lomas de Lurín. |
| Operaciones persistidas en el backend | No se dispone de evidencia de persistencia en producción de los prospectos, separaciones y vouchers de estas sesiones; debe confirmarse su almacenamiento local con el responsable. La extracción OCR y la sincronización no se evaluaron. | Las consultas del catálogo no escriben datos. La implementación de la simulación exige una sesión BUYER y solicita una cotización con `POST /api/v1/lots/{lotId}/quotations`; falta el registro de cada sesión para acreditar en qué entorno se persistió. No se registraron separaciones ni pagos, porque esas funciones no existían en el Sprint 2. |

---

#### 4.3.2. Registro de Entrevistas

Para cada entrevista se registran los datos del participante, el enlace a su video individual y la duración de ese video, el tramo que ocupa dentro del video recopilatorio, un cuadro del video y el resumen de sus apreciaciones. El enlace al recopilatorio se encuentra al final de esta sección. Cinco entrevistas aparecen completas en el recopilatorio, por lo que su tramo dura lo mismo que su video individual. De la entrevista 3, en cambio, el recopilatorio incluye un extracto de 02:43, mientras que su video individual dura 04:55. Las figuras 4.109 a 4.114 muestran el cuadro inicial de cada video.

##### Segmento 1: Agentes Comerciales de Campo

* **Entrevista 1**
  * **Nombre y Apellidos:** Azbel Capillo Varillas
  * **Edad:** 42 años
  * **Distrito:** Norte Chico
  * **URL del Video Evidencia:** [Ver Video de Validación - Entrevista 1](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241c101_upc_edu_pe/IQBRbvKhaySWRYgbPRnuzo2gAddnZ7ohKTYtavNTTdz40fQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=wwoeFy)
  * **Duración del video individual:** 05:08
  * **Tramo en el video recopilatorio:** 00:00:00 a 00:05:08

  <a id="figura-4-109"></a>

  **Figura 4.109**

  *Cuadro inicial del video de la entrevista 1*

  <img src="../assets/validation-interviews/entrevista1.png" alt="Cuadro inicial del video de la entrevista 1" width="480" style="max-width: 100%; height: auto;" />

  * **Resumen Descriptivo:** El entrevistado señaló que la identificación de lotes mediante códigos de colores en el plano interactivo es la mejor opción, ya que es el estándar que manejan las inmobiliarias para diferenciar visualmente las unidades disponibles, separadas y vendidas ante los clientes. Respecto al registro de separaciones, indicó que resulta un gran acierto poder capturar el voucher de pago en el momento, y sugirió añadir también la captura del documento de identidad del comprador para un mejor archivo digital. En cuanto al registro de prospectos, destacó la importancia de incorporar un campo para detallar el perfil del cliente (por ejemplo, si busca lotes industriales, primera vivienda o propiedades cercanas a parques) para orientar mejor las siguientes interacciones. Finalmente, en el flujo de contrato y separaciones, propuso incluir campos flexibles para registrar negociaciones especiales, como descuentos autorizados, bonos u ofertas acordadas por la gerencia, así como la opción de enviar un resumen digital automatizado al WhatsApp del cliente con todos los acuerdos, fechas de cuotas iniciales y plazos pactados

* **Entrevista 2**
  * **Nombre y Apellidos:** Ann Miriam Lema Santillan
  * **Edad:** 54 años
  * **Distrito:** San Luis
  * **URL del Video Evidencia:** [Ver Video de Validación - Entrevista 2](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241c101_upc_edu_pe/IQDxDIAMTKNoSZSTsZbn2VURAeDOvRpqVlOqBtW6kYfeuF0?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=8WHlKQ)
  * **Duración del video individual:** 05:41
  * **Tramo en el video recopilatorio:** 00:05:09 a 00:10:50

  <a id="figura-4-110"></a>

  **Figura 4.110**

  *Cuadro inicial del video de la entrevista 2*

  <img src="../assets/validation-interviews/entrevista2.png" alt="Cuadro inicial del video de la entrevista 2" width="480" style="max-width: 100%; height: auto;" />

  * **Resumen Descriptivo:** La entrevistada indicó que el mapa interactivo resulta muy claro para identificar qué lotes están vendidos, separados o disponibles. Asimismo, calificó el proceso para registrar una separación como bastante claro, destacando la facilidad de poder recuperar ("jalar") la información básica del prospecto que fue ingresada previamente. Evaluó el formulario de registro de nuevos clientes como muy ágil, señalando la importancia operativa de bloquear el lote durante la etapa de separación mientras el comprador reúne la cuota inicial o consulta con su familia, evitando que otros vendedores lo ofrezcan. Finalmente, realizó dos observaciones técnicas clave para el despliegue real: precisó que la nomenclatura de ubicación sigue una jerarquía secuencial (proyecto, manzana, lote y parcela, con excepciones donde no aplica manzana), y consultó sobre la capacidad del sistema para cargar planos técnicos de proyectos mucho más extensos e irregulares con lotes de distintos tamaños y formas.

* **Entrevista 3**
  * **Nombre y Apellidos:** Jorge Chacón
  * **Edad:** 33 años
  * **Distrito:** Cercado de Lima
  * **URL del Video Evidencia:** [Ver Video de Validación - Entrevista 3](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241c101_upc_edu_pe/IQDGjq_vIegJSL1vTUIEwFXNAcjtW8HXd-tcKqjpVQnBcX0?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=lpst8d)
  * **Duración del video individual:** 04:55
  * **Tramo en el video recopilatorio:** 00:10:50 a 00:13:33 (extracto de 02:43)

  <a id="figura-4-111"></a>

  **Figura 4.111**

  *Cuadro inicial del video de la entrevista 3*

  <img src="../assets/validation-interviews/entrevista3.png" alt="Cuadro inicial del video de la entrevista 3" width="480" style="max-width: 100%; height: auto;" />

  * **Resumen Descriptivo:** El entrevistado calificó el mapa interactivo como sumamente intuitivo, destacando que la distinción visual por colores ahorra tiempo en comparación con los planos impresos y evita llamadas de confirmación a la central. Respecto al proceso de separación, indicó que el flujo es lógico, natural y ágil, diseñado específicamente para no volverse tedioso durante la atención presencial con el cliente en el terreno. Asimismo, señaló que el formulario de registro de prospectos es rápido y solicita únicamente la información básica necesaria para mantener la fluidez de la visita sin perder la atención del comprador. Finalmente, como mejora para optimizar la experiencia en campo, sugirió que los mapas no se limiten a formas rectangulares estándar, sino que representen la forma real y la distribución geométrica del terreno, ayudando a que el cliente comprenda mejor su ubicación exacta en relación con el entorno circundante.

##### Segmento 2: Compradores e Inversionistas

Las tres participantes de este segmento tienen 19 años, por debajo del rango de 28 a 60 años del perfil definido en la [sección 1.3](Chapter-01.md#13-segmentos-objetivo). La experiencia o intención real de compra o inversión de cada participante todavía no está documentada: sus fichas no aportan evidencia verificable de esa experiencia. Por ello, esta muestra se considera exploratoria para evaluar la comprensión y la facilidad de uso de la interfaz; su inclusión no está justificada como muestra representativa del segmento. Los resultados describen la comprensión de la interfaz por estas participantes y no se generalizan al perfil completo del segmento.

* **Entrevista 4**
  * **Nombre y Apellidos:** Danella Palacios Jauregui
  * **Edad:** 19 años
  * **Experiencia o intención de compra o inversión:** No registrado en la evidencia disponible
  * **Distrito:** Surco
  * **URL del Video Evidencia:** [Ver Video de Validación - Entrevista 4](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241c101_upc_edu_pe/IQDTzIKsmBvXSo338X0RQHueAXsORS_cEgz7f3Reeu6Jt8A?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=JS4FRG)
  * **Duración del video individual:** 02:35
  * **Tramo en el video recopilatorio:** 00:13:33 a 00:16:08

  <a id="figura-4-112"></a>

  **Figura 4.112**

  *Cuadro inicial del video de la entrevista 4*

  <img src="../assets/validation-interviews/entrevista4.png" alt="Cuadro inicial del video de la entrevista 4" width="480" style="max-width: 100%; height: auto;" />

  * **Resumen Descriptivo:** La entrevistada evaluó positivamente la interfaz web, destacando que el diseño limpio y ordenado facilita la comparación rápida de precios y la disponibilidad de los lotes en el residencial. Valoró la intuitividad de los filtros por etapas y el acceso directo al cotizador con el icono de la calculadora. Asimismo, consideró muy claro el cuadro de la cuota mensual y el cronograma detallado, sugiriendo como mejoras la incorporación de la descarga del cronograma en formato PDF y el reemplazo del icono genérico de la cabecera por fotografías reales o renders del proyecto.

* **Entrevista 5**
  * **Nombre y Apellidos:** Shayli Michelle Flores Urbano
  * **Edad:** 19 años
  * **Experiencia o intención de compra o inversión:** No registrado en la evidencia disponible
  * **Distrito:** Surquillo
  * **URL del Video Evidencia:** [Ver Video de Validación - Entrevista 5](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241c101_upc_edu_pe/IQDDWC7zRMCuT76UqlwgaSbFAYiZ1-LJtJFa8syEvsVRUcE?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=DMaDUK)
  * **Duración del video individual:** 02:06
  * **Tramo en el video recopilatorio:** 00:16:08 a 00:18:14

  <a id="figura-4-113"></a>

  **Figura 4.113**

  *Cuadro inicial del video de la entrevista 5*

  <img src="../assets/validation-interviews/entrevista5.png" alt="Cuadro inicial del video de la entrevista 5" width="480" style="max-width: 100%; height: auto;" />

  * **Resumen Descriptivo:** La usuaria calificó la sección de proyectos como muy directa, destacando que se comprende con facilidad la ubicación, el nombre de la urbanización y los montos límite por lote sin rodeos. En cuanto al flujo financiero, señaló que las condiciones globales en la parte superior y el acceso al cotizador hacen que la selección sea bastante intuitiva y ordenada. Propuso como adiciones de valor la inclusión de una sección de preguntas frecuentes sobre el proceso de compra y un canal de chat directo con soporte o asesoría comercial.

* **Entrevista 6**
  * **Nombre y Apellidos:** Ariana Naomi Capillo Madera
  * **Edad:** 19 años
  * **Experiencia o intención de compra o inversión:** No registrado en la evidencia disponible
  * **Distrito:** Los Olivos
  * **URL del Video Evidencia:** [Ver Video de Validación - Entrevista 6](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241c101_upc_edu_pe/IQD0z3rHGbbhTYpvXfeKHxcMAbofU83smXTclp9ZtuBgQIo?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=pa6AVz)
  * **Duración del video individual:** 02:16
  * **Tramo en el video recopilatorio:** 00:18:15 a 00:20:31

  <a id="figura-4-114"></a>

  **Figura 4.114**

  *Cuadro inicial del video de la entrevista 6*

  <img src="../assets/validation-interviews/entrevista6.png" alt="Cuadro inicial del video de la entrevista 6" width="480" style="max-width: 100%; height: auto;" />

  * **Resumen Descriptivo:** La entrevistada destacó la claridad inmediata para visualizar rangos de precios, ubicaciones y porcentajes de disponibilidad en la plataforma. En el detalle del proyecto, valoró positivamente el resumen de las condiciones de financiamiento (10% de inicial mínima, tasa y plazo máximo de 60 meses) y la rapidez del simulador para desglosar la cuota mensual, el capital, los intereses y la vigencia del cálculo. Como mejoras clave para la toma de decisiones, sugirió integrar un plano gráfico de la distribución de los lotes y habilitar un botón directo de reserva o contacto con asesores desde el propio simulador.

##### Resumen General del Análisis de Validaciones
La síntesis cualitativa de las 6 entrevistas de validación muestra que los participantes comprendieron y aceptaron los flujos mostrados y los consideraron fáciles de usar. Estos resultados tienen tres límites:
- las sesiones no midieron el tiempo de registro en campo, la conversión ni la pérdida de comprobantes ([Tabla 1.7](Chapter-01.md#tabla-1-7));
- en el Segmento 1 no se evaluaron la extracción OCR ni la sincronización, y la aplicación funcionó solo con datos locales ([Tabla 4.44](#tabla-4-44));
- las participantes del Segmento 2 no cumplen el rango de edad del perfil.

1. **Segmento 1 (Agentes):** Los tres agentes calificaron como claro el mapa interactivo con códigos de colores para diferenciar lotes disponibles, separados y vendidos. Uno de ellos señaló que esa distinción evita consultar planos impresos y hacer llamadas de confirmación a la central. Los agentes de las entrevistas 2 y 3 valoraron la agilidad y la lógica de los formularios de prospección y de registro de separaciones, y el de la entrevista 1 destacó la captura del voucher en el momento de la separación. Como oportunidades de mejora, sugirieron incorporar campos para el perfil del cliente, el documento de identidad y los acuerdos de negociación especial, soportar planos con geometrías irregulares y enviar al cliente un resumen por WhatsApp. Estas apreciaciones respaldan la comprensión y la aceptación de la interfaz. No demuestran que la aplicación reduzca el tiempo de registro ni las pérdidas de vouchers en campo.
2. **Segmento 2 (Compradores):** Las participantes consideraron clara y ordenada la presentación de los precios, los porcentajes de disponibilidad y las condiciones de financiamiento, como la cuota inicial mínima y el plazo de hasta 60 meses. Las participantes de las entrevistas 4 y 6 calificaron como claros el simulador de cuotas y el cronograma, y la de la entrevista 5 consideró intuitivo el acceso al cotizador. Como oportunidades de mejora, sugirieron mostrar planos de distribución y fotografías reales en lugar de iconos genéricos, descargar el cronograma en PDF, incluir un botón de reserva o de contacto con un asesor y agregar una sección de preguntas frecuentes. Estas apreciaciones respaldan la comprensión y la facilidad de uso de la interfaz. No demuestran un aumento de la conversión ni validan el perfil completo del segmento.

  * **URL del Video recopilación:** [Ver Video de Validación Recopilatorio](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241c101_upc_edu_pe/IQAQ9wSb17R1SqilWZKj1G8hAYC1K0WezG8JQpDfMJuQ9Vk?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=O2p8Ni)

---

#### 4.3.3. Evaluaciones según heurísticas

* **CARRERA:** Ingeniería de Software
* **CURSO:** Aplicaciones para Dispositivos Móviles
* **NRC:** 13981
* **PROFESOR:** Mayta Guillermo, Jorge Luis
* **AUDITOR:** Equipo de Desarrollo - InmoNode
* **CLIENTE(S):** Segmento 1: Azbel Capillo Varillas, Ann Miriam Lema Santillan y Jorge Chacón. Segmento 2: Danella Palacios Jauregui, Shayli Michelle Flores Urbano y Ariana Naomi Capillo Madera.

* **SITE / APP A EVALUAR:** InmoNode: aplicación Android de campo, InmoNode-Mobile en el commit `efc7678`, versión 1.0 (Segmento 1), y aplicación Flutter de compradores, InmoNode-Flutter del Sprint 2, versión 0.2.0+2 (Segmento 2). La [Tabla 4.44](#tabla-4-44) detalla sus condiciones de ejecución.

**TAREAS A EVALUAR:**
El alcance de esta evaluación incluye la revisión de la usabilidad de las siguientes tareas:
1. Exploración del catálogo de proyectos y visualización de disponibilidad de lotes en mapa interactivo (Segmento 1 y 2).
2. Simulación de financiamiento y visualización de cronograma de cuotas (Segmento 2).
3. Registro de un nuevo prospecto / cliente interesado en campo (Segmento 1).
4. Registro de separación de lote y captura de comprobante de pago / voucher (Segmento 1).

**NO ESTÁN INCLUIDAS EN ESTA VERSIÓN DE LA EVALUACIÓN:**
1. Gestión avanzada de créditos hipotecarios bancarios externos.
2. Pasarela de pagos directa con tarjetas de crédito internacionales.
3. Sincronización masiva de catálogos multiregionales.

---

**ESCALA DE SEVERIDAD:**
* **Nivel 1:** Problema superficial: Puede ser fácilmente superado por el usuario y ocurre con muy poca frecuencia. No necesita ser arreglado a no ser que exista disponibilidad de tiempo.
* **Nivel 2:** Problema menor: Puede ocurrir un poco más frecuentemente o es un poco más difícil de superar para el usuario. Se le debería asignar una prioridad baja para resolverlo de cara al siguiente release.
* **Nivel 3:** Problema mayor: Ocurre frecuentemente o los usuarios no son capaces de resolverlos. Es importante que sean corregidos y se les debe asignar una prioridad alta.
* **Nivel 4:** Problema muy grave: Un error de gran impacto que impide al usuario continuar con el uso de la herramienta. Es imperativo que sea corregido antes del lanzamiento.

---

##### TABLA RESUMEN

La [Tabla 4.45](#tabla-4-45) resume los problemas encontrados, su severidad, la heurística o principio que vulneran y la sesión de validación en la que se observaron.

<a id="tabla-4-45"></a>

**Tabla 4.45**

*Problemas de la evaluación según heurísticas*

<div style="font-size: 12px; line-height: 1.45;">

| # | Problema | Escala de severidad | Heurística/Principio violada(o) | Sesión |
|---|---|---|---|---|
| 1 | En la cabecera de la ficha del proyecto en la web, se muestra un icono genérico en lugar de fotografías reales o renders del urbanismo. | 2 | Usability: Coincidencia entre el sistema y el mundo real | Entrevista 4 |
| 2 | Al finalizar la simulación de financiamiento, no existe un botón de llamada a la acción (CTA) directo para apartar/separar el lote ni para exportar el cronograma en PDF. | 3 | Usability: Flexibilidad y eficiencia de uso | Entrevistas 4 y 6 |
| 3 | En los mapas catastrales de proyectos extensos, el sistema actualmente muestra una distribución estándar sin reflejar las geometrías irregulares reales de las parcelas. | 3 | Usability: Coincidencia entre el sistema y el mundo real | Entrevistas 2 y 3 |
| 4 | En el formulario de registro de prospectos y separaciones en campo, el sistema no contempla campos específicos para registrar negociaciones especiales, bonos o descuentos acordados. | 2 | Information Architecture: Labelling Systems & Organization | Entrevista 1 |
| 5 | Al registrar una separación, la aplicación no incluye un mecanismo inmediato para adjuntar o capturar de forma complementaria el documento de identidad del comprador. | 2 | Usability: Prevención de errores | Entrevista 1 |

</div>

---

##### DESCRIPCIÓN DE PROBLEMAS

###### PROBLEMA #1: Uso de icono genérico en la cabecera de proyectos
* **Severidad:** 2
* **Heurística violada:** Usability - Coincidencia entre el sistema y el mundo real
* **Sesión de referencia:** Entrevista 4 (Segmento 2).
* **Problema:** Durante la validación con los usuarios del Segmento 2 (Compradores e Inversionistas), se observó que la cabecera del detalle de proyectos muestra un icono genérico en lugar de fotografías reales o renders atractivos del entorno, reduciendo el impacto visual y la confianza inicial sobre la urbanización.

<a id="figura-4-115"></a>

**Figura 4.115**

*Cabecera del detalle de proyecto con un icono genérico (Problema #1)*

<p align="center">
  <img src="../assets/sprint2/flutter-project-detail.jpeg" alt="Detalle del proyecto Residencial Las Lomas de Lurín con un icono genérico en la cabecera" width="300" style="max-width: 100%; height: auto;" />
</p>

* **Recomendación:** Reemplazar el icono genérico por un carrusel o imagen destacada de cabecera que muestre renders fotorrealistas o fotografías reales del proyecto inmobiliario.

###### PROBLEMA #2: Ausencia de CTA de reserva y exportación en el simulador
* **Severidad:** 3
* **Heurística violada:** Usability - Flexibilidad y eficiencia de uso
* **Sesión de referencia:** Entrevistas 4 y 6 (Segmento 2).
* **Problema:** Los usuarios del Segmento 2 indicaron que tras obtener el cálculo exitoso en el simulador de cuotas, la interfaz no ofrece un botón directo de llamada a la acción para iniciar el proceso de separación del lote ni permite descargar el cronograma detallado en formato PDF para conservarlo como respaldo.

<a id="figura-4-116"></a>

**Figura 4.116**

*Cierre del cronograma de la simulación sin acción de reserva ni de descarga (Problema #2)*

<p align="center">
  <img src="../assets/sprint2/flutter-simulator-schedule-end.jpeg" alt="Última cuota del cronograma de la simulación sin botón de reserva ni de descarga en PDF" width="300" style="max-width: 100%; height: auto;" />
</p>

* **Recomendación:** Integrar un botón principal de *"Reservar Lote"* o contacto directo con un asesor comercial, junto con un botón secundario para *"Descargar Cronograma en PDF"* al finalizar la simulación financiera.

###### PROBLEMA #3: Representación geométrica limitada en planos catastrales
* **Severidad:** 3
* **Heurística violada:** Usability - Coincidencia entre el sistema y el mundo real
* **Sesión de referencia:** Entrevistas 2 y 3 (Segmento 1).
* **Problema:** Los agentes comerciales de campo (Segmento 1) señalaron que los planos de ejemplo actuales muestran lotes estrictamente rectangulares y uniformes, mientras que en proyectos extensos reales existen manzanas con geometrías irregulares y diversas distribuciones que dificultan ubicar al cliente respecto al entorno real.

* **Recomendación:** Habilitar soporte para la carga de planos técnicos vectoriales personalizados que se adapten a las formas geométricas reales de cada terreno e hitos circundantes (parques, avenidas o colegios).

###### PROBLEMA #4: Falta de campos para condiciones de negociación especial
* **Severidad:** 2
* **Heurística violada:** Information Architecture - Labelling Systems & Organization
* **Sesión de referencia:** Entrevista 1 (Segmento 1).
* **Problema:** Los agentes comerciales indicaron que durante el cierre en campo frecuentemente se pactan condiciones especiales, bonos, premios o descuentos autorizados por la gerencia, los cuales no encuentran un espacio estructurado de registro dentro del formulario actual de separación.

* **Recomendación:** Incorporar campos opcionales editables en el formulario de separación destinados a registrar descuentos aprobados, bonos, perfil del prospecto y observaciones de negociación comercial.

###### PROBLEMA #5: Ausencia de captura del documento de identidad en separaciones
* **Severidad:** 2
* **Heurística violada:** Usability - Prevención de errores
* **Sesión de referencia:** Entrevista 1 (Segmento 1).
* **Problema:** Al registrar una separación y capturar el voucher de pago desde la aplicación móvil, el sistema archiva el comprobante monetario pero no contempla la captura simultánea del documento de identidad (DNI) del comprador para respaldar el expediente digital desde el primer contacto.

* **Recomendación:** Añadir un campo opcional de escaneo o carga fotográfica del documento de identidad del cliente en el flujo de separación de lotes para consolidar un legajo digital completo y auditable.

