<a id="conclusiones"></a>

# Conclusiones

<a id="conclusiones-y-recomendaciones"></a>

## Conclusiones y recomendaciones

**Conclusiones al cierre del Sprint 1 (TB1).**

1. El Problem Statement identificó como brecha principal la falta de operación offline y de digitalización de comprobantes en los CRM inmobiliarios. El Sprint 1 atacó la primera parte de esa brecha: la aplicación Android registra prospectos sin conexión, los conserva en la base local tras reiniciar la aplicación y rechaza los registros sin documento de identidad (US-04), como muestran las figuras 4.6 a 4.8.
2. La oferta inmobiliaria que consumen los demás procesos ya puede administrarse: los Web Services permiten dar de alta proyectos y lotes con su polígono catastral, publicarlos y consultarlos desde el catálogo público (US-51, US-52, US-53 y US-15). Las 63 pruebas automatizadas ejecutadas terminaron sin fallos, y el servicio está desplegado en Render con su documentación OpenAPI y protección por token.
3. La Landing Page está publicada en GitHub Pages y presenta la propuesta de valor a los dos segmentos objetivo, lo que da un canal público para la captación de agencias inmobiliarias planteada en los Business Assumptions.
4. Las Hypothesis Statements aún no pueden aceptarse ni rechazarse: el equipo no ha realizado las Validation Interviews con usuarios de los segmentos objetivo. Las métricas de éxito del Problem Statement (tiempo de registro en campo, conversión de prospectos y pérdida de comprobantes) se medirán a partir de esas sesiones.

**Conclusiones al cierre del Sprint 2 (AV2).**

1. El autoservicio del comprador ya funciona sobre los Web Services desplegados: en la aplicación Flutter, para Android y Web, el comprador crea y verifica su cuenta, explora los proyectos publicados y simula el financiamiento de un lote disponible con su cronograma de cuotas (US-14, US-15 y US-17). El back-office registra y publica proyectos y lotes desde una interfaz gráfica (US-51, US-52 y US-53), lo que completa las interfaces que quedaron en To Do en el Sprint 1. Las 196 pruebas de la aplicación (182 unitarias y de widgets y 14 casos de aceptación BDD) y las 454 del backend terminaron sin fallos.
2. Las entrevistas con compradores e inversionistas muestran que las participantes comprendieron los precios, la disponibilidad y las condiciones de financiamiento, y que consideraron claros el simulador y el cronograma sin ayuda de un agente. Es evidencia de comprensión y facilidad de uso, no una validación del Hypothesis Statement H5: las tres participantes tienen 19 años, fuera del rango de 28 a 60 años del segmento, y la proporción de cotizaciones que terminan en separación todavía no puede medirse ([Tabla 1.7](Chapter-01.md#tabla-1-7)). Las entrevistas también muestran qué falta para convertir esa autonomía en compras: una acción directa de reserva o contacto y la descarga del cronograma (Problema #2, severidad 3).
3. Los agentes comerciales valoraron el mapa con estados por color y la agilidad de los formularios de prospecto y de separación, lo que respalda la aceptación de la interfaz. El informe vincula las sesiones con InmoNode-Mobile 1.0 y el commit `efc7678` mediante una reconstrucción del historial, pero falta acreditar el binario instalado, el dispositivo y la procedencia de los datos de cada sesión ([Tabla 4.44](Chapter-04.md#tabla-4-44)). Por tanto, las entrevistas no acreditan la integración con producción ni una reducción del tiempo de registro en campo. Los agentes pidieron además geometrías reales en el plano, campos para negociaciones especiales y la captura del documento de identidad en la separación.
4. Los Hypothesis Statements de reducción del papel, extracción OCR de vouchers y sincronización automática (H1, H3 y H4) siguen sin validar, porque dependen del flujo de campo del Sprint 3 (US-07, US-09 y US-11) y de su operación en una agencia piloto.
5. La entrega del Sprint 2 cumple solo en parte los requisitos de internacionalización, términos y condiciones y accesibilidad del enunciado. Los Web Services responden en inglés por defecto y en español según la cabecera `Accept-Language`, y la Landing Page incluye atributos ARIA. Sin embargo, la Landing Page y las aplicaciones Flutter y Android están solo en español, ningún producto presenta términos y condiciones, y la accesibilidad de las aplicaciones es parcial. El [Anexo B](#anexo-b-estado-de-internacionalizacion-terminos-y-condiciones-y-accesibilidad) registra el estado y la evidencia de cada producto.

**Conclusiones al cierre del Sprint 3 (TB2).**

1. El flujo de campo sin conexión, que el Problem Statement identificó como la brecha principal de los CRM inmobiliarios, ya funciona en un dispositivo físico. En InmoNode-Mobile 1.2.0 el agente descarga su portafolio, consulta el plano con los lotes coloreados según su estado, separa un lote sin conexión con sus condiciones de negociación, extrae los datos del voucher con ML Kit Text Recognition y genera el contrato preliminar ([figuras 4.73 a 4.81](Chapter-04.md#figura-4-73)). La sincronización con los Web Services y el aviso de conflicto de disponibilidad se validaron en el mismo dispositivo (tareas T50, T59 y T60), y la cola de verificación del back-office recibe los comprobantes que sincronizan los agentes ([Figura 4.89](Chapter-04.md#figura-4-89)).
2. El comprador completa en línea el ciclo que va de la simulación al contrato. En InmoNode-Flutter 0.3.1, ejecutada contra los Web Services desplegados, el comprador separa el lote desde el simulador y adjunta el comprobante de la inicial; el administrador de finanzas aprueba el comprobante y emite el contrato; y el comprador lee el contrato, registra su conformidad y consulta su estado de cuenta y sus lotes ([figuras 4.82 a 4.99](Chapter-04.md#figura-4-82)). La separación y la descarga del cronograma desde el simulador atienden el Problema #2, de severidad 3, de la evaluación según heurísticas.
3. Las pruebas y los despliegues del Sprint 3 son verificables: Flutter CI aprobó 304 pruebas unitarias y de widgets y los 28 escenarios de su etapa de aceptación BDD, el backend ejecutó 649 pruebas sin fallos ni errores, la suite unitaria de la aplicación Android aprobó 203 pruebas en una ejecución local, y las dos aplicaciones Android se distribuyeron con Firebase App Distribution (InmoNode Campo 1.2.1 e InmoNode Portal 0.3.0 y 0.3.1). La recepción de esas releases está acreditada para un solo verificador.
4. El cobro de cuotas con Stripe y la firma electrónica con DocuSeal están implementados en los Web Services ([sección 4.2.3.4](Chapter-04.md#4234-development-evidence-for-sprint-review)), pero el informe no presenta su ejecución: el recorrido termina con el contrato emitido y pendiente de firma ([Figura 4.94](Chapter-04.md#figura-4-94)) y con el estado de cuenta y sus acciones de pago ([Figura 4.98](Chapter-04.md#figura-4-98)). Falta acreditar un pago confirmado por la pasarela y un contrato firmado.
5. Los Hypothesis Statements H1, H3 y H4 ya cuentan con las funcionalidades que deben medir: la separación sin papel en campo, la extracción OCR del voucher y la sincronización automática. Aun así, siguen sin aceptarse ni rechazarse, porque el Sprint 3 no incluyó Validation Interviews ni la operación en una agencia piloto que permita medir sus indicadores ([Tabla 1.7](Chapter-01.md#tabla-1-7)). H5 tampoco puede evaluarse con las entrevistas del Sprint 2, cuyas participantes están fuera del rango de edad del segmento.
6. La Landing Page publicada en GitHub Pages abre en inglés (en-US), ofrece español latinoamericano (es-419) y enlaza los términos y condiciones desde el pie en ambos idiomas. Se comprobó la navegación por teclado y axe-core no detectó infracciones de nivel A o AA en las páginas evaluadas. El [Anexo B](#anexo-b-estado-de-internacionalizacion-terminos-y-condiciones-y-accesibilidad) detalla las verificaciones de accesibilidad y los requisitos pendientes de las aplicaciones y los Web Services.

**Recomendaciones y roadmap.**

1. Medir los Hypothesis Statements en una agencia piloto con el protocolo de la [Tabla 1.7](Chapter-01.md#tabla-1-7), con valores, fechas, cohortes y responsables, antes de afirmar la reducción del papel, la precisión del OCR o la sincronización automática.
2. Validar las aplicaciones y la Landing Page con agentes comerciales y con compradores e inversionistas de 28 a 60 años con intención de compra o inversión, y registrar la versión, el dispositivo y el origen de los datos de cada sesión.
3. Acreditar en ejecución el cobro de una cuota con Stripe y la firma de un contrato con DocuSeal, y ampliar el grupo de verificadores de Firebase App Distribution para que la recepción de las releases no dependa de un solo dispositivo.
4. Cerrar los requisitos de internacionalización, términos y condiciones y accesibilidad que el [Anexo B](#anexo-b-estado-de-internacionalizacion-terminos-y-condiciones-y-accesibilidad) registra como no cumplidos o cumplidos en parte, y acreditar cada uno con su commit y su captura.
5. Que un integrante distinto del autor revise cada pull request y que cada integrante trabaje en su propia rama, también en el repositorio del informe, para que el historial refleje el aporte de todos.

<a id="video-app-validation"></a>

## Video App Validation

El video App Validation consolida las sesiones de validación realizadas con representantes de los segmentos objetivo, quienes interactuaron con las aplicaciones móviles de InmoNode y manifestaron sus observaciones respecto a los flujos evaluados. A través de los registros audiovisuales, se presentan las interacciones de los agentes comerciales de campo y los compradores e inversionistas con las funcionalidades principales de la solución, permitiendo evidenciar sus apreciaciones, fortalezas identificadas y oportunidades de mejora.

**Figura 4.117**

<p align="center">
  <img src="../assets/videos/app-validation.png" alt="Captura representativa del video App Validation de InmoNode" width="600" style="max-width: 100%; height: auto;" />
</p>

- **Enlace OneDrive:** [upc-pre-202620-1acc0238-13981-novacorp-app-validation.mp4](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241c101_upc_edu_pe/IQDMqSrGBnHrQ5VXif4jvn5nAQT6rZ4jHtCSSloqHQthj9E?e=gYrG3o&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)
- **Duración:** 02:53

El video incluye fragmentos de las sesiones de validación realizadas con representantes de los segmentos objetivo 1 y 2, correspondientes a agentes comerciales de campo y compradores e inversionistas, respectivamente.

#### Evaluación Heurística – Síntesis Consolidada

A partir de la revisión de las entrevistas de validación y la experiencia de uso observada en las sesiones, se consolidó la evaluación heurística de InmoNode considerando las dimensiones de usabilidad, arquitectura de información y diseño inclusivo. Los hallazgos identificados, junto con sus niveles de severidad, heurísticas afectadas y sesiones de referencia, se detallan en la sección 4.3.3. Evaluaciones según heurísticas, incluyendo las oportunidades de mejora propuestas para futuras iteraciones del producto.

<a id="video-about-the-product"></a>

## Video About-the-Product

El video About-the-Product presenta InmoNode como una solución digital orientada a facilitar la gestión comercial inmobiliaria y la experiencia de compradores e inversionistas. A través de una presentación audiovisual breve, se expone el modelo de negocio, las principales funcionalidades de los productos digitales y los beneficios que estos ofrecen a los segmentos objetivo. Asimismo, se incorporan testimonios de participantes de las entrevistas de validación, que permiten reforzar la propuesta de valor desde la perspectiva de los usuarios.

**Figura 4.118**

<p align="center">
  <img src="../assets/videos/about-the-product.png" alt="Captura representativa del video About-the-Product de InmoNode" width="600" style="max-width: 100%; height: auto;" />
</p>

- **Enlace OneDrive:** [upc-pre-202620-1acc0238-13981-novacorp-about-the-product.mp4](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241c101_upc_edu_pe/IQAgL3QjBLMpQZEKrhiEKXiDAUHpwvzBDU2RchvwivR17qM?e=qxy72f&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)
- **Enlace YouTube:** [https://youtu.be/91RYdC3DCqs](https://youtu.be/91RYdC3DCqs)
- **Duración:** 01:39

El video se encuentra incrustado en la sección correspondiente de la Landing Page, permitiendo que los visitantes conozcan las principales características y beneficios de InmoNode.

<a id="video-about-the-team"></a>

## Video About-the-Team

El video About-the-Team resume el proceso de trabajo de NovaCorp a lo largo del proyecto y presenta a los integrantes del equipo. Hasta el minuto 01:45 recorre las etapas del trabajo: el descubrimiento, con las entrevistas, Lean UX, EventStorming, DDD y el modelo C4; el diseño, con las guías de estilo, la Landing Page y el prototipo en Figma; y la implementación de los Sprints 1 y 2, con los servicios web, la aplicación Flutter y las Validation Interviews, acompañada de pantallas de la aplicación. Desde ese minuto hasta el final, cinco integrantes del equipo intervienen ante cámara.

**Figura 4.119**

*Portada del video About-the-Team de InmoNode*

<p align="center">
  <img src="../assets/videos/about-the-team.png" alt="Portada del video About-the-Team: NovaCorp presenta InmoNode, plataforma offline-first para la venta y gestión de lotes" width="600" style="max-width: 100%; height: auto;" />
</p>

- **Enlace OneDrive:** [upc-pre-202602-1acc0238-13981-NovaCorp- about-the-team-TB2.mp4](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231e515_upc_edu_pe/IQDU-NJOjfwFQIEF_Q6kYy5tAZAlgsu5gRXzUEolfklrr4k?e=kYeViC)
- **Enlace YouTube:** [https://youtu.be/PrGwxDg-5yI](https://youtu.be/PrGwxDg-5yI)
- **Duración:** 09:04

<div style="break-before: page; page-break-before: always;"></div>

<a id="glosario"></a>

# Glosario

Los términos del dominio del negocio se definen en el Ubiquitous Language de la sección 2.3.6. Este glosario reúne los términos técnicos, metodológicos y las siglas utilizadas en el informe.

- **API (Application Programming Interface):** conjunto de operaciones que un sistema expone para que otros sistemas lo utilicen.
- **APK (Android Package Kit):** formato del archivo instalable de una aplicación Android.
- **ASO (App Store Optimization):** prácticas para mejorar la visibilidad de una aplicación en una tienda de aplicaciones.
- **BDD (Behavior-Driven Development):** práctica que especifica el comportamiento esperado del software mediante escenarios en lenguaje natural estructurado, como Gherkin.
- **Bounded Context:** límite explícito dentro del cual un modelo de dominio y su lenguaje tienen un significado único.
- **C4 Model:** técnica de representación de la arquitectura de software en cuatro niveles: contexto, contenedores, componentes y código.
- **CI (Continuous Integration):** práctica de compilar y probar automáticamente cada cambio integrado en el repositorio.
- **Conventional Commits:** convención para redactar mensajes de commit con un tipo, un alcance opcional y una descripción.
- **DDD (Domain-Driven Design):** enfoque de diseño de software que organiza el modelo y el código alrededor del dominio del negocio.
- **DTO (Data Transfer Object):** objeto que transporta datos entre capas o sistemas sin lógica de negocio.
- **ETag:** identificador de versión de un recurso HTTP que permite responder 304 Not Modified cuando el recurso no cambió.
- **EventStorming:** taller colaborativo que modela un dominio a partir de los eventos que ocurren en él.
- **GeoJSON:** formato estándar basado en JSON para representar geometrías geográficas, como los polígonos de los lotes.
- **Gherkin:** lenguaje estructurado con las palabras clave Given, When y Then para redactar criterios de aceptación.
- **GitFlow:** modelo de ramas de Git con ramas main, develop, feature, release y hotfix.
- **JWT (JSON Web Token):** token firmado que transporta la identidad y los roles de un usuario autenticado.
- **LACX (Leadership-and-Collaboration Matrix):** matriz que indica el líder y los colaboradores de cada aspecto de un Sprint.
- **Lean UX:** proceso que aplica supuestos, hipótesis y experimentación para orientar el diseño de productos digitales.
- **Material Design:** sistema de diseño de Google que define componentes, color, tipografía e interacción para Android y la web.
- **Mock-up:** representación visual de alta fidelidad de una pantalla, sin interacción.
- **OCR (Optical Character Recognition):** reconocimiento automático de texto en imágenes.
- **OpenAPI:** especificación estándar para describir APIs RESTful; Swagger UI la presenta de forma navegable.
- **Pull request:** solicitud para integrar los cambios de una rama en otra, que permite revisarlos antes de su integración.
- **REST (Representational State Transfer):** estilo arquitectónico para servicios web basado en recursos y verbos HTTP.
- **SaaS (Software as a Service):** modelo de distribución de software como servicio por suscripción.
- **SEO (Search Engine Optimization):** prácticas para mejorar la visibilidad de un sitio web en los motores de búsqueda.
- **Spike:** historia orientada a investigar o probar la viabilidad técnica de una solución antes de implementarla.
- **Sprint:** iteración de duración fija en la que el equipo entrega un incremento del producto.
- **Story Point:** unidad relativa para estimar el esfuerzo de una historia de usuario.
- **User Flow:** diagrama del recorrido de un usuario para cumplir un objetivo, con su camino principal y sus caminos alternos.
- **User Story:** descripción breve de una funcionalidad desde la perspectiva del usuario que la necesita.
- **Wireflow:** diagrama que combina wireframes con las transiciones entre ellos para un objetivo del usuario.
- **Wireframe:** representación de baja fidelidad de la estructura de una pantalla.

<div style="break-before: page; page-break-before: always;"></div>

<a id="bibliografia"></a>

# Bibliografía

**Dominio del negocio**

Chui, M., Manyika, J., Bughin, J., Dobbs, R., Roxburgh, C., Sarrazin, H., Sands, G., & Westergren, M. (2012). *The social economy: Unlocking value and productivity through social technologies*. McKinsey Global Institute. https://www.mckinsey.com/industries/technology-media-and-telecommunications/our-insights/the-social-economy

Indecopi impone más de 260 sanciones en el sector inmobiliario por infringir derechos de los consumidores. (2026, 8 de junio). *El Peruano*. https://elperuano.pe/noticia/297548-indecopi-impone-mas-de-260-sanciones-en-el-sector-inmobiliario-por-infringir-derechos-de-los-consumidores

Instituto Nacional de Estadística e Informática. (2026). *Estadísticas de las tecnologías de información y comunicación en los hogares: II trimestre 2026* (Informe Técnico N.° 03). https://www.inei.gob.pe/media/MenuRecursivo/boletines/boletin-tic-iit2026.pdf

**Métodos y técnicas de ingeniería de software**

Adzic, G. (2012). *Impact mapping: Making a big impact with software products and projects*. Provoking Thoughts.

Brandolini, A. (s.f.). *Introducing EventStorming*. Leanpub. https://leanpub.com/introducing_eventstorming

Brown, S. (s.f.). *The C4 model for visualising software architecture*. https://c4model.com/

Cohn, M. (2004). *User stories applied: For agile software development*. Addison-Wesley.

Conventional Commits. (s.f.). *Conventional Commits 1.0.0*. https://www.conventionalcommits.org/en/v1.0.0/

DDD Crew. (s.f.). *The Bounded Context Canvas*. GitHub. https://github.com/ddd-crew/bounded-context-canvas

Driessen, V. (2010, 5 de enero). *A successful Git branching model*. nvie.com. https://nvie.com/posts/a-successful-git-branching-model/

Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley.

Gothelf, J., & Seiden, J. (2021). *Lean UX: Applying lean principles to improve user experience* (3.ª ed.). O'Reilly Media.

Hofer, S., & Schwentner, H. (2021). *Domain storytelling: A collaborative, visual, and agile way to build domain-driven software*. Addison-Wesley.

Preston-Werner, T. (s.f.). *Semantic Versioning 2.0.0*. https://semver.org/

Schwaber, K., & Sutherland, J. (2020). *The Scrum Guide*. https://scrumguides.org/

**Lenguajes, frameworks y herramientas**

Android Developers. (s.f.-a). *Jetpack Compose*. https://developer.android.com/compose

Android Developers. (s.f.-b). *Save data in a local database using Room*. https://developer.android.com/training/data-storage/room

Cucumber. (s.f.). *Gherkin reference*. https://cucumber.io/docs/gherkin/reference/

Firebase. (s.f.). *Firebase App Distribution*. https://firebase.google.com/docs/app-distribution

GitHub. (s.f.). *GitHub Pages documentation*. https://docs.github.com/en/pages

Google. (s.f.-a). *Material Design 3*. https://m3.material.io/

Google. (s.f.-b). *Text recognition v2*. ML Kit. https://developers.google.com/ml-kit/vision/text-recognition/v2

OpenAPI Initiative. (2021). *OpenAPI Specification v3.1.0*. https://spec.openapis.org/oas/v3.1.0

Render. (s.f.). *Docker on Render*. https://render.com/docs/docker

Spring. (s.f.). *Spring Boot reference documentation*. https://docs.spring.io/spring-boot/

**Formato del documento**

American Psychological Association. (2020). *Publication manual of the American Psychological Association* (7.ª ed.).

<div style="break-before: page; page-break-before: always;"></div>

<a id="anexos"></a>

# Anexos

<a id="anexo-a-videos-de-exposiciones"></a>

## Anexo A. Videos de Exposiciones

La [Tabla A.1](#tabla-A-1) registra el enlace privado del video de exposición de cada entrega.

<a id="tabla-A-1"></a>

**Tabla A.1**

*Videos de exposición por entrega*

| Entrega | Contenido | Enlace |
|:---|:---|:---|
| TB1 | Exposición del Stage Review: capítulos III y IV y Sprint 1. | [Carpeta del video de exposición TB1](https://drive.google.com/drive/folders/1R6WQafmtbeu7hPq1Y36eYpJY4tSB80CM?usp=drive_link) |

<div style="break-before: page; page-break-before: always;"></div>

<a id="anexo-b-estado-de-internacionalizacion-terminos-y-condiciones-y-accesibilidad"></a>

## Anexo B. Estado de Internacionalización, Términos y Condiciones y Accesibilidad

El enunciado exige internacionalización (i18n) en inglés (en_US) y español latinoamericano (es_419), con el inglés como idioma por defecto, en la Landing Page, las aplicaciones y los Web Services. También exige términos y condiciones enlazados en el footer de la Landing Page y presentados al registrar la cuenta en la aplicación, y accesibilidad (a11y) con atributos ARIA en la Landing Page y en las aplicaciones. La [Tabla B.1](#tabla-B-1) registra el estado de cada producto según sus repositorios al 1 de diciembre de 2026, al cierre del Sprint 3.

<a id="tabla-B-1"></a>

**Tabla B.1**

*Estado de internacionalización, términos y condiciones y accesibilidad por producto*

| Producto y revisión | Internacionalización | Términos y condiciones | Accesibilidad |
|:---|:---|:---|:---|
| Landing Page: [InmoNode-Landing-Page](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Landing-Page), `main` en [014ea1c](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Landing-Page/commit/014ea1cd866f3279cc9821b67ff327e21b5c9775) | **Cumple.** [Inglés (en-US)](https://1acc0238-2620-13981-novacorp-inmonode.github.io/InmoNode-Landing-Page/) por defecto y [español latinoamericano (es-419)](https://1acc0238-2620-13981-novacorp-inmonode.github.io/InmoNode-Landing-Page/es.html), con un selector visible. | **Cumple.** El pie enlaza los términos y condiciones en [inglés](https://1acc0238-2620-13981-novacorp-inmonode.github.io/InmoNode-Landing-Page/terms.html) y [español](https://1acc0238-2620-13981-novacorp-inmonode.github.io/InmoNode-Landing-Page/terminos.html). | **Cumple en parte.** El menú usa `aria-expanded` y `aria-controls`. Se comprobó la navegación por teclado, el salto al contenido y el comportamiento con movimiento reducido. axe-core no detectó infracciones de nivel A o AA en las dos versiones de la Landing Page y las cuatro páginas legales evaluadas ([PR #4](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Landing-Page/pull/4)). Queda pendiente la prueba con lector de pantalla. |
| Web Services: [InmoNode-Backend](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Backend), `main` en `493dbbc` | **Cumple en parte.** Desde el commit `37a7f84` (2026-10-06), `LocaleConfiguration` elige el idioma según la cabecera `Accept-Language`, usa el inglés por defecto y admite el español con `messages.properties` y `messages_es.properties`. El español se declara como `es` y no como `es-419`. | No aplica: el registro de la cuenta se presenta en las aplicaciones, aunque el backend aún no guarda la aceptación de los términos. | No aplica según el enunciado. |
| Aplicación Flutter: [InmoNode-Flutter](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter), `main` en `a1821ef` (0.3.1+4) | **No cumple.** La aplicación fija el español latinoamericano (`es-419`) como único idioma y usa `flutter_localizations` solo para los textos propios de Material, como el selector de fechas. Los textos de la interfaz están escritos en español dentro del código, sin archivos de traducción ni versión en inglés, y la aplicación pide a los Web Services los mensajes en español (`Accept-Language: es`). | **No cumple.** El registro de cuenta (US-14) no presenta los términos y condiciones ni registra su aceptación. | **Cumple en parte.** Once botones de ícono declaran un `tooltip`, que el lector de pantalla anuncia (actualizar, mostrar u ocultar la contraseña y cambiar de fotografía), y el plano de lotes, la galería del proyecto, el avance de pagos, las páginas del contrato y la foto del documento de identidad declaran etiquetas semánticas; no se han revisado el contraste, el escalado del texto ni el orden de lectura. |
| Aplicación Android de campo: [InmoNode-Mobile](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Mobile), `main` en `e40ac57` (1.2.1) | **No cumple.** Sus 218 textos están externalizados en `res/values/strings.xml`, pero solo en español: no hay recursos en inglés ni en `values-b+es+419`, y el idioma por defecto no es el inglés. | No aplica al registro: las cuentas de agente las crea la empresa, y la aplicación no tiene registro de cuenta. | **Cumple en parte.** Los botones de ícono de cámara, galería, linterna, centrado del mapa y retroceso declaran `contentDescription`; no se ha auditado con TalkBack. |

Para cerrar las brechas de la Tabla B.1, el informe debe registrar el commit y la evidencia de ejecución de los requisitos pendientes en cada producto.
