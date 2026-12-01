<div align="center" style="text-align: center;">

<p align="center"><img src="assets/upc_logo.png" alt="Logo de la Universidad Peruana de Ciencias Aplicadas" width="110"></p>

<p align="center"><strong>Universidad Peruana de Ciencias Aplicadas</strong><br>
Carrera de Ingeniería de Software</p>

<p align="center"><strong>1ACC0238 - Aplicaciones para Dispositivos Móviles</strong><br>
NRC: 13981<br>
Docente: Mayta Guillermo, Jorge Luis</p>

<h2 align="center">Informe de Trabajo Final</h2>

<p align="center">Equipo: <strong>NovaCorp</strong><br>
Proyecto: <strong>InmoNode</strong></p>

<p align="center"><strong>Integrantes</strong><br>
U202419462 - Caisahuana Osores, Becker Junior<br>
U20241C101 - Capillo Lema, Mía Valentina<br>
U20231E795 - Nuñez Soto, Andy Arturo<br>
U202418577 - Perez Encarnacion, Breithner Rodolfo<br>
U20231E515 - Rocca Mariaca, Angel Mathias</p>

<p align="center">Periodo 202620<br>
Noviembre 2026</p>

</div>

<div style="break-before: page; page-break-before: always;"></div>

<a id="registro-de-versiones-del-informe"></a>

# Registro de Versiones del Informe

---

La [Tabla P.1](#tabla-P-1) registra la evolución del informe y las correcciones incorporadas.

<a id="tabla-P-1"></a>

**Tabla P.1**

*Registro de versiones del informe*

| Versión | Fecha | Autor | Descripción de modificación |
|---------|-------|-------|-----------------------------|
| 1.0 | 2026-09-09 | Rocca Mariaca, Angel Mathias | Creación del repositorio del informe y de la estructura base en formato Markdown. |
| 1.1 | 2026-09-17 | NovaCorp | AV1: incorporación del Capítulo I (Presentación) y del Capítulo II (Requirements Development and Software Solution Design), integrados mediante los pull requests #2, #3 y #4. |
| 1.2 | 2026-10-07 | NovaCorp | Ajuste de carátula según plantilla oficial, objetivos SMART individuales, índice, saltos de página y referencias de tablas de las secciones preliminares. |
| 1.3 | 2026-10-10 | NovaCorp | TB1: corrección de las observaciones de la entrega anterior, incorporación del Capítulo III (Solution UI/UX Design) y del Capítulo IV (Product Implementation & Validation, Sprint 1), y actualización del índice, del Student Outcome y de los objetivos SMART. |
| 1.4 | 2026-11-07 | Rocca Mariaca, Angel Mathias | Corrección de las observaciones del TB1: carátula en una sola página y con el orden de la plantilla, numeración y títulos APA de tablas y figuras, rediseño de las tablas que excedían el ancho de página, reorganización del Student Outcome por integrante, corrección de términos según el Anexo F del enunciado e incorporación de Conclusiones, Glosario, Bibliografía y Anexos. |
| 1.5 | 2026-11-12 | NovaCorp | AV2: incorporación del Sprint 2 en el Capítulo IV (secciones 4.2.2.1 a 4.2.2.9) y de las Validation Interviews (sección 4.3), corrección de la numeración APA y de las evidencias de commits del Capítulo IV, y actualización de las Conclusiones, del Project Report Collaboration Insights y del Student Outcome. |
| 1.6 | 2026-11-26 | Rocca Mariaca, Angel Mathias | Corrección de las observaciones del informe evaluado tras el Sprint 2: fuentes verificables de las cifras del Capítulo I y su registro en la Bibliografía, criterios de éxito medibles de los Hypothesis Statements, condiciones de ejecución, muestra y alcance de las Validation Interviews, estado de la distribución del APK en Firebase App Distribution (T46), evidencias del aporte de cada integrante, tramos del video recopilatorio, estado de internacionalización, términos y condiciones y accesibilidad (Anexo B), saltos de página y anchos de tabla, y nombre del archivo de entrega con el periodo 202620. |
| 1.7 | 2026-12-01 | NovaCorp | TB2: incorporación del Sprint 3 en el Capítulo IV (secciones 4.2.3.1 a 4.2.3.9), con el Sprint Planning, la LACX y el Sprint Backlog 3 con su tablero de Trello, y las evidencias de desarrollo, de pruebas, de ejecución en Android y Flutter, de documentación de servicios y de distribución en Firebase App Distribution; precisión del protocolo de medición de los Hypothesis Statements y de las condiciones de las Validation Interviews; registro de los videos App Validation, About-the-Product y About-the-Team en los Anexos; y actualización de las Conclusiones y del Project Report Collaboration Insights. |

Cada entrega del informe se publica en PDF con la nomenclatura del enunciado y el periodo académico de la carátula: `upc-pre-202620-1acc0238-13981-NovaCorp-report-<entrega>.pdf`, por ejemplo `upc-pre-202620-1acc0238-13981-NovaCorp-report-tb2.pdf`.

<div style="break-before: page; page-break-before: always;"></div>

<a id="project-report-collaboration-insights"></a>

# Project Report Collaboration Insights

---

El informe se elabora de forma colaborativa en el repositorio [InmoNode-Project-Report](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Project-Report) de la organización de GitHub del equipo. Se aplica GitFlow: cada capítulo se desarrolla en una rama `feature/chapter-0n` creada desde `develop`, se integra mediante pull request a `develop` y, al cerrar cada entrega, `develop` se integra en `main`. Los mensajes de commit siguen Conventional Commits (por ejemplo, `docs(chapter-04): add Team Collaboration Insights during Sprint`).

**AV1.** Entre el 9 y el 17 de septiembre de 2026 el equipo elaboró los capítulos I y II. Cada integrante asumió secciones específicas: Rocca Mariaca, Angel Mathias, el análisis competitivo y el diseño estratégico (27 commits); Perez Encarnacion, Breithner Rodolfo, el proceso Lean UX y el Big Picture EventStorming (21 commits); Caisahuana Osores, Becker Junior, los artefactos de Needfinding y el diseño táctico (19 commits); Capillo Lema, Mía Valentina, las entrevistas y su análisis (14 commits); y Nuñez Soto, Andy Arturo, el Product Backlog y los Bounded Context Canvases (4 commits). Las ramas `feature/chapter-01` y `feature/chapter-02` se integraron mediante los pull requests #2, #3 y #4. La [Figura P.1](#figura-P-1) muestra las contribuciones registradas en GitHub para esta entrega.

<a id="figura-P-1"></a>

**Figura P.1**

*Contribuciones al repositorio del informe durante la entrega AV1*

![Contribuciones al repositorio del informe durante la entrega AV1](assets/collaboration_insights_av1.png)

**TB1.** Entre el 3 y el 10 de octubre de 2026 el equipo corrigió las observaciones de la AV1 e incorporó los capítulos III y IV. Rocca Mariaca, Angel Mathias, elaboró el diseño UX/UI de la aplicación móvil (40 commits); Caisahuana Osores, Becker Junior, las evidencias del Sprint 1 (17 commits); Capillo Lema, Mía Valentina, las guías de estilo y la Landing Page (5 commits); Perez Encarnacion, Breithner Rodolfo, la arquitectura de la información (5 commits); y Nuñez Soto, Andy Arturo, la configuración de la gestión del software (3 commits). Las ramas `feature/chapter-01` a `feature/chapter-04` se integraron mediante los pull requests #6 al #10, y la rama `hotfix/fix-branch-merge` corrigió la integración final (pull request #11). La [Figura P.2](#figura-P-2) muestra las contribuciones acumuladas al cierre de la entrega.

<a id="figura-P-2"></a>

**Figura P.2**

*Contribuciones al repositorio del informe durante la entrega TB1*

![Contribuciones al repositorio del informe durante la entrega TB1](assets/collaboration_insights_tb1.png)

La distribución de commits de la TB1 muestra una concentración en dos integrantes. Como mejora para la AV2, cada integrante registrará en su propia rama `feature/` los cambios de las secciones que lidera, de modo que el historial refleje la autoría de cada aporte.

**AV2.** Entre el 7 y el 12 de noviembre de 2026 el equipo corrigió las observaciones del TB1, integradas mediante el pull request #13, e incorporó el Sprint 2 y las Validation Interviews en la rama `feature/sprint-2`. Las secciones se repartieron según los aspectos de la Leadership-and-Collaboration Matrix del Sprint 2 ([Tabla 4.20](docs/Chapter-04.md#tabla-4-20)). Rocca Mariaca, Angel Mathias, líder de Flutter App Base & IAM, aplicó las correcciones del TB1 y redactó el Sprint Planning 2, la LACX, el Sprint Backlog 2 y las evidencias de pruebas y de documentación de servicios (15 commits); Perez Encarnacion, Breithner Rodolfo, líder del Catalog Back-office, las evidencias de desarrollo y de ejecución (2 commits); Caisahuana Osores, Becker Junior, líder del Buyer Self-Service, las evidencias de despliegue y de colaboración del equipo (1 commit); Capillo Lema, Mía Valentina, líder de Testing, las Validation Interviews y la evaluación según heurísticas (1 commit); y Nuñez Soto, Andy Arturo, líder de Deployment, no registró commits en el repositorio del informe durante esta entrega. Los conteos corresponden al historial de Git hasta el commit `86d9265`; la revisión final de la entrega, que corrigió la numeración y las evidencias de commits, se registró después en la misma rama.

La mejora comprometida en la TB1 se cumplió en parte: cuatro de los cinco integrantes registraron commits con las secciones que lideran, aunque todos trabajaron sobre la rama compartida `feature/sprint-2` y la autoría siguió concentrada en un integrante. Para el Sprint 3, cada integrante abrirá su propia rama `feature/` desde `develop` y la integrará mediante pull request.

**TB2.** Entre el 13 de noviembre y el 1 de diciembre de 2026 el equipo corrigió las observaciones de la AV2, registradas en la versión 1.6, e incorporó el Sprint 3 en la rama `feature/sprint-3`. Las secciones se repartieron según los aspectos de la Leadership-and-Collaboration Matrix del Sprint 3 ([Tabla 4.34](docs/Chapter-04.md#tabla-4-34)). Rocca Mariaca, Angel Mathias, líder de Field App (Android), redactó el Sprint Planning 3, la LACX y el Sprint Backlog 3, aplicó las correcciones de la versión 1.6 y registró las evidencias de ejecución en Android y Flutter, la distribución en Firebase App Distribution, el tablero de Trello y el video About-the-Team (20 commits); Caisahuana Osores, Becker Junior, líder de Buyer Self-Service (Flutter), precisó el protocolo de los Hypothesis Statements y las condiciones de las Validation Interviews, y registró la trazabilidad de las evidencias del Sprint 3 y el seguimiento de las observaciones pendientes (13 commits); Capillo Lema, Mía Valentina, líder de Testing, registró los videos App Validation y About-the-Product (3 commits); Perez Encarnacion, Breithner Rodolfo, líder de Financial Control & Integrations, las evidencias de desarrollo y de pruebas (2 commits); y Nuñez Soto, Andy Arturo, líder de Deployment, la primera versión de las evidencias de ejecución y de documentación de servicios (1 commit). Los conteos corresponden al historial de Git hasta el commit `433d0b3`; el registro de esta versión se realizó después en la misma rama. Las figuras [P.3](#figura-P-3) a [P.5](#figura-P-5) muestran en GitHub la comparación de `main` con `433d0b3`: los 39 commits de la entrega, agrupados por fecha y con el usuario de GitHub de su autor, que la [Tabla 4.34](docs/Chapter-04.md#tabla-4-34) relaciona con cada integrante.

<a id="figura-P-3"></a>

**Figura P.3**

*Commits de la entrega TB2 en el repositorio del informe, del 18 al 26 de noviembre de 2026*

![Comparación de main con 433d0b3 en GitHub, con 39 commits, 50 archivos modificados y 5 contribuidores, y los commits del 18 y del 26 de noviembre de 2026](assets/collaboration_insights_tb2_1.png)

<a id="figura-P-4"></a>

**Figura P.4**

*Commits de la entrega TB2 en el repositorio del informe, del 29 de noviembre de 2026*

![Commits del 29 de noviembre de 2026 en GitHub: trece de becker693 y dos de MiaCL-5](assets/collaboration_insights_tb2_2.png)

<a id="figura-P-5"></a>

**Figura P.5**

*Commits de la entrega TB2 en el repositorio del informe, del 30 de noviembre al 1 de diciembre de 2026*

![Commits del 30 de noviembre y del 1 de diciembre de 2026 en GitHub, de MiaCL-5, arturo-ns, Breithner1 y MRMpro13](assets/collaboration_insights_tb2_3.png)

La mejora comprometida en la AV2 se cumplió en parte: a diferencia de la AV2, los cinco integrantes registraron commits con las secciones de su aspecto, pero todos trabajaron sobre la rama compartida `feature/sprint-3`, sin ramas individuales ni pull requests intermedios, y 33 de los 39 commits corresponden a dos integrantes. Como en las entregas anteriores, la rama se integra en `develop` y luego en `main` mediante pull request al cerrar la entrega.

La [Tabla P.2](#tabla-P-2) identifica el repositorio utilizado para la elaboración colaborativa del informe. Los enlaces a los videos de exposición se registran en el [Anexo A](docs/Conclusions-Bibliography-Annexes.md#anexo-a-videos-de-exposiciones).

<a id="tabla-P-2"></a>

**Tabla P.2**

*Repositorio colaborativo del informe*

| Recurso | Enlace |
|---------|--------|
| Repositorio del informe del proyecto | [github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Project-Report](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Project-Report) |

<div style="break-before: page; page-break-before: always;"></div>

<a id="contenido"></a>

# Contenido

## Tabla de Contenidos

- [Registro de Versiones del Informe](#registro-de-versiones-del-informe)
- [Project Report Collaboration Insights](#project-report-collaboration-insights)
- [Student Outcome](#student-outcome)
- [Objetivos SMART](#objetivos-smart)
- [Capítulo I: Presentación](docs/Chapter-01.md)
  - [1.1. Startup Profile](docs/Chapter-01.md#11-startup-profile)
    - [1.1.1. Descripción de la Startup](docs/Chapter-01.md#111-descripción-de-la-startup)
    - [1.1.2. Perfiles de integrantes del equipo](docs/Chapter-01.md#112-perfiles-de-integrantes-del-equipo)
  - [1.2. Solution Profile](docs/Chapter-01.md#12-solution-profile)
    - [1.2.1. Antecedentes y problemática](docs/Chapter-01.md#121-antecedentes-y-problemática)
    - [1.2.2. Lean UX Process](docs/Chapter-01.md#122-lean-ux-process)
      - [1.2.2.1. Lean UX Problem Statements](docs/Chapter-01.md#1221-lean-ux-problem-statements)
      - [1.2.2.2. Lean UX Assumptions](docs/Chapter-01.md#1222-lean-ux-assumptions)
      - [1.2.2.3. Lean UX Hypothesis Statements](docs/Chapter-01.md#1223-lean-ux-hypothesis-statements)
      - [1.2.2.4. Lean UX Canvas](docs/Chapter-01.md#1224-lean-ux-canvas)
  - [1.3. Segmentos objetivo](docs/Chapter-01.md#13-segmentos-objetivo)
- [Capítulo II: Requirements Development and Software Solution Design](docs/Chapter-02.md)
  - [2.1. Competidores](docs/Chapter-02.md#21-competidores)
    - [2.1.1. Análisis competitivo](docs/Chapter-02.md#211-análisis-competitivo)
    - [2.1.2. Estrategias y tácticas frente a competidores](docs/Chapter-02.md#212-estrategias-y-tácticas-frente-a-competidores)
  - [2.2. Entrevistas](docs/Chapter-02.md#22-entrevistas)
    - [2.2.1. Diseño de entrevistas](docs/Chapter-02.md#221-diseño-de-entrevistas)
    - [2.2.2. Registro de entrevistas](docs/Chapter-02.md#222-registro-de-entrevistas)
    - [2.2.3. Análisis de entrevistas](docs/Chapter-02.md#223-análisis-de-entrevistas)
  - [2.3. Needfinding](docs/Chapter-02.md#23-needfinding)
    - [2.3.1. User Personas](docs/Chapter-02.md#231-user-personas)
    - [2.3.2. User Task Matrix](docs/Chapter-02.md#232-user-task-matrix)
    - [2.3.3. User Journey Mapping](docs/Chapter-02.md#233-user-journey-mapping)
    - [2.3.4. Empathy Mapping](docs/Chapter-02.md#234-empathy-mapping)
    - [2.3.5. Big Picture EventStorming](docs/Chapter-02.md#235-big-picture-eventstorming)
    - [2.3.6. Ubiquitous Language](docs/Chapter-02.md#236-ubiquitous-language)
  - [2.4. Requirements specification](docs/Chapter-02.md#24-requirements-specification)
    - [2.4.1. User Stories](docs/Chapter-02.md#241-user-stories)
    - [2.4.2. Impact Mapping](docs/Chapter-02.md#242-impact-mapping)
    - [2.4.3. Product Backlog](docs/Chapter-02.md#243-product-backlog)
  - [2.5. Strategic-Level Domain-Driven Design](docs/Chapter-02.md#25-strategic-level-domain-driven-design)
    - [2.5.1. EventStorming](docs/Chapter-02.md#251-eventstorming)
      - [2.5.1.1. Candidate Context Discovery](docs/Chapter-02.md#2511-candidate-context-discovery)
      - [2.5.1.2. Domain Message Flows Modeling](docs/Chapter-02.md#2512-domain-message-flows-modeling)
      - [2.5.1.3. Bounded Context Canvases](docs/Chapter-02.md#2513-bounded-context-canvases)
    - [2.5.2. Context Mapping](docs/Chapter-02.md#252-context-mapping)
    - [2.5.3. Software Architecture](docs/Chapter-02.md#253-software-architecture)
      - [2.5.3.1. Software Architecture Context Level Diagrams](docs/Chapter-02.md#2531-software-architecture-context-level-diagrams)
      - [2.5.3.2. Software Architecture Container Level Diagrams](docs/Chapter-02.md#2532-software-architecture-container-level-diagrams)
      - [2.5.3.3. Software Architecture Deployment Diagrams](docs/Chapter-02.md#2533-software-architecture-deployment-diagrams)
  - [2.6. Tactical-Level Domain-Driven Design](docs/Chapter-02.md#26-tactical-level-domain-driven-design)
    - [2.6.1. Bounded Context: Gestión Comercial en Campo](docs/Chapter-02.md#261-bounded-context-gestión-comercial-en-campo)
      - [2.6.1.1. Domain Layer](docs/Chapter-02.md#2611-domain-layer)
      - [2.6.1.2. Interface Layer](docs/Chapter-02.md#2612-interface-layer)
      - [2.6.1.3. Application Layer](docs/Chapter-02.md#2613-application-layer)
      - [2.6.1.4. Infrastructure Layer](docs/Chapter-02.md#2614-infrastructure-layer)
      - [2.6.1.5. Bounded Context Software Architecture Component Level Diagrams](docs/Chapter-02.md#2615-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.1.6. Bounded Context Software Architecture Code Level Diagrams](docs/Chapter-02.md#2616-bounded-context-software-architecture-code-level-diagrams)
        - [2.6.1.6.1. Bounded Context Domain Layer Class Diagrams](docs/Chapter-02.md#26161-bounded-context-domain-layer-class-diagrams)
        - [2.6.1.6.2. Bounded Context Database Design Diagram](docs/Chapter-02.md#26162-bounded-context-database-design-diagram)
    - [2.6.2. Bounded Context: Gestión de Comprobantes](docs/Chapter-02.md#262-bounded-context-gestión-de-comprobantes)
      - [2.6.2.1. Domain Layer](docs/Chapter-02.md#2621-domain-layer)
      - [2.6.2.2. Interface Layer](docs/Chapter-02.md#2622-interface-layer)
      - [2.6.2.3. Application Layer](docs/Chapter-02.md#2623-application-layer)
      - [2.6.2.4. Infrastructure Layer](docs/Chapter-02.md#2624-infrastructure-layer)
      - [2.6.2.5. Bounded Context Software Architecture Component Level Diagrams](docs/Chapter-02.md#2625-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.2.6. Bounded Context Software Architecture Code Level Diagrams](docs/Chapter-02.md#2626-bounded-context-software-architecture-code-level-diagrams)
        - [2.6.2.6.1. Bounded Context Domain Layer Class Diagrams](docs/Chapter-02.md#26261-bounded-context-domain-layer-class-diagrams)
        - [2.6.2.6.2. Bounded Context Database Design Diagram](docs/Chapter-02.md#26262-bounded-context-database-design-diagram)
    - [2.6.3. Bounded Context: Cotización y Separación Digital](docs/Chapter-02.md#263-bounded-context-cotización-y-separación-digital)
      - [2.6.3.1. Domain Layer](docs/Chapter-02.md#2631-domain-layer)
      - [2.6.3.2. Interface Layer](docs/Chapter-02.md#2632-interface-layer)
      - [2.6.3.3. Application Layer](docs/Chapter-02.md#2633-application-layer)
      - [2.6.3.4. Infrastructure Layer](docs/Chapter-02.md#2634-infrastructure-layer)
      - [2.6.3.5. Bounded Context Software Architecture Component Level Diagrams](docs/Chapter-02.md#2635-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.3.6. Bounded Context Software Architecture Code Level Diagrams](docs/Chapter-02.md#2636-bounded-context-software-architecture-code-level-diagrams)
        - [2.6.3.6.1. Bounded Context Domain Layer Class Diagrams](docs/Chapter-02.md#26361-bounded-context-domain-layer-class-diagrams)
        - [2.6.3.6.2. Bounded Context Database Design Diagram](docs/Chapter-02.md#26362-bounded-context-database-design-diagram)
    - [2.6.4. Bounded Context: Control Financiero y Documental](docs/Chapter-02.md#264-bounded-context-control-financiero-y-documental)
      - [2.6.4.1. Domain Layer](docs/Chapter-02.md#2641-domain-layer)
      - [2.6.4.2. Interface Layer](docs/Chapter-02.md#2642-interface-layer)
      - [2.6.4.3. Application Layer](docs/Chapter-02.md#2643-application-layer)
      - [2.6.4.4. Infrastructure Layer](docs/Chapter-02.md#2644-infrastructure-layer)
      - [2.6.4.5. Bounded Context Software Architecture Component Level Diagrams](docs/Chapter-02.md#2645-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.4.6. Bounded Context Software Architecture Code Level Diagrams](docs/Chapter-02.md#2646-bounded-context-software-architecture-code-level-diagrams)
        - [2.6.4.6.1. Bounded Context Domain Layer Class Diagrams](docs/Chapter-02.md#26461-bounded-context-domain-layer-class-diagrams)
        - [2.6.4.6.2. Bounded Context Database Design Diagram](docs/Chapter-02.md#26462-bounded-context-database-design-diagram)
    - [2.6.5. Bounded Context: Catálogo Inmobiliario](docs/Chapter-02.md#265-bounded-context-catálogo-inmobiliario)
      - [2.6.5.1. Domain Layer](docs/Chapter-02.md#2651-domain-layer)
      - [2.6.5.2. Interface Layer](docs/Chapter-02.md#2652-interface-layer)
      - [2.6.5.3. Application Layer](docs/Chapter-02.md#2653-application-layer)
      - [2.6.5.4. Infrastructure Layer](docs/Chapter-02.md#2654-infrastructure-layer)
      - [2.6.5.5. Bounded Context Software Architecture Component Level Diagrams](docs/Chapter-02.md#2655-bounded-context-software-architecture-component-level-diagrams)
      - [2.6.5.6. Bounded Context Software Architecture Code Level Diagrams](docs/Chapter-02.md#2656-bounded-context-software-architecture-code-level-diagrams)
        - [2.6.5.6.1. Bounded Context Domain Layer Class Diagrams](docs/Chapter-02.md#26561-bounded-context-domain-layer-class-diagrams)
        - [2.6.5.6.2. Bounded Context Database Design Diagram](docs/Chapter-02.md#26562-bounded-context-database-design-diagram)
- [Capítulo III: Solution UI/UX Design](docs/Chapter-03.md)
  - [3.1. Product design](docs/Chapter-03.md#31-product-design)
    - [3.1.1. Style Guidelines](docs/Chapter-03.md#311-style-guidelines)
      - [3.1.1.1. General Style Guidelines](docs/Chapter-03.md#3111-general-style-guidelines)
      - [3.1.1.2. Mobile Style Guidelines](docs/Chapter-03.md#3112-mobile-style-guidelines)
    - [3.1.2. Information Architecture](docs/Chapter-03.md#312-information-architecture)
      - [3.1.2.1. Organization Systems](docs/Chapter-03.md#3121-organization-systems)
      - [3.1.2.2. Labelling Systems](docs/Chapter-03.md#3122-labelling-systems)
      - [3.1.2.3. SEO Tags and Meta Tags](docs/Chapter-03.md#3123-seo-tags-and-meta-tags)
      - [3.1.2.4. Searching Systems](docs/Chapter-03.md#3124-searching-systems)
      - [3.1.2.5. Navigation Systems](docs/Chapter-03.md#3125-navigation-systems)
    - [3.1.3. Landing Page UI Design](docs/Chapter-03.md#313-landing-page-ui-design)
      - [3.1.3.1. Landing Page Wireframe](docs/Chapter-03.md#3131-landing-page-wireframe)
      - [3.1.3.2. Landing Page Mock-up](docs/Chapter-03.md#3132-landing-page-mock-up)
    - [3.1.4. Mobile Applications UX/UI Design](docs/Chapter-03.md#314-mobile-applications-uxui-design)
      - [3.1.4.1. Mobile Applications Wireframes](docs/Chapter-03.md#3141-mobile-applications-wireframes)
      - [3.1.4.2. Mobile Applications Wireflow Diagrams](docs/Chapter-03.md#3142-mobile-applications-wireflow-diagrams)
      - [3.1.4.3. Mobile Applications Mock-ups](docs/Chapter-03.md#3143-mobile-applications-mock-ups)
      - [3.1.4.4. Mobile Applications User Flow Diagrams](docs/Chapter-03.md#3144-mobile-applications-user-flow-diagrams)
      - [3.1.4.5. Mobile Applications Prototyping](docs/Chapter-03.md#3145-mobile-applications-prototyping)
- [Capítulo IV: Product Implementation & Validation](docs/Chapter-04.md)
  - [4.1. Software Configuration Management](docs/Chapter-04.md#41-software-configuration-management)
    - [4.1.1. Software Development Environment Configuration](docs/Chapter-04.md#411-software-development-environment-configuration)
    - [4.1.2. Source Code Management](docs/Chapter-04.md#412-source-code-management)
    - [4.1.3. Source Code Style Guide & Conventions](docs/Chapter-04.md#413-source-code-style-guide--conventions)
    - [4.1.4. Software Deployment Configuration](docs/Chapter-04.md#414-software-deployment-configuration)
  - [4.2. Landing Page & Mobile Application Implementation](docs/Chapter-04.md#42-landing-page--mobile-application-implementation)
    - [4.2.1. Sprint 1](docs/Chapter-04.md#421-sprint-1)
      - [4.2.1.1. Sprint Planning 1](docs/Chapter-04.md#4211-sprint-planning-1)
      - [4.2.1.2. Aspect Leaders and Collaborators](docs/Chapter-04.md#4212-aspect-leaders-and-collaborators)
      - [4.2.1.3. Sprint Backlog 1](docs/Chapter-04.md#4213-sprint-backlog-1)
      - [4.2.1.4. Development Evidence for Sprint Review](docs/Chapter-04.md#4214-development-evidence-for-sprint-review)
      - [4.2.1.5. Testing Suite Evidence for Sprint Review](docs/Chapter-04.md#4215-testing-suite-evidence-for-sprint-review)
      - [4.2.1.6. Execution Evidence for Sprint Review](docs/Chapter-04.md#4216-execution-evidence-for-sprint-review)
      - [4.2.1.7. Services Documentation Evidence for Sprint Review](docs/Chapter-04.md#4217-services-documentation-evidence-for-sprint-review)
      - [4.2.1.8. Software Deployment Evidence for Sprint Review](docs/Chapter-04.md#4218-software-deployment-evidence-for-sprint-review)
      - [4.2.1.9. Team Collaboration Insights during Sprint](docs/Chapter-04.md#4219-team-collaboration-insights-during-sprint)
    - [4.2.2. Sprint 2](docs/Chapter-04.md#422-sprint-2)
      - [4.2.2.1. Sprint Planning 2](docs/Chapter-04.md#4221-sprint-planning-2)
      - [4.2.2.2. Aspect Leaders and Collaborators](docs/Chapter-04.md#4222-aspect-leaders-and-collaborators)
      - [4.2.2.3. Sprint Backlog 2](docs/Chapter-04.md#4223-sprint-backlog-2)
      - [4.2.2.4. Development Evidence for Sprint Review](docs/Chapter-04.md#4224-development-evidence-for-sprint-review)
      - [4.2.2.5. Testing Suite Evidence for Sprint Review](docs/Chapter-04.md#4225-testing-suite-evidence-for-sprint-review)
      - [4.2.2.6. Execution Evidence for Sprint Review](docs/Chapter-04.md#4226-execution-evidence-for-sprint-review)
      - [4.2.2.7. Services Documentation Evidence for Sprint Review](docs/Chapter-04.md#4227-services-documentation-evidence-for-sprint-review)
      - [4.2.2.8. Software Deployment Evidence for Sprint Review](docs/Chapter-04.md#4228-software-deployment-evidence-for-sprint-review)
      - [4.2.2.9. Team Collaboration Insights during Sprint](docs/Chapter-04.md#4229-team-collaboration-insights-during-sprint)
    - [4.2.3. Sprint 3](docs/Chapter-04.md#423-sprint-3)
      - [4.2.3.1. Sprint Planning 3](docs/Chapter-04.md#4231-sprint-planning-3)
      - [4.2.3.2. Aspect Leaders and Collaborators](docs/Chapter-04.md#4232-aspect-leaders-and-collaborators)
      - [4.2.3.3. Sprint Backlog 3](docs/Chapter-04.md#4233-sprint-backlog-3)
      - [4.2.3.4. Development Evidence for Sprint Review](docs/Chapter-04.md#4234-development-evidence-for-sprint-review)
      - [4.2.3.5. Testing Suite Evidence for Sprint Review](docs/Chapter-04.md#4235-testing-suite-evidence-for-sprint-review)
      - [4.2.3.6. Execution Evidence for Sprint Review](docs/Chapter-04.md#4236-execution-evidence-for-sprint-review)
      - [4.2.3.7. Services Documentation Evidence for Sprint Review](docs/Chapter-04.md#4237-services-documentation-evidence-for-sprint-review)
      - [4.2.3.8. Software Deployment Evidence for Sprint Review](docs/Chapter-04.md#4238-software-deployment-evidence-for-sprint-review)
      - [4.2.3.9. Team Collaboration Insights during Sprint](docs/Chapter-04.md#4239-team-collaboration-insights-during-sprint)
  - [4.3. Validation Interviews](docs/Chapter-04.md#43-validation-interviews)
    - [4.3.1. Diseño de Entrevistas](docs/Chapter-04.md#431-diseño-de-entrevistas)
    - [4.3.2. Registro de Entrevistas](docs/Chapter-04.md#432-registro-de-entrevistas)
    - [4.3.3. Evaluaciones según heurísticas](docs/Chapter-04.md#433-evaluaciones-según-heurísticas)
- [Conclusiones](docs/Conclusions-Bibliography-Annexes.md#conclusiones)
  - [Conclusiones y recomendaciones](docs/Conclusions-Bibliography-Annexes.md#conclusiones-y-recomendaciones)
  - [Video App Validation](docs/Conclusions-Bibliography-Annexes.md#video-app-validation)
  - [Video About-the-Product](docs/Conclusions-Bibliography-Annexes.md#video-about-the-product)
  - [Video About-the-Team](docs/Conclusions-Bibliography-Annexes.md#video-about-the-team)
- [Glosario](docs/Conclusions-Bibliography-Annexes.md#glosario)
- [Bibliografía](docs/Conclusions-Bibliography-Annexes.md#bibliografia)
- [Anexos](docs/Conclusions-Bibliography-Annexes.md#anexos)
  - [Anexo A. Videos de Exposiciones](docs/Conclusions-Bibliography-Annexes.md#anexo-a-videos-de-exposiciones)
  - [Anexo B. Estado de Internacionalización, Términos y Condiciones y Accesibilidad](docs/Conclusions-Bibliography-Annexes.md#anexo-b-estado-de-internacionalizacion-terminos-y-condiciones-y-accesibilidad)

<div style="break-before: page; page-break-before: always;"></div>

<a id="student-outcome"></a>

# Student Outcome

---

El curso contribuye al cumplimiento del Student Outcome ABET:

**ABET – EAC - Student Outcome 7**

Criterio: La capacidad de adquirir y aplicar nuevos conocimientos según sea necesario, utilizando estrategias de aprendizaje apropiadas.

En el siguiente cuadro se describe las acciones realizadas y enunciados de conclusiones por parte del grupo, que permiten sustentar el haber alcanzado el logro del ABET – EAC - Student Outcome 7.

La [Tabla P.3](#tabla-P-3) relaciona las acciones y conclusiones del equipo con los criterios 7.c1 y 7.c2 del Student Outcome 7.

<a id="tabla-P-3"></a>

**Tabla P.3**

*Acciones y conclusiones del Student Outcome 7*

| Criterio específico | Acciones realizadas | Conclusiones |
|---|---|---|
| **7.c1. Actualiza conceptos y conocimientos necesarios para su desarrollo profesional y en especial para su proyecto en soluciones de ingeniería de software.** | **Caisahuana Osores, Becker Junior**<br>AV1: Investigó herramientas de modelado de experiencia de usuario (UXPressia) para desarrollar Needfinding (Personas, Empathy/Journey Maps) y patrones tácticos de Domain-Driven Design (DDD) aplicados a contextos offline.<br>TB1: Investigó cómo sustentar un Sprint con evidencias verificables: pruebas unitarias y de integración con JUnit, Mockito y Testcontainers, documentación de servicios RESTful con OpenAPI/Swagger y despliegue con Docker y Render, para elaborar el Sprint Backlog 1 y las evidencias de desarrollo, pruebas, ejecución, documentación y despliegue.<br>AV2: Como líder del autoservicio del comprador, estudió el consumo de Web Services desde Flutter con DTOs y mappers y el cálculo de cuotas por el sistema francés para integrar el catálogo publicado y la simulación de financiamiento, así como la ejecución de pruebas de integración con Testcontainers en GitHub Actions y la revisión de contratos OpenAPI.<br>TB2: Aplicó sus conocimientos de Flutter y de consumo de Web Services al implementar la separación de lotes desde la web, la carga de comprobantes y la vista de lotes del comprador. También incorporó la galería de proyectos y el plano de lotes.<br><br>**Capillo Lema, Mía Valentina**<br>AV1: Profundizó en técnicas de investigación cualitativa (Needfinding) para el diseño, ejecución y análisis de entrevistas estructuradas a los segmentos comerciales.<br>TB1: Estudió la construcción de guías de estilo (branding, paleta de colores, tipografía y retícula de 8 px) y el diseño de wireframes y mock-ups responsivos en Figma para definir las General Style Guidelines y la Landing Page en Desktop y Mobile Web Browser.<br>AV2: Como líder de Testing, aprendió a automatizar pruebas unitarias y de widgets con flutter_test y pruebas de aceptación BDD con Gherkin y bdd_widget_test, y aplicó el formato de evaluación según heurísticas de usabilidad, arquitectura de información y diseño inclusivo en las Validation Interviews.<br>TB2: Aplicó técnicas de documentación audiovisual de la validación al registrar en los anexos los videos App Validation y About-the-Product con sus descripciones, capturas y enlaces.<br><br>**Nuñez Soto, Andy Arturo**<br>AV1: Se capacitó en gestión ágil de requisitos (Product Backlog), Candidate Context Discovery y diagramación de flujos de mensajes (Domain Message Flows).<br>TB1: Se capacitó en gestión de la configuración de software: modelo de ramas (main, develop, feature, release y hotfix), Conventional Commits, Semantic Versioning, guías de estilo por lenguaje y configuración de despliegue con Vercel, Render, Supabase y Firebase App Distribution, además de la planificación del Sprint 1.<br>AV2: Como líder de Deployment, se capacitó en la publicación de Flutter Web en Vercel con reescritura de rutas, la configuración de orígenes CORS y de URL de verificación en Render, y la firma del APK de release y su publicación en Firebase App Distribution.<br>TB2: Aplicó OpenAPI y Swagger UI para documentar los servicios de sincronización, verificación de comprobantes, contratos y pagos, detallando los roles, parámetros y códigos de respuesta. También registró la ejecución de los flujos de campo en Android y de autoservicio en Flutter.<br><br>**Perez Encarnacion, Breithner Rodolfo**<br>AV1: Adquirió conocimientos en el proceso Lean UX (Problem/Hypothesis Statements) y talleres colaborativos de arquitectura como Big Picture EventStorming.<br>TB1: Adquirió conocimientos de arquitectura de la información para definir los sistemas de organización, etiquetado, búsqueda y navegación, así como los SEO tags y meta tags de la plataforma web y la aplicación móvil.<br>AV2: Como líder del back-office del catálogo, estudió la construcción de formularios validados en Flutter con el patrón MVVM y la validación geométrica de polígonos catastrales (figura cerrada y sin cruces) para el alta y la publicación de proyectos y lotes.<br>TB2: Documentó cómo Flutter y el backend soportan la separación de lotes, la verificación de comprobantes y la gestión de contratos. Incorporó al informe los resultados de las pruebas automatizadas de ambos repositorios en GitHub Actions.<br><br>**Rocca Mariaca, Angel Mathias**<br>AV1: Estudió herramientas de análisis estratégico (SWOT) y modelado arquitectónico avanzado usando C4 Model y Context Mapping.<br>TB1: Profundizó en diseño UX/UI para Android en Figma, aprendiendo a elaborar wireframes, wireflows, mock-ups, user flow diagrams y un prototipo navegable de las 31 pantallas de la aplicación de ventas en campo.<br>AV2: Como líder de la base de la aplicación y de IAM, profundizó en Flutter para Android y Web: organización por bounded context, inyección de dependencias con get_it, autenticación con JWT y refresh token rotativo, almacenamiento seguro de la sesión y navegación según el rol.<br>TB2: Integró ML Kit Text Recognition para extraer los datos del comprobante en Android y aplicó mecanismos de persistencia y sincronización para completar la separación de lotes sin conexión y gestionar los conflictos de disponibilidad. | AV1: El equipo demostró la capacidad de investigar y aplicar de forma autónoma marcos de trabajo avanzados de diseño de software (DDD, Lean UX, C4 Model, EventStorming) que no se cubren en su totalidad en los cursos introductorios, logrando adaptar estos marcos de trabajo y técnicas a las necesidades reales del proyecto InmoNode.<br><br>TB1: El equipo actualizó sus conocimientos en diseño UX/UI (guías de estilo, arquitectura de la información, wireframes, mock-ups y prototipado en Figma) y en implementación de software (gestión de la configuración, pruebas automatizadas, documentación OpenAPI y despliegue en la nube), y los aplicó en los capítulos III y IV y en el Sprint 1 de InmoNode.<br><br>AV2: El equipo incorporó Flutter como tecnología multiplataforma para Android y Web, junto con pruebas automatizadas (flutter_test y BDD), despliegue web y móvil (Vercel y Firebase App Distribution) y validación con usuarios según heurísticas, y las aplicó en el Sprint 2 de InmoNode.<br><br>TB2: El equipo aplicó conocimientos de desarrollo sin conexión, reconocimiento de texto, integración de servicios, documentación OpenAPI y pruebas automatizadas. Sustentó el incremento del Sprint 3 con evidencias de código, ejecución y validación con usuarios. |
| **7.c2. Reconoce la necesidad del aprendizaje permanente para el desempeño profesional y el desarrollo de proyectos en soluciones de tecnologías de ingeniería de software.** | **Caisahuana Osores, Becker Junior**<br>AV1: Aplicó el autoaprendizaje para estructurar el Tactical DDD del Bounded Context de Gestión Comercial y el User Task Matrix.<br>TB1: Aplicó el autoaprendizaje para organizar la matriz de liderazgo y colaboración (LACX), descomponer las historias del Sprint 1 en tareas dentro de Trello y analizar la colaboración del equipo a partir del historial de Git y GitHub Pulse.<br>AV2: Reconoció que integrar una aplicación cliente con Web Services exige contrastar la documentación con el comportamiento real de los endpoints, y lo aplicó a los códigos de respuesta y esquemas que consume el autoservicio del comprador.<br>TB2: Ajustó el protocolo de medición de las hipótesis y las condiciones de las entrevistas al revisar la evidencia disponible. También dejó constancia del alcance de las pruebas locales de Flutter y de las verificaciones pendientes para orientar las siguientes validaciones.<br><br>**Capillo Lema, Mía Valentina**<br>AV1: Validó y adaptó de forma iterativa sus resúmenes descriptivos tras analizar las grabaciones de los usuarios reales.<br>TB1: Iteró los wireframes y mock-ups de la Landing Page aplicando criterios de diseño inclusivo (contraste, jerarquía tipográfica y áreas táctiles mínimas de 48 × 48 px) y sustentó cada decisión de UI frente a la historia US-P01.<br>AV2: Reconoció que la validación con usuarios reales revela necesidades que las pruebas automatizadas no anticipan, como la descarga del cronograma o la captura del documento de identidad, y las registró como problemas con su severidad y su recomendación.<br>TB2: Documentó las observaciones de usuarios en App Validation y los testimonios que acompañan la propuesta de valor en About-the-Product. Revisó y corrigió los enlaces de ambos videos para que la evidencia se pudiera consultar en entregas posteriores.<br><br>**Nuñez Soto, Andy Arturo**<br>AV1: Documentó de manera exhaustiva los Bounded Context Canvases asimilando iterativamente la complejidad técnica del dominio.<br>TB1: Evaluó de forma autónoma herramientas y servicios de plan gratuito para el entorno de desarrollo y el despliegue, y los alineó con la arquitectura definida en el Capítulo II y con el Sprint Planning 1 (seis historias y 21 Story Points).<br>AV2: Reconoció que cada plataforma de despliegue impone requisitos propios, como los permisos de red del APK de release, las rutas de una aplicación web de una sola página y los orígenes CORS, que deben verificarse en cada entrega.<br>TB2: Registró las condiciones de ejecución, los resultados por historia de usuario y ejemplos de respuestas de la API. Dejó una referencia para repetir las verificaciones y detectar cambios en el comportamiento entre versiones.<br><br>**Perez Encarnacion, Breithner Rodolfo**<br>AV1: Reconoció la importancia de los lenguajes ubicuos (Ubiquitous Language) y el Impact Mapping como herramientas de alineación continua entre negocio y tecnología.<br>TB1: Reconoció la importancia de mantener el Ubiquitous Language del dominio en las etiquetas de la interfaz y de adaptar la búsqueda y la navegación al trabajo sin conexión del agente de campo.<br>AV2: Reconoció la necesidad de traducir las reglas del dominio catastral (etapas, polígonos y orden de publicación de proyectos y lotes) en mensajes claros para el administrador del catálogo.<br>TB2: Relacionó las funcionalidades documentadas con los commits de integración y los resultados de las pruebas en GitHub Actions. Dejó evidencia que el equipo puede volver a consultar para evaluar el impacto de cambios posteriores.<br><br>**Rocca Mariaca, Angel Mathias**<br>AV1: Iteró la arquitectura de software investigando cómo separar el Control Financiero de la Cotización Digital.<br>TB1: Relacionó cada pantalla con sus historias de usuario y con los recursos del backend, e incorporó en los flujos los caminos alternos de los escenarios Gherkin (modo sin conexión, conflictos de sincronización y voucher rechazado), reconociendo la necesidad de validar el diseño con un prototipo antes de desarrollar código.<br>AV2: Reconoció que una aplicación multiplataforma necesita pruebas automatizadas en integración continua para sostener cambios frecuentes, y lo aplicó con un workflow de GitHub Actions que ejecuta el análisis estático y las pruebas unitarias y de aceptación.<br>TB2: Trasladó los hallazgos de validación de la AV2 al Sprint Backlog 3 y comprobó en un dispositivo físico los recorridos de campo y de autoservicio. Registró los resultados y las versiones distribuidas mediante Firebase App Distribution para facilitar nuevas comprobaciones. | AV1: Los integrantes del equipo comprenden que la construcción de un producto de software escalable exige un proceso de investigación y validación tecnológica constante. Cada miembro asumió el reto de especializarse en componentes específicos del ciclo de vida del software, demostrando un compromiso claro con la mejora continua.<br><br>TB1: Al corregir las observaciones de la entrega anterior y pasar del diseño a la implementación, el equipo reconoció que cada etapa del producto exige aprender herramientas y prácticas nuevas. Cada integrante asumió un aspecto distinto (diseño visual, arquitectura de la información, diseño móvil, configuración y despliegue, y evidencias del Sprint) y lo sustentó con resultados verificables en el informe y en los repositorios.<br><br>AV2: Al validar la aplicación con usuarios de ambos segmentos, el equipo reconoció que el aprendizaje continúa después de implementar: los hallazgos de las entrevistas y de la evaluación según heurísticas orientan el roadmap del Sprint 3, y cada integrante asumió un aspecto de la LACX que le exigió aprender herramientas nuevas.<br><br>TB2: El equipo incorporó las observaciones de la AV2 a la planificación del Sprint 3. Registró los entornos, las versiones y los resultados de pruebas y validación para que las siguientes iteraciones puedan repetir las verificaciones e incorporar nuevos hallazgos de los usuarios. |

<div style="break-before: page; page-break-before: always;"></div>

<a id="objetivos-smart"></a>

# Objetivos SMART

Los siguientes objetivos constituyen un plan de desarrollo profesional después de finalizar la carrera. Cada integrante plantea dos metas específicas, medibles, alcanzables, relevantes y con un plazo definido. Los plazos se cuentan desde la graduación y el avance se revisará mediante las evidencias indicadas.

La [Tabla P.4](#tabla-P-4) presenta los dos objetivos de cada integrante y detalla los cinco criterios SMART para su seguimiento.

<a id="tabla-P-4"></a>

**Tabla P.4**

*Plan de desarrollo profesional: objetivos SMART por integrante*

| Integrante | Objetivo SMART 1 | Objetivo SMART 2 |
|-----------|------------------|------------------|
| **Caisahuana Osores, Becker Junior — U202419462** | **1. Certificación en bases de datos relacionales**<br>**Específico:** Obtener una certificación de nivel asociado en SQL y bases de datos relacionales, como Oracle Database SQL Certified Associate.<br><br>**Medible:** El certificado emitido y un simulacro previo aprobado con al menos 80 % de aciertos.<br><br>**Alcanzable:** Dedicar cinco horas semanales al material oficial y a ejercicios prácticos sobre PostgreSQL.<br><br>**Relevante:** Respaldar ante empleadores mi especialidad en modelado y persistencia de datos.<br><br>**Plazo:** 8 meses después de la graduación. | **2. Optimización de consultas en un sistema real**<br>**Específico:** Reducir en al menos 30 % el tiempo de respuesta de las cinco consultas más lentas de un sistema en el que trabaje o de un proyecto de código abierto.<br><br>**Medible:** Cinco consultas optimizadas, cada una con su plan de ejecución y su medición antes y después, reunidas en un informe técnico publicado.<br><br>**Alcanzable:** Trabajar tres horas semanales sobre una copia con datos de prueba, aplicando índices, particionamiento y reescritura de consultas.<br><br>**Relevante:** Desempeñarme como desarrollador backend orientado a datos con resultados demostrables.<br><br>**Plazo:** 18 meses después de la graduación. |
| **Capillo Lema, Mía Valentina — U20241C101** | **1. Certificación en accesibilidad digital**<br>**Específico:** Obtener la certificación CPACC (Certified Professional in Accessibility Core Competencies) de la IAAP.<br><br>**Medible:** El certificado emitido tras aprobar el examen.<br><br>**Alcanzable:** Estudiar cuatro horas semanales el temario oficial de la IAAP y las pautas WCAG 2.2 durante seis meses antes de rendir el examen.<br><br>**Relevante:** Sustentar formalmente mi enfoque de diseño inclusivo.<br><br>**Plazo:** 10 meses después de la graduación. | **2. Portafolio de UX con investigación con usuarios**<br>**Específico:** Publicar un portafolio con tres casos de estudio de productos digitales, cada uno con investigación con al menos seis usuarios, prototipo en Figma y auditoría de accesibilidad WCAG nivel AA.<br><br>**Medible:** Tres casos publicados, dieciocho sesiones con usuarios registradas y tres informes de auditoría.<br><br>**Alcanzable:** Completar un caso cada cinco meses a partir de proyectos independientes o de voluntariado.<br><br>**Relevante:** Postular a puestos de diseño UX/UI con evidencia del proceso completo, desde la investigación hasta la evaluación.<br><br>**Plazo:** 15 meses después de la graduación. |
| **Nuñez Soto, Andy Arturo — U20231E795** | **1. Aplicación web publicada con métricas de rendimiento**<br>**Específico:** Publicar en producción una aplicación web desarrollada con Angular que consuma una API REST y alcance al menos 90 puntos en rendimiento y en accesibilidad en Lighthouse.<br><br>**Medible:** Una URL pública, el repositorio y los reportes de Lighthouse con 90 puntos o más en ambas categorías.<br><br>**Alcanzable:** Dedicar cinco horas semanales al desarrollo, desplegar en un servicio gratuito y medir y optimizar la aplicación cada mes.<br><br>**Relevante:** Demostrar que puedo construir interfaces fluidas y bien integradas con el servidor.<br><br>**Plazo:** 6 meses después de la graduación. | **2. Contribución a proyectos de código abierto**<br>**Específico:** Lograr la integración de cinco pull requests en proyectos de código abierto de frontend, como bibliotecas de componentes o herramientas de desarrollo.<br><br>**Medible:** Cinco pull requests fusionados y visibles en mi perfil de GitHub.<br><br>**Alcanzable:** Empezar por incidencias etiquetadas para nuevos colaboradores y enviar un pull request cada dos o tres meses.<br><br>**Relevante:** Adquirir experiencia con la revisión de código y los estándares de equipos distribuidos.<br><br>**Plazo:** 14 meses después de la graduación. |
| **Perez Encarnacion, Breithner Rodolfo — U202418577** | **1. Certificación ISTQB Foundation Level**<br>**Específico:** Aprobar el examen ISTQB Certified Tester Foundation Level.<br><br>**Medible:** El certificado emitido y dos simulacros previos con al menos 75 % de aciertos.<br><br>**Alcanzable:** Estudiar cuatro horas semanales el programa de estudios oficial durante cuatro meses antes de rendir el examen.<br><br>**Relevante:** Formalizar mis conocimientos de aseguramiento de calidad de software.<br><br>**Plazo:** 6 meses después de la graduación. | **2. Integración y entrega continua con pruebas automatizadas**<br>**Específico:** Implementar, en un proyecto propio o laboral, un pipeline con GitHub Actions que ejecute pruebas automatizadas con al menos 80 % de cobertura y despliegue cada versión en un entorno de pruebas.<br><br>**Medible:** El pipeline versionado, un reporte de cobertura de 80 % o más y diez versiones etiquetadas y desplegadas.<br><br>**Alcanzable:** Dedicar tres horas semanales a ampliar la cobertura de forma progresiva y a publicar una versión cada mes.<br><br>**Relevante:** Orientar mi carrera hacia la automatización de pruebas y la entrega de software.<br><br>**Plazo:** 16 meses después de la graduación. |
| **Rocca Mariaca, Angel Mathias — U20231E515** | **1. Certificación en arquitectura en la nube**<br>**Específico:** Obtener la certificación AWS Certified Solutions Architect – Associate.<br><br>**Medible:** El certificado emitido y dos exámenes de práctica con al menos 80 % de aciertos.<br><br>**Alcanzable:** Dedicar cinco horas semanales al estudio y a laboratorios en la capa gratuita de AWS.<br><br>**Relevante:** Sustentar mis decisiones de arquitectura con criterios de escalabilidad, seguridad y costo.<br><br>**Plazo:** 9 meses después de la graduación. | **2. Servicio de extracción documental con OCR**<br>**Específico:** Publicar como código abierto un servicio que extraiga monto, fecha y código de operación de comprobantes de pago con al menos 92 % de exactitud por campo, y difundir sus resultados en un artículo técnico.<br><br>**Medible:** Un repositorio público, un reporte de métricas sobre 200 comprobantes de prueba y un artículo publicado.<br><br>**Alcanzable:** Avanzar en iteraciones mensuales con comprobantes sintéticos y registrar las métricas de cada iteración.<br><br>**Relevante:** Especializarme en la integración de OCR e inteligencia artificial aplicada a documentos.<br><br>**Plazo:** 20 meses después de la graduación. |
