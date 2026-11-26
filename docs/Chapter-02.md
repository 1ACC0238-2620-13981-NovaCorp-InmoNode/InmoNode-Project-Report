<a id="capitulo-ii-requirements-development-and-software-solution-design"></a>

# Capítulo II: Requirements Development and Software Solution Design

<a id="21-competidores"></a>

## 2.1. Competidores

En el contexto actual del ecosistema inmobiliario y PropTech, existen diversas plataformas que abordan la gestión comercial y operativa desde distintos enfoques tecnológicos. A continuación, se presentan los principales competidores de InmoNode, considerando su propuesta de valor y alcance funcional:

- **HubSpot CRM:** El líder global en automatización de marketing y gestión de clientes. Su principal fortaleza radica en la integración multicanal y analítica avanzada de embudos de venta, aunque carece de operatividad sin internet y requiere un alto grado de personalización para adaptarse a la venta de lotes.
- **AppFolio:** Corporación global de software PropTech enfocada en la gestión de carteras y administración de propiedades a gran escala. Destaca por su ecosistema impulsado por IA y flujos de trabajo corporativos, pero su arquitectura centralizada y altos costos excluyen a promotoras emergentes y operativas de campo en zonas desconectadas.
- **Wasi CRM:** Plataforma masiva en Latinoamérica enfocada en el efecto de red y la bolsa inmobiliaria compartida entre corredores. Facilita la adopción rápida mediante planes de suscripciones; sin embargo, no considera la digitalización automatizada de pagos ni la sincronización offline necesarias para los procesos de habilitación urbana y comercialización de lotes.

Estas soluciones representan enfoques dependientes de la nube o genéricos, lo que evidencia una oportunidad para InmoNode de incorporar una resiliencia offline estricta, trazabilidad y gestión documental financiera, y agilidad operativa en el lugar de trabajo.

<a id="211-analisis-competitivo"></a>

### 2.1.1. Análisis competitivo

La [Tabla 2.1](#tabla-2-1) permite comparar las propuestas de valor, capacidades y estrategias de las plataformas. La [Figura 2.1](#figura-2-1) identifica InmoNode. La [Figura 2.2](#figura-2-2) identifica HubSpot CRM. La [Figura 2.3](#figura-2-3) identifica AppFolio. La [Figura 2.4](#figura-2-4) identifica Wasi CRM.

<a id="tabla-2-1"></a>

**Tabla 2.1**

*Análisis competitivo*

<table border="1" cellspacing="0" cellpadding="5">
  <tr>
    <th colspan="7">Competitive Analysis Landscape</th>
  </tr>

  <tr>
    <td colspan="2" rowspan="2"><b>¿Por qué llevar a cabo este análisis?</b></td>
    <td colspan="5">
      Identificar las fortalezas, debilidades y oportunidades de las plataformas inmobiliarias y CRMs actuales, con el fin de comprender el posicionamiento de InmoNode dentro del nicho de venta de lotes y trabajo de campo.
    </td>
  </tr>
  <tr>
    <td colspan="5">
      Validar la ventaja de una arquitectura offline-first y la extracción de datos mediante OCR frente a infraestructuras genéricas dependientes de conectividad.
    </td>
  </tr>

   <tr>
    <td colspan="3"></td>
    <td align="center">
      <b>InmoNode</b><br>
      <a id="figura-2-1"></a><img src="../assets/inmonode_logo.png" alt="InmoNode" height="56"><br><em>Figura 2.1. InmoNode.</em>
    </td>
    <td align="center">
      <b>HubSpot CRM</b><br>
      <a id="figura-2-2"></a><img src="../assets/hubspot_logo.jpg" alt="HubSpot CRM" height="56"><br><em>Figura 2.2. HubSpot CRM.</em>
    </td>
    <td align="center">
      <b>AppFolio</b><br>
      <a id="figura-2-3"></a><img src="../assets/appfolio_logo.png" alt="AppFolio" height="56"><br><em>Figura 2.3. AppFolio.</em>
    </td>
    <td align="center">
      <b>Wasi CRM</b><br>
      <a id="figura-2-4"></a><img src="../assets/wasi_logo.jpg" alt="Wasi CRM" height="56"><br><em>Figura 2.4. Wasi CRM.</em>
    </td>
  </tr>

  <tr>
    <td rowspan="2"><b>Perfil</b></td>
    <td colspan="2">Overview</td>
    <td>Plataforma PropTech offline-first que integra CRM, ventas en campo y digitalización OCR de comprobantes.</td>
    <td>Gigante tecnológico global de CRM y automatización de marketing (Inbound).</td>
    <td>Líder mundial en software PropTech para la gestión operativa de bienes raíces a gran escala.</td>
    <td>Plataforma masiva de gestión inmobiliaria y red de negocios (Brokerage Network).</td>
  </tr>

  <tr>
    <td colspan="2">Ventaja competitiva ¿Qué valor ofrece a los clientes?</td>
    <td>Procesamiento local, sincronización diferida y digitalización automatizada de vouchers in situ mediante OCR.</td>
    <td>Ecosistema masivo de integraciones omnicanal y análisis de marketing de primer nivel.</td>
    <td>Ecosistema unificado para gestionar operaciones y contabilidad corporativa de forma centralizada.</td>
    <td>Efecto de red masivo que permite a agentes compartir inventario instantáneamente en LATAM.</td>
  </tr>

  <tr>
    <td rowspan="2"><b>Perfil de Marketing</b></td>
    <td colspan="2">Mercado objetivo</td>
    <td>Agentes de campo, compradores e inversionistas, promotoras de lotes y empresas de habilitación urbana.</td>
    <td>Empresas de múltiples sectores; en real estate, agencias con fuerte enfoque digital.</td>
    <td>Propietarios institucionales y grandes desarrolladores (principalmente en Norteamérica).</td>
    <td>Agentes independientes y pequeñas/medianas agencias dispersas en Latinoamérica.</td>
  </tr>

  <tr>
    <td colspan="2">Estrategias de marketing</td>
    <td>Enfoque B2B demostrando empíricamente la operatividad sin internet y la extracción ágil del OCR.</td>
    <td>Estrategia Inbound masiva, certificaciones gratuitas y modelo freemium agresivo.</td>
    <td>Venta consultiva corporativa basada en liderazgo tecnológico e integración de flujos de trabajo.</td>
    <td>Modelo de suscripción escalonado para captura en la base de la pirámide y capacitación digital.</td>
  </tr>

  <tr>
    <td rowspan="3"><b>Perfil de Producto</b></td>
    <td colspan="2">Productos & Servicios</td>
    <td>App móvil nativa con base de datos local, sincronización automatizada y motor OCR para comprobantes.</td>
    <td>Suite en la nube (Marketing, Sales, Service) con profunda personalización.</td>
    <td>Plataforma en la nube integral para gestión, mantenimiento y contabilidad avanzada.</td>
    <td>CRM web ligero, creador de páginas inmobiliarias y bolsa de propiedades compartidas.</td>
  </tr>

  <tr>
    <td colspan="2">Precios & Costos</td>
    <td>Modelo SaaS escalado por número de agentes de campo o por volumen de documentos procesados.</td>
    <td>Versión gratuita muy básica; escala a miles de dólares para automatización avanzada.</td>
    <td>Altos costos de licenciamiento (SaaS B2B corporativo) inalcanzables para pymes.</td>
    <td>Plan "Inicio" ($27 USD/mes) limitado y Plan "Pro" ($48 USD/mes) con funciones completas.</td>
  </tr>

  <tr>
    <td colspan="2">Canales de distribución (Web y/o Móvil)</td>
    <td>Aplicación móvil nativa optimizada para funcionamiento offline y portal web de gestión.</td>
    <td>Distribución eminentemente web (SaaS cloud-first).</td>
    <td>Plataforma web corporativa centralizada que requiere conectividad continua.</td>
    <td>Plataforma web y app móvil dependiente de conexión a red constante.</td>
  </tr>

  <tr>
    <td rowspan="5"><b>Análisis SWOT</b></td>
  </tr>

  <tr>
    <td colspan="2">Fortalezas</td>
    <td>Capacidad operativa ininterrumpida offline. Automatización de la extracción de datos (OCR).</td>
    <td>Integración omnicanal insuperable y capacidad de seguimiento del prospecto.</td>
    <td>Absoluto dominio en la gestión integral del activo corporativo y grandes portafolios.</td>
    <td>Enorme base de usuarios, interfaz probada y alta liquidez de inventario cruzado.</td>
  </tr>

  <tr>
    <td colspan="2">Debilidades</td>
    <td>Marca emergente sin trayectoria. Retos de legibilidad en el OCR ante vouchers deteriorados.</td>
    <td>Requiere semanas de configuración. Presenta limitaciones para operar sin conexión a internet.</td>
    <td>Alto costo. Orientado más a la administración de edificios que a las ventas de lotes en campo.</td>
    <td>Baja especialización técnica para flujos financieros; aplicación móvil sin capacidades offline reales.</td>
  </tr>

  <tr>
    <td colspan="2">Oportunidades</td>
    <td>Expansión de la habilitación urbana hacia zonas periurbanas sin cobertura de red.</td>
    <td>Agencias que buscan centralizar todo su pautaje digital en un solo panel.</td>
    <td>Consolidación de portafolios que demandan automatización para reportes gerenciales.</td>
    <td>Crecimiento de la economía gig impulsa la incursión de agentes libres.</td>
  </tr>

  <tr>
    <td colspan="2">Amenazas</td>
    <td>Inercia y resistencia tecnológica en el sector construcción para abandonar el papel.</td>
    <td>Proliferación de CRMs genéricos de bajo costo.</td>
    <td>Diferencias regulatorias en LATAM que dificultan estandarizar la contabilidad.</td>
    <td>Integración de catálogos y CRM directamente en aplicaciones como WhatsApp.</td>
  </tr>

</table>

<a id="212-estrategias-y-tacticas-frente-a-competidores"></a>

### 2.1.2. Estrategias y tácticas frente a competidores

A partir del análisis competitivo y del análisis SWOT realizado, se definen estrategias y tácticas preliminares que permitirán a InmoNode afrontar las fortalezas de sus competidores, aprovechar sus debilidades y capitalizar las oportunidades del entorno, mitigando a su vez las amenazas del mercado.

#### Estrategias

- **Estrategia de diferenciación frente a fortalezas de competidores:**
  Mientras aplicaciones como HubSpot destacan por su marketing automatizado, AppFolio por su robustez corporativa y Wasi por su alcance masivo, InmoNode propone una diferenciación técnica basada en la resiliencia operativa (*offline-first*) y la digitalización móvil. Esto permite ofrecer una experiencia de trabajo en campo sin interrupciones, algo que las infraestructuras de la competencia no están orientadas a brindar de forma nativa.

- **Estrategia de aprovechamiento de debilidades del mercado:**
  Se identificó que los competidores presentan limitaciones funcionales significativas sin conexión a internet y dependen de la transcripción manual de los comprobantes de pago. InmoNode capitaliza esta debilidad integrando una base de datos local sólida y un motor OCR capaz de extraer la información de los vouchers en segundos directamente desde el dispositivo.

- **Estrategia de explotación de oportunidades:**
  El déficit habitacional ha desplazado los proyectos inmobiliarios hacia zonas periurbanas con baja o nula cobertura de red. InmoNode se posiciona estratégicamente como la herramienta indispensable de productividad ininterrumpida y trazabilidad documental frente a este escenario.

- **Estrategia de mitigación de amenazas:**
  Frente a la inercia institucional del sector y la presencia de marcas establecidas, se prioriza la venta consultiva demostrativa (pruebas empíricas de registro sin conexión) y una barrera de adopción mínima mediante un modelo de suscripción escalable, alineando el costo con la reducción de la fricción operativa del cliente.

#### Tácticas

- **Frente a fortalezas de competidores:**
    - Diseñar una interfaz móvil nativa de extrema fluidez que priorice la rapidez de captura de datos en el dispositivo por encima de menús corporativos complejos.
    - Incorporar herramientas de consulta de inventario local (ej. disponibilidad de lotes) accesibles incluso sin internet.

- **Frente a debilidades de competidores:**
    - Implementar un sistema de sincronización asíncrona que consolide los datos recolectados en campo hacia el repositorio web central tan pronto se recupere la señal.
    - Desarrollar un flujo de cámara optimizado para que el OCR extraiga el monto, fecha y código de operación del voucher, reduciendo el error de tipeo.

- **Frente a oportunidades del entorno:**
    - Crear contenido demostrativo enfocado en la eliminación del riesgo de pérdida de documentos físicos (vouchers de papel) y el ahorro de horas administrativas.
    - Promover pilotos operativos gratuitos directamente en los proyectos de lotización alejados de la ciudad.

- **Frente a amenazas del mercado:**
    - Garantizar la integridad de las transacciones registradas localmente mediante validaciones estructuradas antes de su sincronización a la nube.
    - Estructurar el portal web de modo que la integración inicial no requiera que la Inmobiliaria abandone por completo sus sistemas contables preexistentes, funcionando como un complemento de primera línea.

#### Enfoque estratégico

NovaCorp adopta con InmoNode una estrategia de especialización enfocada en el entorno físico de ventas. A diferencia de sus competidores, que abordan el sector desde el escritorio y la conectividad perpetua, InmoNode desplaza la autonomía operativa directamente al campo. Al combinar almacenamiento local robusto con la digitalización automatizada de comprobantes, la solución se posiciona como el pilar indispensable para el ciclo de venta en terrenos, resolviendo la fricción documental que los CRMs tradicionales no pueden atender por diseño.

<a id="22-entrevistas"></a>

## 2.2. Entrevistas

<a id="221-diseno-de-entrevistas"></a>

### 2.2.1. Diseño de entrevistas

#### Preguntas Demográficas y Contextuales (Ambos segmentos)
1. ¿Cuál es su nombre completo, edad, ocupación y distrito de residencia?

#### Preguntas para Segmento 1: Agentes Comerciales de Campo

1. ¿Cómo es un día típico de trabajo cuando acompañas a un cliente a visitar los terrenos en la zona del proyecto?
2. ¿Con qué frecuencia encuentras problemas de señal o cobertura móvil mientras estás mostrando lotes en campo?
3. Al estar parado en el terreno, ¿cómo verificas en tiempo real si un lote específico está disponible, separado o vendido? 
4. ¿Qué dificultades se te presentan al momento de mostrarle al cliente la ubicación exacta, dimensiones o linderos de una parcela?
5. ¿Cómo registras actualmente la separación de un lote o el recibo de un comprobante de pago cuando estás en el terreno?
6. ¿Qué sucede si recibes un voucher de depósito en físico o por foto en una zona sin internet? ¿Cómo evitas que se pierda o traspase?
7. ¿Cuánto tiempo tardas en enviar la información recolectada en campo a la oficina central para validar una reserva o pago?

#### Preguntas Principales para Segmento 2: Compradores e Inversionistas

1. Si estuvieras buscando invertir en un lote cerca a zonas de alto desarrollo, ¿cuáles son los primeros datos que buscarías en internet antes de contactar a un vendedor?
2. ¿Qué factores o elementos te transmiten mayor confianza al evaluar la compra de un terreno en planos?
3. En tus experiencias previas de compra o financiamiento, ¿qué tan fácil o difícil ha sido acceder a tus documentos legales (contratos, escrituras, cartas de separación)? 
4. ¿Te resultaría útil contar con un portal web donde puedas previsualizar y descargar tus documentos digitalizados en cualquier momento?
5. Si adquieres un lote al crédito, ¿cómo te gustaría visualizar el estado de tu cuenta, las cuotas pendientes y las alertas de vencimiento?
6. ¿Qué tan cómodo te sentirías adjuntando tus comprobantes de pago digitales a través de una plataforma web en lugar de enviarlos por correo o mensajería instantánea?
7. ¿Qué herramientas o secciones considerarías indispensables en una página web inmobiliaria para decidirte a solicitar una cotización formal?

<a id="222-registro-de-entrevistas"></a>

### 2.2.2. Registro de entrevistas

#### Segmento 1: Agentes Comerciales de Campo

##### Entrevista 1
* **Nombre y Apellidos:** Azbel Capillo Varillas
* **Edad:** 42
* **Distrito:** Norte chico
* **URL del Video Evidencia:** [Entrevista 1](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241c101_upc_edu_pe/IQAxtrlWYi1wTo2_5Rs2I34mAZWtQH9UEHl9WsnKoMgTDMI?e=oiJRM2)
* **Timestamp de Inicio:** `00:00:00`
* **Duración:** `11:58`

La [Figura 2.5](#figura-2-5) documenta la entrevista con el agente comercial de campo y respalda el registro de entrevistas de esta sección.

<a id="figura-2-5"></a>

**Figura 2.5**

*Captura de la entrevista 1*

![Captura de la entrevista 1](../assets/screenshot_entrevista1.png)

* **Resumen Descriptivo de la Entrevista:**
La entrevista realizada al supervisor comercial de campo expuso la dinámica operativa y las complejidades de atender visitas en proyectos urbanos con baja cobertura de red, donde el trayecto supera las 2 horas y la verificación de lotes depende de llamados verbales o grupos de WhatsApp coordinados desde Lima. Ante la desactualización de herramientas como Google Maps que solo muestran arenales, el equipo recurre a imágenes estáticas para proyectar el proyecto sin generar desconfianza en el comprador. En el plano financiero, la falta de equipamiento portátil obliga a emitir recibos provisionales a mano y recabar vouchers en papel térmico que suelen extraviarse o borrarse con rapidez. El entrevistado enfatizó que en las etapas iniciales de un proyecto o durante la incorporación de asesores junior, es muy común cometer errores por inexperiencia y falta de flujos estandarizados, tales como olvidar tomar fotografías del DNI, omitir la verificación del estado civil para la firma de cónyuges, o no registrar variaciones en la inicial y cuotas acordadas. Estos desaciertos iniciales provocan que el envío de información a la oficina y la emisión formal de la boleta o reserva se retrasen de 2 a 4 días debido a la necesidad de recontactar al cliente. Asimismo, el asesor experimenta el estrés constante de garantizar la seguridad de la transacción in situ, resolver la pérdida de comprobantes mediante conciliaciones bancarias manuales y mantener la fluidez de la venta sin depender de la señal móvil.

---

##### Entrevista 2
* **Nombre y Apellidos:** Ann Miriam Lema Santillan
* **Edad:** 54
* **Distrito:** San Luis
* **URL del Video Evidencia:** [Entrevista 2](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241c101_upc_edu_pe/IQAg8u82wfTjTKmp6yxWzux5AYJcH2K1HYQQbrgX-e25uVI?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=BIMWyT)
* **Timestamp de Inicio:** `00:00:00`
* **Duración:** `05:09`

La [Figura 2.6](#figura-2-6) documenta la entrevista con Ann Miriam Lema Santillan y respalda el registro de entrevistas de esta sección.

<a id="figura-2-6"></a>

**Figura 2.6**

*Captura de la entrevista 2*

![Captura de la entrevista 2](../assets/screenshot_entrevista2.png)

* **Resumen Descriptivo de la Entrevista:**
  La entrevistada se desempeña en el área administrativa de la inmobiliaria, actuando como el centro a donde se redireccionan las reservas, separaciones y comprobantes de pago generados por los agentes comerciales en campo durante sus visitas a los proyectos ubicados en Huacho. Reporta que los vendedores experimentan problemas recurrentes de cobertura móvil, lo cual los obliga a predescargar carpetas compartidas en Google Drive o llevar material impreso para consultar disponibilidad y linderos sin depender de la red online. Asimismo, destaca que el flujo de registro actual se realiza de forma manual mediante WhatsApp ni bien el vendedor recupera la conexión (a menudo en el trayecto de regreso a Lima), enviando fotografías o capturas de vouchers (Yape o transferencias bancarias) junto con los datos del cliente (DNI y nombre completo). Enfatiza la importancia de contar con la imagen completa del voucher y el número de operación visible, dado que estos comprobantes son indispensables para emitir la boleta de venta y anexarse obligatoriamente a la minuta notarial al liquidar la propiedad. Finalmente, señala que la demora en la transmisión de datos desde el campo hacia administración representa un riesgo operativo constante, pues la actualización manual de los planos en el servidor es el único mecanismo actual para prevenir conflictos de doble venta o sobreoferta de un mismo lote entre distintos vendedores.

---

##### Entrevista 3
* **Nombre y Apellidos:** Rosy de la Torre
* **Edad:** 57
* **Distrito:** Norte Chico
* **URL del Video Evidencia:** [Entrevista 3](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241c101_upc_edu_pe/IQBu-MwzX3syQ4fo8HgZOX6dAc8cLKws1doAIE7f5SbUsIw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=mFVful)
* **Timestamp de Inicio:** `00:00:00`
* **Duración:** `05:01`

La [Figura 2.7](#figura-2-7) documenta la entrevista con Rosy de la Torre y respalda el registro de entrevistas de esta sección.

<a id="figura-2-7"></a>

**Figura 2.7**

*Captura de la entrevista 3*

![Captura de la entrevista 3](../assets/screenshot_entrevista3.png)

* **Resumen Descriptivo de la Entrevista:**
  La entrevistada se desempeña como asesora comercial de campo acompañando a clientes en las visitas guiadas a los terrenos de los proyectos, enfocándose en construir confianza, guiar el recorrido de acceso desde la vía principal (Panamericana Norte) y mostrar la ubicación estratégica y linderos de cada parcela. En cuanto a conectividad, señala que el impacto varía según el operador móvil utilizado, observando que otros compañeros con distintos operadores sufren caídas de señal al adentrarse en zonas alejadas o de playa. Para verificar la disponibilidad y registrar reservas, el entrevistado indica que dependen exclusivamente de un grupo de comunicación en WhatsApp, donde envían la manzana y lote seleccionado para que el área correspondiente marque manualmente el terreno como separado y evite sobreofertas. Asimismo, enfatiza que, aunque conoce el terreno físicamente, disponer de planos interactivos claros con datos de metraje, costos y bonos es crucial para acelerar la toma de decisiones del cliente durante la visita presencial.

#### Segmento 2: Compradores e Inversionistas

##### Entrevista 4
* **Nombre y Apellidos:** Diego Alonso Marín Huamán
* **Edad:** 25
* **Distrito:** Surco, Lima
* **URL del Video Evidencia:** [Entrevista 4](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241c101_upc_edu_pe/IQAKeyRt9XceSIAC7NbsCcrSAbbqpCCntYFNA42yGxk7v3I?e=Wsq6SC)
* **Timestamp de Inicio:** `00:00:00`
* **Duración:** `03:19`

La [Figura 2.8](#figura-2-8) documenta la entrevista con Diego Marín y respalda el registro de entrevistas de esta sección.

<a id="figura-2-8"></a>

**Figura 2.8**

*Captura de la entrevista 4*

![Captura de la entrevista 4](../assets/screenshot_entrevista4.png)

* **Resumen Descriptivo de la Entrevista:**

Se evidenció que la búsqueda de seguridad financiera y la transparencia documental son los factores determinantes al evaluar la compra de un lote en planos. A nivel inicial, el usuario busca contrastar el precio por metro cuadrado, verificar la habilitación urbana y acceder a imágenes o videos reales del terreno frente a los renders publicitarios. No obstante, su mayor frustración en experiencias previas radica en la tediosa gestión documental, donde la falta de un repositorio centralizado lo obligaba a archivar comprobantes de pago mediante fotos en el celular y solicitar copias de contratos de manera reiterada. En este contexto, el entrevistado enfatizó que la comunicación por WhatsApp genera alta desconfianza debido a la pérdida frecuente de archivos o el cambio de número del asesor comercial, prefiriendo de forma contundente la carga de comprobantes en un portal web con confirmación de recepción. Asimismo, destacó como indispensables el contar con un dashboard intuitivo para monitorear el cronograma de cuotas y fechas de vencimiento con alertas de mora, junto con herramientas de autoservicio que incluyan catálogos filtrables, simuladores de crédito en tiempo real y la capacidad de verificar e incluso reservar un lote de manera autónoma sin depender exclusivamente de la intermediación del vendedor.

---

##### Entrevista 5
* **Nombre y Apellidos:** Avril Camila Lagos Arauco
* **Edad:** 19
* **Distrito:** La Molina
* **URL del Video Evidencia:** [Entrevista 5](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202420991_upc_edu_pe/IQDv8Oc2VbnDS7AOjVyr7Ec2Ae4MgWpElXchwvwpL9PHaaw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=krmFps)
* **Timestamp de Inicio:** `00:00:00`
* **Duración:** `03:24`

La [Figura 2.9](#figura-2-9) documenta la entrevista con Avril Lagos y respalda el registro de entrevistas de esta sección.

<a id="figura-2-9"></a>

**Figura 2.9**

*Captura de la entrevista 5*

![Captura de la entrevista 5](../assets/screenshot_entrevista5.png)

* **Resumen Descriptivo de la Entrevista:**

La entrevista evidenció que la validación de la legitimidad legal de la empresa y la transparencia son los requisitos fundamentales antes de iniciar el proceso de compra de un terreno. A nivel inicial, la usuaria indaga antecedentes corporativos en internet y evalúa la presencia de páginas web actualizadas con precios reales que demuestren seriedad y eliminen el temor a posibles fraudes. En su experiencia previa, identificó como principal foco de frustración la lentitud administrativa y la falta de respuesta oportuna por parte de los asesores al solicitar contratos o documentos legalizados, lo que genera una dependencia excesiva de llamadas de seguimiento. Ante esto, la entrevistada valoró como indispensables las herramientas digitales de autoservicio que permitan descargar documentos digitalizados, consultar el historial cronológico de la propiedad y monitorear el cronograma de pagos mediante un portal con alertas claras de vencimiento. Asimismo, expresó un fuerte rechazo hacia el envío de comprobantes de pago por WhatsApp debido a la informalidad y la desconfianza que produce el extravío de imágenes en chats, prefiriendo un módulo web centralizado con validación automática de comprobantes, sumado a un cotizador transparente y un plano interactivo que refleje la disponibilidad del lote en tiempo real.

---

<a id="223-analisis-de-entrevistas"></a>

### 2.2.3. Análisis de entrevistas

#### Segmento 1: Agentes Comerciales de Campo

Se expone una alta dependencia de procesos manuales y canales informales que impactan directamente en la eficiencia de las ventas en el terreno. Las jornadas de trabajo en proyectos periurbanos enfrentan serias barreras operativas derivadas de la baja cobertura móvil, lo que obliga a coordinar la disponibilidad de inventario mediante grupos de WhatsApp o anuncios verbales directos, y a sustituir herramientas desactualizadas como Google Maps por material publicitario estático para evitar transmitir desconfianza al cliente. En el ámbito financiero y administrativo, la falta de equipamiento tecnológico portátil resulta en la emisión de recibos provisionales a mano y el uso de vouchers físicos en papel térmico, los cuales tienden a deteriorarse o extraviarse rápidamente, exigiendo conciliaciones bancarias manuales desde la sede central. Asimismo, la curva de aprendizaje y la incorporación de asesores junior sin flujos estandarizados intensifican la tasa de errores operativos, tales como la omisión de datos críticos de los compradores (fotografías de DNI, estado civil o modificaciones en las condiciones de financiamiento), lo que posterga el registro formal de reservas y boletas entre 2 y 4 días debido a recontactos obligatorios. Frente a esta problemática, el segmento demanda herramientas digitales adaptadas a campo con soporte offline, verificación de precios e inventario en tiempo real, catálogo técnico interactivo y captura automatizada de comprobantes de pago.

#### Segmento 2: Compradores e Inversionistas

Se evidencia que la transparencia informativa y la validación de la legitimidad legal de la empresa son los pilares fundamentales para concretar la adquisición de un terreno. En la etapa de exploración inicial, los usuarios priorizan verificar antecedentes corporativos, contrastar el precio por metro cuadrado frente al mercado, corroborar la habilitación urbana y acceder a imágenes o videos reales del terreno para evitar ser engañados. Asimismo, se identificó que el principal punto de dolor en sus experiencias previas radica en la lentitud administrativa y la gestión documental informal, donde el envío de comprobantes de pago por WhatsApp genera alta desconfianza por el temor constante a que las fotos se pierdan en el chat o el asesor cambie de número, obligándolos a archivar recibos en el celular y realizar llamadas de seguimiento para solicitar copias de contratos. Ante estas limitaciones, el segmento demanda de manera unánime la implementación de una plataforma web con herramientas de autoservicio que incluya un dashboard intuitivo para monitorear el cronograma de cuotas y alertas de vencimiento, un repositorio digital centralizado para descargar documentos legalizados, un módulo de carga de comprobantes con confirmación de recepción, y herramientas interactivas como planos en tiempo real, catálogos filtrables y simuladores de crédito que permitan cotizar y reservar lotes con total autonomía.

<a id="23-needfinding"></a>

## 2.3. Needfinding

<a id="231-user-personas"></a>

### 2.3.1. User Personas
Para la construcción de los User Personas del proyecto **InmoNode**, se procesaron y sintetizaron los hallazgos cualitativos y cuantitativos obtenidos en la fase de investigación, abarcando el Análisis Competitivo y el Análisis de Entrevistas. A partir de la información recolectada en las entrevistas a representantes de cada segmento objetivo —tales como la entrevista realizada a Azbel Capillo (Supervisor Comercial de Campo) y a Diego Marín (Comprador)— se identificaron los patrones de comportamiento, herramientas tecnológicas más utilizadas, frustraciones recurrentes y las principales necesidades operativas.
A continuación, se presentan las fichas elaboradas en la herramienta **UXPressia** para cada uno de los dos segmentos objetivo identificados:
---

#### User Persona 1: Agentes Comerciales de Campo
La [Figura 2.10](#figura-2-10) presenta la ficha de User Persona de Azbel Capillo, agente comercial de campo.

<a id="figura-2-10"></a>

**Figura 2.10**

*Azbel Capillo - Agente Comercial perfil de usuario*

<img src="../assets/persona_Azbel_Capillo.png" alt="Azbel Capillo - Agente Comercial Profile Picture" height="1200" width="1000"/>

#### User Persona 2: Compradores e Inversionistas
La [Figura 2.11](#figura-2-11) presenta la ficha de User Persona de Diego Marín, comprador e inversionista.

<a id="figura-2-11"></a>

**Figura 2.11**

*Diego Marín - Inversionista perfil de usuario*

<img src="../assets/persona_Diego_Marin.png" alt="Diego Marín - Inversionista Profile Picture" height="1200" width="1000"/>

<a id="232-user-task-matrix"></a>

### 2.3.2. User Task Matrix
La User Task Matrix nos permite descomponer las actividades y tareas que nuestros usuarios realizan para alcanzar sus objetivos dentro del ecosistema de InmoNode. Al clasificar estas tareas según su frecuencia e importancia, podemos priorizar nuestros recursos en el desarrollo del MVP, enfocándonos en las funcionalidades que eliminan la fricción operativa en el campo y garantizan la transparencia para los compradores.

La [Tabla 2.2](#tabla-2-2) permite comparar la frecuencia e importancia de las tareas de ambos segmentos.

<a id="tabla-2-2"></a>

**Tabla 2.2**

*User Task Matrix*

| User Task | Azbel (Frecuencia) | Azbel (Importancia) | Diego (Frecuencia) | Diego (Importancia) |
| :--- | :--- | :--- | :--- | :--- |
| **Consultar disponibilidad de lotes en mapa interactivo** | Often | High | Often | High |
| **Cotizar y simular plan de financiamiento** | Often | High | Often | High |
| **Registrar separación/reserva de lote** | Often | High | Rarely | Medium |
| **Capturar imagen de voucher de pago (In situ)** | Often | High | Sometimes | High |
| **Extraer y validar datos de voucher (OCR)** | Often | High | Rarely | Low |
| **Sincronizar registros locales a la nube (Offline a Online)** | Often | High | Rarely | Low |
| **Consultar estado de cuenta y cronograma de pagos** | Sometimes | Medium | Often | High |
| **Visualizar y descargar contratos digitalizados** | Sometimes | Low | Often | High |

La User Task Matrix revela que Azbel (Agente Comercial) y Diego (Comprador) comparten tareas críticas en la etapa inicial de venta, como la consulta de disponibilidad y la cotización, ambas con alta frecuencia e importancia. Sin embargo, divergen en la operatividad: el día a día de Azbel depende fuertemente del registro offline, la captura del voucher y la sincronización a la nube, tareas que garantizan su productividad. Por otro lado, Diego prioriza el autoservicio y el seguimiento posterior a la compra, subiendo sus vouchers por la web y consultando constantemente sus estados de cuenta y contratos para asegurar su tranquilidad y evitar el envío por WhatsApp.

Al clasificar estas tareas según su recurrencia y valor, el equipo de InmoNode puede enfocar el MVP en el flujo central que conecta el trabajo en campo con la oficina: la consulta del catálogo, el registro offline, la captura mediante OCR y la sincronización de datos. Esto permite diferir requisitos secundarios, asegurando que la operatividad sin red de Azbel y la confianza de Diego estén garantizadas desde el primer despliegue.

<a id="233-user-journey-mapping"></a>

### 2.3.3. User Journey Mapping

Esta sección detalla el ciclo completo de experiencia del usuario en el ecosistema multiplataforma InmoNode, enfocado en sus dos públicos objetivo: Agentes Comerciales de Campo y Compradores e Inversionistas. El análisis del recorrido del usuario (formato As-Is) abarca desde el primer contacto con la gestión de lotes o con la inmobiliaria, continuando con los procesos de registro y cotización, el uso operativo de las herramientas en su día a día (offline y online), hasta la fidelización o los escenarios de posible deserción por frustraciones operativas.

#### 1. User Journey: Azbel Capillo (Agente Comercial de Campo)

La [Figura 2.12](#figura-2-12) presenta el User Journey Map (As-Is) de Azbel Capillo, agente comercial de campo.

<a id="figura-2-12"></a>

**Figura 2.12**

*Recorrido de Azbel Capillo, agente comercial de campo*

<img alt="Recorrido de Azbel Capillo, agente comercial de campo" src="../assets/Azbel_Capillo_journey_map.png" />

#### 2. User Journey: Diego Marín (Comprador e Inversionista)
La [Figura 2.13](#figura-2-13) presenta el User Journey Map (As-Is) de Diego Marín, comprador e inversionista.

<a id="figura-2-13"></a>

**Figura 2.13**

*Recorrido de Diego Marín, comprador e inversionista*

<img alt="Recorrido de Diego Marín, comprador e inversionista" src="../assets/Diego_Marin_journey_map.png" />

<a id="234-empathy-mapping"></a>

### 2.3.4. Empathy Mapping

En esta sección se sintetiza la investigación cualitativa mediante el Mapa de Empatía para los dos segmentos objetivo del sistema InmoNode. Este mapa nos permite profundizar en el entorno de cada arquetipo, analizando sus sensaciones, pensamientos, acciones, dolores y necesidades reales durante el proceso de comercialización y gestión de lotes.

#### 1. Empathy Map: Azbel Capillo (Agente Comercial de Campo)

La [Figura 2.14](#figura-2-14) presenta el Empathy Map de Azbel Capillo.

<a id="figura-2-14"></a>

**Figura 2.14**

*Mapa de empatía de Azbel Capillo*

<img alt="Mapa de empatía de Azbel Capillo" src="../assets/Azbel_Capillo_empathy_map.png" />

#### 2. Empathy Map: Diego Marín (Comprador e Inversionista)

La [Figura 2.15](#figura-2-15) presenta el Empathy Map de Diego Marín.

<a id="figura-2-15"></a>

**Figura 2.15**

*Mapa de empatía de Diego Marín*

<img alt="Mapa de empatía de Diego Marín" src="../assets/Diego_Marin_empathy_map.png" />

<a id="235-big-picture-eventstorming"></a>

### 2.3.5. Big Picture EventStorming

El equipo llevó a cabo una sesión colaborativa de Big Picture Event Storming utilizando la herramienta Miro, con el objetivo de explorar el dominio del negocio de la comercialización y gestión de lotes inmobiliarios a alto nivel. A diferencia de un flujo técnico o de registro de usuarios, el Big Picture Event Storming se enfoca en capturar el flujo de negocio completo que ocurre en el mundo real, desde la prospección y venta en el terreno hasta la conciliación financiera y emisión de contratos.

Durante la sesión, se identificaron los eventos significativos que ocurren en el ciclo de vida de la venta de un lote y la interacción con los distintos actores del ecosistema. El proceso permitió visualizar el flujo completo del negocio inmobiliario, exponiendo las relaciones entre los eventos clave, los actores involucrados (agente de campo, comprador, back-office, herramientas de IA y red) y las políticas de negocio que rigen el comportamiento del sistema.

A continuación, se presentan los principales elementos identificados en el Big Picture Event Storming:

**Domain Events (Eventos de Dominio):** Eventos en tiempo pasado que ocurren en el proceso de negocio.
*   Project Created (Proyecto creado)
*   Lot Created (Lote creado)
*   Lot Published to Catalog (Lote publicado en catálogo)
*   Catalog Downloaded (Catálogo descargado)
*   Prospect Registered (Prospecto registrado)
*   Financing Simulated (Financiamiento simulado)
*   Lot Reserved (Lote separado)
*   Voucher Captured (Voucher fotográfico capturado)
*   Voucher Data Extracted (Datos del voucher extraídos)
*   Offline Data Synchronized (Datos offline sincronizados)
*   Concurrency Conflict Detected (Conflicto de concurrencia detectado)
*   Payment Reconciled (Pago financiero conciliado)
*   Digital Contract Generated (Contrato digital generado)
*   Contract Terms Accepted (Términos del contrato aceptados)
*   Installment Paid (Cuota mensual pagada)
*   Lot Fully Paid (Lote totalmente pagado)
*   Clearance Certificate Generated (Certificado de no adeudo generado)

**Actors (Actores):** Personas o sistemas que ejecutan comandos o generan eventos.
*   **Catalog Administrator / Back-Office (Administrador / Back-office de Catálogo)** - Actor administrativo que da de alta los proyectos y lotes (dimensiones, polígono, precio base) y los publica para que estén disponibles al resto del ecosistema.
*   **Field Sales Agent (Agente Comercial de Campo)** - Actor principal que prospecta, cotiza, separa lotes y captura vouchers directamente en el terreno (con o sin internet).
*   **Buyer / Investor (Comprador / Inversionista)** - Actor que evalúa lotes, simula financiamientos de forma autónoma, firma contratos y realiza pagos de cuotas.
*   **Financial Back-Office (Back-Office Financiero)** - Actor administrativo que recibe las sincronizaciones, audita los vouchers y concilia los ingresos en las cuentas bancarias.
*   **OCR Engine (Motor OCR)** - Actor del sistema (IA) que procesa las imágenes de los vouchers para extraer automáticamente el monto, fecha y código de operación.
*   **Network Monitor (Monitor de Red)** - Actor del sistema que detecta las caídas y recuperaciones de conectividad a internet de los dispositivos móviles.

**Policies (Políticas):** Reglas de negocio que se disparan ante eventos específicos.
*   **When a Lot is Published, trigger Availability for Reservation** (Cuando un lote se publica en el catálogo, entonces queda disponible para separación).
*   **When Network is Lost, trigger Offline Mode** (Cuando se pierde la conexión, disparar el almacenamiento en la base de datos local).
*   **When Network is Restored, trigger Automatic Synchronization** (Cuando se recupera la conexión, disparar la sincronización automática de las transacciones pendientes).
*   **When Voucher is Captured, trigger OCR Data Extraction** (Cuando se captura la foto de un comprobante, disparar la extracción de datos por visión artificial).
*   **When Offline Reservation Syncs and Lot is Sold, trigger Concurrency Alert** (Cuando una separación offline se sincroniza y el lote ya está vendido, disparar alerta de conflicto de concurrencia).
*   **When Payment is Reconciled, trigger Contract Generation** (Cuando el back-office concilia la separación, disparar la generación y visualización del contrato digital).
*   **When Installment Due Date is near (5 days), trigger Payment Alert** (Cuando faltan 5 días para el vencimiento de una cuota, disparar alerta de cobro al comprador).
*   **When Lot Debt reaches Zero, trigger Clearance Certificate Generation** (Cuando la deuda total del lote llega a cero, disparar la generación del certificado de no adeudo).

El tablero se organiza en tres paneles cronológicos: la gestión de catálogo que precede a toda operación comercial, la operación comercial de campo con su captura y sincronización offline, y el autoservicio web con la conciliación, el contrato y el seguimiento posterior.

**Panel 1. Gestión de catálogo.**

La [Figura 2.16](#figura-2-16) presenta el panel «Gestión de catálogo» del Big Picture EventStorming.

<a id="figura-2-16"></a>

**Figura 2.16**

*Big Picture EventStorming — Gestión de catálogo*

![Big Picture EventStorming — Gestión de catálogo](../assets/cap2/BigPictureEventStorming_1.png)

**Panel 2. Operación comercial de campo.**

La [Figura 2.17](#figura-2-17) presenta el panel «Operación comercial de campo» del Big Picture EventStorming.

<a id="figura-2-17"></a>

**Figura 2.17**

*Big Picture EventStorming — Operación comercial de campo*

![Big Picture EventStorming — Operación comercial de campo](../assets/cap2/BigPictureEventStorming_2.png)

**Panel 3. Autoservicio web y seguimiento posterior.**

La [Figura 2.18](#figura-2-18) presenta el panel «Autoservicio web y seguimiento posterior» del Big Picture EventStorming.

<a id="figura-2-18"></a>

**Figura 2.18**

*Big Picture EventStorming — Autoservicio web y seguimiento posterior*

![Big Picture EventStorming — Autoservicio web y seguimiento posterior](../assets/cap2/BigPictureEventStorming_3.png)

<a id="236-ubiquitous-language"></a>

### 2.3.6. Ubiquitous Language

**Glosario de Términos del Dominio**

*   **Plot / Lot (Lote):** Unidad de terreno delimitada dentro de un proyecto inmobiliario, que representa el activo principal disponible para cotización, separación o compra.
*   **Real Estate Project (Proyecto Inmobiliario):** Conjunto de lotes urbanizados o semi-urbanizados organizados en etapas, que forman el catálogo de ventas expuesto en las plataformas.
*   **Lot Onboarding (Alta de Lote):** Proceso administrativo de registrar un lote nuevo con sus datos comerciales y geoespaciales, previo a que esté disponible para separación o venta.
*   **Catastral Polygon (Polígono Catastral):** Conjunto de coordenadas georreferenciadas que delimitan la forma y ubicación exacta de un lote dentro del plano del proyecto.
*   **Catalog Publication (Publicación de Catálogo):** Acción que habilita un lote recién dado de alta para su lectura y disponibilidad comercial por parte del resto del ecosistema.
*   **Field Sales Agent (Agente Comercial de Campo):** Asesor encargado de la prospección, cotización y venta *in situ* de los lotes, operando principalmente desde la aplicación móvil.
*   **Prospect / Lead (Prospecto):** Cliente potencial interesado en adquirir uno o varios lotes, cuya información de contacto e interacciones son registradas para seguimiento comercial.
*   **Buyer / Investor (Comprador / Inversionista):** Cliente final o entidad jurídica que adquiere lotes y utiliza la plataforma web de autoservicio para gestionar sus contratos y finanzas.
*   **Reservation (Separación):** Acción comercial de bloquear temporalmente la disponibilidad de un lote en el sistema mediante un pago inicial, asegurando la intención de compra del cliente.
*   **Financing Simulation (Simulación de Financiamiento):** Cálculo algorítmico que proyecta el desglose de cuotas mensuales, plazos y tasas de interés para la adquisición a crédito de un lote.
*   **Payment Voucher (Voucher / Comprobante de Pago):** Evidencia física o digital de una transacción bancaria (transferencia o depósito) realizada por el cliente para separar o amortizar un lote.
*   **OCR Extraction (Extracción OCR):** Proceso automatizado mediante visión artificial (Reconocimiento Óptico de Caracteres) que lee y extrae datos críticos (monto, fecha, N° de operación) directamente de la fotografía de un voucher.
*   **Offline Mode (Modo Offline / Sin Conexión):** Capacidad operativa de la aplicación móvil que permite a los agentes continuar registrando prospectos y separaciones en zonas rurales o de expansión urbana sin acceso a internet.
*   **Synchronization (Sincronización):** Proceso bidireccional de transferencia, resolución de conflictos y consolidación de datos entre la base local del dispositivo móvil (SQLite) y el repositorio central en la nube.
*   **Digital Contract (Contrato Digital):** Documento legal de compra-venta generado dinámicamente inyectando las variables del cliente y del lote, disponible para previsualización y firma.
*   **Electronic Signature (Firma Electrónica):** Mecanismo de validación criptográfica con valor legal cualificado que permite a los clientes aceptar y firmar sus contratos de manera 100% digital, eliminando el papel.
*   **Digital Repository (Repositorio Digital):** Espacio centralizado y seguro en la nube (ej. un almacenamiento de objetos compatible con S3) donde se indexan, almacenan y vinculan todos los documentos, contratos y comprobantes de un expediente.
*   **Account Statement (Estado de Cuenta):** Panel financiero consolidado que muestra el histórico de recibos validados, el saldo deudor, las próximas fechas de vencimiento y el porcentaje de amortización de un cliente.
*   **Interactive Map (Mapa Interactivo / Plano Catastral):** Representación visual de polígonos vectoriales georreferenciados que permite a los usuarios ver la ubicación, dimensiones y estado en tiempo real (disponible, separado, vendido) de cada lote.
*   **Financial Reconciliation (Conciliación Financiera):** Proceso administrativo de *back-office* donde el equipo contable audita y valida que la información extraída del voucher coincida con los ingresos reales en las cuentas bancarias de la empresa.
*   **Dashboard (Panel de Control):** Interfaz visual consolidada que permite a los agentes ver sus comisiones, a los compradores ver su patrimonio y a los administradores evaluar el rendimiento general de ventas.

<a id="24-requirements-specification"></a>

## 2.4. Requirements specification

<a id="241-user-stories"></a>

### 2.4.1. User Stories

Las *User Stories* expresan los requisitos del producto a nivel funcional, desde la perspectiva del valor que recibe cada actor dentro del ecosistema multiplataforma de comercialización y gestión de lotes inmobiliarios. Los criterios de aceptación siguen estrictamente el formato Gherkin (Dado/Cuando/Entonces) y describen el comportamiento observable del sistema frente a múltiples escenarios, omitiendo detalles específicos de la interfaz de usuario o decisiones de implementación.

El detalle profundo de la arquitectura interna —protocolos, encriptación, estructuras de datos, integraciones de IA (OCR) y pasarelas de pago— se especifica de forma independiente mediante las *Technical Stories* y *Spikes*, dirigidas exclusivamente al equipo de desarrollo.

Para organizar el alcance del sistema, las historias se han clasificado en las siguientes seis épicas principales:

*   **EP-01 | Gestión Operativa In Situ :** Funcionalidades enfocadas en la labor de campo del Agente Comercial sin conexión, como catálogos, mapas y registro de clientes.
*   **EP-02 | Captura y Digitalización Documental :** Capacidades del motor OCR, manejo de cámara, compresión de imágenes y validación visual de vouchers.
*   **EP-03 | Exploración y Cotización Autónoma :** Módulos para que el Comprador filtre lotes, vea planos y simule financiamientos de forma independiente.
*   **EP-04 | Autoservicio y Control Financiero :** Gestión centralizada de contratos, estados de cuenta, constancias y alertas de pago para clientes.
*   **EP-05 | Technical & Spike Stories :** Requisitos técnicos del backend, integraciones, seguridad, endpoints y rendimiento dirigidos al equipo de desarrollo.
*   **EP-06 | Gestión de Catálogo Maestro :** Alta y publicación de proyectos y lotes por parte del área administrativa, origen del inventario que el resto del sistema consulta o cuyo estado modifica.

<!-- US-P01 -->
La [Tabla 2.3](#tabla-2-3) detalla la historia US-P01, «Landing Page informativa», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-3"></a>

**Tabla 2.3**

*US-P01: Landing Page informativa*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-P01</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Comprador e Inversionista</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-03</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Landing Page informativa</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Comprador e Inversionista, quiero acceder a una Landing Page informativa sobre InmoNode y los proyectos disponibles para conocer la propuesta de valor y las alternativas de cotización.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Visualización pública de la propuesta de valor.</i><br><br>
      <b>Dado que</b> un visitante no autenticado ingresa al dominio público de InmoNode,<br>
      <b>Cuando</b> el sistema carga la página principal,<br>
      <b>Entonces</b> muestra la propuesta de valor, un listado de proyectos inmobiliarios destacados y un llamado a la acción para explorar el catálogo o registrarse.<br><br>
      <i>Escenario 2: Redirección hacia la exploración del catálogo.</i><br><br>
      <b>Dado que</b> el visitante revisa un proyecto destacado en la Landing Page,<br>
      <b>Cuando</b> selecciona dicho proyecto o el botón de "Cotizar",<br>
      <b>Entonces</b> el sistema lo redirige al flujo de exploración del catálogo (US-15), solicitando el registro de cuenta (US-14) si aún no inició sesión.
  </td></tr>
</table>

<!-- US-01 -->
La [Tabla 2.4](#tabla-2-4) detalla la historia US-01, «Autenticación segura in situ», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-4"></a>

**Tabla 2.4**

*US-01: Autenticación segura in situ*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-01</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Agente Comercial de Campo</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-01</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Autenticación segura in situ</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Agente Comercial de Campo, quiero autenticar mi identidad en la aplicación móvil para acceder al portafolio de lotes asignados de manera segura.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Autenticación exitosa.</i><br><br>
      <b>Dado que</b> el agente comercial posee credenciales válidas,<br>
      <b>Cuando</b> el sistema recibe la solicitud de autenticación con conexión a internet,<br>
      <b>Entonces</b> el sistema valida las credenciales, otorga el token de acceso y permite la entrada al perfil.<br><br>
      <i>Escenario 2: Bloqueo por credenciales inválidas múltiples.</i><br><br>
      <b>Dado que</b> el agente comercial intenta iniciar sesión,<br>
      <b>Cuando</b> ingresa credenciales erróneas por quinta vez consecutiva,<br>
      <b>Entonces</b> el sistema bloquea temporalmente el acceso por 15 minutos y emite un registro de seguridad al backend.
  </td></tr>
</table>

<!-- US-02 -->
La [Tabla 2.5](#tabla-2-5) detalla la historia US-02, «Descarga de portafolio para inicio de jornada», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-5"></a>

**Tabla 2.5**

*US-02: Descarga de portafolio para inicio de jornada*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-02</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Agente Comercial de Campo</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-01</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Descarga de portafolio para inicio de jornada</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Agente Comercial de Campo, quiero descargar el catálogo actualizado de lotes al iniciar sesión para asegurar la disponibilidad de la información durante el trabajo en campo sin internet.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Sincronización inicial completa.</i><br><br>
      <b>Dado que</b> el agente inicia sesión exitosamente con conexión a la red,<br>
      <b>Cuando</b> el sistema despliega la vista principal,<br>
      <b>Entonces</b> descarga y almacena en la base de datos local (SQLite) el estado actual del catálogo de lotes.<br><br>
      <i>Escenario 2: Interrupción de descarga por fallo de red.</i><br><br>
      <b>Dado que</b> la descarga del portafolio está en proceso,<br>
      <b>Cuando</b> el dispositivo pierde abruptamente la conexión a internet,<br>
      <b>Entonces</b> el sistema cancela la operación parcial, mantiene la última versión estable conocida y alerta sobre la sincronización incompleta.
  </td></tr>
</table>

<!-- US-03 -->
La [Tabla 2.6](#tabla-2-6) detalla la historia US-03, «Detección automática de conectividad», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-6"></a>

**Tabla 2.6**

*US-03: Detección automática de conectividad*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-03</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Agente Comercial de Campo</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-01</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Detección automática de conectividad</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Agente Comercial de Campo, quiero que la aplicación detecte la pérdida de red para transicionar automáticamente al modo de trabajo offline sin interrumpir mi flujo.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Transición a modo offline.</i><br><br>
      <b>Dado que</b> el dispositivo móvil pierde el acceso a internet en zona de campo,<br>
      <b>Cuando</b> el listener de red del sistema detecta la ausencia de ping,<br>
      <b>Entonces</b> el sistema enruta todas las escrituras a la base local y expone un indicador visual de "Modo sin conexión".<br><br>
      <i>Escenario 2: Recuperación de estado online.</i><br><br>
      <b>Dado que</b> la aplicación opera en modo offline,<br>
      <b>Cuando</b> el dispositivo recupera acceso a una red estable,<br>
      <b>Entonces</b> el sistema remueve la alerta visual y reactiva las llamadas directas a la RESTful API.
  </td></tr>
</table>

<!-- US-04 -->
La [Tabla 2.7](#tabla-2-7) detalla la historia US-04, «Registro de prospectos offline», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-7"></a>

**Tabla 2.7**

*US-04: Registro de prospectos offline*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-04</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Agente Comercial de Campo</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-01</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Registro de prospectos offline</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Agente Comercial de Campo, quiero registrar la información de nuevos clientes potenciales sin conexión para no perder oportunidades comerciales en zonas remotas.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Guardado local exitoso.</i><br><br>
      <b>Dado que</b> la aplicación opera en modo offline,<br>
      <b>Cuando</b> el agente registra nombre, documento y teléfono de un prospecto,<br>
      <b>Entonces</b> el sistema guarda el registro en la base de datos local y lo añade a la cola de sincronización.<br><br>
      <i>Escenario 2: Rechazo por campos requeridos ausentes.</i><br><br>
      <b>Dado que</b> el agente intenta registrar un prospecto offline,<br>
      <b>Cuando</b> omite el ingreso del documento de identidad obligatorio,<br>
      <b>Entonces</b> el sistema impide el guardado y exige completar la información faltante.
  </td></tr>
</table>

<!-- US-05 -->
La [Tabla 2.8](#tabla-2-8) detalla la historia US-05, «Consulta del plano maestro catastral in situ», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-8"></a>

**Tabla 2.8**

*US-05: Consulta del plano maestro catastral in situ*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-05</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Agente Comercial de Campo</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-01</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Consulta del plano maestro catastral in situ</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Agente Comercial de Campo, quiero abrir el plano detallado de la etapa del proyecto para explicar colindancias y áreas verdes al prospecto.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Renderizado vectorial sin red.</i><br><br>
      <b>Dado que</b> el agente selecciona la vista del mapa general,<br>
      <b>Cuando</b> solicita su visualización,<br>
      <b>Entonces</b> el sistema lee los vectores geoespaciales almacenados en caché local y renderiza el polígono sin requerir carga externa.<br><br>
      <i>Escenario 2: Interacción espacial del lote.</i><br><br>
      <b>Dado que</b> el plano está renderizado,<br>
      <b>Cuando</b> el agente selecciona un lote específico en el mapa,<br>
      <b>Entonces</b> el sistema destaca el lote y expone en una superposición su área total y su estado (disponible/vendido).<br><br>
      <i>Escenario 3: Geometría catastral real.</i><br><br>
      <b>Dado que</b> los lotes de la etapa tienen registrado su polígono catastral (US-52),<br>
      <b>Cuando</b> el agente abre el plano,<br>
      <b>Entonces</b> el sistema dibuja cada lote con los vértices de su polígono, incluidas las formas irregulares, en lugar de una distribución rectangular estándar.
  </td></tr>
</table>

<!-- US-06 -->
La [Tabla 2.9](#tabla-2-9) detalla la historia US-06, «Registro de separación de lote offline con validación», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-9"></a>

**Tabla 2.9**

*US-06: Registro de separación de lote offline con validación*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-06</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Agente Comercial de Campo</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-01</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Registro de separación de lote offline con validación</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Agente Comercial de Campo, quiero registrar una separación de lote de forma local para asegurar la intención de compra del cliente en el terreno.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Separación temporal local.</i><br><br>
      <b>Dado que</b> el agente solicita la separación de un lote en modo offline,<br>
      <b>Cuando</b> procesa la reserva con los datos del prospecto,<br>
      <b>Entonces</b> el sistema marca el lote como "Separación pendiente" en la base local para prevenir dobles ventas desde el mismo dispositivo.<br><br>
      <i>Escenario 2: Lote no disponible en caché local.</i><br><br>
      <b>Dado que</b> el agente intenta separar un lote,<br>
      <b>Cuando</b> el estado del lote en la base local ya figura como "Separado" o "Vendido",<br>
      <b>Entonces</b> el sistema rechaza la transacción y alerta sobre la indisponibilidad del activo.
  </td></tr>
</table>

<!-- US-07 -->
La [Tabla 2.10](#tabla-2-10) detalla la historia US-07, «Captura fotográfica del voucher de pago», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-10"></a>

**Tabla 2.10**

*US-07: Captura fotográfica del voucher de pago*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-07</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Agente Comercial de Campo</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-02</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Captura fotográfica del voucher de pago</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Agente Comercial de Campo, quiero utilizar la cámara para capturar la imagen del voucher físico de separación y adjuntarlo al expediente.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Captura y vinculación.</i><br><br>
      <b>Dado que</b> el sistema activa el flujo de evidencia de pago,<br>
      <b>Cuando</b> el agente captura y confirma la fotografía del documento,<br>
      <b>Entonces</b> el sistema guarda la imagen en el almacenamiento local y la asocia mediante ID foráneo a la separación actual.<br><br>
      <i>Escenario 2: Rechazo por falta de permisos.</i><br><br>
      <b>Dado que</b> el agente inicia el módulo de captura,<br>
      <b>Cuando</b> el dispositivo no tiene otorgados los permisos de hardware para la cámara,<br>
      <b>Entonces</b> el sistema detiene el proceso y emite un diálogo nativo solicitando los permisos requeridos.
  </td></tr>
</table>

<!-- US-08 -->
La [Tabla 2.11](#tabla-2-11) detalla la historia US-08, «Compresión de imagen antes de sincronización», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-11"></a>

**Tabla 2.11**

*US-08: Compresión de imagen antes de sincronización*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-08</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Agente Comercial de Campo</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-02</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Compresión de imagen antes de sincronización</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Agente Comercial de Campo, quiero que la aplicación reduzca el tamaño de las fotografías para consumir menos ancho de banda de mis datos móviles al enviar vouchers.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Compresión exitosa dentro del límite.</i><br><br>
      <b>Dado que</b> existe una imagen original lista para sincronizar,<br>
      <b>Cuando</b> el agente recupera conexión a internet,<br>
      <b>Entonces</b> el sistema procesa el archivo reduciendo su peso por debajo de los 2MB garantizando la legibilidad antes de su transmisión a la nube.<br><br>
      <i>Escenario 2: Protección ante corrupción de imagen.</i><br><br>
      <b>Dado que</b> el sistema intenta comprimir el archivo,<br>
      <b>Cuando</b> el proceso falla y corrompe la salida resultante,<br>
      <b>Entonces</b> el sistema cancela la compresión, preserva la imagen original en el dispositivo y alerta sobre el fallo de preparación.
  </td></tr>
</table>

<!-- US-09 -->
La [Tabla 2.12](#tabla-2-12) detalla la historia US-09, «Extracción automatizada de datos mediante OCR», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-12"></a>

**Tabla 2.12**

*US-09: Extracción automatizada de datos mediante OCR*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-09</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Agente Comercial de Campo</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-02</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Extracción automatizada de datos mediante OCR</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Agente Comercial de Campo, quiero que el sistema extraiga el monto, fecha y código de operación del voucher fotográfico para evitar errores de digitación manual.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Extracción limpia de metadatos.</i><br><br>
      <b>Dado que</b> el agente acepta la fotografía capturada,<br>
      <b>Cuando</b> el motor nativo de reconocimiento óptico de caracteres (OCR) procesa la imagen,<br>
      <b>Entonces</b> identifica los patrones numéricos y rellena automáticamente los campos de Monto, Fecha y N° Operación en el formulario.<br><br>
      <i>Escenario 2: Imagen borrosa (Fallo de umbral).</i><br><br>
      <b>Dado que</b> el OCR analiza la fotografía,<br>
      <b>Cuando</b> el contraste del texto es inferior al 40% de legibilidad estructural,<br>
      <b>Entonces</b> el sistema interrumpe el procesamiento, notifica "Imagen ilegible" y exige capturar la foto nuevamente.
  </td></tr>
</table>

<!-- US-10 -->
La [Tabla 2.13](#tabla-2-13) detalla la historia US-10, «Corrección manual de datos del voucher (Fallback)», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-13"></a>

**Tabla 2.13**

*US-10: Corrección manual de datos del voucher (Fallback)*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-10</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Agente Comercial de Campo</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-02</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Corrección manual de datos del voucher (Fallback)</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Agente Comercial de Campo, quiero editar manualmente los datos pre-rellenados por el OCR en caso de que este haya cometido un error en la lectura de un número.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Sobrescritura manual permitida.</i><br><br>
      <b>Dado que</b> el OCR completó la extracción de datos y los expone en pantalla,<br>
      <b>Cuando</b> el agente detecta un dígito erróneo y lo modifica con el teclado del dispositivo,<br>
      <b>Entonces</b> el sistema acepta el cambio y prioriza la entrada humana para su guardado definitivo.<br><br>
      <i>Escenario 2: Auditoría de alteración manual.</i><br><br>
      <b>Dado que</b> el agente realiza una modificación manual sobre un campo pre-rellenado por OCR,<br>
      <b>Cuando</b> el sistema guarda la transacción,<br>
      <b>Entonces</b> adjunta un indicador lógico (flag = true) en el payload advirtiendo al back-office que los datos fueron alterados post-OCR.
  </td></tr>
</table>

<!-- US-11 -->
La [Tabla 2.14](#tabla-2-14) detalla la historia US-11, «Sincronización automática de registros pendientes», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-14"></a>

**Tabla 2.14**

*US-11: Sincronización automática de registros pendientes*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-11</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Agente Comercial de Campo</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-01</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Sincronización automática de registros pendientes</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Agente Comercial de Campo, quiero que los registros locales se envíen al servidor automáticamente al recuperar conexión para asegurar la venta sin intervención manual.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Ejecución en segundo plano exitosa.</i><br><br>
      <b>Dado que</b> el dispositivo recupera acceso a internet y existen datos locales pendientes,<br>
      <b>Cuando</b> el proceso de sincronización inicia automáticamente,<br>
      <b>Entonces</b> el sistema transfiere las transacciones al repositorio central y marca los registros locales como "Sincronizados".<br><br>
      <i>Escenario 2: Pausa por red inestable (Timeout).</i><br><br>
      <b>Dado que</b> la sincronización de un lote está en curso,<br>
      <b>Cuando</b> la latencia de red supera los 15 segundos (timeout),<br>
      <b>Entonces</b> el sistema pausa la transmisión, mantiene el registro como pendiente y programa un reintento automático.
  </td></tr>
</table>

<!-- US-12 -->
La [Tabla 2.15](#tabla-2-15) detalla la historia US-12, «Manejo de conflictos de concurrencia de lotes», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-15"></a>

**Tabla 2.15**

*US-12: Manejo de conflictos de concurrencia de lotes*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-12</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Agente Comercial de Campo</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-01</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Manejo de conflictos de concurrencia de lotes</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Agente Comercial de Campo, quiero ser notificado si un lote separado offline ya fue vendido por otro agente para reubicar al prospecto rápidamente.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Conflicto detectado en nube.</i><br><br>
      <b>Dado que</b> el sistema intenta sincronizar una separación offline,<br>
      <b>Cuando</b> el servidor central detecta que otro actor ya tomó el lote antes de la sincronización,<br>
      <b>Entonces</b> el sistema rechaza la sincronización, marca el lote local como no disponible (sin asumir una venta confirmada que el dispositivo no puede conocer) y genera una alerta de conflicto al agente.<br><br>
      <i>Escenario 2: Reasignación posterior a conflicto.</i><br><br>
      <b>Dado que</b> un agente recibe una alerta de conflicto de disponibilidad,<br>
      <b>Cuando</b> visualiza el registro rechazado,<br>
      <b>Entonces</b> el sistema retiene los datos del prospecto y permite asignarle un nuevo lote disponible sin necesidad de digitar nuevamente.
  </td></tr>
</table>

<!-- US-13 -->
La [Tabla 2.16](#tabla-2-16) detalla la historia US-13, «Visualización de borrador de contrato in situ», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-16"></a>

**Tabla 2.16**

*US-13: Visualización de borrador de contrato in situ*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-13</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Agente Comercial de Campo</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-01</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Visualización de borrador de contrato in situ</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Agente Comercial de Campo, quiero proyectar el contrato preliminar para que el cliente valide las cláusulas y montos antes de la firma oficial.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Renderizado local exitoso.</i><br><br>
      <b>Dado que</b> se completó el registro financiero y de contacto de forma local,<br>
      <b>Cuando</b> el agente solicita la previsualización del documento,<br>
      <b>Entonces</b> el sistema renderiza la plantilla PDF inyectando las variables almacenadas en el dispositivo móvil.<br><br>
      <i>Escenario 2: Bloqueo por falta de datos.</i><br><br>
      <b>Dado que</b> el agente solicita previsualizar el contrato preliminar,<br>
      <b>Cuando</b> existen variables críticas vacías (ej. Estado civil del prospecto),<br>
      <b>Entonces</b> el sistema detiene el renderizado e indica el campo específico que debe completarse.
  </td></tr>
</table>

<!-- US-14 -->
La [Tabla 2.17](#tabla-2-17) detalla la historia US-14, «Registro de cuenta de usuario web», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-17"></a>

**Tabla 2.17**

*US-14: Registro de cuenta de usuario web*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-14</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Comprador e Inversionista</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-03</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Registro de cuenta de usuario web</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Comprador e Inversionista, quiero crear una cuenta en la plataforma web para explorar proyectos, simular precios y gestionar mis adquisiciones inmobiliarias.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Creación de cuenta y validación.</i><br><br>
      <b>Dado que</b> el usuario proporciona información válida y un correo de contacto,<br>
      <b>Cuando</b> envía el formulario de registro web,<br>
      <b>Entonces</b> el sistema crea el perfil con estado "Inactivo" y envía un enlace de verificación de token único al correo indicado.<br><br>
      <i>Escenario 2: Correo electrónico ya registrado.</i><br><br>
      <b>Dado que</b> el usuario intenta registrarse,<br>
      <b>Cuando</b> ingresa un correo electrónico que ya existe en la base de datos,<br>
      <b>Entonces</b> el sistema rechaza el registro y sugiere derivar al flujo de recuperación de contraseña.
  </td></tr>
</table>

<!-- US-15 -->
La [Tabla 2.18](#tabla-2-18) detalla la historia US-15, «Exploración del catálogo de proyectos inmobiliarios», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-18"></a>

**Tabla 2.18**

*US-15: Exploración del catálogo de proyectos inmobiliarios*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-15</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Comprador e Inversionista</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-03</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Exploración del catálogo de proyectos inmobiliarios</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Comprador e Inversionista, quiero visualizar la lista de proyectos disponibles para evaluar opciones de compra según ubicación geográfica y precios base.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Visualización general activa.</i><br><br>
      <b>Dado que</b> el usuario autenticado accede al portal web,<br>
      <b>Cuando</b> el sistema recupera la base de datos comercial,<br>
      <b>Entonces</b> expone los proyectos activos con miniaturas representativas, rango de precios y porcentaje de disponibilidad.<br><br>
      <i>Escenario 2: Indicador de proyectos sin stock.</i><br><br>
      <b>Dado que</b> el usuario revisa el portafolio global,<br>
      <b>Cuando</b> un proyecto específico alcanza el 100% de lotes vendidos,<br>
      <b>Entonces</b> el sistema lo mantiene visible en el catálogo pero le superpone una etiqueta inactiva de "Vendido Totalmente" (Sold Out).
  </td></tr>
</table>

<!-- US-16 -->
La [Tabla 2.19](#tabla-2-19) detalla la historia US-16, «Filtrado interactivo de lotes en mapa», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-19"></a>

**Tabla 2.19**

*US-16: Filtrado interactivo de lotes en mapa*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-16</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Comprador e Inversionista</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-03</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Filtrado interactivo de lotes en mapa</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Comprador e Inversionista, quiero filtrar lotes específicos dentro de un proyecto por dimensiones, precio o ubicación para agilizar mi toma de decisiones.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Aplicación de filtros geométricos.</i><br><br>
      <b>Dado que</b> el sistema expone el mapa catastral del proyecto,<br>
      <b>Cuando</b> el usuario aplica un rango de metraje (ej. 120m2 a 150m2),<br>
      <b>Entonces</b> el sistema recalcula los polígonos y aísla visualmente únicamente los lotes que cumplen el parámetro.<br><br>
      <i>Escenario 2: Búsqueda sin resultados coincidentes.</i><br><br>
      <b>Dado que</b> el usuario manipula los controles de filtrado,<br>
      <b>Cuando</b> los parámetros ingresados no coinciden con ningún activo disponible,<br>
      <b>Entonces</b> el mapa muestra todos los lotes bloqueados (gris) y se despliega un mensaje indicando la ausencia de stock.
  </td></tr>
</table>

<!-- US-17 -->
La [Tabla 2.20](#tabla-2-20) detalla la historia US-17, «Simulación de financiamiento autónoma», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-20"></a>

**Tabla 2.20**

*US-17: Simulación de financiamiento autónoma*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-17</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Comprador e Inversionista</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-03</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Simulación de financiamiento autónoma</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Comprador e Inversionista, quiero simular cronogramas de pago en la web para analizar la viabilidad financiera de mi inversión sin necesidad de contactar a un agente.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Cálculo con tasa estándar.</i><br><br>
      <b>Dado que</b> el usuario selecciona un lote disponible,<br>
      <b>Cuando</b> ingresa el monto de cuota inicial y selecciona el plazo de meses,<br>
      <b>Entonces</b> el algoritmo del sistema calcula y genera un desglose proyectado de cuotas mensuales y tasas de interés aplicadas.<br><br>
      <i>Escenario 2: Validación de inicial mínima requerida.</i><br><br>
      <b>Dado que</b> el usuario intenta simular un financiamiento,<br>
      <b>Cuando</b> el monto de la cuota inicial ingresada es inferior al porcentaje mínimo estipulado por las reglas de negocio (ej. 20%),<br>
      <b>Entonces</b> el sistema rechaza el cálculo y requiere ajustar el monto ingresado al umbral mínimo.
  </td></tr>
</table>

<!-- US-18 -->
La [Tabla 2.21](#tabla-2-21) detalla la historia US-18, «Descarga de cotización de financiamiento PDF», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-21"></a>

**Tabla 2.21**

*US-18: Descarga de cotización de financiamiento PDF*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-18</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Comprador e Inversionista</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-03</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Descarga de cotización de financiamiento PDF</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Comprador e Inversionista, quiero descargar la simulación de financiamiento en formato PDF para mantener un registro documental de la evaluación.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Generación y exportación a PDF.</i><br><br>
      <b>Dado que</b> el sistema muestra el cronograma financiero en pantalla,<br>
      <b>Cuando</b> el usuario solicita la exportación documental,<br>
      <b>Entonces</b> el sistema compila y descarga un archivo PDF estructurado con la vigencia de la oferta, datos del lote y tabla de cuotas.<br><br>
      <i>Escenario 2: Prevención de manipulación de datos.</i><br><br>
      <b>Dado que</b> el sistema genera el archivo de exportación,<br>
      <b>Cuando</b> se compila el PDF,<br>
      <b>Entonces</b> el archivo generado se bloquea con permisos de solo lectura para evitar alteraciones por software externo.
  </td></tr>
</table>

<!-- US-19 -->
La [Tabla 2.22](#tabla-2-22) detalla la historia US-19, «Solicitud formal de separación de lote desde web», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-22"></a>

**Tabla 2.22**

*US-19: Solicitud formal de separación de lote desde web*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-19</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Comprador e Inversionista</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-03</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Solicitud formal de separación de lote desde web</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Comprador e Inversionista, quiero solicitar la separación de un lote directamente desde la web para asegurar su adquisición rápidamente y retirarlo del mercado.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Bloqueo de lote exitoso.</i><br><br>
      <b>Dado que</b> el lote está disponible y la simulación fue aprobada por el usuario,<br>
      <b>Cuando</b> envía la intención formal de reserva,<br>
      <b>Entonces</b> el sistema bloquea temporalmente el lote (1 hora), genera un identificador de transacción y habilita la pasarela de pago o carga de voucher.<br><br>
      <i>Escenario 2: Lote tomado por concurrencia.</i><br><br>
      <b>Dado que</b> el usuario intenta iniciar la separación de un lote,<br>
      <b>Cuando</b> el servidor verifica y constata que el lote fue bloqueado milisegundos antes por otro actor,<br>
      <b>Entonces</b> el sistema rechaza la solicitud, revierte el proceso y notifica al usuario que debe seleccionar un nuevo lote.<br><br>
      <i>Escenario 3: Datos del comprador en la primera separación.</i><br><br>
      <b>Dado que</b> el usuario todavía no tiene un perfil de comprador asociado a su cuenta,<br>
      <b>Cuando</b> envía su primera intención de reserva,<br>
      <b>Entonces</b> el sistema exige su documento (DNI/RUC), nombre completo, teléfono y una imagen de su documento de identidad antes de bloquear el lote, y los precarga en las separaciones siguientes.<br><br>
      <i>Escenario 4: Acciones al cerrar la simulación.</i><br><br>
      <b>Dado que</b> el comprador obtuvo el cronograma de cuotas de un lote disponible (US-17),<br>
      <b>Cuando</b> llega al final de la simulación,<br>
      <b>Entonces</b> el sistema muestra la acción principal «Separar lote», que inicia la solicitud con el lote y la simulación elegidos, y la acción secundaria «Descargar cronograma en PDF» (US-18).
  </td></tr>
</table>

<!-- US-20 -->
La [Tabla 2.23](#tabla-2-23) detalla la historia US-20, «Carga manual de comprobante de pago web», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-23"></a>

**Tabla 2.23**

*US-20: Carga manual de comprobante de pago web*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-20</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Comprador e Inversionista</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-04</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Carga manual de comprobante de pago web</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Comprador e Inversionista, quiero adjuntar el comprobante de transferencia bancaria en la web para validar mi proceso de separación si decido no usar la pasarela online.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Recepción de evidencia exitosa.</i><br><br>
      <b>Dado que</b> existe una reserva pendiente dentro del marco de tiempo permitido,<br>
      <b>Cuando</b> el usuario sube un archivo válido (JPEG o PDF) e ingresa el monto, la fecha y el número de operación de la transferencia,<br>
      <b>Entonces</b> el sistema lo almacena, cambia el estado del lote a "Esperando verificación financiera" y notifica al área administrativa.<br><br>
      <i>Escenario 2: Rechazo por archivo inválido.</i><br><br>
      <b>Dado que</b> el usuario intenta adjuntar el comprobante de pago,<br>
      <b>Cuando</b> el archivo supera el límite de 5MB o no cumple con las extensiones permitidas,<br>
      <b>Entonces</b> el sistema interrumpe la subida y arroja una alerta de formato no admitido.<br><br>
      <i>Escenario 3: Datos de la transferencia incompletos.</i><br><br>
      <b>Dado que</b> el usuario adjuntó un archivo válido,<br>
      <b>Cuando</b> deja vacío el monto, la fecha o el número de operación, o ingresa un monto no positivo o una fecha futura,<br>
      <b>Entonces</b> el sistema no envía el comprobante y señala el campo que debe corregir, porque el área administrativa necesita esos datos para contrastar la evidencia.
  </td></tr>
</table>

<!-- US-21 -->
La [Tabla 2.24](#tabla-2-24) detalla la historia US-21, «Visualización centralizada de contratos», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-24"></a>

**Tabla 2.24**

*US-21: Visualización centralizada de contratos*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-21</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Comprador e Inversionista</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-04</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Visualización centralizada de contratos</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Comprador e Inversionista, quiero visualizar mi contrato de compra-venta y sus anexos de forma digital para verificar las cláusulas legales antes de la firma.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Disponibilidad de documentos aprobados.</i><br><br>
      <b>Dado que</b> el equipo de back-office emite el contrato preliminar,<br>
      <b>Cuando</b> el usuario ingresa al módulo documental de su perfil web,<br>
      <b>Entonces</b> el sistema expone el archivo PDF para lectura directa y descarga segura.<br><br>
      <i>Escenario 2: Contrato aún no emitido.</i><br><br>
      <b>Dado que</b> la separación del lote fue pagada pero no ha sido auditada,<br>
      <b>Cuando</b> el usuario ingresa al módulo documental,<br>
      <b>Entonces</b> el sistema muestra un indicador visual de estado "Contrato en elaboración" e inhabilita el área de descarga.
  </td></tr>
</table>

<!-- US-22 -->
La [Tabla 2.25](#tabla-2-25) detalla la historia US-22, «Conformidad digital de términos contractuales», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-25"></a>

**Tabla 2.25**

*US-22: Conformidad digital de términos contractuales*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-22</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Comprador e Inversionista</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-04</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Conformidad digital de términos contractuales</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Comprador e Inversionista, quiero registrar mi conformidad preliminar con los términos del contrato en el portal web para agilizar el proceso administrativo de firmas.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Sello de tiempo de aceptación.</i><br><br>
      <b>Dado que</b> el sistema presenta el contrato legal digitalizado,<br>
      <b>Cuando</b> el usuario confirma la lectura mediante la acción designada (checkbox),<br>
      <b>Entonces</b> el sistema registra el timestamp de aceptación y notifica al área legal que el cliente está listo para la firma final.<br><br>
      <i>Escenario 2: Restricción de lectura previa.</i><br><br>
      <b>Dado que</b> el usuario ingresa a la vista del contrato,<br>
      <b>Cuando</b> intenta marcar la casilla de conformidad sin haber hecho scroll hasta el final del documento,<br>
      <b>Entonces</b> el sistema mantiene deshabilitado el control de aceptación obligando la navegación completa del documento.
  </td></tr>
</table>

<!-- US-23 -->
La [Tabla 2.26](#tabla-2-26) detalla la historia US-23, «Visualización del estado de cuenta consolidado», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-26"></a>

**Tabla 2.26**

*US-23: Visualización del estado de cuenta consolidado*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-23</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Comprador e Inversionista</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-04</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Visualización del estado de cuenta consolidado</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Comprador e Inversionista, quiero visualizar un resumen de mi estado de cuenta para monitorear el saldo pendiente y el avance de pagos de mi lote.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Cálculos de amortización al día.</i><br><br>
      <b>Dado que</b> el usuario accede al módulo financiero,<br>
      <b>Cuando</b> el sistema recupera la información transaccional,<br>
      <b>Entonces</b> despliega dinámicamente el monto total pagado, la deuda restante y un gráfico circular con el porcentaje de avance de pago.<br><br>
      <i>Escenario 2: Lote cancelado al 100%.</i><br><br>
      <b>Dado que</b> el usuario ha finalizado de pagar todas sus cuotas,<br>
      <b>Cuando</b> revisa su estado de cuenta,<br>
      <b>Entonces</b> el sistema expone un indicador de saldo "0.00", llena el gráfico al 100% y marca el estado de cuenta como "Liquidado" (la disponibilidad comercial del lote permanece en `SOLD`; la liquidación es un atributo del estado de cuenta, no del inventario).
  </td></tr>
</table>

<!-- US-24 -->
La [Tabla 2.27](#tabla-2-27) detalla la historia US-24, «Notificaciones de vencimiento de cuotas», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-27"></a>

**Tabla 2.27**

*US-24: Notificaciones de vencimiento de cuotas*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-24</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Comprador e Inversionista</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-04</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Notificaciones de vencimiento de cuotas</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Comprador e Inversionista, quiero recibir alertas automatizadas sobre mis próximas fechas de pago para evitar recargos por mora y mantener un historial financiero sano.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Alerta preventiva de vencimiento.</i><br><br>
      <b>Dado que</b> el cronograma proyecta un vencimiento en los próximos 5 días,<br>
      <b>Cuando</b> el proceso programado diario (cron job) se ejecuta,<br>
      <b>Entonces</b> el sistema emite una alerta destacada en el dashboard web y despacha un recordatorio vía correo electrónico.<br><br>
      <i>Escenario 2: Vencimiento expirado con mora.</i><br><br>
      <b>Dado que</b> la fecha de vencimiento superó el día actual sin registrarse el pago,<br>
      <b>Cuando</b> se actualiza el estado de cuenta,<br>
      <b>Entonces</b> el sistema clasifica la cuota como "Vencida" y expone visualmente el recargo o penalidad acumulada según la tasa configurada.
  </td></tr>
</table>

<!-- US-25 -->
La [Tabla 2.28](#tabla-2-28) detalla la historia US-25, «Historial de recibos financieros validados», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-28"></a>

**Tabla 2.28**

*US-25: Historial de recibos financieros validados*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-25</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Comprador e Inversionista</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-04</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Historial de recibos financieros validados</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Comprador e Inversionista, quiero acceder al repositorio histórico de vouchers que han sido verificados por administración como comprobante legal de mis aportes.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Acceso a repositorio de evidencias.</i><br><br>
      <b>Dado que</b> el equipo de back-office concilia un pago exitosamente,<br>
      <b>Cuando</b> el usuario navega a la sección de "Mis Pagos",<br>
      <b>Entonces</b> el sistema expone los comprobantes digitalizados con estado "Aprobado" y habilita su descarga en PDF/Imagen.<br><br>
      <i>Escenario 2: Comprobante rechazado u observado.</i><br><br>
      <b>Dado que</b> el equipo de back-office rechaza un comprobante (ej. ilegible o cuenta incorrecta),<br>
      <b>Cuando</b> el usuario ingresa al repositorio,<br>
      <b>Entonces</b> el sistema marca la evidencia como "Rechazada", expone el motivo administrativo y habilita un botón para cargar un nuevo voucher sustituto.
  </td></tr>
</table>

<!-- US-26 -->
La [Tabla 2.29](#tabla-2-29) detalla la historia US-26, «Generación del certificado de no adeudo», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-29"></a>

**Tabla 2.29**

*US-26: Generación del certificado de no adeudo*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-26</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Comprador e Inversionista</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-04</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Generación del certificado de no adeudo</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Comprador e Inversionista, quiero generar y descargar un documento de "No Adeudo" automático al finalizar mis cuotas para iniciar los trámites de escrituración notarial.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Emisión por cancelación total.</i><br><br>
      <b>Dado que</b> el algoritmo valida que la deuda total de capital e intereses vinculada al lote es cero,<br>
      <b>Cuando</b> el usuario solicita la constancia de cancelación,<br>
      <b>Entonces</b> el sistema compila el PDF dinámicamente y otorga acceso al certificado con la firma digital representativa.<br><br>
      <i>Escenario 2: Restricción por deuda residual.</i><br><br>
      <b>Dado que</b> el usuario solicita la emisión del certificado de no adeudo,<br>
      <b>Cuando</b> el sistema detecta que existe un saldo deudor (así sea mínimo, por comisiones o moras),<br>
      <b>Entonces</b> bloquea la generación del documento e indica al cliente el monto exacto faltante a cancelar.
  </td></tr>
</table>

<!-- US-27 -->
La [Tabla 2.30](#tabla-2-30) detalla la historia US-27, «Consolidación de múltiples activos (Dashboard)», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-30"></a>

**Tabla 2.30**

*US-27: Consolidación de múltiples activos (Dashboard)*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-27</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Comprador e Inversionista</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-04</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Consolidación de múltiples activos (Dashboard)</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Comprador e Inversionista, quiero que el sistema consolide todos mis lotes adquiridos en una sola vista panorámica para facilitar la gestión global de mi patrimonio.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Agrupación de portafolio patrimonial.</i><br><br>
      <b>Dado que</b> el usuario posee múltiples contratos activos bajo la misma identificación (DNI/RUC),<br>
      <b>Cuando</b> el sistema renderiza el panel de inicio,<br>
      <b>Entonces</b> agrupa la información financiera totalizando la inversión acumulada y la deuda global de todas las propiedades.<br><br>
      <i>Escenario 2: Desglose individual de activos.</i><br><br>
      <b>Dado que</b> el dashboard exhibe el consolidado patrimonial,<br>
      <b>Cuando</b> el usuario selecciona un lote específico del listado inferior,<br>
      <b>Entonces</b> el sistema aplica un filtro sobre la vista principal y refresca las métricas para mostrar únicamente el comportamiento de ese lote.
  </td></tr>
</table>

<!-- US-28 -->
La [Tabla 2.31](#tabla-2-31) detalla la historia US-28, «Designación de co-propietario o cónyuge», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-31"></a>

**Tabla 2.31**

*US-28: Designación de co-propietario o cónyuge*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-28</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Comprador e Inversionista</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Baja</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-04</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Designación de co-propietario o cónyuge</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Comprador e Inversionista, quiero añadir los datos de un co-titular en la plataforma web para que los contratos emitidos incluyan ambos sujetos jurídicos en la transacción.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Inclusión de co-titular.</i><br><br>
      <b>Dado que</b> el usuario gestiona su perfil antes de emitirse un contrato,<br>
      <b>Cuando</b> ingresa y asocia un documento de identidad válido de un tercero,<br>
      <b>Entonces</b> el sistema adjunta los datos del co-propietario como variable activa para la compilación legal.<br><br>
      <i>Escenario 2: Restricción de modificación post-firma.</i><br><br>
      <b>Dado que</b> el contrato ya fue generado y se encuentra en estado "Emitido" (existe un `Contract` para esa reserva),<br>
      <b>Cuando</b> el usuario intenta añadir o modificar un co-titular,<br>
      <b>Entonces</b> el sistema bloquea la acción y emite una alerta indicando que debe procesarse mediante una adenda legal a través de servicio al cliente.
  </td></tr>
</table>

<!-- US-29 -->
La [Tabla 2.32](#tabla-2-32) detalla la historia US-29, «Spike: Estrategia de encriptación de base de datos local SQLite», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-32"></a>

**Tabla 2.32**

*US-29: Spike: Estrategia de encriptación de base de datos local SQLite*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-29</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Spike: Estrategia de encriptación de base de datos local SQLite</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero investigar estrategias de cifrado (ej. SQLCipher) para asegurar que los datos financieros en los móviles offline estén protegidos ante robos o manipulación.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Benchmark de seguridad vs rendimiento.</i><br><br>
      <b>Dado que</b> el sistema almacena información crítica (datos de prospectos y transacciones),<br>
      <b>Cuando</b> el desarrollador analiza los mecanismos de cifrado AES-256 integrables,<br>
      <b>Entonces</b> establece un entorno de prueba y verifica que la encriptación no degrade el rendimiento de consulta en más de un 15% frente a bases sin cifrar.<br><br>
      <i>Escenario 2: Manejo seguro de llaves maestras.</i><br><br>
      <b>Dado que</b> se requiere desencriptar la base al abrir la App,<br>
      <b>Cuando</b> el desarrollador define la arquitectura criptográfica,<br>
      <b>Entonces</b> provee un esquema documentado sobre cómo almacenar el passkey en el KeyStore (Android) o Keychain (iOS) evitando que quede expuesto en el código fuente.
  </td></tr>
</table>

<!-- US-30 -->
La [Tabla 2.33](#tabla-2-33) detalla la historia US-30, «Spike: Evaluación de proveedores de firma electrónica cualificada», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-33"></a>

**Tabla 2.33**

*US-30: Spike: Evaluación de proveedores de firma electrónica cualificada*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-30</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Spike: Evaluación de proveedores de firma electrónica cualificada</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero investigar APIs de soluciones de firma electrónica con valor legal para integrarlas en el flujo web y erradicar el papeleo en los contratos inmobiliarios.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Informe técnico y viabilidad comercial.</i><br><br>
      <b>Dado que</b> el proyecto busca un entorno 100% libre de papel con validez legal peruana,<br>
      <b>Cuando</b> el desarrollador compara a los proveedores del mercado (ej. Firma Perú, DocuSign, TuFirma, DocuSeal),<br>
      <b>Entonces</b> entrega una matriz técnica comparativa con costos transaccionales, facilidad de integración vía API y recomendación arquitectónica de uso.<br><br>
      <i>Escenario 2: Diseño de Webhook para callbacks.</i><br><br>
      <b>Dado que</b> el proveedor de firmas enviará notificaciones asíncronas sobre el estado del documento,<br>
      <b>Cuando</b> el desarrollador prototipa la arquitectura,<br>
      <b>Entonces</b> diseña el esquema del endpoint de tipo Webhook en el backend capaz de recibir e interpretar los callbacks de "Firmado exitosamente" emitidos por el proveedor externo.
  </td></tr>
</table>

<!-- US-31 -->
La [Tabla 2.34](#tabla-2-34) detalla la historia US-31, «Implementación de seguridad JWT en la API RESTful», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-34"></a>

**Tabla 2.34**

*US-31: Implementación de seguridad JWT en la API RESTful*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-31</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Implementación de seguridad JWT en la API RESTful</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero implementar la validación de JSON Web Tokens (JWT) en los endpoints protegidos para garantizar que solo usuarios autenticados accedan a la información del sistema.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Rechazo de token inválido o expirado.</i><br><br>
      <b>Dado que</b> el desarrollador recibe una petición HTTP a un endpoint comercial,<br>
      <b>Cuando</b> el token en la cabecera "Authorization" es inválido o ha superado su fecha de expiración,<br>
      <b>Entonces</b> el sistema rechaza la solicitud devolviendo un código HTTP 401 Unauthorized sin procesar la lógica de negocio.<br><br>
      <i>Escenario 2: Extracción exitosa de contexto.</i><br><br>
      <b>Dado que</b> una petición ingresa con un token firmado correctamente,<br>
      <b>Cuando</b> el middleware de seguridad valida la firma criptográfica,<br>
      <b>Entonces</b> el sistema extrae los identificadores del usuario (claims) y los inyecta en el flujo de la petición para las consultas a la base de datos.
  </td></tr>
</table>

<!-- US-32 -->
La [Tabla 2.35](#tabla-2-35) detalla la historia US-32, «Desarrollo de API Endpoint para sincronización masiva (Bulk Upload)», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-35"></a>

**Tabla 2.35**

*US-32: Desarrollo de API Endpoint para sincronización masiva (Bulk Upload)*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-32</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Desarrollo de API Endpoint para sincronización masiva (Bulk Upload)</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero construir un endpoint capaz de recibir múltiples transacciones en un solo payload para que la aplicación móvil sincronice todos sus datos pendientes de un solo golpe.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Inserción de lote exitosa.</i><br><br>
      <b>Dado que</b> el endpoint recibe un arreglo JSON con 10 prospectos y 5 separaciones,<br>
      <b>Cuando</b> el backend procesa las transacciones y todas son válidas estructuralmente,<br>
      <b>Entonces</b> el sistema las guarda mediante una transacción de base de datos e informa HTTP 201 Created.<br><br>
      <i>Escenario 2: Integridad transaccional ante error (Rollback).</i><br><br>
      <b>Dado que</b> se procesa un arreglo de transacciones múltiples,<br>
      <b>Cuando</b> el elemento número 5 genera un error de llave foránea (ej. lote inexistente),<br>
      <b>Entonces</b> el sistema aborta toda la operación (Rollback), no guarda ningún elemento y retorna un HTTP 400 Bad Request detallando el índice problemático.
  </td></tr>
</table>

<!-- US-33 -->
La [Tabla 2.36](#tabla-2-36) detalla la historia US-33, «Integración de almacenamiento cloud para vouchers (compatible con S3)», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-36"></a>

**Tabla 2.36**

*US-33: Integración de almacenamiento cloud para vouchers (compatible con S3)*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-33</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Integración de almacenamiento cloud para vouchers (compatible con S3)</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero integrar el backend con un servicio de almacenamiento externo compatible con la API de S3 para descargar al servidor principal del peso de miles de fotos de comprobantes y PDFs.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Generación de URLs pre-firmadas.</i><br><br>
      <b>Dado que</b> un usuario o agente requiere subir un comprobante al sistema,<br>
      <b>Cuando</b> solicita la carga a través del endpoint de almacenamiento,<br>
      <b>Entonces</b> el sistema retorna una URL pre-firmada con un token temporal válido por 10 minutos para subir el archivo directamente al bucket externo.<br><br>
      <i>Escenario 2: Restricción de tamaño desde el origen.</i><br><br>
      <b>Dado que</b> se establece la conexión con el bucket,<br>
      <b>Cuando</b> un cliente intenta inyectar un archivo de 20MB a la URL pre-firmada,<br>
      <b>Entonces</b> el servicio cloud rechaza la carga basándose en la política estricta de tamaño máximo definida (ej. 5MB) en la firma.
  </td></tr>
</table>

<!-- US-34 -->
La [Tabla 2.37](#tabla-2-37) detalla la historia US-34, «Endpoint de monitoreo y Health Check», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-37"></a>

**Tabla 2.37**

*US-34: Endpoint de monitoreo y Health Check*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-34</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Endpoint de monitoreo y Health Check</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero crear una ruta de validación rápida `/health` para que los balanceadores de carga monitoreen si la API y sus conexiones a bases de datos están operativas.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Reporte de salud óptimo.</i><br><br>
      <b>Dado que</b> se realiza una petición GET a la ruta de salud,<br>
      <b>Cuando</b> el servidor responde y la base de datos devuelve un ping exitoso,<br>
      <b>Entonces</b> el sistema retorna un HTTP 200 OK estructurado en JSON con el estado de los servicios internos marcados como "UP".<br><br>
      <i>Escenario 2: Degradación de base de datos.</i><br><br>
      <b>Dado que</b> se consulta la ruta de salud,<br>
      <b>Cuando</b> el servidor principal no puede alcanzar el puerto de la base de datos (timeout),<br>
      <b>Entonces</b> el sistema retorna HTTP 503 Service Unavailable y expone un mensaje JSON indicando la desconexión del cluster principal.
  </td></tr>
</table>

<!-- US-35 -->
La [Tabla 2.38](#tabla-2-38) detalla la historia US-35, «Automatización de backups de base de datos», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-38"></a>

**Tabla 2.38**

*US-35: Automatización de backups de base de datos*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-35</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Automatización de backups de base de datos</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero programar volcados de la base de datos PostgreSQL diariamente para prevenir pérdidas masivas de información contractual o financiera ante fallos de hardware.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Volcado automático diario.</i><br><br>
      <b>Dado que</b> el reloj del servidor alcanza el horario de bajo tráfico (ej. 02:00 UTC),<br>
      <b>Cuando</b> el cronograma dispara la tarea (cron job),<br>
      <b>Entonces</b> el sistema ejecuta un volcado completo, lo comprime (GZIP) y lo envía automáticamente a una bóveda de almacenamiento externa.<br><br>
      <i>Escenario 2: Política de retención (Limpieza).</i><br><br>
      <b>Dado que</b> el sistema termina de subir un nuevo respaldo diario,<br>
      <b>Cuando</b> detecta copias que superan el límite máximo de retención configurado (ej. 7 días de antigüedad),<br>
      <b>Entonces</b> el script procede a borrar permanentemente el archivo más antiguo para evitar sobrecostos en almacenamiento.
  </td></tr>
</table>

<!-- US-36 -->
La [Tabla 2.39](#tabla-2-39) detalla la historia US-36, «Implementación de Rate Limiting en API», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-39"></a>

**Tabla 2.39**

*US-36: Implementación de Rate Limiting en API*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-36</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Implementación de Rate Limiting en API</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero limitar la cantidad de peticiones concurrentes por dirección IP para evitar ataques de denegación de servicio (DDoS) que tiren abajo la plataforma.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Bloqueo de tráfico malicioso.</i><br><br>
      <b>Dado que</b> una dirección IP emite más peticiones que el límite permitido en un minuto,<br>
      <b>Cuando</b> el middleware detecta el abuso,<br>
      <b>Entonces</b> devuelve un código HTTP 429 Too Many Requests para todas las consultas subsecuentes y congela la IP temporalmente.<br><br>
      <i>Escenario 2: Límite dinámico según criticidad.</i><br><br>
      <b>Dado que</b> existen rutas de distinto peso computacional,<br>
      <b>Cuando</b> se consulta una ruta de descarga de PDF frente a una consulta de listado,<br>
      <b>Entonces</b> el sistema aplica un límite más estricto a la ruta de PDF (ej. 10/min) que a la del catálogo (ej. 150/min).
  </td></tr>
</table>

<!-- US-37 -->
La [Tabla 2.40](#tabla-2-40) detalla la historia US-37, «Spike: Arquitectura de colas de mensajes (RabbitMQ)», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-40"></a>

**Tabla 2.40**

*US-37: Spike: Arquitectura de colas de mensajes (RabbitMQ)*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-37</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Spike: Arquitectura de colas de mensajes (RabbitMQ)</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero investigar la implementación de una cola de mensajes asíncrona para que la generación de contratos PDF no congele los servidores principales bajo estrés.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Documentación de tolerancia a fallos.</i><br><br>
      <b>Dado que</b> 50 clientes solicitan su contrato al mismo tiempo,<br>
      <b>Cuando</b> el desarrollador propone el uso de colas (message broker),<br>
      <b>Entonces</b> entrega un esquema técnico demostrando que las solicitudes se encolan y se procesan por hilos independientes devolviendo un 202 Accepted inmediato.<br><br>
      <i>Escenario 2: Manejo de errores en cola (Dead Letter Queue).</i><br><br>
      <b>Dado que</b> una solicitud encolada falla varias veces durante su ejecución,<br>
      <b>Cuando</b> el desarrollador documenta el modelo,<br>
      <b>Entonces</b> incluye el envío de ese mensaje erróneo a una "Dead Letter Queue" para evitar que bloquee todo el proceso y pueda ser auditado manualmente.
  </td></tr>
</table>

<!-- US-38 -->
La [Tabla 2.41](#tabla-2-41) detalla la historia US-38, «Configuración de CORS y cabeceras de seguridad», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-41"></a>

**Tabla 2.41**

*US-38: Configuración de CORS y cabeceras de seguridad*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-38</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Configuración de CORS y cabeceras de seguridad</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero configurar las políticas de Cross-Origin Resource Sharing (CORS) para evitar que orígenes web externos intenten consumir o modificar la información de nuestra API.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Petición desde dominio autorizado.</i><br><br>
      <b>Dado que</b> el backend recibe una petición HTTP OPTIONS (Preflight),<br>
      <b>Cuando</b> la cabecera Origin coincide con los dominios oficiales de la empresa inmobiliaria,<br>
      <b>Entonces</b> el servidor responde con HTTP 200 y habilita los métodos GET, POST, PUT, DELETE.<br><br>
      <i>Escenario 2: Rechazo de orígenes no registrados.</i><br><br>
      <b>Dado que</b> una plataforma externa (ej. script malicioso local) intenta acceder a los endpoints,<br>
      <b>Cuando</b> el servidor evalúa la cabecera Origin que no figura en la lista de permitidos,<br>
      <b>Entonces</b> deniega el acceso y el navegador del cliente lanza un error de política CORS.
  </td></tr>
</table>

<!-- US-39 -->
La [Tabla 2.42](#tabla-2-42) detalla la historia US-39, «Endpoint optimizado de polígonos GeoJSON», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-42"></a>

**Tabla 2.42**

*US-39: Endpoint optimizado de polígonos GeoJSON*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-39</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Endpoint optimizado de polígonos GeoJSON</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero diseñar un endpoint de mapas geográficos que utilice compresión para enviar las coordenadas de los lotes sin colapsar el ancho de banda del celular de los agentes.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Compresión GZIP activa.</i><br><br>
      <b>Dado que</b> un dispositivo solicita la carga del mapa maestro (miles de coordenadas),<br>
      <b>Cuando</b> el payload supera los 10KB de texto crudo,<br>
      <b>Entonces</b> el servidor aplica automáticamente compresión GZIP reduciendo el tamaño del cuerpo de la respuesta en al menos un 60% antes del envío de red.<br><br>
      <i>Escenario 2: Caché distribuido (ETag).</i><br><br>
      <b>Dado que</b> un agente solicita el mapa por segunda vez,<br>
      <b>Cuando</b> envía el identificador de caché (ETag) y el mapa no ha cambiado en base de datos,<br>
      <b>Entonces</b> el servidor responde con un HTTP 304 Not Modified, evitando enviar el cuerpo del mensaje para ahorrar recursos de datos.
  </td></tr>
</table>

<!-- US-40 -->
La [Tabla 2.43](#tabla-2-43) detalla la historia US-40, «Implementación de Logs Centralizados para Auditoría», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-43"></a>

**Tabla 2.43**

*US-40: Implementación de Logs Centralizados para Auditoría*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-40</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Implementación de Logs Centralizados para Auditoría</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero crear un middleware que intercepte y guarde las peticiones críticas del sistema (pagos, contratos) para que administración tenga evidencia inmutable en auditorías.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Registro inmutable de transacciones.</i><br><br>
      <b>Dado que</b> un usuario ejecuta una solicitud POST/PUT en el módulo financiero o de separación,<br>
      <b>Cuando</b> el servidor procesa la respuesta,<br>
      <b>Entonces</b> graba de forma asíncrona un archivo de log indexado con el método, IP, usuario, fecha y respuesta entregada.<br><br>
      <i>Escenario 2: Ofuscamiento de datos sensibles.</i><br><br>
      <b>Dado que</b> el sistema intercepta las peticiones para su guardado en texto plano,<br>
      <b>Cuando</b> encuentra propiedades en el JSON como contraseñas, tokens o números de tarjetas,<br>
      <b>Entonces</b> ofusca su contenido (ej. reemplazando por `****`) antes de guardar el registro en el historial.
  </td></tr>
</table>

<!-- US-41 -->
La [Tabla 2.44](#tabla-2-44) detalla la historia US-41, «Implementación de caché en memoria (Caffeine) para catálogo», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-44"></a>

**Tabla 2.44**

*US-41: Implementación de caché en memoria (Caffeine) para catálogo*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-41</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Implementación de caché en memoria (Caffeine) para catálogo</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero implementar un caché en memoria con Caffeine para cachear el catálogo maestro de lotes y reducir el consumo de recursos de la base de datos principal ante tráfico intenso.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Cache Hit exitoso.</i><br><br>
      <b>Dado que</b> un usuario consulta el catálogo web,<br>
      <b>Cuando</b> los datos ya existen en el caché en memoria,<br>
      <b>Entonces</b> el sistema retorna la respuesta directamente desde el caché (tiempo < 50ms) sin ejecutar la query SQL.<br><br>
      <i>Escenario 2: Invalidadación de caché por actualización (Cache Invalidation).</i><br><br>
      <b>Dado que</b> un lote es publicado, bloqueado, liberado por expiración, reservado o vendido,<br>
      <b>Cuando</b> la transacción se confirma en la base de datos principal,<br>
      <b>Entonces</b> el sistema purga automáticamente la clave correspondiente en el caché para forzar una lectura fresca en la siguiente consulta; además, cada clave expira por sí sola a los 5 minutos y la decisión de bloquear un lote nunca se toma con datos del caché.
  </td></tr>
</table>

<!-- US-42 -->
La [Tabla 2.45](#tabla-2-45) detalla la historia US-42, «Sincronización de estados en tiempo real (WebSockets)», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-45"></a>

**Tabla 2.45**

*US-42: Sincronización de estados en tiempo real (WebSockets)*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-42</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Sincronización de estados en tiempo real (WebSockets)</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero implementar conexiones WebSockets para notificar instantáneamente a los usuarios web cuando un lote cambia su estado de disponibilidad.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Emisión (Broadcast) de evento.</i><br><br>
      <b>Dado que</b> un usuario está observando el mapa de lotes activo,<br>
      <b>Cuando</b> otro comprador concreta una separación en el backend,<br>
      <b>Entonces</b> el servidor emite un evento WebSocket y el frontend del primer usuario actualiza el lote a "Separado" sin recargar la página.<br><br>
      <i>Escenario 2: Manejo de desconexiones (Heartbeat).</i><br><br>
      <b>Dado que</b> la conexión del cliente es intermitente,<br>
      <b>Cuando</b> el servidor deja de recibir el "ping" del cliente por 30 segundos,<br>
      <b>Entonces</b> cierra el socket de manera segura y libera el hilo de conexión en el servidor.
  </td></tr>
</table>

<!-- US-43 -->
La [Tabla 2.46](#tabla-2-46) detalla la historia US-43, «Control de versiones del esquema de base de datos», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-46"></a>

**Tabla 2.46**

*US-43: Control de versiones del esquema de base de datos*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-43</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Control de versiones del esquema de base de datos</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero integrar herramientas de migración (ej. Flyway o Liquibase) para mantener la consistencia en la estructura de la base de datos entre los entornos de desarrollo, pruebas y producción.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Ejecución de nueva migración.</i><br><br>
      <b>Dado que</b> se despliega una nueva versión de la API que incluye una nueva tabla,<br>
      <b>Cuando</b> la aplicación arranca en producción,<br>
      <b>Entonces</b> el sistema ejecuta automáticamente el script SQL de migración e inserta el registro en la tabla de control de versiones.<br><br>
      <i>Escenario 2: Protección contra migraciones alteradas.</i><br><br>
      <b>Dado que</b> un script histórico fue modificado accidentalmente,<br>
      <b>Cuando</b> la herramienta calcula el Checksum y no coincide con el almacenado,<br>
      <b>Entonces</b> el sistema detiene el arranque del servidor para evitar la corrupción del esquema.
  </td></tr>
</table>

<!-- US-44 -->
La [Tabla 2.47](#tabla-2-47) detalla la historia US-44, «Gestión centralizada de secretos y variables de entorno», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-47"></a>

**Tabla 2.47**

*US-44: Gestión centralizada de secretos y variables de entorno*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-44</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Gestión centralizada de secretos y variables de entorno</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero implementar un gestor seguro para no exponer las credenciales de base de datos ni tokens de pasarelas de pago en el código fuente del repositorio.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Inyección dinámica en Runtime.</i><br><br>
      <b>Dado que</b> el contenedor del servidor inicializa sus procesos,<br>
      <b>Cuando</b> requiere conectar con servicios externos (Supabase, Stripe),<br>
      <b>Entonces</b> extrae las llaves directamente del sistema de variables de entorno del host, sin referenciar archivos estáticos.<br><br>
      <i>Escenario 2: Protección contra fugas en Logs.</i><br><br>
      <b>Dado que</b> el sistema emite errores a la consola,<br>
      <b>Cuando</b> falla la conexión a la base de datos,<br>
      <b>Entonces</b> el logger ofusca automáticamente las contraseñas inyectadas impidiendo que queden impresas en los registros.
  </td></tr>
</table>

<!-- US-45 -->
La [Tabla 2.48](#tabla-2-48) detalla la historia US-45, «Generación asíncrona de documentos PDF», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-48"></a>

**Tabla 2.48**

*US-45: Generación asíncrona de documentos PDF*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-45</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Generación asíncrona de documentos PDF</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero desacoplar el renderizado HTML a PDF de la API mediante el broker de mensajes, para que este procesamiento pesado no afecte los tiempos de respuesta de la API principal.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Generación y almacenamiento asíncrono.</i><br><br>
      <b>Dado que</b> el backend recibe una petición para emitir un contrato de 10 páginas,<br>
      <b>Cuando</b> publica el pedido con el payload JSON en el broker de mensajes,<br>
      <b>Entonces</b> el servicio principal responde rápido con un estado "En proceso" y el consumidor de PDF sube el PDF al repositorio de archivos al terminar.<br><br>
      <i>Escenario 2: Timeout por plantilla corrupta.</i><br><br>
      <b>Dado que</b> el consumidor de PDF intenta renderizar la plantilla,<br>
      <b>Cuando</b> el proceso supera el límite de 30 segundos (loop infinito),<br>
      <b>Entonces</b> aborta la operación y envía una notificación de fallo crítico.
  </td></tr>
</table>

<!-- US-46 -->
La [Tabla 2.49](#tabla-2-49) detalla la historia US-46, «Paginación optimizada de registros financieros», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-49"></a>

**Tabla 2.49**

*US-46: Paginación optimizada de registros financieros*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-46</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Paginación optimizada de registros financieros</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero implementar paginación basada en cursor u offset en el listado de comprobantes para optimizar el consumo de memoria en la API y los clientes móviles.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Limitación por página.</i><br><br>
      <b>Dado que</b> un usuario posee un historial de 300 recibos,<br>
      <b>Cuando</b> solicita el endpoint GET con los parámetros `?limit=20&page=1`,<br>
      <b>Entonces</b> la base de datos transfiere exactamente 20 registros junto con el conteo total (Total-Count) en las cabeceras.<br><br>
      <i>Escenario 2: Protección de tamaño máximo.</i><br><br>
      <b>Dado que</b> el cliente solicita información,<br>
      <b>Cuando</b> inyecta el parámetro `?limit=5000` intentando causar un desbordamiento de memoria,<br>
      <b>Entonces</b> el servidor trunca el parámetro y devuelve únicamente el límite máximo seguro configurado (ej. 100 registros).
  </td></tr>
</table>

<!-- US-47 -->
La [Tabla 2.50](#tabla-2-50) detalla la historia US-47, «Spike: Precisión de librerías nativas OCR (Vision API)», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-50"></a>

**Tabla 2.50**

*US-47: Spike: Precisión de librerías nativas OCR (Vision API)*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-47</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Spike: Precisión de librerías nativas OCR (Vision API)</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero investigar y prototipar herramientas como Google ML Kit Vision para evaluar si la extracción offline de vouchers cumple con la precisión financiera requerida.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Prototipo y Benchmark funcional.</i><br><br>
      <b>Dado que</b> el equipo requiere extraer montos sin conexión a internet,<br>
      <b>Cuando</b> el desarrollador evalúa las librerías nativas,<br>
      <b>Entonces</b> entrega un documento con pruebas sobre 50 vouchers de muestra, confirmando una tasa de acierto (accuracy) superior al 85%.<br><br>
      <i>Escenario 2: Validación de hardware (Consumo de RAM).</i><br><br>
      <b>Dado que</b> el procesamiento de imágenes es pesado,<br>
      <b>Cuando</b> el prototipo se ejecuta en dispositivos de gama media-baja,<br>
      <b>Entonces</b> documenta si el proceso arroja errores de "Out Of Memory" (OOM) o se mantiene estable.
  </td></tr>
</table>

<!-- US-48 -->
La [Tabla 2.51](#tabla-2-51) detalla la historia US-48, «Spike: Integración de pasarela de pagos web (Stripe)», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-51"></a>

**Tabla 2.51**

*US-48: Spike: Integración de pasarela de pagos web (Stripe)*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-48</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Spike: Integración de pasarela de pagos web (Stripe)</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero investigar la API del procesador de pagos para documentar la arquitectura necesaria que permita el abono de cuotas con tarjeta de crédito/débito de manera segura.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Flujo de tokenización PCI-DSS.</i><br><br>
      <b>Dado que</b> se requiere alta seguridad en los cobros web,<br>
      <b>Cuando</b> el desarrollador evalúa el SDK web de la pasarela,<br>
      <b>Entonces</b> entrega un diagrama garantizando que los datos de la tarjeta viajan directamente del cliente al proveedor sin tocar nuestro backend (Tokenización).<br><br>
      <i>Escenario 2: Diseño del receptor de Webhooks.</i><br><br>
      <b>Dado que</b> el proveedor confirmará el cobro de forma asíncrona,<br>
      <b>Cuando</b> se presenta la arquitectura,<br>
      <b>Entonces</b> incluye el diseño del endpoint que recibirá e interpretará los eventos POST (Webhooks) de pago exitoso.
  </td></tr>
</table>

<!-- US-49 -->
La [Tabla 2.52](#tabla-2-52) detalla la historia US-49, «Generación automatizada de documentación de API (Swagger)», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-52"></a>

**Tabla 2.52**

*US-49: Generación automatizada de documentación de API (Swagger)*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-49</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Generación automatizada de documentación de API (Swagger)</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero integrar herramientas de especificación OpenAPI para generar documentación viva facilitando el consumo por parte del equipo Frontend y Mobile.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Autogeneración tras despliegue.</i><br><br>
      <b>Dado que</b> se añaden o modifican endpoints en el código backend,<br>
      <b>Cuando</b> el servidor compila y arranca en el entorno de desarrollo,<br>
      <b>Entonces</b> actualiza automáticamente la interfaz gráfica de Swagger UI en la ruta `/api-docs`.<br><br>
      <i>Escenario 2: Restricción de interfaz en producción.</i><br><br>
      <b>Dado que</b> se despliega la aplicación final para los clientes,<br>
      <b>Cuando</b> la variable de entorno indique "producción",<br>
      <b>Entonces</b> la ruta de documentación de Swagger UI quedará deshabilitada por motivos de seguridad.
  </td></tr>
</table>

<!-- US-50 -->
La [Tabla 2.53](#tabla-2-53) detalla la historia US-50, «Configuración del Pipeline de Integración Continua (CI/CD)», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-53"></a>

**Tabla 2.53**

*US-50: Configuración del Pipeline de Integración Continua (CI/CD)*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-50</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Configuración del Pipeline de Integración Continua (CI/CD)</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero configurar un pipeline de GitHub Actions automatizado para compilar código y ejecutar pruebas antes de mezclar a la rama principal.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Ejecución de Test Suite en PR.</i><br><br>
      <b>Dado que</b> un desarrollador abre un Pull Request hacia la rama `main`,<br>
      <b>Cuando</b> se dispara el evento en el repositorio remoto,<br>
      <b>Entonces</b> el servidor de CI instala dependencias y ejecuta toda la suite de pruebas unitarias automáticamente.<br><br>
      <i>Escenario 2: Prevención de código fallido.</i><br><br>
      <b>Dado que</b> el pipeline ejecuta la suite de pruebas,<br>
      <b>Cuando</b> uno o más tests unitarios fallan (código de salida != 0),<br>
      <b>Entonces</b> el flujo de CI se marca como rojo y el repositorio bloquea el botón de "Merge" hasta que el código sea arreglado.
  </td></tr>
</table>

<!-- US-51 -->
La [Tabla 2.54](#tabla-2-54) detalla la historia US-51, «Alta de proyecto inmobiliario», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-54"></a>

**Tabla 2.54**

*US-51: Alta de proyecto inmobiliario*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-51</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Administrador / Back-office de Catálogo</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-06</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Alta de proyecto inmobiliario</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Administrador / Back-office de Catálogo, quiero registrar un nuevo proyecto inmobiliario con su nombre, ubicación y etapas para habilitar la carga posterior de sus lotes.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Creación exitosa del proyecto.</i><br><br>
      <b>Dado que</b> el administrador completa el formulario de alta con nombre, ubicación y etapas válidas,<br>
      <b>Cuando</b> confirma el registro,<br>
      <b>Entonces</b> el sistema crea el proyecto en estado "Borrador" y lo habilita para la carga de lotes.<br><br>
      <i>Escenario 2: Rechazo por datos incompletos.</i><br><br>
      <b>Dado que</b> el administrador intenta registrar un proyecto,<br>
      <b>Cuando</b> omite un campo obligatorio (ej. ubicación),<br>
      <b>Entonces</b> el sistema rechaza el registro y señala el campo faltante.
  </td></tr>
</table>

<!-- US-52 -->
La [Tabla 2.55](#tabla-2-55) detalla la historia US-52, «Alta de lote con ficha técnica y polígono catastral», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-55"></a>

**Tabla 2.55**

*US-52: Alta de lote con ficha técnica y polígono catastral*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-52</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Administrador / Back-office de Catálogo</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-06</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Alta de lote con ficha técnica y polígono catastral</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Administrador / Back-office de Catálogo, quiero registrar un lote dentro de un proyecto con sus dimensiones, precio base y polígono catastral para disponer de su ficha técnica completa antes de publicarlo.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Registro de lote asociado a un proyecto existente.</i><br><br>
      <b>Dado que</b> el proyecto ya fue creado,<br>
      <b>Cuando</b> el administrador ingresa el código del lote, dimensiones, área, precio base y el polígono catastral,<br>
      <b>Entonces</b> el sistema guarda el lote en estado "No publicado" vinculado al proyecto.<br><br>
      <i>Escenario 2: Rechazo por polígono inválido.</i><br><br>
      <b>Dado que</b> el administrador carga el polígono del lote,<br>
      <b>Cuando</b> las coordenadas no forman una figura geométrica cerrada válida,<br>
      <b>Entonces</b> el sistema rechaza el guardado y solicita corregir el polígono.
  </td></tr>
</table>

<!-- US-53 -->
La [Tabla 2.56](#tabla-2-56) detalla la historia US-53, «Publicación de lote al catálogo», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-56"></a>

**Tabla 2.56**

*US-53: Publicación de lote al catálogo*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-53</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Administrador / Back-office de Catálogo</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-06</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Publicación de lote al catálogo</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Administrador / Back-office de Catálogo, quiero publicar un lote ya registrado para que quede disponible para separación en el resto del ecosistema.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Publicación exitosa.</i><br><br>
      <b>Dado que</b> el lote cuenta con polígono, precio base y proyecto asociado completos,<br>
      <b>Cuando</b> el administrador confirma la publicación,<br>
      <b>Entonces</b> el sistema cambia el estado del lote a "Publicado" y lo expone como disponible para separación.<br><br>
      <i>Escenario 2: Bloqueo por datos incompletos.</i><br><br>
      <b>Dado que</b> el administrador intenta publicar un lote,<br>
      <b>Cuando</b> falta el polígono catastral o el precio base,<br>
      <b>Entonces</b> el sistema impide la publicación e indica el dato faltante.
  </td></tr>
</table>

<!-- US-54 -->
La [Tabla 2.57](#tabla-2-57) detalla la historia US-54, «Verificación financiera de comprobantes de pago», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-57"></a>

**Tabla 2.57**

*US-54: Verificación financiera de comprobantes de pago*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-54</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Área administrativa o control financiero</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-04</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Verificación financiera de comprobantes de pago</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Área administrativa o control financiero, quiero revisar y aprobar o rechazar un comprobante de pago adjuntado por el comprador o sincronizado desde campo para habilitar la emisión del contrato o solicitar un comprobante sustituto.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Aprobación habilita el contrato.</i><br><br>
      <b>Dado que</b> existe un comprobante pendiente de revisión en la cola de verificación financiera,<br>
      <b>Cuando</b> el área administrativa contrasta el comprobante contra el monto y plazo esperados y lo aprueba con una nota de verificación,<br>
      <b>Entonces</b> el sistema aprueba el comprobante, mueve la separación a estado verificado y la habilita para la emisión del contrato.<br><br>
      <i>Escenario 2: Rechazo habilita el sustituto.</i><br><br>
      <b>Dado que</b> el área administrativa determina que el comprobante no corresponde al monto, la cuenta o el plazo esperado,<br>
      <b>Cuando</b> lo rechaza indicando el motivo,<br>
      <b>Entonces</b> el sistema mueve la separación a estado rechazado y habilita en pantalla el botón de sustituto para que el comprador o el agente de campo reenvíen una nueva evidencia (US-25) sin perder el historial de evidencias previas.
  </td></tr>
</table>

<!-- US-55 -->
La [Tabla 2.58](#tabla-2-58) detalla la historia US-55, «Integración de la pasarela de pagos para el cobro de cuotas», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-58"></a>

**Tabla 2.58**

*US-55: Integración de la pasarela de pagos para el cobro de cuotas*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-55</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Alta</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Integración de la pasarela de pagos para el cobro de cuotas</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero implementar el cobro de cuotas con la pasarela elegida en el spike (US-48), con confirmación por webhook, correlación e idempotencia, para que un pago solo se acredite una vez y únicamente cuando el proveedor lo confirma.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Acreditación por webhook confirmado.</i><br><br>
      <b>Dado que</b> el comprador inició el pago de una cuota y la pasarela aprobó el cobro,<br>
      <b>Cuando</b> el backend recibe el webhook, confirma el cobro consultándolo en la pasarela y el monto coincide con el de la cuota,<br>
      <b>Entonces</b> el sistema acredita la cuota una sola vez, registra el identificador de transacción del proveedor y actualiza el estado de cuenta.<br><br>
      <i>Escenario 2: Webhook repetido o inválido.</i><br><br>
      <b>Dado que</b> la pasarela reenvía la notificación de un cobro ya acreditado, o envía una notificación no auténtica o con monto distinto,<br>
      <b>Cuando</b> el backend la procesa,<br>
      <b>Entonces</b> no vuelve a acreditar el pago: responde con el pago ya registrado si es un reenvío, o registra el intento y lo descarta si es inválido.<br><br>
      <i>Escenario 3: Reintento del comprador.</i><br><br>
      <b>Dado que</b> el comprador pierde la respuesta al iniciar el pago,<br>
      <b>Cuando</b> reintenta con la misma clave de idempotencia,<br>
      <b>Entonces</b> el sistema devuelve el mismo cobro en curso en lugar de abrir otro.
  </td></tr>
</table>

<!-- US-56 -->
La [Tabla 2.59](#tabla-2-59) detalla la historia US-56, «Integración del proveedor de firma electrónica para contratos», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-59"></a>

**Tabla 2.59**

*US-56: Integración del proveedor de firma electrónica para contratos*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-56</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Developer</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-05</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Integración del proveedor de firma electrónica para contratos</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Developer, quiero implementar el envío de contratos al proveedor de firma elegido en el spike (US-30) y la recepción de su callback, con correlación y reintentos, para registrar la firma legal solo cuando el proveedor la confirma.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Firma confirmada por callback.</i><br><br>
      <b>Dado que</b> un contrato emitido fue enviado a firma con su identificador como referencia del documento,<br>
      <b>Cuando</b> el proveedor envía el callback de "Firmado exitosamente" con firma válida,<br>
      <b>Entonces</b> el sistema registra la firma legal en ese contrato, conserva el documento firmado y marca el lote como vendido.<br><br>
      <i>Escenario 2: Callback repetido o fallo de envío.</i><br><br>
      <b>Dado que</b> el proveedor reenvía un callback ya procesado, o el envío del contrato a firma falla por un error del proveedor,<br>
      <b>Cuando</b> el backend procesa el callback o el error,<br>
      <b>Entonces</b> no registra la firma dos veces y reintenta el envío fallido con espera creciente, alertando al back-office si se agotan los reintentos.
  </td></tr>
</table>

Las historias US-57, US-58 y US-59 se incorporaron después de la evaluación según heurísticas del Sprint 2 ([sección 4.3.3](Chapter-04.md#433-evaluaciones-según-heurísticas)) y atienden los problemas #1, #4 y #5, de severidad 2. Los problemas #2 y #3, de severidad 3, se atienden con los escenarios añadidos a US-19 y US-05.

<!-- US-57 -->
La [Tabla 2.60](#tabla-2-60) detalla la historia US-57, «Galería de fotografías del proyecto», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-60"></a>

**Tabla 2.60**

*US-57: Galería de fotografías del proyecto*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-57</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Comprador e Inversionista</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-03</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Galería de fotografías del proyecto</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Comprador e Inversionista, quiero ver fotografías y renders reales del proyecto en su ficha para evaluar el entorno de la urbanización con confianza antes de cotizar un lote.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Carga de imágenes en el back-office.</i><br><br>
      <b>Dado que</b> el administrador de catálogo edita un proyecto registrado,<br>
      <b>Cuando</b> adjunta fotografías o renders en formato JPG o PNG de hasta 5 MB cada uno,<br>
      <b>Entonces</b> el sistema almacena las imágenes en el almacenamiento de archivos (US-33), las asocia al proyecto y rechaza los archivos de otro formato o de mayor tamaño.<br><br>
      <i>Escenario 2: Ficha con fotografías.</i><br><br>
      <b>Dado que</b> el proyecto tiene imágenes cargadas,<br>
      <b>Cuando</b> el comprador abre la ficha del proyecto,<br>
      <b>Entonces</b> el sistema muestra en la cabecera una galería con esas imágenes en lugar del icono genérico.<br><br>
      <i>Escenario 3: Proyecto sin fotografías.</i><br><br>
      <b>Dado que</b> el proyecto todavía no tiene imágenes cargadas,<br>
      <b>Cuando</b> el comprador abre su ficha,<br>
      <b>Entonces</b> el sistema muestra una imagen de respaldo con el nombre y la ubicación del proyecto, sin espacios vacíos ni errores de carga.
  </td></tr>
</table>

<!-- US-58 -->
La [Tabla 2.61](#tabla-2-61) detalla la historia US-58, «Registro de condiciones de negociación especial», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-61"></a>

**Tabla 2.61**

*US-58: Registro de condiciones de negociación especial*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-58</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Agente Comercial de Campo</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-01</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Registro de condiciones de negociación especial</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Agente Comercial de Campo, quiero registrar en la separación los descuentos, bonos y condiciones especiales autorizados por la gerencia para que el expediente refleje lo pactado con el cliente.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Separación con condiciones especiales.</i><br><br>
      <b>Dado que</b> el agente registra una separación offline (US-06),<br>
      <b>Cuando</b> completa los campos opcionales de descuento autorizado, bono y observaciones de la negociación,<br>
      <b>Entonces</b> el sistema guarda esas condiciones con la separación, muestra el precio final resultante y las envía al servidor en la siguiente sincronización (US-11).<br><br>
      <i>Escenario 2: Descuento inválido.</i><br><br>
      <b>Dado que</b> el agente ingresa un descuento en la separación,<br>
      <b>Cuando</b> el monto es negativo o iguala o supera el precio del lote,<br>
      <b>Entonces</b> el sistema no guarda la separación y le indica el rango válido del descuento.
  </td></tr>
</table>

<!-- US-59 -->
La [Tabla 2.62](#tabla-2-62) detalla la historia US-59, «Captura del documento de identidad en la separación», con su prioridad, épica y criterios de aceptación.

<a id="tabla-2-62"></a>

**Tabla 2.62**

*US-59: Captura del documento de identidad en la separación*

<table style="width:100%; border-collapse: collapse; border: 1px solid black; margin-bottom: 20px; font-family: sans-serif;">
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center; width: 15%;">Story ID</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 35%;">User</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Priority</th><th style="border: 1px solid black; padding: 8px; text-align: center; width: 25%;">Epic</th></tr>
  <tr><td style="border: 1px solid black; padding: 8px; text-align: center;">US-59</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Agente Comercial de Campo</td><td style="border: 1px solid black; padding: 8px; text-align: center;">Media</td><td style="border: 1px solid black; padding: 8px; text-align: center;">EP-02</td></tr>
  <tr><th style="border: 1px solid black; padding: 8px; text-align: center;">Title</th><td colspan="3" style="border: 1px solid black; padding: 8px;">Captura del documento de identidad en la separación</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Description</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">Como Agente Comercial de Campo, quiero capturar con la cámara el documento de identidad del comprador al registrar la separación para completar su expediente digital desde el primer contacto.</td></tr>
  <tr><th colspan="4" style="border: 1px solid black; padding: 8px; text-align: center;">Acceptance Criteria</th></tr>
  <tr><td colspan="4" style="border: 1px solid black; padding: 8px;">
      <i>Escenario 1: Captura y vinculación del documento.</i><br><br>
      <b>Dado que</b> el agente registra una separación,<br>
      <b>Cuando</b> captura y confirma la fotografía del documento de identidad del comprador,<br>
      <b>Entonces</b> el sistema comprime la imagen (US-08), la guarda en el almacenamiento local asociada a la separación y la envía con el voucher en la siguiente sincronización (US-11).<br><br>
      <i>Escenario 2: Separación sin documento.</i><br><br>
      <b>Dado que</b> el comprador no tiene su documento de identidad a la mano,<br>
      <b>Cuando</b> el agente omite la captura,<br>
      <b>Entonces</b> el sistema registra la separación y marca su expediente como «Documento de identidad pendiente» hasta que se adjunte.
  </td></tr>
</table>

<a id="242-impact-mapping"></a>

### 2.4.2. Impact Mapping

El equipo elaboró el Impact Mapping en UXPressia a partir del Business Goal SMART: **"Reducir la fricción operativa en un 80% y eliminar por completo el uso de papel físico en el ciclo de comercialización y gestión de lotes inmobiliarios durante el primer año."** Este objetivo es específico (fricción operativa y uso de papel en el ciclo de comercialización), medible (80% de reducción), alcanzable mediante la digitalización del registro y los comprobantes, relevante para la problemática identificada en el 5W2H, y acotado en el tiempo (durante el primer año). A partir de este Business Goal se identificaron los dos User Persona previamente definidos como Actors, respondiendo a la pregunta ¿quiénes ayudarán a lograr la meta?, y para cada uno se definieron los Impacts (cómo debe cambiar su comportamiento), los Deliverables (qué construirá el negocio digital para provocar ese cambio) y los User Stories asociados.

### Impact Mapping: Agente Comercial de Campo

Para el Agente Comercial de Campo se identificaron dos Impacts. El primero, **garantizar el flujo de ventas in situ sin depender de la conectividad**, se traduce en los Deliverables de modo offline con base de datos local y caché del catálogo con planos interactivos, que dan origen a los User Stories de operar la aplicación sin conexión para registrar prospectos y separaciones, y de descargar el catálogo y el plano catastral para mostrarlo al cliente en campo sin consumir datos móviles. El segundo, **erradicar los errores humanos y la pérdida de comprobantes de pago físicos**, se traduce en los Deliverables de un motor de captura fotográfica con extracción OCR y una cola de sincronización segura en segundo plano, que dan origen a los User Stories de capturar y extraer automáticamente la información del voucher para agilizar la captura financiera, y de sincronizar automáticamente los vouchers capturados al recuperar señal para que el área de contabilidad reciba las evidencias sin extravíos.

La [Figura 2.19](#figura-2-19) presenta el Impact Mapping del agente comercial de campo.

<a id="figura-2-19"></a>

**Figura 2.19**

*Impact Mapping del agente comercial de campo*

![ImpactMappingAgenteComercialdeCampo.png](../assets/cap2/ImpactMappingAgenteComercialdeCampo.png)

### Impact Mapping: Comprador e Inversionista

Para el Comprador e Inversionista se identificaron otros dos Impacts. El primero, **otorgar total autonomía para cotizar y separar lotes**, se traduce en los Deliverables de un simulador interactivo de financiamiento y un módulo web de reserva con carga de vouchers, que dan origen a los User Stories de filtrar lotes en un mapa interactivo y simular su propio financiamiento sin intermediarios, y de solicitar la separación de un lote adjuntando el comprobante digitalmente desde el portal. El segundo, **generar transparencia y seguridad legal sobre su inversión**, se traduce en los Deliverables de un dashboard de estado de cuenta consolidado y un repositorio documental con firma electrónica, que dan origen a los User Stories de visualizar el estado de cuenta con cuotas pagadas y pendientes, y de acceder a un repositorio digital con sus contratos y constancias de no adeudo para tener seguridad jurídica sobre su lote.

La [Figura 2.20](#figura-2-20) presenta el Impact Mapping del comprador e inversionista.

<a id="figura-2-20"></a>

**Figura 2.20**

*Impact Mapping del comprador e inversionista*

![ImpactMappingCompradoreInversionista.png](../assets/cap2/ImpactMappingCompradoreInversionista.png)

<a id="243-product-backlog"></a>

### 2.4.3. Product Backlog
El Product Backlog traduce las necesidades de agentes comerciales de campo y compradores e inversionistas en una lista de trabajo ordenada por valor para el negocio. En el caso de InmoNode, el mayor valor se concentra inicialmente en reducir la pérdida de oportunidades comerciales y la dependencia del papel durante la prospección, separación de lotes y captura de comprobantes en zonas con conectividad limitada.
El orden propuesto no corresponde a una secuencia técnica de implementación. Se priorizan primero las capacidades que permiten mostrar la propuesta de valor, capturar información comercial relevante, proteger la disponibilidad del lote y conservar evidencia documental.

La [Tabla 2.63](#tabla-2-63) permite relacionar las historias priorizadas con el alcance del producto.

<a id="tabla-2-63"></a>

**Tabla 2.63**

*Product Backlog*

| Orden | User Story ID | Título | User Story | Story Points (1 / 2 / 3 / 5 / 8) | Sprint |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | US-51 | Alta de proyecto inmobiliario | Como Administrador / Back-office de Catálogo, quiero registrar un nuevo proyecto inmobiliario con su nombre, ubicación y etapas para habilitar la carga posterior de sus lotes. | 3 | Sprint 1 y 2 |
| 2 | US-52 | Alta de lote con ficha técnica y polígono catastral | Como Administrador / Back-office de Catálogo, quiero registrar un lote dentro de un proyecto con sus dimensiones, precio base y polígono catastral para disponer de su ficha técnica completa antes de publicarlo. | 5 | Sprint 1 y 2 |
| 3 | US-53 | Publicación de lote al catálogo | Como Administrador / Back-office de Catálogo, quiero publicar un lote ya registrado para que quede disponible para separación en el resto del ecosistema. | 2 | Sprint 1 y 2 |
| 4 | US-P01 | Landing Page informativa | Como Comprador e Inversionista, quiero acceder a una Landing Page informativa sobre InmoNode y los proyectos disponibles para conocer la propuesta de valor y las alternativas de cotización. | 3 | Sprint 1 |
| 5 | US-15 | Explorar proyectos inmobiliarios | Como Comprador e Inversionista, quiero visualizar la lista de proyectos disponibles para evaluar opciones de compra según ubicación geográfica y precios base. | 3 | Sprint 1 y 2 |
| 6 | US-04 | Registrar prospectos offline | Como Agente Comercial de Campo, quiero registrar la información de nuevos clientes potenciales sin conexión para no perder oportunidades comerciales en zonas remotas. | 5 | Sprint 1 |
| 7 | US-05 | Consultar plano del proyecto | Como Agente Comercial de Campo, quiero abrir el plano detallado de la etapa del proyecto para explicar colindancias y áreas verdes al prospecto. | 5 | Sprint 3 |
| 8 | US-06 | Registrar separación offline | Como Agente Comercial de Campo, quiero registrar una separación de lote de forma local para asegurar la intención de compra del cliente en el terreno. | 8 | Sprint 3 |
| 9 | US-07 | Capturar voucher de separación | Como Agente Comercial de Campo, quiero utilizar la cámara para capturar la imagen del voucher físico de separación y adjuntarlo al expediente. | 5 | Sprint 3 |
| 10 | US-09 | Extraer datos del voucher | Como Agente Comercial de Campo, quiero que el sistema extraiga el monto, fecha y código de operación del voucher fotográfico para evitar errores de digitación manual. | 8 | Sprint 3 |
| 11 | US-10 | Corregir datos extraídos | Como Agente Comercial de Campo, quiero editar manualmente los datos pre-rellenados por el OCR en caso de que este haya cometido un error en la lectura de un número. | 3 | Sprint 3 |
| 12 | US-11 | Sincronizar registros pendientes | Como Agente Comercial de Campo, quiero que los registros locales se envíen al servidor automáticamente al recuperar conexión para asegurar la venta sin intervención manual. | 8 | Sprint 3 |
| 13 | US-12 | Resolver conflictos de disponibilidad | Como Agente Comercial de Campo, quiero ser notificado si un lote separado offline ya fue vendido por otro agente para reubicar al prospecto rápidamente. | 8 | Sprint 3 |
| 14 | US-58 | Registrar condiciones de negociación | Como Agente Comercial de Campo, quiero registrar en la separación los descuentos, bonos y condiciones especiales autorizados por la gerencia para que el expediente refleje lo pactado con el cliente. | 3 | Sprint 3 |
| 15 | US-59 | Capturar documento de identidad | Como Agente Comercial de Campo, quiero capturar con la cámara el documento de identidad del comprador al registrar la separación para completar su expediente digital desde el primer contacto. | 3 | Sprint 3 |
| 16 | US-17 | Simular financiamiento | Como Comprador e Inversionista, quiero simular cronogramas de pago en la web para analizar la viabilidad financiera de mi inversión sin necesidad de contactar a un agente. | 5 | Sprint 2 |
| 17 | US-19 | Solicitar separación web | Como Comprador e Inversionista, quiero solicitar la separación de un lote directamente desde la web para asegurar su adquisición rápidamente y retirarlo del mercado. | 8 | Sprint 3 |
| 18 | US-20 | Adjuntar comprobante web | Como Comprador e Inversionista, quiero adjuntar el comprobante de transferencia bancaria en la web para validar mi proceso de separación si decido no usar la pasarela online. | 5 | Sprint 3 |
| 19 | US-21 | Consultar contratos digitales | Como Comprador e Inversionista, quiero visualizar mi contrato de compra-venta y sus anexos de forma digital para verificar las cláusulas legales antes de la firma. | 5 | Sprint 3 |
| 20 | US-23 | Consultar estado de cuenta | Como Comprador e Inversionista, quiero visualizar un resumen de mi estado de cuenta para monitorear el saldo pendiente y el avance de pagos de mi lote. | 5 | Sprint 3 |
| 21 | US-24 | Recibir alertas de cuotas | Como Comprador e Inversionista, quiero recibir alertas automatizadas sobre mis próximas fechas de pago para evitar recargos por mora y mantener un historial financiero sano. | 5 | Sprint 3 |
| 22 | US-13 | Previsualizar contrato preliminar | Como Agente Comercial de Campo, quiero proyectar el contrato preliminar para que el cliente valide las cláusulas y montos antes de la firma oficial. | 5 | Sprint 3 |
| 23 | US-16 | Filtrar lotes en mapa | Como Comprador e Inversionista, quiero filtrar lotes específicos dentro de un proyecto por dimensiones, precio o ubicación para agilizar mi toma de decisiones. | 5 | Sprint 3 |
| 24 | US-57 | Ver fotografías del proyecto | Como Comprador e Inversionista, quiero ver fotografías y renders reales del proyecto en su ficha para evaluar el entorno de la urbanización con confianza antes de cotizar un lote. | 5 | Sprint 3 |
| 25 | US-18 | Descargar cotización | Como Comprador e Inversionista, quiero descargar la simulación de financiamiento en formato PDF para mantener un registro documental de la evaluación. | 3 | Sprint 3 |
| 26 | US-22 | Registrar conformidad contractual | Como Comprador e Inversionista, quiero registrar mi conformidad preliminar con los términos del contrato en el portal web para agilizar el proceso administrativo de firmas. | 3 | Sprint 3 |
| 27 | US-03 | Detectar conectividad | Como Agente Comercial de Campo, quiero que la aplicación detecte la pérdida de red para transicionar automáticamente al modo de trabajo offline sin interrumpir mi flujo. | 5 | Sprint 3 |
| 28 | US-02 | Descargar portafolio | Como Agente Comercial de Campo, quiero descargar el catálogo actualizado de lotes al iniciar sesión para asegurar la disponibilidad de la información durante el trabajo en campo sin internet. | 5 | Sprint 1 |
| 29 | US-08 | Comprimir imágenes | Como Agente Comercial de Campo, quiero que la aplicación reduzca el tamaño de las fotografías para consumir menos ancho de banda de mis datos móviles al enviar vouchers. | 3 | Sprint 3 |
| 30 | US-14 | Crear cuenta web | Como Comprador e Inversionista, quiero crear una cuenta en la plataforma web para explorar proyectos, simular precios y gestionar mis adquisiciones inmobiliarias. | 5 | Sprint 2 |
| 31 | US-01 | Autenticar acceso in situ | Como Agente Comercial de Campo, quiero autenticar mi identidad en la aplicación móvil para acceder al portafolio de lotes asignados de manera segura. | 5 | Sprint 1 |
| 32 | US-25 | Historial de recibos financieros validados | Como Comprador e Inversionista, quiero acceder al repositorio histórico de vouchers que han sido verificados por administración como comprobante legal de mis aportes. | 3 | Sprint 3 |
| 33 | US-26 | Generación del certificado de no adeudo | Como Comprador e Inversionista, quiero generar y descargar un documento de "No Adeudo" automático al finalizar mis cuotas para iniciar los trámites de escrituración notarial. | 5 | Sprint 3 |
| 34 | US-27 | Consolidación de múltiples activos (Dashboard) | Como Comprador e Inversionista, quiero que el sistema consolide todos mis lotes adquiridos en una sola vista panorámica para facilitar la gestión global de mi patrimonio. | 5 | Sprint 3 |
| 35 | US-28 | Designación de co-propietario o cónyuge | Como Comprador e Inversionista, quiero añadir los datos de un co-titular en la plataforma web para que los contratos emitidos incluyan ambos sujetos jurídicos en la transacción. | 3 | Sprint 3 |
| 36 | US-29 | Spike: Estrategia de encriptación de base de datos local SQLite | Como Developer, quiero investigar estrategias de cifrado (ej. SQLCipher) para asegurar que los datos financieros en los móviles offline estén protegidos ante robos o manipulación. | 5 | Sprint 3 |
| 37 | US-31 | Implementación de seguridad JWT en la API RESTful | Como Developer, quiero implementar la validación de JSON Web Tokens (JWT) en los endpoints protegidos para garantizar que solo usuarios autenticados accedan a la información del sistema. | 5 | Sprint 1 |
| 38 | US-34 | Endpoint de monitoreo y Health Check | Como Developer, quiero crear una ruta de validación rápida `/health` para que los balanceadores de carga monitoreen si la API y sus conexiones a bases de datos están operativas. | 2 | Sprint 1 |
| 39 | US-35 | Automatización de backups de base de datos | Como Developer, quiero programar volcados de la base de datos PostgreSQL diariamente para prevenir pérdidas masivas de información contractual o financiera ante fallos de hardware. | 3 | Sprint 1 |
| 40 | US-36 | Implementación de Rate Limiting en API | Como Developer, quiero limitar la cantidad de peticiones concurrentes por dirección IP para evitar ataques de denegación de servicio (DDoS) que tiren abajo la plataforma. | 3 | Sprint 1 |
| 41 | US-38 | Configuración de CORS y cabeceras de seguridad | Como Developer, quiero configurar las políticas de Cross-Origin Resource Sharing (CORS) para evitar que orígenes web externos intenten consumir o modificar la información de nuestra API. | 2 | Sprint 1 |
| 42 | US-40 | Implementación de Logs Centralizados para Auditoría | Como Developer, quiero crear un middleware que intercepte y guarde las peticiones críticas del sistema (pagos, contratos) para que administración tenga evidencia inmutable en auditorías. | 5 | Sprint 1 |
| 43 | US-43 | Control de versiones del esquema de base de datos | Como Developer, quiero integrar herramientas de migración (ej. Flyway o Liquibase) para mantener la consistencia en la estructura de la base de datos entre los entornos de desarrollo, pruebas y producción. | 3 | Sprint 1 |
| 44 | US-44 | Gestión centralizada de secretos y variables de entorno | Como Developer, quiero implementar un gestor seguro para no exponer las credenciales de base de datos ni tokens de pasarelas de pago en el código fuente del repositorio. | 3 | Sprint 1 |
| 45 | US-49 | Generación automatizada de documentación de API (Swagger) | Como Developer, quiero integrar herramientas de especificación OpenAPI para generar documentación viva facilitando el consumo por parte del equipo Frontend y Mobile. | 2 | Sprint 1 |
| 46 | US-50 | Configuración del Pipeline de Integración Continua (CI/CD) | Como Developer, quiero configurar un pipeline de GitHub Actions automatizado para compilar código y ejecutar pruebas antes de mezclar a la rama principal. | 5 | Sprint 1 |
| 47 | US-39 | Endpoint optimizado de polígonos GeoJSON | Como Developer, quiero diseñar un endpoint de mapas geográficos que utilice compresión para enviar las coordenadas de los lotes sin colapsar el ancho de banda del celular de los agentes. | 5 | Sprint 1 |
| 48 | US-41 | Implementación de caché en memoria (Caffeine) para catálogo | Como Developer, quiero implementar un caché en memoria con Caffeine para cachear el catálogo maestro de lotes y reducir el consumo de recursos de la base de datos principal ante tráfico intenso. | 5 | Sprint 1 |
| 49 | US-32 | Desarrollo de API Endpoint para sincronización masiva (Bulk Upload) | Como Developer, quiero construir un endpoint capaz de recibir múltiples transacciones en un solo payload para que la aplicación móvil sincronice todos sus datos pendientes de un solo golpe. | 8 | Sprint 1 |
| 50 | US-33 | Integración de almacenamiento cloud para vouchers (compatible con S3) | Como Developer, quiero integrar el backend con un servicio de almacenamiento externo compatible con la API de S3 para descargar al servidor principal del peso de miles de fotos de comprobantes y PDFs. | 5 | Sprint 1 |
| 51 | US-47 | Spike: Precisión de librerías nativas OCR (Vision API) | Como Developer, quiero investigar y prototipar herramientas como Google ML Kit Vision para evaluar si la extracción offline de vouchers cumple con la precisión financiera requerida. | 8 | Sprint 1 |
| 52 | US-30 | Spike: Evaluación de proveedores de firma electrónica cualificada | Como Developer, quiero investigar APIs de soluciones de firma electrónica con valor legal para integrarlas en el flujo web y erradicar el papeleo en los contratos inmobiliarios. | 5 | Sprint 3 |
| 53 | US-37 | Spike: Arquitectura de colas de mensajes (RabbitMQ) | Como Developer, quiero investigar la implementación de una cola de mensajes asíncrona para que la generación de contratos PDF no congele los servidores principales bajo estrés. | 5 | Sprint 3 |
| 54 | US-45 | Generación asíncrona de documentos PDF | Como Developer, quiero desacoplar el renderizado HTML a PDF de la API mediante el broker de mensajes, para que este procesamiento pesado no afecte los tiempos de respuesta de la API principal. | 8 | Sprint 3 |
| 55 | US-42 | Sincronización de estados en tiempo real (WebSockets) | Como Developer, quiero implementar conexiones WebSockets para notificar instantáneamente a los usuarios web cuando un lote cambia su estado de disponibilidad. | 8 | Sprint 3 |
| 56 | US-46 | Paginación optimizada de registros financieros | Como Developer, quiero implementar paginación basada en cursor u offset en el listado de comprobantes para optimizar el consumo de memoria en la API y los clientes móviles. | 3 | Sprint 3 |
| 57 | US-48 | Spike: Integración de pasarela de pagos web (Stripe) | Como Developer, quiero investigar la API del procesador de pagos para documentar la arquitectura necesaria que permita el abono de cuotas con tarjeta de crédito/débito de manera segura. | 5 | Sprint 3 |
| 58 | US-54 | Verificación financiera de comprobantes de pago | Como Área administrativa o control financiero, quiero revisar y aprobar o rechazar un comprobante de pago adjuntado por el comprador o sincronizado desde campo para habilitar la emisión del contrato o solicitar un comprobante sustituto. | 5 | Sprint 3 |
| 59 | US-55 | Integración de la pasarela de pagos para el cobro de cuotas | Como Developer, quiero implementar el cobro de cuotas con la pasarela elegida en el spike (US-48), con confirmación por webhook, correlación e idempotencia, para que un pago solo se acredite una vez y únicamente cuando el proveedor lo confirma. | 8 | Sprint 3 |
| 60 | US-56 | Integración del proveedor de firma electrónica para contratos | Como Developer, quiero implementar el envío de contratos al proveedor de firma elegido en el spike (US-30) y la recepción de su callback, con correlación y reintentos, para registrar la firma legal solo cuando el proveedor la confirma. | 8 | Sprint 3 |

La priorización propuesta utiliza como criterio principal el valor de negocio asociado a la continuidad de la venta en campo, la preservación de evidencia de pago y la reducción de errores que retrasan la formalización de separaciones. Por ello, las historias iniciales permiten informar al prospecto, registrar sus datos, consultar el lote y registrar la separación incluso cuando no existe conectividad.

Las capacidades de captura de voucher, extracción OCR y sincronización ocupan las primeras posiciones del orden porque materializan la diferenciación de InmoNode frente a procesos basados en papel. Luego se incorporan las capacidades de autoservicio web, cotización, reserva, contratos y seguimiento financiero, las cuales incrementan la transparencia para compradores e inversionistas. La autenticación se mantiene como una dependencia relevante, pero no encabeza automáticamente el backlog, pues su orden debe justificarse por el valor de la operación comercial y no únicamente por razones técnicas. Aun así, la asignación de sprints respeta las dependencias funcionales: ninguna historia se planifica en un sprint anterior al de la historia de la que depende. El registro de cuenta (US-14) llega con la exploración autenticada (US-15) en el Sprint 2. La autenticación del agente (US-01), la descarga del catálogo (US-02), el spike de OCR (US-47), el endpoint de sincronización masiva (US-32) y el almacenamiento de vouchers (US-33) se ubican en el Sprint 1, antes de las historias de campo del Sprint 3, que van de la detección de conectividad (US-03) a la previsualización del contrato (US-13). Los spikes de pasarela y firma (US-48 y US-30) se planifican en el Sprint 3 junto con sus historias de implementación (US-55 y US-56).

El curso comprende tres Sprints, y el TB2 corresponde a la revisión del Sprint 3. Después de la revisión del Sprint 1, el equipo dedicó el Sprint 2 a la aplicación Flutter del comprador y del back-office, que consume los Web Services ya desplegados: US-14 y US-17 pasan al Sprint 2, y US-15, US-51, US-52 y US-53, cuyos Web Services se entregaron en el Sprint 1, completan su interfaz en el Sprint 2. El Sprint 3 comprende, en primer lugar, el flujo de campo de la aplicación Android, de US-03 a US-13, salvo US-04, entregada en el Sprint 1: la detección de conectividad, la consulta del plano, la separación offline, la captura del voucher con la cámara del dispositivo (US-07), su compresión, la extracción de sus datos con ML Kit (US-09), que constituye el feature de aprendizaje autónomo, su corrección manual, la sincronización con los Web Services, la resolución de conflictos de disponibilidad y la previsualización del contrato. El código de estas historias se incorporó al repositorio InmoNode-Mobile durante el Sprint 1, fuera de su alcance y sin validación, por lo que el trabajo del Sprint 3 consiste en integrarlo con los Web Services desplegados, probarlo y validarlo en el dispositivo. Las historias técnicas antes ubicadas en un Sprint 0 se implementaron en los Web Services durante el Sprint 1 y se registran en él, con excepción del spike de cifrado local (US-29). Como el TB2 exige presentar la aplicación con todas las funcionalidades del Product Backlog, el Sprint 3 incorpora también las historias restantes, que conservan su orden en el backlog: el autoservicio web de separación, comprobantes, contratos y seguimiento financiero (US-16 y de US-18 a US-28), la verificación de comprobantes (US-54), las integraciones de pago y firma con sus spikes (US-30, US-48, US-55 y US-56) y las historias técnicas pendientes (US-29, US-37, US-42, US-45 y US-46). Además, incorpora las correcciones de la evaluación según heurísticas del Sprint 2 ([sección 4.3.3](Chapter-04.md#433-evaluaciones-según-heurísticas)): las historias US-57, US-58 y US-59, ubicadas junto a las historias del comprador y de la separación en campo con las que se relacionan, y los escenarios añadidos a US-05 y US-19.

**Enlace público del Product Backlog:**  
[Ver Product Backlog en Jira](https://arturons.atlassian.net/jira/software/projects/INMO/boards/35?sprintStarted=true&filter=&groupBy=none&atlOrigin=eyJpIjoiZGM3ZGM4ZGZmNzg3NDI5YmFkMTE2MjFiODY0MWM2YTkiLCJwIjoiaiJ9)

<a id="25-strategic-level-domain-driven-design"></a>

## 2.5. Strategic-Level Domain-Driven Design

El diseño estratégico basado en Domain-Driven Design se emplea en InmoNode para ordenar un dominio que reúne ventas de lotes en campo, gestión documental, validación de comprobantes, cotización, contratos y seguimiento financiero. El análisis parte de los procesos y requisitos documentados, con énfasis en la continuidad operativa sin conexión, la disminución del uso de papel y la transparencia requerida por compradores e inversionistas.

La descomposición propuesta busca identificar subconjuntos del negocio con responsabilidades y lenguaje ubicuo propios, sin equipararlos automáticamente con pantallas o componentes técnicos. El trabajo sigue una secuencia: EventStorming permite explorar hechos relevantes del dominio; Candidate Context Discovery agrupa dichos hechos para proponer límites naturales; Domain Message Flow Modelling representa la colaboración entre contextos en escenarios de mayor valor; finalmente, los Bounded Context Canvases profundizan propósitos, reglas, capacidades, dependencias y puntos de validación de cada contexto candidato.

<a id="251-eventstorming"></a>

### 2.5.1. EventStorming

EventStorming se aplica para construir una primera representación compartida del dominio de comercialización de lotes, con foco en el recorrido que inicia cuando un agente comercial atiende a un prospecto en campo y continúa hasta la sincronización, verificación del comprobante y disponibilidad de información para el comprador. El propósito es hacer visibles los cambios de estado que actualmente se gestionan con registros manuales, vouchers físicos y comunicación no centralizada, identificando los momentos donde InmoNode aporta continuidad y trazabilidad.

El alcance abarca la exploración del lote, el registro del prospecto, la separación, la captura y digitalización del voucher, la sincronización de registros, el manejo de conflictos de disponibilidad, la recepción de comprobantes y la disponibilidad de contratos o estados de cuenta. La sesión de EventStorming tuvo una duración de 2 horas. 

El proceso se desarrolló de forma secuencial. Primero se identificaron los eventos de dominio redactados como hechos ya ocurridos. Luego se ordenaron temporalmente y se incorporaron comandos que expresan la intención previa a cada hecho. Sobre esa base se registraron actores, políticas, consultas de información, reglas y hotspots vinculados a conectividad, legibilidad del voucher, conflicto de disponibilidad y validación financiera. Finalmente, se revisó la secuencia para evitar duplicidades y diferenciar los eventos propios del negocio de los detalles de implementación.

La [Tabla 2.64](#tabla-2-64) permite organizar la información utilizada en esta sección.

<a id="tabla-2-64"></a>

**Tabla 2.64**

*EventStorming*

| Orden | Tipo de elemento | Nombre | Propósito o descripción | Evidencia o justificación |
| :---: | :---: | :---: | :---: | :---: |
| 1 | Actor | Administrador / Back-office de Catálogo | Da de alta y publica los proyectos y lotes con su información comercial y geoespacial. | épica EP-06. |
| 2 | Comando | Crear proyecto | Expresa la intención de registrar un nuevo proyecto inmobiliario. | US-51. |
| 3 | Evento de dominio | Proyecto creado | Confirma que el proyecto fue registrado y queda habilitado para la carga de lotes. | US-51. |
| 4 | Comando | Crear lote | Expresa la intención de registrar un lote con sus dimensiones, precio base y polígono catastral. | US-52. |
| 5 | Evento de dominio | Lote creado | Confirma que el lote fue registrado con su ficha técnica completa, en estado no publicado. | US-52. |
| 6 | Comando | Publicar lote al catálogo | Expresa la intención de habilitar un lote ya creado para su disponibilidad comercial. | US-53. |
| 7 | Evento de dominio | Lote publicado en catálogo | Confirma que el lote queda disponible para su consulta y separación por el resto del ecosistema. | US-53. |
| 8 | Política | Cuando un lote se publica, entonces queda disponible para separación | Habilita la disponibilidad comercial consolidada en Control Financiero y Documental. | US-53. |
| 9 | Actor | Agente Comercial de Campo | Atiende al prospecto, consulta lotes y registra información durante el trabajo en terreno. | épica de Gestión Operativa In Situ. |
| 10 | Actor | Comprador e Inversionista | Explora proyectos, simula financiamiento, solicita separación, adjunta comprobantes y consulta documentos. | épicas EP-03 y EP-04. |
| 11 | Actor | Área administrativa o control financiero | Recibe información y requiere validar comprobantes para avanzar la separación y documentación. | US-20 y US-54. |
| 12 | Consulta | Consultar disponibilidad y ficha del lote | Permite conocer el estado, área y demás información comercial disponible del lote antes de la separación. | US-05, US-15 y US-16. |
| 13 | Comando | Registrar prospecto | Expresa la intención de almacenar los datos de un nuevo cliente potencial. | US-04. |
| 14 | Evento de dominio | Prospecto registrado | Confirma que la información del prospecto fue registrada para continuar la gestión comercial. | US-04. |
| 15 | Comando | Registrar separación de lote | Expresa la intención de reservar un lote para el prospecto o comprador. | US-06 y US-19. |
| 16 | Regla de negocio | Lote disponible para separación | Un lote no debe separarse si ya figura como separado o vendido en la información disponible. | US-06 y US-19. |
| 17 | Evento de dominio | Lote separado | Representa el registro de la intención de separación del lote. En modo offline, queda pendiente de sincronización. | US-06. |
| 18 | Comando | Capturar voucher de pago | Expresa la intención de registrar evidencia documental de una separación. | US-07. |
| 19 | Evento de dominio | Voucher capturado | Confirma que la fotografía del comprobante fue asociada a la separación. | US-07. |
| 20 | Comando | Extraer datos del voucher | Solicita identificar monto, fecha y código de operación a partir de la imagen capturada. | US-09. |
| 21 | Evento de dominio | Datos del voucher extraídos | Indica que el OCR obtuvo datos del comprobante para su revisión o corrección. | US-09. |
| 22 | Política | Cuando la imagen sea ilegible, entonces solicitar una nueva captura | Evita continuar con información insuficiente para sustentar el comprobante. | US-09. |
| 23 | Comando | Corregir datos del voucher | Permite que el agente ajuste los datos extraídos cuando identifique una lectura incorrecta. | US-10. |
| 24 | Evento de dominio | Datos del voucher corregidos | Registra que los valores extraídos fueron modificados manualmente antes de su guardado. | US-10. |
| 25 | Evento de dominio | Conectividad recuperada | Señala que existe la condición necesaria para remitir los registros pendientes. | US-03 y US-11. |
| 26 | Comando | Sincronizar registros pendientes | Expresa la intención de transferir registros locales al repositorio central. | US-11. |
| 27 | Evento de dominio | Registros sincronizados | Confirma que los registros locales fueron transferidos y reconocidos como sincronizados. | US-11. |
| 28 | Política | Cuando una separación sincronizada entre en conflicto, entonces notificar conflicto de disponibilidad | Responde a la existencia de un lote vendido o separado por otro actor antes de consolidar la operación. | US-12. |
| 29 | Evento de dominio | Conflicto de disponibilidad detectado | Comunica que una separación no puede consolidarse por discrepancia con la disponibilidad central. | US-12. |
| 30 | Comando | Solicitar separación de lote | Expresa la intención del comprador de iniciar una reserva mediante el portal web. | US-19. |
| 31 | Evento de dominio | Solicitud de separación registrada | Confirma que se registró la intención formal de separar el lote desde la web. | US-19. |
| 32 | Comando | Adjuntar comprobante de pago | Expresa la intención del comprador de entregar evidencia de transferencia bancaria. | US-20. |
| 33 | Evento de dominio | Comprobante de pago recibido | Confirma que la evidencia fue recibida para el proceso de verificación. | US-20. |
| 34 | Evento de dominio | Lote en espera de verificación financiera | Indica que la separación requiere revisión financiera antes de avanzar. | US-20. |
| 35 | Evento de dominio | Contrato emitido | Representa que el back-office emitió el contrato preliminar disponible para el comprador. | US-21. |
| 36 | Consulta | Consultar contrato digital | Permite al comprador revisar contrato y anexos cuando estén emitidos. | US-21. |
| 37 | Consulta  | Consultar estado de cuenta | Permite visualizar monto pagado, deuda restante y avance de pago. | US-23. |
| 38 | Evento de dominio | Cuota vencida | Representa el cambio de estado de una cuota no registrada dentro de su fecha de vencimiento. | US-24. |
| 39 | Política | Cuando una cuota venza sin pago registrado, entonces clasificarla como vencida | Permite reflejar el estado de pago en el seguimiento financiero. | US-24. |

La [Tabla 2.65](#tabla-2-65) permite organizar la información utilizada en esta sección.

<a id="tabla-2-65"></a>

**Tabla 2.65**

*EventStorming*

| Orden | Acción o comando | Evento de dominio resultante | Regla, decisión u observación |
| :---: | :---: | :---: | :---: |
| 1 | Crear proyecto | Proyecto creado | El proyecto debe existir antes de poder registrar lotes asociados a él. |
| 2 | Crear lote | Lote creado | El lote requiere dimensiones, precio base y polígono catastral para completar su ficha técnica. |
| 3 | Publicar lote al catálogo | Lote publicado en catálogo | Un lote no puede publicarse sin polígono, precio y proyecto asociado completos. |
| 4 | Consultar disponibilidad y ficha del lote | Información de lote consultada | La consulta debe diferenciar lotes disponibles, separados y vendidos según la información disponible. |
| 5 | Registrar prospecto | Prospecto registrado | El documento indica que ciertos datos, como documento de identidad, son obligatorios para el registro. |
| 6 | Registrar separación de lote | Lote separado | La separación offline queda pendiente de sincronización y no evita por sí sola conflictos con otros dispositivos. |
| 7 | Capturar voucher de pago | Voucher capturado | La evidencia debe asociarse a la separación correspondiente. |
| 8 | Extraer datos del voucher | Datos del voucher extraídos | Se obtienen monto, fecha y código de operación; la lectura requiere validación si existen errores. |
| 9 | Corregir datos del voucher | Datos del voucher corregidos | La corrección manual se contempla como alternativa ante limitaciones del OCR. |
| 10 | Sincronizar registros pendientes | Registros sincronizados | El flujo depende de la recuperación de conectividad. |
| 11 | Sincronizar separación pendiente | Conflicto de disponibilidad detectado | Si el lote ya fue vendido por otro actor, la separación local debe ser revisada y el agente debe ser notificado. |
| 12 | Solicitar separación de lote | Solicitud de separación registrada | La solicitud web depende de que el lote esté disponible y puede ser rechazada por concurrencia. |
| 13 | Adjuntar comprobante de pago | Comprobante de pago recibido | La recepción deriva en un estado de espera de verificación financiera. |
| 14 | Emitir contrato preliminar | Contrato emitido | La disponibilidad del contrato se vincula con la emisión por el back-office; sus reglas completas deben validarse. |
| 15 | Actualizar estado de cuenta | Cuota vencida | El documento indica que una cuota sin pago registrado puede clasificarse como vencida. |

El tablero se organiza en los mismos tres paneles cronológicos que el Big Picture, esta vez con el detalle de Comandos, Consultas y Reglas de negocio que sustentan la tabla anterior.

La [Figura 2.21](#figura-2-21) presenta el panel «Gestión de catálogo» del EventStorming del dominio.

<a id="figura-2-21"></a>

**Figura 2.21**

*EventStorming del dominio — Gestión de catálogo*

![EventStorming del dominio — Gestión de catálogo](../assets/cap2/Eventstorming_1.png)

La [Figura 2.22](#figura-2-22) presenta el panel «Operación comercial de campo» del EventStorming del dominio.

<a id="figura-2-22"></a>

**Figura 2.22**

*EventStorming del dominio — Operación comercial de campo*

![EventStorming del dominio — Operación comercial de campo](../assets/cap2/Eventstorming_2.png)

La [Figura 2.23](#figura-2-23) presenta el panel «Autoservicio web y seguimiento posterior» del EventStorming del dominio.

<a id="figura-2-23"></a>

**Figura 2.23**

*EventStorming del dominio — Autoservicio web y seguimiento posterior*

![EventStorming del dominio — Autoservicio web y seguimiento posterior](../assets/cap2/Eventstorming_3.png)

#### 2.5.1.1. Candidate Context Discovery

La técnica aplicada es **Look-for-pivotal-events**, porque el flujo documentado presenta cambios de estado y de responsabilidad que permiten distinguir etapas de negocio: la publicación de un lote al catálogo, la separación de un lote, la captura y digitalización de un voucher, la sincronización de registros pendientes, la recepción de un comprobante para validación financiera y la emisión de un contrato. Estos eventos pivote modifican el tratamiento del lote, del comprobante y de la información del comprador, por lo que constituyen una base razonable para proponer límites de contexto.

Los eventos se agruparon considerando propósito de negocio, responsables, reglas, lenguaje ubicuo y transición de estados. La sesión de descubrimiento de contextos no se excedió de 2 horas.

La [Tabla 2.66](#tabla-2-66) permite organizar la información utilizada en esta sección.

<a id="tabla-2-66"></a>

**Tabla 2.66**

*Candidate Context Discovery*

| Contexto candidato | Descripción del contexto candidato |
|:---|:---|
| Gestión Comercial en Campo | **Propósito de negocio:** Permitir que el agente mantenga la continuidad de la atención comercial y registre información en lugares con conectividad limitada.<br>**Eventos asociados:** Prospecto registrado; Lote separado; Conectividad recuperada; Registros sincronizados; Conflicto de disponibilidad detectado.<br>**Conceptos del lenguaje ubicuo:** Prospecto, lote, disponibilidad, separación, agente comercial, sincronización, conflicto.<br>**Actores:** Agente Comercial de Campo.<br>**Responsabilidades:** Consultar información de lote, registrar prospectos, registrar separaciones locales y gestionar registros pendientes de sincronización.<br>**Justificación del límite:** Su lenguaje se centra en la operación comercial in situ y en la continuidad de la venta, con reglas específicas de disponibilidad y operación offline.<br>**Clasificación estratégica:** Core, como propuesta sujeta a validación. |
| Gestión de Comprobantes | **Propósito de negocio:** Digitalizar la evidencia de pago y obtener datos relevantes para reducir errores de transcripción y pérdida documental.<br>**Eventos asociados:** Voucher capturado; Datos del voucher extraídos; Datos del voucher corregidos; Comprobante de pago recibido.<br>**Conceptos del lenguaje ubicuo:** Voucher, comprobante, monto, fecha, código de operación, OCR, corrección.<br>**Actores:** Agente Comercial de Campo; Comprador e Inversionista; área administrativa.<br>**Responsabilidades:** Capturar o recibir evidencia documental, extraer información, permitir corrección y entregar la evidencia para revisión.<br>**Justificación del límite:** El comprobante posee reglas, riesgos y terminología propios, especialmente por la legibilidad de la imagen y la corrección de datos extraídos.<br>**Clasificación estratégica:** Core, como propuesta sujeta a validación. |
| Cotización y Separación Digital | **Propósito de negocio:** Facilitar que el comprador explore proyectos, revise lotes, simule financiamiento e inicie una solicitud de separación desde el canal web.<br>**Eventos asociados:** Solicitud de separación registrada.<br>**Conceptos del lenguaje ubicuo:** Proyecto inmobiliario, lote, cotización, financiamiento, cuota inicial, solicitud de separación.<br>**Actores:** Comprador e Inversionista.<br>**Responsabilidades:** Exponer proyectos y lotes, permitir filtros, generar simulaciones y registrar la intención de separación.<br>**Justificación del límite:** El objetivo es apoyar la decisión y la adquisición autónoma del comprador, con reglas comerciales sobre disponibilidad e inicial mínima.<br>**Clasificación estratégica:** Supporting, como propuesta sujeta a validación. |
| Control Financiero y Documental | **Propósito de negocio:** Verificar el avance de pagos y habilitar información contractual y financiera para el comprador.<br>**Eventos asociados:** Lote en espera de verificación financiera; Contrato emitido; Cuota vencida.<br>**Conceptos del lenguaje ubicuo:** Verificación financiera, contrato, anexo, estado de cuenta, pago, cuota, vencimiento.<br>**Actores:** Área administrativa o control financiero; back-office; Comprador e Inversionista; área legal.<br>**Responsabilidades:** Gestionar el estado de verificación, disponibilizar contratos emitidos, consolidar estados de cuenta y reflejar cuotas vencidas.<br>**Justificación del límite:** El lenguaje y las decisiones se orientan a la trazabilidad financiera y documental posterior a la separación, diferenciándose de la operación comercial en campo.<br>**Clasificación estratégica:** Supporting, como propuesta sujeta a validación. |
| Catálogo Inmobiliario | **Propósito de negocio:** Permitir que el área administrativa dé de alta y publique proyectos y lotes con su información comercial y geoespacial.<br>**Eventos asociados:** Proyecto creado; Lote creado; Lote publicado en catálogo.<br>**Conceptos del lenguaje ubicuo:** Proyecto inmobiliario, lote, alta de lote, polígono catastral, publicación de catálogo.<br>**Actores:** Administrador / Back-office de Catálogo.<br>**Responsabilidades:** Registrar proyectos, registrar lotes con su ficha técnica y publicarlos para su disponibilidad comercial.<br>**Justificación del límite:** Su lenguaje se centra en el origen y la calidad de los datos del inventario, antes de que cualquier otro contexto pueda leerlo o cambiar su estado comercial.<br>**Clasificación estratégica:** Supporting, como propuesta sujeta a validación. |

**Gestión Comercial en Campo**

* Propósito: sostener la atención comercial y el registro de prospectos y separaciones en campo, incluso cuando la conectividad sea limitada.  
* Alcance: consulta de información del lote, registro de prospectos, separación local, identificación de registros pendientes y tratamiento del resultado de sincronización.  
* Elementos incluidos: prospecto, lote, estado de disponibilidad, separación, agente comercial, conectividad y conflicto de disponibilidad.  
* Elementos excluidos: extracción OCR del voucher, validación financiera, emisión de contratos, cálculo detallado de financiamiento y cobranza.  
* Eventos y reglas asociados: Prospecto registrado, Lote separado, Conectividad recuperada, Registros sincronizados y Conflicto de disponibilidad detectado; un lote separado o vendido no debe volver a separarse.  
* Razón de la delimitación: el contexto posee un propósito coherente centrado en evitar que la venta se interrumpa por falta de señal y en conservar la información comercial originada en el terreno.  
* Dependencias con otros contextos: entrega información de separación y prospecto a Gestión de Comprobantes y requiere la información consolidada de disponibilidad para identificar conflictos.

**Gestión de Comprobantes**

* Propósito: transformar una evidencia física o digital de pago en información trazable y disponible para el proceso de verificación.  
* Alcance: captura del voucher, recepción de comprobantes adjuntados, extracción OCR, revisión de legibilidad y corrección manual de datos.  
* Elementos incluidos: voucher, comprobante, imagen, monto, fecha, código de operación, datos extraídos y datos corregidos.  
* Elementos excluidos: decisión definitiva de aprobación financiera, cálculo de cuotas, emisión contractual y disponibilidad comercial del lote.  
* Eventos y reglas asociados: Voucher capturado, Datos del voucher extraídos, Datos del voucher corregidos y Comprobante de pago recibido; ante una imagen ilegible debe solicitarse una nueva captura.  
* Razón de la delimitación: el comprobante tiene una semántica propia y concentra el principal riesgo documental identificado en el caso: pérdida, deterioro, lectura deficiente o digitación errónea.  
* Dependencias con otros contextos: recibe la referencia de separación desde Gestión Comercial en Campo o Cotización y Separación Digital; entrega evidencia e información extraída a Control Financiero y Documental.

**Cotización y Separación Digital**

* Propósito: brindar al comprador e inversionista un canal de autoservicio para explorar alternativas de lote, evaluar financiamiento e iniciar una separación.  
* Alcance: catálogo de proyectos, información de lotes, filtros, simulación, descarga de cotización y solicitud formal de separación.  
* Elementos incluidos: proyecto inmobiliario, lote, cotización, financiamiento, cuota inicial, plazo, solicitud de separación y disponibilidad.  
* Elementos excluidos: registro offline en campo, procesamiento OCR de vouchers, validación administrativa del pago y emisión de contratos.  
* Eventos y reglas asociados: Solicitud de separación registrada; la solicitud depende de la disponibilidad del lote y la simulación debe respetar la inicial mínima documentada.  
* Razón de la delimitación: el lenguaje se enfoca en explorar, evaluar y solicitar, actividades orientadas a la decisión autónoma del comprador antes de la formalización administrativa.  
* Dependencias con otros contextos: consulta disponibilidad de lote; remite la solicitud de separación y el comprobante recibido a Gestión de Comprobantes y a Control Financiero y Documental.

**Control Financiero y Documental**

* Propósito: mantener la trazabilidad de pagos, verificación financiera, contratos y estados de cuenta que respaldan la relación posterior a la separación.  
* Alcance: estado de espera de verificación financiera, emisión y disponibilidad de contratos, consulta de estado de cuenta y tratamiento de cuotas vencidas.  
* Elementos incluidos: verificación financiera, contrato, anexos, estado de cuenta, pago registrado, saldo, cuota y vencimiento.  
* Elementos excluidos: captura inicial del voucher, lectura OCR, prospección, consulta de plano y simulación de financiamiento previa a la separación.  
* Eventos y reglas asociados: Lote en espera de verificación financiera, Contrato emitido y Cuota vencida; un contrato no debe mostrarse como disponible si aún no fue emitido.  
* Razón de la delimitación: el contexto agrupa decisiones de seguimiento financiero y documental que ocurren después de la recepción de evidencia y que involucran responsables administrativos y de back-office.  
* Dependencias con otros contextos: requiere comprobantes y datos de separación; comunica la emisión de contratos y la información de estado de cuenta a los canales de autoservicio.

**Catálogo Inmobiliario**

* Propósito: permitir que el área administrativa registre y publique proyectos y lotes con su información comercial y geoespacial, como origen del inventario que el resto del sistema consulta o cuyo estado modifica.
* Alcance: alta de proyecto, alta de lote con dimensiones, precio base y polígono catastral, y publicación del lote al catálogo.
* Elementos incluidos: proyecto inmobiliario, lote, polígono catastral, precio base, alta de lote, publicación de catálogo.
* Elementos excluidos: disponibilidad comercial posterior a la publicación, bloqueo, separación y venta del lote, que son responsabilidad de Control Financiero y Documental.
* Eventos y reglas asociados: Proyecto creado, Lote creado y Lote publicado en catálogo; un lote no puede publicarse sin polígono, precio y proyecto asociado completos.
* Razón de la delimitación: el contexto agrupa decisiones sobre el origen y la calidad de los datos del inventario, una responsabilidad distinta de administrar su disponibilidad comercial una vez publicado.
* Dependencias con otros contextos: comunica la publicación de un lote a Control Financiero y Documental, que lo consolida como inventario disponible para separación.

La [Figura 2.24](#figura-2-24) presenta el panel «Gestión de catálogo» del Candidate Context Discovery.

<a id="figura-2-24"></a>

**Figura 2.24**

*Candidate Context Discovery — Gestión de catálogo*

![Candidate Context Discovery — Gestión de catálogo](../assets/cap2/Candidate-Context-Discovery_1.png)

La [Figura 2.25](#figura-2-25) presenta el panel «Operación comercial de campo» del Candidate Context Discovery.

<a id="figura-2-25"></a>

**Figura 2.25**

*Candidate Context Discovery — Operación comercial de campo*

![Candidate Context Discovery — Operación comercial de campo](../assets/cap2/Candidate-Context-Discovery_2.png)

La [Figura 2.26](#figura-2-26) presenta el panel «Autoservicio web y seguimiento posterior» del Candidate Context Discovery.

<a id="figura-2-26"></a>

**Figura 2.26**

*Candidate Context Discovery — Autoservicio web y seguimiento posterior*

![Candidate Context Discovery — Autoservicio web y seguimiento posterior](../assets/cap2/Candidate-Context-Discovery_3.png)

#### 2.5.1.2. Domain Message Flows Modeling

Los Domain Message Flows se elaboran con la técnica Domain Message Flow Modelling de ddd-crew para representar cómo los contextos candidatos colaboran en los escenarios de mayor valor. Cada diagrama cubre un solo escenario y muestra a los actores, los bounded contexts y los sistemas que participan, unidos por los mensajes que intercambian. Cada mensaje es un comando, un evento o una consulta, e indica su orden en el flujo, su nombre y los datos significativos que transporta; en las consultas, la solicitud y su respuesta se presentan como una sola unidad. El objetivo no es describir interfaces técnicas, sino visibilizar qué actor inicia una interacción, qué mensaje se intercambia y qué responsabilidad de negocio asume cada contexto durante el flujo. Para mantener cada diagrama legible, cada escenario se limita a un máximo de nueve mensajes; por ello la operación de campo se modela en dos escenarios: la separación sin conexión y su sincronización posterior.

**Escenario 1: Separación de lote en campo con comprobante**

* Objetivo de negocio: permitir que un agente comercial registre un prospecto, separe un lote y preserve la evidencia de pago aun cuando opere sin conexión.
* Actor iniciador: Agente Comercial de Campo.
* Evento o acción de inicio: consultar la disponibilidad de un lote y registrar al prospecto.
* Condición o evento de cierre: Datos del voucher extraídos y, si corresponde, corregidos; la separación y su comprobante quedan como registros pendientes de sincronización.
* Bounded Contexts participantes: Gestión Comercial en Campo y Gestión de Comprobantes.
* Información o reglas relevantes: el lote debe encontrarse disponible según la información consultada; el voucher debe asociarse a la separación; si la imagen del voucher es ilegible, se solicita una nueva captura.

La [Tabla 2.67](#tabla-2-67) permite organizar la información utilizada en esta sección.

<a id="tabla-2-67"></a>

**Tabla 2.67**

*Mensajes del escenario 1: Separación de lote en campo con comprobante*

| Paso | Mensaje | Detalle |
|:---|:---|:---|
| 1 | **Consultar disponibilidad y ficha del lote** (consulta)<br>Agente Comercial de Campo → Gestión Comercial en Campo | **Propósito:** Obtener información comercial para atender al prospecto.<br>**Datos significativos:** Lote y proyecto; la respuesta incluye estado de disponibilidad, área y datos del proyecto disponibles.<br>**Disparador o condición:** El prospecto solicita información sobre un lote. |
| 2 | **Registrar prospecto** (comando)<br>Agente Comercial de Campo → Gestión Comercial en Campo | **Propósito:** Crear el registro comercial del potencial comprador.<br>**Datos significativos:** Datos de contacto y documento de identidad requerido.<br>**Disparador o condición:** El agente recopila datos del prospecto. |
| 3 | **Prospecto registrado** (evento)<br>Gestión Comercial en Campo → Agente Comercial de Campo | **Propósito:** Comunicar que el prospecto fue almacenado.<br>**Datos significativos:** Referencia del prospecto registrado.<br>**Disparador o condición:** El registro cumple los datos obligatorios. |
| 4 | **Registrar separación de lote** (comando)<br>Agente Comercial de Campo → Gestión Comercial en Campo | **Propósito:** Marcar la intención de separación del lote para el prospecto.<br>**Datos significativos:** Lote, prospecto y estado de separación.<br>**Disparador o condición:** El lote figura disponible en la información local. |
| 5 | **Lote separado** (evento)<br>Gestión Comercial en Campo → Gestión de Comprobantes | **Propósito:** Informar que existe una separación a la cual se asociará la evidencia de pago.<br>**Datos significativos:** Referencia de separación y lote.<br>**Disparador o condición:** Se registró la separación en campo. |
| 6 | **Capturar voucher de pago** (comando)<br>Agente Comercial de Campo → Gestión de Comprobantes | **Propósito:** Registrar la fotografía del comprobante de separación.<br>**Datos significativos:** Imagen del voucher y referencia de separación.<br>**Disparador o condición:** El agente recibe la evidencia de pago. |
| 7 | **Datos del voucher extraídos** (evento)<br>Gestión de Comprobantes → Agente Comercial de Campo | **Propósito:** Presentar los datos reconocidos para revisión.<br>**Datos significativos:** Monto, fecha y código de operación.<br>**Disparador o condición:** El voucher fue capturado y el OCR procesó la imagen. |
| 8 | **Corregir datos del voucher** (comando)<br>Agente Comercial de Campo → Gestión de Comprobantes | **Propósito:** Ajustar datos cuando el agente identifique una lectura incorrecta.<br>**Datos significativos:** Datos corregidos del voucher.<br>**Disparador o condición:** Paso opcional: el agente detecta una inconsistencia. |

El flujo respalda la separación entre Gestión Comercial en Campo y Gestión de Comprobantes: el primer contexto concentra la continuidad de la venta y la disponibilidad del lote, mientras que el segundo trata la evidencia de pago y su lectura. La captura y la extracción de datos del voucher son pasos internos de Gestión de Comprobantes, por lo que el diagrama muestra solo su resultado, Datos del voucher extraídos.

La [Figura 2.27](#figura-2-27) presenta el Domain Message Flow del escenario 1.

<a id="figura-2-27"></a>

**Figura 2.27**

*Domain Message Flow del escenario 1: Separación de lote en campo con comprobante*

![Domain Message Flow del escenario 1: Separación de lote en campo con comprobante](../assets/cap2/Domain-Message-Flows-1.png)

**Escenario 2: Sincronización de registros de campo**

* Objetivo de negocio: consolidar en la información central la separación registrada sin conexión y su comprobante, e informar si el lote ya no estaba disponible.
* Actor iniciador: ninguno; el flujo lo dispara el dispositivo móvil al recuperar conectividad.
* Evento o acción de inicio: Conectividad recuperada, con registros pendientes en el dispositivo.
* Condición o evento de cierre: Registros sincronizados y Comprobante de pago recibido, o Conflicto de disponibilidad detectado.
* Bounded Contexts participantes: Gestión Comercial en Campo, Control Financiero y Documental y Gestión de Comprobantes.
* Información o reglas relevantes: si se recupera conectividad, los registros pendientes se sincronizan; puede ocurrir un conflicto de disponibilidad si el lote fue gestionado por otro actor; el comprobante se entrega a verificación solo cuando su separación fue consolidada.

La [Tabla 2.68](#tabla-2-68) permite organizar la información utilizada en esta sección.

<a id="tabla-2-68"></a>

**Tabla 2.68**

*Mensajes del escenario 2: Sincronización de registros de campo*

| Paso | Mensaje | Detalle |
|:---|:---|:---|
| 1 | **Conectividad recuperada** (evento)<br>Dispositivo móvil → Gestión Comercial en Campo | **Propósito:** Indicar que existe condición para remitir datos pendientes.<br>**Datos significativos:** Estado de conectividad.<br>**Disparador o condición:** El dispositivo recupera acceso a red. |
| 2 | **Sincronizar registros pendientes** (comando)<br>Gestión Comercial en Campo → Control Financiero y Documental | **Propósito:** Transferir la separación y referencias asociadas para su consolidación.<br>**Datos significativos:** Prospecto, lote, separación y estado pendiente.<br>**Disparador o condición:** Hay conectividad y registros pendientes. |
| 3 | **Registros sincronizados** (evento)<br>Control Financiero y Documental → Gestión Comercial en Campo | **Propósito:** Confirmar que los registros fueron reconocidos por la información central.<br>**Datos significativos:** Referencias sincronizadas.<br>**Disparador o condición:** Ruta principal: no existe inconsistencia de disponibilidad. |
| 4 | **Conflicto de disponibilidad detectado** (evento)<br>Control Financiero y Documental → Gestión Comercial en Campo | **Propósito:** Comunicar que el lote no puede consolidarse por una discrepancia de disponibilidad.<br>**Datos significativos:** Lote y referencia de separación rechazada.<br>**Disparador o condición:** Ruta alternativa: el lote ya figura vendido o separado por otro actor. |
| 5 | **Comprobante de pago recibido** (evento)<br>Gestión de Comprobantes → Control Financiero y Documental | **Propósito:** Informar que existe evidencia documental por verificar.<br>**Datos significativos:** Comprobante y referencia de separación.<br>**Disparador o condición:** Ruta principal: la separación asociada ya fue sincronizada. |

Control Financiero y Documental aparece cuando la información requiere consolidación o validación posterior: es el único contexto que decide si la separación registrada en campo se consolida o entra en conflicto. El principal punto de validación es determinar cómo se resolverá, a nivel de negocio, una separación offline que entra en conflicto después de sincronizarse.

La [Figura 2.28](#figura-2-28) presenta el Domain Message Flow del escenario 2.

<a id="figura-2-28"></a>

**Figura 2.28**

*Domain Message Flow del escenario 2: Sincronización de registros de campo*

![Domain Message Flow del escenario 2: Sincronización de registros de campo](../assets/cap2/Domain-Message-Flows-2.png)

**Escenario 3: Solicitud web de separación y seguimiento documental**

* Objetivo de negocio: permitir que un comprador o inversionista explore un lote, solicite su separación, adjunte un comprobante y posteriormente acceda a información contractual y financiera.
* Actor iniciador: Comprador e Inversionista.
* Evento o acción de inicio: consultar proyectos, lotes y condiciones de financiamiento.
* Condición o evento de cierre: Contrato emitido o Lote en espera de verificación financiera, según el avance de la validación.
* Bounded Contexts participantes: Cotización y Separación Digital, Gestión de Comprobantes y Control Financiero y Documental.
* Información o reglas relevantes: el lote debe estar disponible; la simulación considera una inicial mínima; la solicitud puede ser rechazada por concurrencia; el comprobante se recibe para verificación financiera; el contrato solo se visualiza cuando ha sido emitido.

La [Tabla 2.69](#tabla-2-69) permite organizar la información utilizada en esta sección.

<a id="tabla-2-69"></a>

**Tabla 2.69**

*Mensajes del escenario 3: Solicitud web de separación y seguimiento documental*

| Paso | Mensaje | Detalle |
|:---|:---|:---|
| 1 | **Consultar proyectos y lotes disponibles** (consulta)<br>Comprador e Inversionista → Cotización y Separación Digital | **Propósito:** Explorar alternativas de compra.<br>**Datos significativos:** Filtros de búsqueda; la respuesta incluye proyecto, lote, precio base, disponibilidad y ubicación disponible.<br>**Disparador o condición:** El comprador ingresa al portal web. |
| 2 | **Simular financiamiento** (comando)<br>Comprador e Inversionista → Cotización y Separación Digital | **Propósito:** Evaluar la viabilidad de compra de un lote seleccionado y obtener el cronograma proyectado de cuotas.<br>**Datos significativos:** Lote, cuota inicial y plazo.<br>**Disparador o condición:** El comprador selecciona un lote y la simulación cumple la regla de inicial mínima. |
| 3 | **Solicitar separación de lote** (comando)<br>Comprador e Inversionista → Cotización y Separación Digital | **Propósito:** Registrar la intención formal de reservar el lote.<br>**Datos significativos:** Lote y datos de la solicitud.<br>**Disparador o condición:** El comprador decide iniciar la separación. |
| 4 | **Solicitud de separación registrada** (evento)<br>Cotización y Separación Digital → Gestión de Comprobantes | **Propósito:** Comunicar que existe una solicitud a la que se puede asociar evidencia de pago.<br>**Datos significativos:** Referencia de solicitud y lote.<br>**Disparador o condición:** El lote se encuentra disponible al registrar la solicitud. |
| 5 | **Adjuntar comprobante de pago** (comando)<br>Comprador e Inversionista → Gestión de Comprobantes | **Propósito:** Entregar el comprobante de transferencia para la separación.<br>**Datos significativos:** Archivo del comprobante y referencia de solicitud.<br>**Disparador o condición:** Existe una reserva pendiente dentro del plazo permitido. |
| 6 | **Comprobante de pago recibido** (evento)<br>Gestión de Comprobantes → Control Financiero y Documental | **Propósito:** Informar que existe evidencia documental por verificar.<br>**Datos significativos:** Comprobante y referencia de separación.<br>**Disparador o condición:** El archivo cumple las condiciones documentadas. |
| 7 | **Lote en espera de verificación financiera** (evento)<br>Control Financiero y Documental → Comprador e Inversionista | **Propósito:** Comunicar que la evidencia ingresó al proceso de revisión.<br>**Datos significativos:** Estado de separación.<br>**Disparador o condición:** Se recibió el comprobante. |
| 8 | **Contrato emitido** (evento)<br>Control Financiero y Documental → Comprador e Inversionista | **Propósito:** Comunicar que el contrato preliminar está disponible.<br>**Datos significativos:** Contrato y anexos emitidos.<br>**Disparador o condición:** El back-office emite el contrato. |
| 9 | **Consultar contrato y estado de cuenta** (consulta)<br>Comprador e Inversionista → Control Financiero y Documental | **Propósito:** Acceder al contrato, sus anexos y el avance de pagos.<br>**Datos significativos:** Referencia del contrato; la respuesta incluye contrato y anexos, total pagado, saldo y estado de cuotas.<br>**Disparador o condición:** El contrato fue emitido. |

Este flujo delimita con claridad la fase de decisión y solicitud respecto de la recepción del comprobante y del seguimiento financiero-documental. Cotización y Separación Digital no debería asumir la verificación de pago ni la emisión del contrato; su responsabilidad termina al registrar la solicitud y comunicarla. Gestión de Comprobantes conserva la responsabilidad sobre la evidencia, mientras que Control Financiero y Documental comunica estados posteriores que afectan la confianza y transparencia percibida por el comprador. La presentación de la simulación forma parte del resultado de Simular financiamiento, y las consultas de contrato y de estado de cuenta se agrupan en un solo mensaje porque ambas se dirigen al mismo contexto después de la emisión del contrato.

La [Figura 2.29](#figura-2-29) presenta el Domain Message Flow del escenario 3.

<a id="figura-2-29"></a>

**Figura 2.29**

*Domain Message Flow del escenario 3: Solicitud web de separación y seguimiento documental*

![Domain Message Flow del escenario 3: Solicitud web de separación y seguimiento documental](../assets/cap2/Domain-Message-Flows-3.png)

**Escenario 4: Alta de proyecto y publicación de lotes al catálogo**

* Objetivo de negocio: permitir que el área administrativa registre un proyecto y sus lotes con la información comercial y geoespacial necesaria, y los publique para que el resto del ecosistema pueda consultarlos o tomarlos como referencia de disponibilidad.
* Actor iniciador: Administrador / Back-office de Catálogo.
* Evento o acción de inicio: crear un proyecto inmobiliario.
* Condición o evento de cierre: Lote publicado en catálogo.
* Bounded Contexts participantes: Catálogo Inmobiliario y Control Financiero y Documental.
* Información o reglas relevantes: un lote no puede publicarse sin polígono, precio base y proyecto asociado completos; una vez publicado, el lote queda disponible para separación en Control Financiero y Documental.

La [Tabla 2.70](#tabla-2-70) permite organizar la información utilizada en esta sección.

<a id="tabla-2-70"></a>

**Tabla 2.70**

*Mensajes del escenario 4: Alta de proyecto y publicación de lotes al catálogo*

| Paso | Mensaje | Detalle |
|:---|:---|:---|
| 1 | **Crear proyecto** (comando)<br>Administrador / Back-office de Catálogo → Catálogo Inmobiliario | **Propósito:** Registrar un nuevo proyecto inmobiliario.<br>**Datos significativos:** Nombre, ubicación y etapas del proyecto.<br>**Disparador o condición:** El administrador inicia el alta de un proyecto nuevo. |
| 2 | **Proyecto creado** (evento)<br>Catálogo Inmobiliario → Administrador / Back-office de Catálogo | **Propósito:** Confirmar que el proyecto fue registrado.<br>**Datos significativos:** Referencia del proyecto creado.<br>**Disparador o condición:** El registro cumple los datos obligatorios. |
| 3 | **Crear lote** (comando)<br>Administrador / Back-office de Catálogo → Catálogo Inmobiliario | **Propósito:** Registrar un lote con sus dimensiones, precio base y polígono catastral.<br>**Datos significativos:** Lote, dimensiones, precio base y polígono catastral.<br>**Disparador o condición:** El proyecto ya fue creado. |
| 4 | **Lote creado** (evento)<br>Catálogo Inmobiliario → Administrador / Back-office de Catálogo | **Propósito:** Confirmar que el lote fue registrado con su ficha técnica completa.<br>**Datos significativos:** Referencia del lote creado, en estado no publicado.<br>**Disparador o condición:** El lote cumple los datos obligatorios de su ficha técnica. |
| 5 | **Publicar lote al catálogo** (comando)<br>Administrador / Back-office de Catálogo → Catálogo Inmobiliario | **Propósito:** Habilitar el lote ya creado para su disponibilidad comercial.<br>**Datos significativos:** Referencia del lote a publicar.<br>**Disparador o condición:** El lote cuenta con polígono, precio base y proyecto asociado completos. |
| 6 | **Lote publicado en catálogo** (evento)<br>Catálogo Inmobiliario → Control Financiero y Documental | **Propósito:** Informar que el lote queda disponible como inventario canónico.<br>**Datos significativos:** Lote, proyecto, dimensiones, precio base y polígono catastral.<br>**Disparador o condición:** El lote fue publicado exitosamente. |

Este flujo delimita la responsabilidad de origen del inventario: Catálogo Inmobiliario concentra la creación y la calidad de los datos del lote, mientras que Control Financiero y Documental recién lo consolida como inventario disponible una vez publicado, sin participar en su alta ni en la carga del polígono o el precio base.

La [Figura 2.30](#figura-2-30) presenta el Domain Message Flow del escenario 4.

<a id="figura-2-30"></a>

**Figura 2.30**

*Domain Message Flow del escenario 4: Alta de proyecto y publicación de lotes al catálogo*

![Domain Message Flow del escenario 4: Alta de proyecto y publicación de lotes al catálogo](../assets/cap2/Domain-Message-Flows-4.png)

#### 2.5.1.3. Bounded Context Canvases

Los Bounded Context Canvases se elaboran de manera iterativa. El proceso comienza con la definición del contexto y su propósito de negocio; luego se condensan reglas y términos del lenguaje ubicuo; se identifican capacidades; se agrupan por capas solo cuando la evidencia lo permite; se registran dependencias; y, finalmente, se realiza una crítica de diseño. El resultado de cada contexto se presenta en el formato Bounded Context Canvas v5 de ddd-crew, con sus secciones Name, Purpose, Strategic Classification, Domain Roles, Inbound Communication, Outbound Communication, Ubiquitous Language, Business Decisions, Assumptions, Verification Metrics y Open Questions. Las tablas de cada contexto documentan los pasos del proceso y la figura que las acompaña reúne el canvas resultante.

##### Bounded Context Canvas: Gestión Comercial en Campo

###### 1. Context Overview Definition

La [Tabla 2.71](#tabla-2-71) permite organizar la información utilizada en esta sección.

<a id="tabla-2-71"></a>

**Tabla 2.71**

*Context Overview Definition*

| Campo | Desarrollo |
| :---: | :---: |
| Nombre del Bounded Context | Gestión Comercial en Campo |
| Propósito de negocio | Permitir que el Agente Comercial de Campo mantenga la atención comercial y registre información de prospectos y separaciones de lote en zonas con conectividad limitada. |
| Problema o necesidad atendida | La dependencia del papel, la falta de señal y la posterior digitación manual ocasionan pérdida de información, retrasos y riesgo de perder oportunidades comerciales. |
| Actores que reciben valor | Agente Comercial de Campo; de forma indirecta, prospecto, comprador e inmobiliaria. |
| Alcance y responsabilidades | Consultar información del lote disponible, registrar prospectos, registrar separaciones locales, conservar registros pendientes y comunicar el resultado de sincronización. |
| Elementos explícitamente excluidos | Captura y OCR de vouchers, validación financiera, emisión de contratos, cálculo de financiamiento y gestión detallada del estado de cuenta. |
| Clasificación estratégica: dominio | Core, como propuesta sujeta a validación, debido a que aborda la operación offline que diferencia a InmoNode. |
| Clasificación estratégica: modelo de negocio | Revenue generator, como propuesta sujeta a validación, porque sostiene directamente el cierre de ventas en campo. |
| Clasificación estratégica: evolución | Custom built, como propuesta sujeta a validación, porque la operación sin conexión se construye a medida para el proceso de la inmobiliaria. |
| Roles de dominio | Execution context, porque conduce el flujo de atención, registro de prospecto y separación; y Draft context, porque la separación registrada sin conexión es provisional hasta que se sincroniza. |

###### 2. Business Rules Distillation & Ubiquitous Language Capture

La [Tabla 2.72](#tabla-2-72) permite organizar la información utilizada en esta sección.

<a id="tabla-2-72"></a>

**Tabla 2.72**

*Business Rules Distillation & Ubiquitous Language Capture*

| Campo | Desarrollo |
| :---: | :---: |
| Regla de negocio o política | Un lote que figure como separado o vendido no debe aceptar una nueva separación desde la información disponible para el agente. |
| Decisión de negocio que controla | Determinar si la intención de separación puede registrarse o debe rechazarse por indisponibilidad. |
| Término del lenguaje ubicuo | Lote disponible |
| Definición contextual del término | Lote cuya información disponible permite iniciar una separación; su condición puede cambiar al sincronizarse la operación con información central. |
| Regla de negocio o política | Cuando se recupera conectividad y existen registros pendientes, entonces se deben sincronizar los registros. |
| Decisión de negocio que controla | Determinar cuándo remitir la información registrada en campo para su consolidación. |
| Término del lenguaje ubicuo | Registro pendiente |
| Definición contextual del término | Información registrada localmente que aún no ha sido reconocida como sincronizada por la información central. |
| Regla de negocio o política | Cuando la separación sincronizada entra en conflicto, entonces se debe notificar al agente. |
| Decisión de negocio que controla | Determinar cómo comunicar la imposibilidad de consolidar una separación por discrepancia de disponibilidad. |
| Término del lenguaje ubicuo | Conflicto de disponibilidad |
| Definición contextual del término | Situación en la que una separación registrada en campo no puede consolidarse porque el lote figura como vendido o gestionado por otro actor. |

###### 3. Capability Analysis

La [Tabla 2.73](#tabla-2-73) permite organizar la información utilizada en esta sección.

<a id="tabla-2-73"></a>

**Tabla 2.73**

*Capability Analysis*

| Capacidad de negocio | Descripción | Valor aportado | Relación con requisitos, procesos o eventos |
| :---: | :---: | :---: | :---: |
| Consultar información de lote | Permitir al agente revisar disponibilidad y datos disponibles del lote durante la atención. | Reduce demoras al explicar el proyecto y mejora la calidad de la orientación comercial. | US-05; consulta de disponibilidad y ficha del lote. |
| Registrar prospecto | Conservar la información del cliente potencial aunque no exista conexión. | Evita pérdida de oportunidades comerciales y reduce la doble digitación posterior. | US-04; Prospecto registrado. |
| Registrar separación local | Registrar la intención de separación de un lote en campo. | Permite continuar la venta sin depender de conectividad inmediata. | US-06; Lote separado. |
| Sincronizar registros pendientes | Remitir información local cuando se recupera conectividad. | Centraliza la información y reduce el retraso administrativo. | US-11; Conectividad recuperada y Registros sincronizados. |
| Notificar conflicto de disponibilidad | Informar al agente si la separación no puede consolidarse. | Permite reorientar la atención del prospecto sin perder los datos recopilados. | US-12; Conflicto de disponibilidad detectado. |

###### 4. Dependencies Capture

La [Tabla 2.74](#tabla-2-74) permite organizar la información utilizada en esta sección.

<a id="tabla-2-74"></a>

**Tabla 2.74**

*Dependencies Capture*

| Tipo | Origen o destino | Mensaje, dato, evento o dependencia | Propósito | Riesgo o punto de validación |
| :---: | :---: | :---: | :---: | :---: |
| Saliente | Gestión de Comprobantes | Evento: Lote separado | Proveer la referencia de separación para asociar evidencia de pago. | Validar que exista una identificación de negocio suficiente para asociar correctamente la evidencia. |
| Saliente | Control Financiero y Documental | Comando: Sincronizar registros pendientes | Consolidar prospectos y separaciones registradas en campo. | Definir la regla de resolución cuando existan separaciones concurrentes. |
| Entrante | Control Financiero y Documental | Evento: Registros sincronizados | Confirmar la consolidación de la información. | Validar qué información queda visible al agente después de sincronizar. |
| Entrante | Control Financiero y Documental | Evento: Conflicto de disponibilidad detectado | Informar que una separación no se consolidó. | Determinar el tratamiento comercial posterior para el prospecto. |
| Saliente | Control Financiero y Documental | Consulta: Consultar disponibilidad y ficha de lotes | Mantener la información de lotes que informa la consulta y controla el inicio de una separación. | La información local puede no reflejar cambios recientes cuando no existe conexión. |
| Saliente | Agente Comercial de Campo | Evento: Prospecto registrado | Confirmar que el prospecto fue almacenado. | Ninguno documentado. |
| Entrante | Agente Comercial de Campo | Consulta: Consultar disponibilidad y ficha del lote; comandos: Registrar prospecto y Registrar separación de lote | Iniciar la atención comercial y la separación en campo. | Validar qué datos del prospecto son obligatorios para registrar la separación. |
| Entrante | Dispositivo móvil | Evento: Conectividad recuperada | Disparar la sincronización de los registros pendientes. | Definir el comportamiento si la conexión se pierde durante la sincronización. |

Gestión Comercial en Campo mantiene cohesión porque concentra el ciclo de atención comercial iniciado por el agente y afectado por la falta de conectividad. Se diferencia de Gestión de Comprobantes al no procesar la evidencia de pago y de Control Financiero y Documental al no validar pagos ni emitir contratos. Su interacción más relevante ocurre cuando una separación y sus registros deben sincronizarse o cuando surge un conflicto de disponibilidad.

El canvas registra además los supuestos, las métricas de verificación y las preguntas abiertas del contexto.

* Supuestos: el agente trabaja con una copia local de la información de lotes, que puede no reflejar cambios recientes mientras no hay conexión; Control Financiero y Documental es la única autoridad sobre la disponibilidad final del lote; el agente recupera conectividad dentro de un plazo razonable para consolidar sus registros.
* Métricas de verificación: porcentaje de separaciones registradas sin conexión que terminan en conflicto de disponibilidad; tiempo entre la recuperación de conectividad y la confirmación de registros sincronizados; número de cambios en este contexto que obligan a modificar Gestión de Comprobantes o Control Financiero y Documental.
* Preguntas abiertas: ¿cómo se resuelve, a nivel de negocio, una separación sin conexión que entra en conflicto después de sincronizarse?; ¿qué tratamiento comercial recibe el prospecto cuya separación no se consolidó?; ¿qué información queda visible para el agente después de sincronizar?

La [Figura 2.31](#figura-2-31) presenta el Bounded Context Canvas de Gestión Comercial en Campo.

<a id="figura-2-31"></a>

**Figura 2.31**

*Bounded Context Canvas de Gestión Comercial en Campo*

![Bounded Context Canvas de Gestión Comercial en Campo](../assets/cap2/Bounded-Context-Canvas-Gestion-Comercial-en-Campo.png)

##### Bounded Context Canvas: Gestión de Comprobantes

###### 1. Context Overview Definition

La [Tabla 2.75](#tabla-2-75) permite organizar la información utilizada en esta sección.

<a id="tabla-2-75"></a>

**Tabla 2.75**

*Context Overview Definition*

| Campo | Desarrollo |
| :---: | :---: |
| Nombre del Bounded Context | Gestión de Comprobantes |
| Propósito de negocio | Digitalizar y organizar la evidencia de pago para disminuir la pérdida de vouchers físicos y reducir errores de digitación. |
| Problema o necesidad atendida | Los vouchers físicos pueden extraviarse, deteriorarse o resultar ilegibles; su transcripción manual ocasiona demoras y errores. |
| Actores que reciben valor | Agente Comercial de Campo, Comprador e Inversionista, área administrativa y control financiero. |
| Alcance y responsabilidades | Capturar vouchers en campo, recibir comprobantes adjuntados en web, extraer monto, fecha y código de operación, permitir la corrección de datos y comunicar la recepción de evidencia. |
| Elementos explícitamente excluidos | Aprobación definitiva del pago, resolución de conflictos de disponibilidad, emisión de contratos, cálculo de cuotas y gestión comercial de prospectos. |
| Clasificación estratégica: dominio | Core, como propuesta sujeta a validación, porque la digitalización documental y la extracción OCR forman parte de la diferenciación propuesta de InmoNode. |
| Clasificación estratégica: modelo de negocio | Compliance enforcer, como propuesta sujeta a validación, porque da trazabilidad a la evidencia de cada pago antes de su verificación. |
| Clasificación estratégica: evolución | Custom built, como propuesta sujeta a validación, porque combina reglas propias de legibilidad y de asociación a la separación con un motor OCR reemplazable. |
| Roles de dominio | Funnel context, porque recibe evidencia de dos canales, campo y web, y la unifica en un solo concepto asociado a la operación de separación; y Draft context, porque los datos extraídos por OCR son un borrador que puede corregirse antes de enviarse a revisión. |

###### 2. Business Rules Distillation & Ubiquitous Language Capture

La [Tabla 2.76](#tabla-2-76) permite organizar la información utilizada en esta sección.

<a id="tabla-2-76"></a>

**Tabla 2.76**

*Business Rules Distillation & Ubiquitous Language Capture*

| Campo | Desarrollo |
| :---: | :---: |
| Regla de negocio o política | Cuando la imagen del voucher sea ilegible, entonces se debe solicitar una nueva captura. |
| Decisión de negocio que controla | Determinar si la evidencia puede continuar hacia la extracción de datos o requiere ser recapturada. |
| Término del lenguaje ubicuo | Voucher |
| Definición contextual del término | Comprobante de pago físico o digital que sirve como evidencia de una separación o pago asociado. |
| Regla de negocio o política | La evidencia capturada debe asociarse a una separación o solicitud correspondiente. |
| Decisión de negocio que controla | Mantener la trazabilidad entre comprobante y operación comercial. |
| Término del lenguaje ubicuo | Comprobante de pago |
| Definición contextual del término | Evidencia documental que puede ser capturada por el agente o adjuntada por el comprador para ser revisada. |
| Regla de negocio o política | Los datos extraídos por OCR pueden ser corregidos manualmente cuando se identifique una lectura incorrecta. |
| Decisión de negocio que controla | Determinar el valor que debe conservarse como dato de comprobante antes de su envío a revisión. |
| Término del lenguaje ubicuo | Datos del voucher extraídos |
| Definición contextual del término | Monto, fecha y código de operación identificados desde la imagen del comprobante. |

###### 3. Capability Analysis

La [Tabla 2.77](#tabla-2-77) permite organizar la información utilizada en esta sección.

<a id="tabla-2-77"></a>

**Tabla 2.77**

*Capability Analysis*

| Capacidad de negocio | Descripción | Valor aportado | Relación con requisitos, procesos o eventos |
| :---: | :---: | :---: | :---: |
| Capturar voucher en campo | Registrar fotográficamente la evidencia de pago recibida por el agente. | Reduce el riesgo de pérdida o deterioro del comprobante físico. | US-07; Voucher capturado. |
| Extraer datos del voucher | Obtener automáticamente monto, fecha y código de operación desde la imagen. | Disminuye la digitación manual y el riesgo de error. | US-09; Datos del voucher extraídos. |
| Corregir datos extraídos | Permitir revisión humana cuando el OCR no represente correctamente la información. | Mantiene la continuidad operativa frente a limitaciones de legibilidad. | US-10; Datos del voucher corregidos. |
| Recibir comprobante web | Registrar evidencia adjuntada por el comprador desde el portal. | Ofrece una alternativa de entrega documental para la separación web. | US-20; Comprobante de pago recibido. |
| Comunicar recepción de evidencia | Informar que el comprobante está disponible para verificación financiera. | Da trazabilidad al inicio de la revisión administrativa. | US-20; Lote en espera de verificación financiera. |

###### 4. Dependencies Capture

La [Tabla 2.78](#tabla-2-78) permite organizar la información utilizada en esta sección.

<a id="tabla-2-78"></a>

**Tabla 2.78**

*Dependencies Capture*

| Tipo | Origen o destino | Mensaje, dato, evento o dependencia | Propósito | Riesgo o punto de validación |
| :---: | :---: | :---: | :---: | :---: |
| Entrante | Gestión Comercial en Campo | Evento: Lote separado | Vincular el voucher capturado con una separación registrada en campo. | Validar la referencia compartida de la separación. |
| Entrante | Cotización y Separación Digital | Evento: Solicitud de separación registrada | Vincular el comprobante adjuntado con la solicitud web. | Definir el tratamiento si el plazo de reserva expira antes de la recepción. |
| Saliente | Control Financiero y Documental | Evento: Comprobante de pago recibido | Comunicar que existe evidencia disponible para revisión financiera. | Definir qué campos son necesarios para la verificación. |
| Entrante | Agente Comercial de Campo | Comandos: Capturar voucher de pago y Corregir datos del voucher | Iniciar la digitalización de la evidencia física y ajustar una lectura incorrecta. | La calidad de imagen puede impedir el procesamiento. |
| Entrante | Comprador e Inversionista | Comando: Adjuntar comprobante de pago | Recibir evidencia documental desde la web. | Validar formatos y condiciones de aceptación sin introducir detalles técnicos no documentados. |
| Saliente | Agente Comercial de Campo | Evento: Datos del voucher extraídos | Presentar los datos reconocidos para su revisión. | Ninguno documentado. |
| Saliente | Motor OCR (ML Kit) | Consulta: Leer datos del voucher | Obtener monto, fecha y código de operación desde la imagen. | La precisión de lectura debe alcanzar el 85 % previsto en el spike; de lo contrario, el motor se reemplaza detrás de su adaptador. |

Gestión de Comprobantes se distingue porque administra el ciclo de vida de la evidencia de pago, desde su captura hasta la comunicación de su recepción. No decide la disponibilidad del lote ni valida definitivamente el pago; ambas responsabilidades pertenecen a Control Financiero y Documental, única autoridad sobre el inventario según lo definido en el Context Map. Su interacción esencial consiste en recibir referencias de separación y entregar comprobantes digitalizados para revisión.

El canvas registra además los supuestos, las métricas de verificación y las preguntas abiertas del contexto.

* Supuestos: toda evidencia corresponde a una separación de campo o a una solicitud web ya registrada; la lectura OCR alcanza una precisión suficiente (objetivo del spike: 85 %) y, cuando no, el agente corrige los datos; la aprobación del pago no ocurre aquí, sino en Control Financiero y Documental.
* Métricas de verificación: porcentaje de vouchers cuyos datos requieren corrección manual después del OCR; porcentaje de capturas rechazadas por ilegibilidad; tiempo entre la captura o el adjunto y el evento Comprobante de pago recibido.
* Preguntas abiertas: ¿qué campos necesita Control Financiero y Documental para verificar un comprobante?; ¿qué ocurre si el plazo de la reserva expira antes de recibir el comprobante?; ¿qué formatos y condiciones de aceptación aplican al comprobante adjuntado desde la web?

La [Figura 2.32](#figura-2-32) presenta el Bounded Context Canvas de Gestión de Comprobantes.

<a id="figura-2-32"></a>

**Figura 2.32**

*Bounded Context Canvas de Gestión de Comprobantes*

![Bounded Context Canvas de Gestión de Comprobantes](../assets/cap2/Bounded-Context-Canvas-Gestion-de-Comprobantes.png)

##### Bounded Context Canvas: Cotización y Separación Digital

###### 1. Context Overview Definition

La [Tabla 2.79](#tabla-2-79) permite organizar la información utilizada en esta sección.

<a id="tabla-2-79"></a>

**Tabla 2.79**

*Context Overview Definition*

| Campo | Desarrollo |
| :---: | :---: |
| Nombre del Bounded Context | Cotización y Separación Digital |
| Propósito de negocio | Permitir que el Comprador e Inversionista explore proyectos, evalúe lotes y financiamiento, y registre una solicitud formal de separación desde el portal web. |
| Problema o necesidad atendida | Los compradores enfrentan procesos lentos y opacos para cotizar lotes y evaluar alternativas sin depender de la atención inmediata de un agente. |
| Actores que reciben valor | Comprador e Inversionista; de forma indirecta, agentes comerciales y empresas inmobiliarias. |
| Alcance y responsabilidades | Visualizar proyectos, consultar lotes, aplicar filtros, simular financiamiento, descargar cotizaciones y registrar solicitudes de separación. |
| Elementos explícitamente excluidos | Captura OCR de vouchers, validación financiera, emisión contractual, estado de cuenta y registro offline de campo. |
| Clasificación estratégica: dominio | Supporting, como propuesta sujeta a validación, pues habilita la experiencia de autoservicio y captación, pero el principal diferenciador declarado se concentra en la operación offline y digitalización documental. |
| Clasificación estratégica: modelo de negocio | Engagement creator, como propuesta sujeta a validación, porque la exploración y la simulación atraen y retienen al comprador antes de la venta. |
| Clasificación estratégica: evolución | Custom built, como propuesta sujeta a validación, porque la simulación y la solicitud responden a las reglas de financiamiento de la inmobiliaria. |
| Roles de dominio | Engagement context, porque ofrece la exploración y la simulación que atraen al comprador; y Draft context, porque la cotización y la solicitud son propuestas que se consolidan en Control Financiero y Documental. |

###### 2. Business Rules Distillation & Ubiquitous Language Capture

La [Tabla 2.80](#tabla-2-80) permite organizar la información utilizada en esta sección.

<a id="tabla-2-80"></a>

**Tabla 2.80**

*Business Rules Distillation & Ubiquitous Language Capture*

| Campo | Desarrollo |
| :---: | :---: |
| Regla de negocio o política | La simulación debe rechazar una cuota inicial inferior al porcentaje mínimo estipulado por las reglas de negocio. |
| Decisión de negocio que controla | Determinar si se puede presentar una simulación de financiamiento bajo las condiciones ingresadas. |
| Término del lenguaje ubicuo | Cuota inicial |
| Definición contextual del término | Monto ingresado por el comprador como parte inicial de la evaluación de financiamiento de un lote. |
| Regla de negocio o política | Una solicitud de separación se registra únicamente si el lote se encuentra disponible al momento de la validación. |
| Decisión de negocio que controla | Determinar si el comprador puede iniciar la reserva del lote seleccionado. |
| Término del lenguaje ubicuo | Solicitud de separación |
| Definición contextual del término | Intención formal del comprador de reservar un lote desde el portal web. |
| Regla de negocio o política | Cuando dos actores intentan separar el mismo lote, la solicitud posterior debe ser rechazada si el lote ya fue bloqueado. |
| Decisión de negocio que controla | Resolver la concurrencia de solicitudes sobre un mismo lote. |
| Término del lenguaje ubicuo | Lote disponible |
| Definición contextual del término | Lote visible para selección cuya disponibilidad debe ser confirmada al iniciar una solicitud de separación. |

###### 3. Capability Analysis

La [Tabla 2.81](#tabla-2-81) permite organizar la información utilizada en esta sección.

<a id="tabla-2-81"></a>

**Tabla 2.81**

*Capability Analysis*

| Capacidad de negocio | Descripción | Valor aportado | Relación con requisitos, procesos o eventos |
| :---: | :---: | :---: | :---: |
| Explorar proyectos | Mostrar proyectos inmobiliarios disponibles para evaluación. | Incrementa la transparencia y facilita el inicio de la decisión de compra. | US-15. |
| Filtrar lotes | Permitir buscar lotes por dimensiones, precio o ubicación. | Agiliza la identificación de opciones relevantes. | US-16. |
| Simular financiamiento | Generar un cronograma proyectado según lote, inicial y plazo. | Permite evaluar viabilidad financiera antes de contactar a un agente. | US-17. |
| Descargar cotización | Proporcionar un registro documental de la simulación. | Facilita la evaluación autónoma y la comunicación de la alternativa elegida. | US-18. |
| Solicitar separación | Registrar una intención formal de reserva del lote. | Acerca el proceso de exploración a la conversión comercial. | US-19; Solicitud de separación registrada. |

###### 4. Dependencies Capture

La [Tabla 2.82](#tabla-2-82) permite organizar la información utilizada en esta sección.

<a id="tabla-2-82"></a>

**Tabla 2.82**

*Dependencies Capture*

| Tipo | Origen o destino | Mensaje, dato, evento o dependencia | Propósito | Riesgo o punto de validación |
| :---: | :---: | :---: | :---: | :---: |
| Saliente | Control Financiero y Documental | Consulta: Consultar disponibilidad y datos de lote y proyecto | Mostrar alternativas y validar la solicitud de separación. | La disponibilidad debe verificarse para evitar reservas concurrentes. |
| Saliente | Gestión de Comprobantes | Evento: Solicitud de separación registrada | Permitir asociar un comprobante de pago a la solicitud web. | Validar la referencia de negocio de la solicitud. |
| Saliente | Control Financiero y Documental | Comando: Bloquear lote para la solicitud de separación | Informar el inicio de un proceso que puede requerir seguimiento financiero y reservar el lote mientras llega el comprobante. | Precisar cuándo corresponde remitir la información a revisión. |
| Entrante | Control Financiero y Documental | Consulta: Consultar plan de financiamiento de una cotización (QuotationSnapshotPort) | Permitir que Control Financiero y Documental recupere el plan de financiamiento simulado al emitir un contrato web. | La vigencia de la cotización se valida al solicitar la separación, cuando sus condiciones quedan congeladas; la consulta posterior debe devolver el plan aunque la cotización ya haya vencido. |
| Entrante | Control Financiero y Documental | Evento: Reserva expirada | Informar que el bloqueo de una solicitud web venció sin pago a tiempo, para mostrarla como expirada al comprador. | Correlacionar el evento con la solicitud por su requestId. |
| Entrante | Comprador e Inversionista | Comando: Simular financiamiento | Iniciar la evaluación de una alternativa de compra. | La regla exacta de inicial mínima debe ser validada. |
| Entrante | Comprador e Inversionista | Comando: Solicitar separación de lote | Iniciar una reserva desde el canal web. | Definir el comportamiento de negocio ante concurrencia. |
| Entrante | Comprador e Inversionista | Consulta: Consultar proyectos y lotes disponibles | Explorar alternativas de compra. | Ninguno documentado. |

Cotización y Separación Digital conserva una responsabilidad clara: ayudar al comprador a descubrir, evaluar y solicitar un lote. Su límite se diferencia de Gestión Comercial en Campo por el canal y el propósito de autoservicio, y de Control Financiero y Documental porque no verifica pagos ni gestiona contratos. La interacción clave consiste en comunicar una solicitud de separación hacia los contextos que administran evidencia y seguimiento posterior.

El canvas registra además los supuestos, las métricas de verificación y las preguntas abiertas del contexto.

* Supuestos: la disponibilidad se confirma siempre contra Control Financiero y Documental al registrar la solicitud, porque lo mostrado en el catálogo puede no reflejar cambios recientes; las condiciones de la cotización quedan congeladas al solicitar la separación; el comprador opera en línea y por autoservicio.
* Métricas de verificación: porcentaje de solicitudes de separación rechazadas por concurrencia; tasa de conversión de simulaciones de financiamiento en solicitudes de separación; porcentaje de solicitudes que terminan como reserva expirada.
* Preguntas abiertas: ¿cuál es el porcentaje exacto de cuota inicial mínima?; ¿en qué momento la solicitud debe pasar a seguimiento financiero?; ¿cómo se comunica al comprador el rechazo de su solicitud por concurrencia?

La [Figura 2.33](#figura-2-33) presenta el Bounded Context Canvas de Cotización y Separación Digital.

<a id="figura-2-33"></a>

**Figura 2.33**

*Bounded Context Canvas de Cotización y Separación Digital*

![Bounded Context Canvas de Cotización y Separación Digital](../assets/cap2/Bounded-Context-Canvas-Cotizacion-y-Separacion-Digital.png)

##### Bounded Context Canvas: Control Financiero y Documental

###### 1. Context Overview Definition

La [Tabla 2.83](#tabla-2-83) permite organizar la información utilizada en esta sección.

<a id="tabla-2-83"></a>

**Tabla 2.83**

*Context Overview Definition*

| Campo | Desarrollo |
| :---: | :---: |
| Nombre del Bounded Context | Control Financiero y Documental |
| Propósito de negocio | Dar seguimiento a comprobantes pendientes de verificación, disponibilizar documentos contractuales emitidos y ofrecer transparencia sobre el estado de cuenta del comprador. |
| Problema o necesidad atendida | La dependencia de archivos físicos y conciliaciones manuales genera demoras, pérdida de trazabilidad y poca visibilidad para compradores e inversionistas. |
| Actores que reciben valor | Área administrativa, control financiero, back-office, área legal, Comprador e Inversionista y empresas inmobiliarias. |
| Alcance y responsabilidades | Recibir información de comprobantes para verificación, reflejar estados de espera, aprobar o rechazar el comprobante, comunicar contratos emitidos, exponer estado de cuenta y registrar el estado de cuotas vencidas. |
| Elementos explícitamente excluidos | Captura de vouchers, extracción OCR, consulta inicial de proyectos, simulación de financiamiento, registro de prospectos y separación offline. |
| Clasificación estratégica: dominio | Supporting, como propuesta sujeta a validación, porque respalda la operación central mediante control, transparencia y documentación posterior a la separación. |
| Clasificación estratégica: modelo de negocio | Compliance enforcer, como propuesta sujeta a validación, porque controla la verificación de pagos, la emisión de contratos y el estado de cuenta. |
| Clasificación estratégica: evolución | Custom built, como propuesta sujeta a validación, porque integra reglas propias de verificación y disponibilidad con proveedores externos reemplazables. |
| Roles de dominio | Approver context, porque aprueba o rechaza la evidencia de pago antes de habilitar el contrato; Execution context, porque conduce la consolidación de separaciones, la emisión de contratos y el estado de cuenta; y Enforcer context, porque hace cumplir una única disponibilidad del lote para todos los canales. |

###### 2. Business Rules Distillation & Ubiquitous Language Capture

La [Tabla 2.84](#tabla-2-84) permite organizar la información utilizada en esta sección.

<a id="tabla-2-84"></a>

**Tabla 2.84**

*Business Rules Distillation & Ubiquitous Language Capture*

| Campo | Desarrollo |
| :---: | :---: |
| Regla de negocio o política | Cuando se recibe un comprobante de pago para una reserva pendiente, entonces el lote pasa al estado de espera de verificación financiera. |
| Decisión de negocio que controla | Determinar el estado visible de la operación mientras la evidencia aún no ha sido revisada. |
| Término del lenguaje ubicuo | Verificación financiera |
| Definición contextual del término | Revisión administrativa requerida después de recibir evidencia de pago antes de avanzar con información contractual. |
| Regla de negocio o política | El contrato se visualiza como disponible cuando ha sido emitido por el back-office. |
| Decisión de negocio que controla | Determinar la disponibilidad del contrato para consulta del comprador. |
| Término del lenguaje ubicuo | Contrato emitido |
| Definición contextual del término | Contrato preliminar y anexos que han sido generados por el back-office y pueden ponerse a disposición del comprador. |
| Regla de negocio o política | Cuando una cuota supera su vencimiento sin pago registrado, entonces se clasifica como vencida. |
| Decisión de negocio que controla | Actualizar el estado de cuenta y reflejar la situación de pago pendiente. |
| Término del lenguaje ubicuo | Cuota vencida |
| Definición contextual del término | Cuota cuyo vencimiento ya ocurrió sin que exista un pago registrado en la información disponible. |

###### 3. Capability Analysis

La [Tabla 2.85](#tabla-2-85) permite organizar la información utilizada en esta sección.

<a id="tabla-2-85"></a>

**Tabla 2.85**

*Capability Analysis*

| Capacidad de negocio | Descripción | Valor aportado | Relación con requisitos, procesos o eventos |
| :---: | :---: | :---: | :---: |
| Registrar espera de verificación financiera | Reflejar que se recibió evidencia de pago y que debe revisarse. | Da trazabilidad y transparencia sobre el avance de la separación. | US-20; Lote en espera de verificación financiera. |
| Aprobar o rechazar comprobante | Permitir que el área administrativa contraste el comprobante contra lo esperado y decida si habilita el contrato o requiere un sustituto. | Es la decisión que transforma la espera de verificación en un resultado concreto para el comprador. | US-54. |
| Disponibilizar contratos emitidos | Permitir que el comprador visualice contratos y anexos una vez emitidos. | Reduce dependencia de documentos físicos y mejora confianza. | US-21; Contrato emitido. |
| Registrar conformidad preliminar | Recoger la aceptación preliminar de términos contractuales en el portal. | Apoya la agilización del proceso administrativo de firmas. | US-22. |
| Exponer estado de cuenta | Mostrar monto pagado, saldo pendiente y avance de pagos. | Incrementa la transparencia financiera para el comprador. | US-23. |
| Comunicar vencimiento de cuotas | Reflejar cuotas vencidas y habilitar alertas de pago. | Facilita el seguimiento de obligaciones pendientes. | US-24; Cuota vencida. |

###### 4. Dependencies Capture

La [Tabla 2.86](#tabla-2-86) permite organizar la información utilizada en esta sección.

<a id="tabla-2-86"></a>

**Tabla 2.86**

*Dependencies Capture*

| Tipo | Origen o destino | Mensaje, dato, evento o dependencia | Propósito | Riesgo o punto de validación |
| :---: | :---: | :---: | :---: | :---: |
| Entrante | Catálogo Inmobiliario | Evento: Lote publicado en catálogo | Dar de alta el lote como inventario canónico disponible para separación. | Validar que el lote llegue con todos los datos requeridos para su disponibilidad comercial. |
| Entrante | Gestión de Comprobantes | Evento: Comprobante de pago recibido | Iniciar el estado de espera de verificación financiera. | No se documentan los criterios definitivos de aprobación o rechazo. |
| Entrante | Gestión Comercial en Campo | Comando: Sincronizar registros pendientes; consulta: Consultar disponibilidad y ficha de lotes | Consolidar información comercial originada en campo y proveer la información de lotes que consulta el agente. | Validar la información necesaria para mantener trazabilidad. |
| Entrante | Cotización y Separación Digital | Consulta: Consultar disponibilidad y datos de lote y proyecto; comando: Bloquear lote para la solicitud de separación | Conocer la intención de reserva generada desde la web y resolver la concurrencia en un solo lugar. | Determinar cuándo la solicitud debe pasar a seguimiento financiero. |
| Saliente | Comprador e Inversionista | Evento: Lote en espera de verificación financiera | Informar el estado posterior a la recepción de evidencia. | Validar el nivel de detalle que debe exponerse al comprador. |
| Saliente | Comprador e Inversionista | Evento: Contrato emitido | Comunicar la disponibilidad del contrato preliminar. | Confirmar reglas y responsables de emisión. |
| Entrante | Comprador e Inversionista | Consultas: Consultar contrato digital y Consultar estado de cuenta | Permitir consulta del contrato, pagos, saldo y cuotas. | Validar la fuente de datos y reglas de actualización sin definir tecnología. |
| Saliente | Gestión Comercial en Campo | Evento: Registros sincronizados o Conflicto de disponibilidad detectado | Comunicar el resultado de consolidación de operaciones originadas offline. | Definir la autoridad que resuelve la disponibilidad final del lote. |
| Saliente | Cotización y Separación Digital | Consulta: Consultar plan de financiamiento de una cotización (QuotationSnapshotPort) | Recuperar el plan de financiamiento simulado para generar el estado de cuenta de un contrato web. | Es la única relación donde este contexto consulta a otro en vez de ser consultado. |
| Saliente | Cotización y Separación Digital | Evento: Reserva expirada | Informar que el bloqueo de una solicitud web venció sin pago a tiempo. | Correlacionar el evento con la solicitud por su requestId. |
| Entrante | Back-office / Control financiero | Comandos: Aprobar o rechazar comprobante y Emitir contrato | Resolver la verificación financiera y habilitar el contrato. | No se documentan los criterios definitivos de aprobación o rechazo. |
| Saliente | Stripe (pasarela de pagos) | Comando: Iniciar cobro de cuota | Cobrar una cuota del estado de cuenta. | Stripe no abre cuentas a empresas con sede en Perú, así que el proveedor debe poder reemplazarse sin tocar las reglas de pago. |
| Entrante | Stripe (pasarela de pagos) | Evento: Pago confirmado | Registrar el pago de una cuota. | Validar la autenticidad, el monto y la moneda de la confirmación. |
| Saliente | DocuSeal (firma electrónica) | Comando: Enviar contrato a firma | Obtener la firma del contrato emitido. | En el alcance académico se usa DocuSeal Cloud en modo de prueba. Su firma no pertenece a la IOFE, así que el contrato incluye una cláusula en la que las partes la aceptan. |
| Entrante | DocuSeal (firma electrónica) | Evento: Contrato firmado | Registrar la firma del contrato. | Validar la firma del webhook y consultar el envío en el proveedor antes de registrar la firma. |
| Saliente | Brevo (correo) | Comando: Enviar alerta de cuota | Avisar al comprador de cuotas por vencer o vencidas. | Ninguno documentado. |

Control Financiero y Documental mantiene cohesión al reunir los estados y documentos que sustentan la relación posterior a la separación. Se diferencia de Gestión de Comprobantes porque no captura ni extrae información del voucher, y se diferencia de Cotización y Separación Digital porque no participa en la exploración ni en la decisión inicial de compra. Sus interacciones más relevantes parten de la recepción de comprobantes y culminan en la transparencia ofrecida al comprador mediante contratos y estados de cuenta.

El canvas registra además los supuestos, las métricas de verificación y las preguntas abiertas del contexto.

* Supuestos: la separación solo se consolida cuando existe evidencia de pago verificada; la verificación del comprobante es una decisión humana del back-office; los proveedores de pago, firma y correo pueden reemplazarse sin tocar las reglas del contexto.
* Métricas de verificación: tiempo entre Comprobante de pago recibido y la decisión de verificación; porcentaje de comprobantes rechazados que requieren un sustituto; número de conflictos de disponibilidad detectados por periodo.
* Preguntas abiertas: ¿cuáles son los criterios definitivos de aprobación o rechazo de un comprobante?; ¿quién es responsable de emitir el contrato y bajo qué reglas?; ¿qué nivel de detalle del estado de la operación se expone al comprador?

La [Figura 2.34](#figura-2-34) presenta el Bounded Context Canvas de Control Financiero y Documental.

<a id="figura-2-34"></a>

**Figura 2.34**

*Bounded Context Canvas de Control Financiero y Documental*

![Bounded Context Canvas de Control Financiero y Documental](../assets/cap2/Bounded-Context-Canvas-Control-Financiero-y-Documental.png)

##### Bounded Context Canvas: Catálogo Inmobiliario

###### 1. Context Overview Definition

La [Tabla 2.87](#tabla-2-87) permite organizar la información utilizada en esta sección.

<a id="tabla-2-87"></a>

**Tabla 2.87**

*Context Overview Definition*

| Campo | Desarrollo |
| :---: | :---: |
| Nombre del Bounded Context | Catálogo Inmobiliario |
| Propósito de negocio | Permitir que el área administrativa registre y publique proyectos y lotes con su información comercial y geoespacial, como origen del inventario que el resto del sistema consulta o cuyo estado modifica. |
| Problema o necesidad atendida | Ningún contexto documenta cómo se origina el inventario de lotes; sin un alta explícita, los demás contextos no tendrían sobre qué operar. |
| Actores que reciben valor | Administrador / Back-office de Catálogo; de forma indirecta, Agente Comercial de Campo, Comprador e Inversionista y Control Financiero y Documental, que dependen de un catálogo completo y correcto. |
| Alcance y responsabilidades | Registrar proyectos, registrar lotes con sus dimensiones, precio base y polígono catastral, y publicarlos para su disponibilidad comercial. |
| Elementos explícitamente excluidos | Disponibilidad comercial posterior a la publicación, bloqueo, separación, venta y verificación financiera del lote. |
| Clasificación estratégica: dominio | Supporting, como propuesta sujeta a validación, porque habilita al resto del sistema sin participar directamente en la venta. |
| Clasificación estratégica: modelo de negocio | Engagement creator, como propuesta sujeta a validación, porque publica la oferta que agentes y compradores exploran. |
| Clasificación estratégica: evolución | Product, como propuesta sujeta a validación, porque la gestión de catálogos es un problema ya conocido en el mercado. |
| Roles de dominio | Specification context, porque define la ficha técnica del lote que los demás contextos toman como referencia. |

###### 2. Business Rules Distillation & Ubiquitous Language Capture

La [Tabla 2.88](#tabla-2-88) permite organizar la información utilizada en esta sección.

<a id="tabla-2-88"></a>

**Tabla 2.88**

*Business Rules Distillation & Ubiquitous Language Capture*

| Campo | Desarrollo |
| :---: | :---: |
| Regla de negocio o política | Un lote no puede publicarse sin polígono catastral, precio base y proyecto asociado completos. |
| Decisión de negocio que controla | Determinar si un lote recién creado puede habilitarse para su disponibilidad comercial. |
| Término del lenguaje ubicuo | Alta de Lote |
| Definición contextual del término | Proceso administrativo de registrar un lote nuevo con sus datos comerciales y geoespaciales, previo a su publicación. |
| Regla de negocio o política | Un lote solo puede crearse dentro de un proyecto previamente registrado. |
| Decisión de negocio que controla | Determinar si el alta de un lote es válida o debe rechazarse por falta de proyecto asociado. |
| Término del lenguaje ubicuo | Polígono Catastral |
| Definición contextual del término | Conjunto de coordenadas georreferenciadas que delimitan la forma y ubicación exacta de un lote dentro del plano del proyecto. |

###### 3. Capability Analysis

La [Tabla 2.89](#tabla-2-89) permite organizar la información utilizada en esta sección.

<a id="tabla-2-89"></a>

**Tabla 2.89**

*Capability Analysis*

| Capacidad de negocio | Descripción | Valor aportado | Relación con requisitos, procesos o eventos |
| :---: | :---: | :---: | :---: |
| Registrar proyecto | Dar de alta un proyecto inmobiliario con nombre, ubicación y etapas. | Habilita la carga posterior de lotes asociados. | US-51; Proyecto creado. |
| Registrar lote | Dar de alta un lote con dimensiones, precio base y polígono catastral. | Completa la ficha técnica necesaria antes de publicar el lote. | US-52; Lote creado. |
| Publicar lote al catálogo | Habilitar un lote ya creado para su disponibilidad comercial. | Permite que el resto del ecosistema consulte o tome como referencia el lote. | US-53; Lote publicado en catálogo. |

###### 4. Dependencies Capture

La [Tabla 2.90](#tabla-2-90) permite organizar la información utilizada en esta sección.

<a id="tabla-2-90"></a>

**Tabla 2.90**

*Dependencies Capture*

| Tipo | Origen o destino | Mensaje, dato, evento o dependencia | Propósito | Riesgo o punto de validación |
| :---: | :---: | :---: | :---: | :---: |
| Saliente | Control Financiero y Documental | Evento: Lote publicado en catálogo | Dar de alta el lote como inventario canónico disponible para separación. | Validar que el lote llegue con todos los datos requeridos para su disponibilidad comercial. |
| Entrante | Administrador / Back-office de Catálogo | Comandos: Crear proyecto, Crear lote, Publicar lote al catálogo | Originar el inventario del sistema. | Ninguno documentado; es el punto de entrada de todo el inventario. |
| Saliente | Administrador / Back-office de Catálogo | Eventos: Proyecto creado y Lote creado | Confirmar el alta del proyecto y del lote. | Ninguno documentado. |

Catálogo Inmobiliario mantiene cohesión al concentrar las decisiones sobre el origen y la calidad de los datos del inventario, antes de que cualquier otro contexto pueda leerlo o cambiar su estado comercial. Se diferencia de Control Financiero y Documental porque no decide disponibilidad, bloqueo ni venta; su responsabilidad termina al publicar un lote con su ficha técnica completa. Su interacción más relevante es la publicación del lote, que consolida el inventario canónico en Control Financiero y Documental.

El canvas registra además los supuestos, las métricas de verificación y las preguntas abiertas del contexto.

* Supuestos: solo el back-office de catálogo crea y publica inventario; después de la publicación, la disponibilidad comercial del lote pertenece a Control Financiero y Documental; el lote se publica con su ficha técnica completa y no requiere datos adicionales para ofrecerse.
* Métricas de verificación: porcentaje de lotes publicados que llegan a Control Financiero y Documental con la ficha completa; tiempo entre el alta de un lote y su publicación; número de correcciones a la ficha de un lote posteriores a su publicación.
* Preguntas abiertas: ¿cómo se corrige o se retira un lote que ya fue publicado?; ¿quién gestiona los cambios de precio base o de etapas después de la publicación?

La [Figura 2.35](#figura-2-35) presenta el Bounded Context Canvas de Catálogo Inmobiliario.

<a id="figura-2-35"></a>

**Figura 2.35**

*Bounded Context Canvas de Catálogo Inmobiliario*

![Bounded Context Canvas de Catálogo Inmobiliario](../assets/cap2/Bounded-Context-Canvas-Catalogo-Inmobiliario.png)

<a id="252-context-mapping"></a>

### 2.5.2. Context Mapping

El Context Map define cómo se relacionan los cinco Bounded Contexts identificados en los canvases y, sobre todo, quién se adapta a quién cuando dos contextos necesitan comunicarse. Antes de fijarlo, el equipo evaluó cuatro alternativas de partición siguiendo las preguntas del proceso de Context Mapping: qué pasaría si se unen dos contextos, si se parte uno, si se mueve una capability a otro contexto o si se crea un shared service.

La [Tabla 2.91](#tabla-2-91) permite organizar la información utilizada en esta sección.

<a id="tabla-2-91"></a>

**Tabla 2.91**

*Context Mapping*

|                                            Alternativa evaluada                                             |           Pregunta de diseño            |                                  Ventaja                                   |                                                                                                                                                                                Motivo del descarte                                                                                                                                                                                |
|:-----------------------------------------------------------------------------------------------------------:|:---------------------------------------:|:--------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Unir Gestión Comercial en Campo y Cotización y Separación Digital en un solo contexto "Separación de Lotes" |   ¿Qué pasa si se unen dos contextos?   |     Un único modelo de separación y una sola regla de disponibilidad.      |                                               Los dos contextos atienden actores, canales y reglas distintas: el agente opera offline y sincroniza después, mientras que el comprador opera en línea con bloqueo inmediato por concurrencia. Unirlos mezclaría el modelo offline, que es el diferenciador, con el autoservicio web.                                               |
|                   Dejar Gestión de Comprobantes dentro de Control Financiero y Documental                   |  ¿Qué pasa si se mueve una capability?  | Evita una relación entre contextos: el comprobante nace donde se verifica. |                                                               La captura y la lectura OCR ocurren en campo, sin conexión y con reglas de legibilidad propias; la verificación es una decisión del back-office. Juntarlos llevaría la lógica de OCR a un contexto financiero y ataría dos ciclos de vida distintos.                                                                |
|               Extraer un contexto "Inventario de Lotes" como shared service de disponibilidad               | ¿Qué pasa si se crea un shared service? |           Una sola autoridad explícita sobre el estado del lote.           | El estado del lote solo cambia por separaciones y por la verificación del pago. Crear un contexto aparte duplicaría el modelo de lote y agregaría un salto en cada separación. Se asigna la autoridad a Control Financiero y Documental, porque la separación solo se consolida cuando existe evidencia verificada. Si la gestión de etapas y precios crece, se extraerá después. |
|           Partir Control Financiero y Documental en "Control Financiero" y "Gestión Contractual"            |   ¿Qué pasa si se parte un contexto?    |        Aísla la integración con el proveedor de firma electrónica.         |                                                         La emisión del contrato se dispara por la verificación financiera y la ejecuta el mismo back-office. Separarlos crearía una relación muy conversacional entre dos contextos pequeños. Es el primer candidato a extraerse cuando se integre la firma electrónica.                                                          |

Estas cuatro alternativas se evaluaron sobre los contextos ya identificados en el Candidate Context Discovery original, el cual no contemplaba un origen explícito del inventario: el lote se trataba como un dato ya existente. Al incorporar la responsabilidad de alta y publicación de proyectos y lotes, se añadió Catálogo Inmobiliario como un quinto contexto, sin reabrir las cuatro alternativas anteriores: su responsabilidad de crear y publicar es distinta de la de cualquiera de los contextos ya evaluados, que solo leen el lote o cambian su estado comercial una vez publicado.

A partir de estas decisiones se obtiene el siguiente mapa de contextos.

La [Figura 2.36](#figura-2-36) presenta el Context Map de InmoNode.

<a id="figura-2-36"></a>

**Figura 2.36**

*Context Map de InmoNode*

![Context Map de InmoNode](../assets/cap2/Context-Map.png)

El mapa definitivo usa cinco patrones de relación de Domain-Driven Design. En cada relación la flecha va del contexto upstream (U) al downstream (D).

La [Tabla 2.92](#tabla-2-92) permite organizar la información utilizada en esta sección.

<a id="tabla-2-92"></a>

**Tabla 2.92**

*Context Mapping*

|            Upstream             |           Downstream            |                       Patrón                        |                                                                                                                      Qué se intercambia                                                                                                                      |
|:-------------------------------:|:-------------------------------:|:---------------------------------------------------:|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Catálogo Inmobiliario | Control Financiero y Documental | Open Host Service / Published Language | Evento Lote publicado en catálogo, con la ficha técnica completa del lote (dimensiones, precio base y polígono catastral), expuesto como contrato público que Control Financiero y Documental consume para dar de alta el inventario canónico; y eventos Proyecto creado y Proyecto activado, que mantienen su proyección de proyectos. |
| Control Financiero y Documental |   Gestión Comercial en Campo    |                  Customer/Supplier                  | Gestión Comercial en Campo, como customer y core, define el contrato de sincronización de los registros pendientes. Control Financiero y Documental consolida la información y responde con Registros sincronizados o Conflicto de disponibilidad detectado. |
| Control Financiero y Documental | Cotización y Separación Digital | Open Host Service / Published Language / Anti-corruption Layer | Consulta de la disponibilidad consolidada de lotes y bloqueo temporal del lote al registrar la solicitud web, expuestos como servicio con contrato público que Cotización y Separación Digital traduce a su propio value object de solo lectura (LotSnapshot) en lugar de adoptar el modelo upstream sin cambios. Así la concurrencia se resuelve en un solo lugar. El bloqueo se pide con el requestId de la solicitud y es idempotente por él, y el vencimiento del bloqueo vuelve a Cotización y Separación Digital como evento Reserva expirada. |
|   Gestión Comercial en Campo    |     Gestión de Comprobantes     |     Published Language / Anti-corruption Layer      |                                                                                                                    Evento Lote separado.                                                                                                                     |
| Cotización y Separación Digital |     Gestión de Comprobantes     |     Published Language / Anti-corruption Layer      |                    Evento Solicitud de separación registrada. La capa anticorrupción de Gestión de Comprobantes traduce este evento y el anterior a un único concepto propio, la operación de separación, a la que se asocia el voucher.                     |
|     Gestión de Comprobantes     | Control Financiero y Documental |                  Customer/Supplier                  |                                         Evento Comprobante de pago recibido con monto, fecha y código de operación. Control Financiero y Documental, como customer, define qué campos necesita para la verificación.                                         |
|       Motor OCR (ML Kit)        |     Gestión de Comprobantes     |                Anti-corruption Layer                |                                Un adaptador aísla la lectura OCR de la librería elegida, de modo que puede reemplazarse por otra API de visión si el spike de precisión no alcanza el 85 % sin tocar las reglas del voucher.                                 |
|   Pasarela de pagos (Stripe)    | Control Financiero y Documental |                Anti-corruption Layer                |                                                           Un adaptador traduce los resultados de la pasarela a pagos registrados. Se usa Stripe en modo de prueba; como Stripe no abre cuentas a empresas con sede en Perú, en producción podría reemplazarse por un adquirente local (por ejemplo, Niubiz o Izipay) sin tocar las reglas de pago.                                                           |
| Firma electrónica (DocuSeal)    | Control Financiero y Documental |                Anti-corruption Layer                |                                                                           Un adaptador envía a firma una hoja que cita el SHA-256 del contrato emitido y traduce el webhook de "firmado" al evento propio del contrato. En el alcance académico se usa DocuSeal Cloud en modo de prueba. Como su firma no pertenece a la IOFE, el contrato incluye una cláusula en la que las partes la aceptan; un proveedor acreditado lo reemplazaría detrás del mismo adaptador.                                                                            |
|          Brevo (SMTP)           | Control Financiero y Documental |                     Conformist                      |                                                                Se usa el envío por SMTP del proveedor tal como viene; no se justifica traducir un servicio de envío que no forma parte del dominio.                                                                |
| Cotización y Separación Digital | Control Financiero y Documental | Open Host Service / Anti-corruption Layer | Plan de financiamiento de una Quotation (inicial, plazo, tasa y cronograma de cuotas), consultado con `QuotationSnapshotPort.getFinancingPlan` y traducido por `FinancingPlanServiceImpl` para generar el estado de cuenta de un contrato web. Es la única relación donde Control Financiero y Documental actúa como downstream: sobre disponibilidad sigue siendo upstream, pero sobre el plan de financiamiento simulado, Cotización y Separación Digital es la única fuente de verdad. |

No se usa Shared Kernel: ningún contexto comparte código de dominio con otro. El concepto de lote, por ejemplo, significa algo distinto en cada uno: una ficha técnica en proceso de alta en Catálogo Inmobiliario, una unidad disponible para ofrecer en Gestión Comercial en Campo, una alternativa para simular en Cotización y Separación Digital y un activo con saldo y cuotas en Control Financiero y Documental. Los datos que un contexto necesita de otro le llegan por eventos o por consultas con un contrato explícito, lo que permite que cada integrante del equipo trabaje en un contexto sin bloquear a los demás.

<a id="253-software-architecture"></a>

### 2.5.3. Software Architecture

#### 2.5.3.1. Software Architecture Context Level Diagrams

El diagrama de contexto representa la visión de más alto nivel de InmoNode. Establece las fronteras del sistema y muestra sus relaciones con los actores humanos (Agente Comercial de Campo, Comprador e Inversionista, Administrador / Back-office de Catálogo, y Área administrativa y control financiero) y con los sistemas externos que habilitan la operación: los bancos, donde ocurre el pago cuya evidencia recibe InmoNode; la pasarela de pagos; el proveedor de firma electrónica; y el servicio de correo.

La [Figura 2.37](#figura-2-37) presenta el diagrama de contexto de InmoNode.

<a id="figura-2-37"></a>

**Figura 2.37**

*Diagrama de contexto de InmoNode*

![Diagrama de contexto de InmoNode](../assets/cap2/C4-Context.png)

#### 2.5.3.2. Software Architecture Container Level Diagrams

El diagrama de contenedores descompone InmoNode en sus unidades ejecutables y de almacenamiento, con la tecnología de cada una y los límites de comunicación entre ellas. La aplicación móvil del agente guarda el catálogo y los registros pendientes en una base de datos local cifrada y lee el voucher en el dispositivo con ML Kit, lo que sostiene la operación sin conexión. La aplicación web reúne el portal del comprador y el panel de back-office. Los Servicios RESTful implementan los cinco bounded contexts como módulos de un monolito modular, con un esquema de PostgreSQL por contexto. A ellos se suma un sexto módulo, Identidad y Acceso, que no es un bounded context de negocio sino un Generic Subdomain compartido: concentra el registro de cuentas y la autenticación (US-01, US-14) y emite los JSON Web Tokens que un middleware, replicado en el mismo proceso por cada uno de los cinco módulos, valida en toda petición a un endpoint protegido (US-31), sin que ninguno de los cinco tenga que modelar su propio concepto de usuario o credencial. Los archivos se suben directamente al repositorio de archivos mediante URLs pre-firmadas, y la generación de PDFs se atiende de forma asíncrona a través del broker de mensajes para no afectar los tiempos de respuesta de la API.

La [Figura 2.38](#figura-2-38) presenta el diagrama de contenedores de InmoNode.

<a id="figura-2-38"></a>

**Figura 2.38**

*Diagrama de contenedores de InmoNode*

![Diagrama de contenedores de InmoNode](../assets/cap2/C4-Container.png)

A diferencia de los cinco bounded contexts, Identidad y Acceso no nació de una capability descubierta en el EventStorming ni tiene Bounded Context Canvas propio, porque es un Generic Subdomain sin reglas de negocio inmobiliario y no exige la misma ceremonia estratégica. Su diseño se resume en cuatro piezas: `User` (Aggregate Root: id, email, passwordHash, role, status) con `{static} register(email, password): User` —crea el perfil en estado `INACTIVE` y genera el token de verificación (US-14, Escenario 1), o rechaza el registro si el correo ya existe (US-14, Escenario 2)—, `verifyEmail(token)`, `authenticate(password): String` —valida la contraseña y retorna el JWT firmado (US-01, Escenario 1)— y `recordFailedAttempt()` —bloquea la cuenta 15 minutos al quinto intento consecutivo fallido (US-01, Escenario 2)—; `AuthController` (POST /api/v1/auth/register, POST /api/v1/auth/login, POST /api/v1/auth/verify-email); `AuthCommandServiceImpl`, que resuelve esos comandos; y `JwtTokenProvider` junto con `JwtAuthenticationFilter`, replicado en el mismo proceso dentro de cada uno de los cinco módulos, que rechaza con HTTP 401 un token inválido o expirado antes de ejecutar la lógica de negocio (US-31, Escenario 1) y, si es válido, extrae sus claims y los inyecta en el contexto de la petición (US-31, Escenario 2). `UserRepositoryImpl` persiste sobre el esquema `identity_access`, separado de los cinco esquemas de negocio.

Validar el token solo prueba quién llama; qué puede hacer se decide con dos reglas adicionales, que cada módulo aplica después de `JwtAuthenticationFilter` y antes de ejecutar el caso de uso. La primera es por rol: `role` toma uno de cuatro valores, uno por actor (`BUYER`, `FIELD_AGENT`, `CATALOG_ADMIN`, `FINANCE_ADMIN`), y cada endpoint declara cuáles admite. Solo `FINANCE_ADMIN` accede a la cola de verificación, aprueba o rechaza evidencias y vinculaciones de cuenta, y emite contratos. Solo `CATALOG_ADMIN` da de alta y publica proyectos y lotes. Solo `FIELD_AGENT` invoca `/api/v1/field-sync/*`, y el servidor toma el `agentId` del token, no del payload. Los endpoints del portafolio, contratos, estados de cuenta, reservas y comprobantes web exigen `BUYER`. La segunda regla es de pertenencia y la aplica el servicio de aplicación de cada módulo, porque solo él conoce el recurso: un comprador accede a una reserva, un contrato o un estado de cuenta solo si pertenece al `Buyer` vinculado a su cuenta mediante una `AccountLinkRequest` aprobada, o si es una reserva que él mismo solicitó (`requesterUserId`), según lo descrito en Control Financiero y Documental. Los endpoints `/buyers/me/*` resuelven el comprador desde el token y nunca reciben su identificador en la ruta. Ante un recurso ajeno se responde HTTP 404 en lugar de 403, para no revelar que existe.

Los POST que el cliente puede reintentar tras perder la respuesta exigen el header `Idempotency-Key`, un UUID que el portal genera una sola vez por intención del usuario: solicitar una separación, adjuntar un comprobante web e iniciar el pago de una cuota. Cada módulo guarda en su propia tabla `idempotency_keys` la pareja usuario–clave, un hash del cuerpo y la respuesta, durante 24 horas. Si llega la misma clave con el mismo cuerpo, devuelve la respuesta guardada sin volver a ejecutar el caso de uso; con un cuerpo distinto, responde HTTP 422. Así, un segundo POST de separación devuelve la misma `SeparationRequest` y su `requestId`, y un segundo POST de comprobante devuelve el mismo `voucherId`, en lugar de crear otros. La sincronización de campo no necesita este header porque sus registros ya traen identificadores generados en el dispositivo.

#### 2.5.3.3. Software Architecture Deployment Diagrams

El diagrama de despliegue ubica los contenedores sobre los nodos de infraestructura del entorno de despliegue del proyecto, que se apoya en servicios con plan gratuito acordes con el alcance académico. La aplicación móvil y su base de datos local corren en el dispositivo Android del agente, al que el APK se distribuye mediante Firebase App Distribution; la aplicación web, compilada con Flutter Web, y la landing page se publican como sitios estáticos en Vercel y se ejecutan en el navegador. Los Servicios RESTful corren como un contenedor Docker en Render (región Virginia); la base de datos es PostgreSQL administrado por Supabase, en la región us-east-1 para mantenerla cerca de la API; el caché del catálogo es un caché en memoria (Caffeine) dentro del mismo proceso; el broker es RabbitMQ administrado por CloudAMQP; y los archivos se guardan en un bucket privado de Supabase Storage, al que se accede por su API compatible con S3. La pasarela de pagos (Stripe, en modo de prueba), el proveedor de firma electrónica (DocuSeal Cloud, en modo de prueba) y el servicio de correo (Brevo, por SMTP) se consumen como servicios de terceros. Un pipeline de GitHub Actions compila y prueba cada Pull Request (US-50), y los cambios fusionados en `main` se despliegan en Render y Vercel. En local, Docker Compose levanta PostgreSQL, RabbitMQ, un almacenamiento compatible con S3 (por ejemplo MinIO) y un servidor SMTP de pruebas (por ejemplo Mailpit), de modo que el equipo desarrolla sin depender de cuentas externas.

Este despliegue se aparta de la referencia que se tomaría en producción (Amazon ECS con Fargate, RDS para PostgreSQL con Multi-AZ, ElastiCache, Amazon MQ, S3, CloudFront y SES) en cuatro decisiones que conviene dejar explícitas:

*   **El servicio de documentos PDF no corre como contenedor separado.** Su consumidor del broker se ejecuta dentro del mismo proceso de los Servicios RESTful. Una instancia gratuita de Render se suspende tras unos minutos sin tráfico HTTP, y un servicio que solo escucha una cola nunca recibiría ese tráfico, por lo que dejaría los pedidos de PDF sin atender. El procesamiento sigue siendo asíncrono a través del broker, pero comparte memoria y CPU con la API; por eso el consumidor se configura con concurrencia 1.
*   **El caché es de una sola instancia.** La purga por cambio de estado del lote es coherente mientras exista una única instancia de la API. Si se escalara a varias, el adaptador del caché debería reimplementarse sobre Redis sin cambiar el dominio ni los servicios de aplicación.
*   **El plan gratuito de la base de datos no incluye respaldos administrados ni alta disponibilidad.** El volcado diario de US-35 se programa como un workflow de GitHub Actions con disparador `schedule` que ejecuta `pg_dump` y guarda el archivo comprimido en un bucket de respaldos.
*   **La instancia gratuita de Render se suspende tras un periodo sin uso**, y la primera petición posterior tarda en responder. La aplicación móvil lo tolera porque reintenta la sincronización en el siguiente ciclo sin perder registros (US-32).

La [Figura 2.39](#figura-2-39) presenta el diagrama de despliegue de InmoNode (servicios con plan gratuito).

<a id="figura-2-39"></a>

**Figura 2.39**

*Diagrama de despliegue de InmoNode (servicios con plan gratuito)*

![Diagrama de despliegue de InmoNode (servicios con plan gratuito)](../assets/cap2/C4-Deployment.png)

<a id="26-tactical-level-domain-driven-design"></a>

## 2.6. Tactical-Level Domain-Driven Design

Esta sección detalla el diseño a nivel de código y base de datos para cada uno de los Bounded Contexts identificados en la arquitectura del sistema InmoNode.

<a id="261-bounded-context-gestion-comercial-en-campo"></a>

### 2.6.1. Bounded Context: Gestión Comercial en Campo

Gestión Comercial en Campo es el contexto **core** de InmoNode: sostiene la atención comercial *in situ* del Agente Comercial de Campo y es el único contexto diseñado para operar completamente sin conexión. Registra las intenciones de compra (separaciones), sincroniza el catálogo de lotes descargado al iniciar la jornada y permite al agente continuar trabajando cuando la conectividad se pierde, sin bloquear la venta ni duplicar información al recuperarla. En el Context Map actúa como *customer* en la relación Customer/Supplier con Control Financiero y Documental, que consolida sus registros pendientes y decide su resultado final, y como *upstream* en una relación Published Language / Anti-corruption Layer hacia Gestión de Comprobantes, a la que solo expone el evento `Lote separado`.

Su modelo gira en torno a tres agregados. **Lot** representa el inventario descargado en el dispositivo y decide, con la información local disponible, si un terreno puede seleccionarse o si ya fue tomado. **Prospect** representa a la persona interesada captada en el terreno, con sus datos de contacto iniciales. **Reservation** es la intención formal de bloqueo del lote: vincula al prospecto y el lote seleccionado junto con las condiciones de financiamiento acordadas con el agente (inicial, plazo y tasa), y es la transacción comercial crítica que debe reconciliarse contra la disponibilidad central. Prospect y Reservation tienen cada uno su propio estado de sincronización, porque ambos viajan al servidor: el prospecto, para no perder la oportunidad comercial aunque no llegue a separar; la reserva, para resolver la disponibilidad. Se separaron en agregados distintos porque sus ciclos de vida no coinciden: el catálogo de lotes se actualiza de forma masiva y periódica, los prospectos pueden generarse y sincronizarse sin llegar a separar un lote, y solo la reserva regresa del servidor con un resultado de negocio (sincronizada o en conflicto).

Por ser *offline-first*, el contexto no puede depender de que el servidor asigne identificadores: `ReservationId` y `ProspectId` se generan como UUID en el propio dispositivo al momento de la captura, de modo que dos agentes sin conexión puedan crear registros de forma simultánea sin colisionar cuando ambos se sincronicen. La disponibilidad, en cambio, se resuelve de forma eventual: `Lot.reserve()` solo valida contra el catálogo descargado localmente, por lo que una separación puede aceptarse en el dispositivo y ser rechazada más tarde por Control Financiero y Documental si el lote ya fue tomado por otro canal; esa respuesta se traduce en el estado `CONFLICT` de la reserva —el evento `Conflicto de disponibilidad detectado` identificado en el EventStorming— en lugar de perderse silenciosamente o quedar indefinida.

#### 2.6.1.1. Domain Layer

La [Tabla 2.93](#tabla-2-93) permite identificar las entidades, reglas y responsabilidades del dominio.

<a id="tabla-2-93"></a>

**Tabla 2.93**

*Domain Layer — Bounded Context: Gestión Comercial en Campo*

<table>
  <colgroup><col width="22%"><col width="13%"><col width="27%"><col width="38%"></colgroup>
  <thead>
    <tr>
      <th>Clase</th>
      <th>Tipo</th>
      <th>Propósito</th>
      <th>Atributos y métodos principales</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Reservation</b></td>
      <td>Aggregate Root</td>
      <td>Entidad principal que enlaza al prospecto, el lote, la intención de compra y las condiciones de financiamiento acordadas por el agente. Su estado de sincronización, a diferencia del de Prospect, incluye el resultado de negocio que devuelve el servidor.</td>
      <td>id, lotId, prospectId, agreedTerms, reservation<wbr>Date, status. <code>create(lot, prospect, agreedTerms, agentId)</code> [factoría estática], <code>confirmSync()</code>, <code>mark<wbr>As<wbr>Conflicted(<wbr>)</code>, <code>mark<wbr>Sync<wbr>Failed(<wbr>)</code>, <code>cancel()</code>.</td>
    </tr>
    <tr>
      <td><b>Lot</b></td>
      <td>Aggregate Root</td>
      <td>Representa un terreno descargado en el catálogo local. Separa el estado que informa el servidor (<code>centralStatus</code>) de la ocupación local todavía no sincronizada (<code>pending<wbr>Reservation<wbr>Id</code>), para que una descarga del catálogo nunca borre una separación hecha sin conexión.</td>
      <td>id (el mismo lotId de Catálogo Inmobiliario), projectId, stageId, dimensions, polygon, price, centralStatus, version (la del servidor), pending<wbr>Reservation<wbr>Id. <code>reserve(<wbr>reservation<wbr>Id)</code>, <code>release()</code>, <code>apply<wbr>Central<wbr>State(<wbr>status)</code>, <code>markAsTaken()</code>, <code>isAvailable()</code> [verdadero solo si <code>centralStatus = AVAILABLE</code> y no hay <code>pending<wbr>Reservation<wbr>Id</code>].</td>
    </tr>
    <tr>
      <td><b>Prospect</b></td>
      <td>Aggregate Root</td>
      <td>Representa a un cliente potencial captado en el campo. Sincroniza de forma independiente a si llega o no a separar un lote, para no perder la oportunidad comercial.</td>
      <td>id, dni (inmutable una vez sincronizado), fullName, phoneNumber, maritalStatus, version, syncStatus. <code>register(dni, fullName, phoneNumber)</code> [factoría estática], <code>update<wbr>Contact<wbr>Info(<wbr>phone<wbr>Number)</code> y <code>set<wbr>Marital<wbr>Status(<wbr>status)</code> [incrementan <code>version</code> y devuelven el prospecto a <code>PENDING_SYNC</code>], <code>confirm<wbr>Sync(<wbr>version)</code>, <code>mark<wbr>Validation<wbr>Failed(<wbr>reason)</code>.</td>
    </tr>
    <tr>
      <td><b>Money</b></td>
      <td>Value Object</td>
      <td>Representa montos monetarios de forma inmutable, evitando la manipulación directa de decimales para la cuota inicial o el precio del lote.</td>
      <td>amount, currency. <code>plus(other)</code>, <code>isPositive()</code>, <code>equals(other)</code>.</td>
    </tr>
    <tr>
      <td><b>Agreed<wbr>Financing<wbr>Terms</b></td>
      <td>Value Object</td>
      <td>Condiciones de financiamiento que el agente acuerda con el prospecto en campo, sin simulación previa en el portal: son las que Control Financiero y Documental usará para verificar el pago inicial y generar el cronograma real.</td>
      <td>agreedPrice (Money, el precio del lote al separar), initialAmount (Money), termMonths, interestRate (efectiva anual, 4 decimales). <code>is<wbr>Valid<wbr>For(<wbr>lot<wbr>Price)</code>.</td>
    </tr>
    <tr>
      <td><b>LotDimensions</b></td>
      <td>Value Object</td>
      <td>Define las medidas del terreno (frente, fondo, área total) para facilitar la visualización técnica en el catálogo.</td>
      <td>front, depth, totalArea.</td>
    </tr>
    <tr>
      <td><b>Reservation<wbr>Status</b></td>
      <td>Enumeración</td>
      <td>Estado de sincronización de una reserva frente a la información central.</td>
      <td>PENDING_SYNC / SYNCED / CONFLICT / FAILED / FAILED_<wbr>VALIDATION.</td>
    </tr>
    <tr>
      <td><b>LotStatus</b></td>
      <td>Enumeración</td>
      <td>Estado central del lote tal como lo informa la última descarga del catálogo (<code>centralStatus</code>); <code>UNAVAILABLE</code> lo asigna también <code>markAsTaken()</code> ante un conflicto. La ocupación local pendiente no es un valor de este enumerado, sino <code>pending<wbr>Reservation<wbr>Id</code>.</td>
      <td>AVAILABLE / BLOCKED / PENDING_<wbr>VERIFICATION / RESERVED / SOLD / UNAVAILABLE. Los cinco primeros coinciden uno a uno con el LotStatus de Control Financiero y Documental; cualquier valor desconocido se trata como UNAVAILABLE.</td>
    </tr>
    <tr>
      <td><b>Prospect<wbr>Sync<wbr>Status</b></td>
      <td>Enumeración</td>
      <td>Estado de sincronización de un prospecto, independiente de si tiene o no una reserva asociada.</td>
      <td>PENDING_SYNC / SYNCED / FAILED_<wbr>VALIDATION.</td>
    </tr>
    <tr>
      <td><b>LotId,<br>ProspectId,<br>ReservationId,<br>ProjectId</b></td>
      <td>Value Object</td>
      <td>Identificadores tipados. <code>ReservationId</code> y <code>ProspectId</code> se generan como UUID en el dispositivo para evitar colisiones entre agentes sin conexión; <code>ProjectId</code> es una referencia externa al catálogo general.</td>
      <td>value.</td>
    </tr>
    <tr>
      <td><b>LotRepository,<br>Prospect<wbr>Repository,<br>Reservation<wbr>Repository</b></td>
      <td>Repository (interfaz)</td>
      <td>Abstracción de persistencia de cada agregado para las bases de datos locales móviles. La implementación vive en Infrastructure Layer.</td>
      <td>findById, find<wbr>All<wbr>Available, save, findByDni, find<wbr>Pending<wbr>Sync, find<wbr>Conflicted.</td>
    </tr>
    <tr>
      <td><b>Reserve<wbr>Lot<wbr>Command,<br>Register<wbr>Prospect<wbr>Command</b></td>
      <td>Command (record)</td>
      <td>Intenciones de cambio originadas en la aplicación móvil. Son inmutables y no contienen lógica.</td>
      <td>lotId, prospectDni, prospect<wbr>Full<wbr>Name, prospect<wbr>Phone<wbr>Number, prospect<wbr>Marital<wbr>Status, initialAmount, termMonths, interestRate, agentId (el precio acordado se toma del lote local al separar).</td>
    </tr>
    <tr>
      <td><b>Lot<wbr>Reserved<wbr>Offline<wbr>Event,<br>Catalog<wbr>Downloaded<wbr>Event,<br>Prospect<wbr>Synced<wbr>Event,<br>Reservation<wbr>Conflict<wbr>Detected<wbr>Event</b></td>
      <td>Domain Event</td>
      <td>Hechos que el contexto local registra. Los tres primeros son utilizados por la capa de sincronización para emitirlos hacia la nube cuando se recupera la conexión; el cuarto se dispara localmente cuando una reserva ya sincronizada es rechazada, y es lo que permite notificar al agente en pantalla.</td>
      <td>Identificadores del lote, prospecto, reserva y fecha del evento.</td>
    </tr>
  </tbody>
</table>

Las reglas de negocio quedan repartidas así: la validación de disponibilidad del terreno reside en `Lot.reserve(reservationId)`, que falla si `isAvailable()` es falso —es decir, si el estado central no es `AVAILABLE` o si ya existe una separación local pendiente— y, si procede, fija `pendingReservationId`. Esa ocupación local solo se limpia cuando la reserva llega a una respuesta definitiva: `confirmSync()` la reemplaza por el estado central `BLOCKED` informado por el servidor, `markAsConflicted()` deja el lote en `UNAVAILABLE` y `cancel()` la libera. `Reservation.create()` es el único punto de entrada para construir una reserva: invoca `Lot.reserve()`, exige unas `AgreedFinancingTerms` válidas para el precio del lote (inicial positiva, plazo y tasa dentro de las reglas comerciales descargadas con el catálogo) y deja la reserva en `PENDING_SYNC`. Las transiciones posteriores —`confirmSync()` hacia `SYNCED`, `markAsConflicted()` hacia `CONFLICT` y `markSyncFailed()` hacia `FAILED`— son controladas exclusivamente por la capa de aplicación, y solo se ejecutan cuando la infraestructura recibe una respuesta definitiva del servidor central; la interfaz de usuario nunca las invoca directamente. Cuando una reserva pasa a `CONFLICT`, `markAsConflicted()` marca el lote localmente mediante `Lot.markAsTaken()`, que lo deja en `UNAVAILABLE` — distinto de `SOLD`, porque el dispositivo no tiene confirmación de una venta completa, solo la certeza de que otro actor ya lo tomó— de modo que el agente no pueda volver a ofrecer ese mismo lote. El `Prospect` capturado no se pierde: la reserva rechazada conserva su referencia para que el agente lo reasigne a un lote distinto sin volver a digitar sus datos, consistente con la capacidad "Notificar conflicto de disponibilidad" del canvas.

#### 2.6.1.2. Interface Layer

La capa de interfaz expone las capacidades a la interfaz de usuario móvil nativa (UI) y recibe interacciones del agente. Dado que es un contexto *offline-first*, actúa como el puente entre las pantallas locales y la capa de aplicación.

La [Tabla 2.94](#tabla-2-94) permite relacionar las interfaces con sus operaciones y recursos.

<a id="tabla-2-94"></a>

**Tabla 2.94**

*Interface Layer — Bounded Context: Gestión Comercial en Campo*

<table>
  <colgroup><col width="22%"><col width="34%"><col width="44%"></colgroup>
  <thead>
    <tr>
      <th>Clase</th>
      <th>Propósito</th>
      <th>Endpoints / Acciones de UI</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>CatalogController</b></td>
      <td>Gestiona la visualización del plano interactivo y la solicitud de actualización masiva del catálogo al iniciar la jornada.</td>
      <td>Acción: Visualizar Lotes Disponibles,<br>Acción: Sincronizar Catálogo.</td>
    </tr>
    <tr>
      <td><b>ReservationController</b></td>
      <td>Recibe los datos ingresados por el agente de campo para generar un nuevo prospecto y separar un lote.</td>
      <td>Acción: Registrar Prospecto,<br>Acción: Separar Lote.</td>
    </tr>
    <tr>
      <td><b>SyncStatusController</b></td>
      <td>Expone la cola de sincronización al agente: cuántas separaciones siguen pendientes, cuáles fallaron por conectividad, cuáles fueron rechazadas por conflicto de disponibilidad y cuáles quedaron en <code>FAILED_VALIDATION</code> y requieren corrección.</td>
      <td>Acción: Consultar Registros Pendientes y Conflictivos,<br>Acción: Reintentar Sincronización,<br>Acción: Corregir o Descartar Registro Inválido.</td>
    </tr>
    <tr>
      <td><b>ContractPreviewController</b></td>
      <td>Proyecta en el dispositivo, sin conexión, el contrato preliminar para que el prospecto valide cláusulas y montos antes de la firma oficial (US-13).</td>
      <td>Acción: Previsualizar Contrato Preliminar.</td>
    </tr>
    <tr>
      <td><b>ReservationRequestDto,<br>LotCatalogDto,<br>PendingSyncItemDto</b></td>
      <td>Recursos de transferencia de datos desde los formularios móviles y hacia la pantalla de sincronización.</td>
      <td>No aplica.</td>
    </tr>
    <tr>
      <td><b>ReserveLotCommandAssembler</b></td>
      <td>Transforma los datos de los formularios de la UI (DTOs) en comandos puros del dominio para desligar a la aplicación de la vista.</td>
      <td>No aplica.</td>
    </tr>
  </tbody>
</table>

#### 2.6.1.3. Application Layer

La capa de aplicación orquesta los casos de uso: recibe un comando desde los controladores móviles, carga los agregados desde las bases locales (SQLite), invoca sus métodos, guarda el estado y encola eventos para sincronización.

La [Tabla 2.95](#tabla-2-95) permite describir la coordinación de los casos de uso.

<a id="tabla-2-95"></a>

**Tabla 2.95**

*Application Layer — Bounded Context: Gestión Comercial en Campo*

<table>
  <colgroup><col width="24%"><col width="16%"><col width="60%"></colgroup>
  <thead>
    <tr>
      <th>Clase</th>
      <th>Tipo</th>
      <th>Responsabilidad</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>ReserveLotCommandHandler</b></td>
      <td>Command Handler</td>
      <td><code>handle(ReserveLotCommand)</code>: obtiene el <code>Lot</code> del repositorio local, crea o reutiliza el <code>Prospect</code> a partir del DNI, invoca <code>Reservation.create(...)</code>, persiste ambos agregados en una sola transacción local y emite <code>LotReservedOfflineEvent</code>.</td>
    </tr>
    <tr>
      <td><b>SyncOfflineDataService</b></td>
      <td>App Service</td>
      <td>Orquesta la reconciliación de datos en un único lote por ciclo, consistente con US-32: recopila todos los <code>Prospect</code> en <code>PENDING_SYNC</code> (tengan o no una reserva asociada) y todas las reservas en <code>PENDING_SYNC</code> y <code>FAILED</code>, y los envía juntos en un solo payload mediante <code>BackendSyncApiClient.syncBatch(...)</code>. Si el backend rechaza el lote completo por un error estructural (ej. referencia a un lote inexistente), el servidor no guarda nada, como exige US-32, y devuelve el índice del elemento problemático: el servicio marca solo ese elemento como <code>FAILED_VALIDATION</code> —<code>Prospect.markValidationFailed</code> o <code>Reservation</code> según el caso—, lo excluye de los envíos siguientes y lo muestra al agente con el motivo para que lo corrija o lo descarte, y reenvía de inmediato el resto, de modo que un registro inválido nunca bloquea a los demás. Si el elemento inválido es un prospecto, sus reservas también quedan en <code>FAILED_VALIDATION</code>, porque no pueden consolidarse sin él; al corregir el prospecto, él y sus reservas vuelven a <code>PENDING_SYNC</code>. Un prospecto ya sincronizado que el agente edita (teléfono o estado civil) incrementa su <code>version</code> y vuelve a <code>PENDING_SYNC</code>, por lo que viaja en el siguiente lote como una actualización, no como un alta. Si el lote se acepta estructuralmente, la respuesta trae un resultado individual por cada prospecto y por cada reserva, identificados por su UUID de dispositivo: cada prospecto que el servidor confirma como persistido recibe <code>confirmSync()</code> y publica <code>ProspectSyncedEvent</code>, tenga o no reserva; ante "Registros sincronizados" la reserva recibe <code>confirmSync()</code>; ante "Conflicto de disponibilidad detectado" llama a <code>markAsConflicted()</code> y publica <code>ReservationConflictDetectedEvent</code>. Un prospecto o una reserva ausentes de la respuesta conservan su estado y se reenvían en el siguiente ciclo; el servidor los deduplica por ese mismo UUID. Ante un error de red para todo el lote, los registros quedan como estaban (reservas en <code>FAILED</code> si correspondía, prospectos y reservas restantes en <code>PENDING_SYNC</code>) para reintentar en el siguiente ciclo sin perder ningún registro.</td>
    </tr>
    <tr>
      <td><b>ResolveConflictCommandHandler</b></td>
      <td>Command Handler</td>
      <td>Permite al agente reconocer una reserva en <code>CONFLICT</code> desde la pantalla de sincronización y, si corresponde, iniciar un nuevo <code>ReserveLotCommand</code> sobre otro lote reutilizando los datos ya capturados del prospecto.</td>
    </tr>
    <tr>
      <td><b>UpdateCatalogCommandHandler</b></td>
      <td>Command Handler</td>
      <td><code>handle(UpdateCatalogCommand)</code>: aplica los cambios descargados mediante upsert por identificador dentro de una transacción, de modo que una descarga interrumpida no deje el catálogo en un estado parcial. El upsert solo aplica un lote si su <code>version</code> es mayor que la local —el servidor envía con solape y algunos lotes llegan repetidos—, solo escribe la ficha y <code>centralStatus</code> (vía <code>applyCentralState</code>) y nunca toca <code>pendingReservationId</code>: si el servidor todavía informa como disponible un lote separado localmente, el lote sigue sin poder ofrecerse hasta que esa reserva se sincronice. Los registros de baja retiran el lote del plano, salvo que tenga una separación local pendiente, en cuyo caso se conserva para que la sincronización resuelva el conflicto. Al terminar guarda el <code>syncToken</code> recibido para la siguiente descarga incremental.</td>
    </tr>
    <tr>
      <td><b>ContractPreviewService</b></td>
      <td>App Service</td>
      <td>Genera la previsualización de US-13 a partir de la reserva local, su prospecto y sus condiciones acordadas. Antes de renderizar verifica las variables críticas de la plantilla (nombre, DNI, estado civil, lote, precio, inicial, plazo y tasa); si falta alguna, detiene el proceso e indica el campo exacto que debe completarse (US-13, Escenario 2). Si están completas, invoca <code>LocalPdfRenderer</code> con la plantilla vigente descargada junto con el catálogo. La previsualización no tiene valor legal ni se sincroniza: el contrato oficial lo emite Control Financiero y Documental.</td>
    </tr>
    <tr>
      <td><b>NetworkRestoredEventHandler</b></td>
      <td>Event Handler</td>
      <td>Escucha los eventos de hardware (conexión recuperada) y dispara automáticamente el <code>SyncOfflineDataService</code> para no depender de acciones manuales del agente.</td>
    </tr>
  </tbody>
</table>

#### 2.6.1.4. Infrastructure Layer

La capa de infraestructura implementa los puertos definidos por el dominio y la aplicación usando las capacidades específicas del dispositivo móvil.

La [Tabla 2.96](#tabla-2-96) permite documentar los adaptadores y mecanismos de persistencia.

<a id="tabla-2-96"></a>

**Tabla 2.96**

*Infrastructure Layer — Bounded Context: Gestión Comercial en Campo*

<table>
  <colgroup><col width="26%"><col width="20%"><col width="54%"></colgroup>
  <thead>
    <tr>
      <th>Clase</th>
      <th>Tipo</th>
      <th>Responsabilidad</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>SqliteLotRepositoryImpl,<br>SqliteProspectRepositoryImpl,<br>SqliteReservationRepositoryImpl</b></td>
      <td>Repository (Room/SQLite)</td>
      <td>Implementan las interfaces del dominio utilizando bases de datos locales móviles. <code>SqliteReservationRepositoryImpl</code> además registra cada intento de sincronización (fecha, resultado y mensaje del servidor) en una tabla de auditoría, sin exponer ese detalle al agregado de dominio.</td>
    </tr>
    <tr>
      <td><b>BackendSyncApiClient</b></td>
      <td>Outbound Service (Retrofit/Axios)</td>
      <td>Cliente HTTP que expone los métodos reales para comunicarse con la nube de InmoNode. <code>syncBatch(prospects, reservations)</code> envía <code>POST /api/v1/field-sync/reservations</code> con un arreglo de prospectos (<code>prospectId</code>, <code>version</code>, <code>dni</code>, <code>fullName</code>, <code>phoneNumber</code>, <code>maritalStatus</code>) y uno de reservas (<code>reservationId</code>, <code>lotId</code>, <code>prospectId</code>, <code>agentId</code>, <code>agreedPrice</code>, <code>initialAmount</code>, <code>currency</code>, <code>termMonths</code>, <code>interestRate</code>, <code>reservationDate</code>) en un solo payload (HTTP 201 si el lote se acepta estructuralmente, con el resultado individual por prospecto y por reserva incluido en la respuesta; HTTP 400 con el índice del elemento problemático si el lote se rechaza por completo); también expone <code>GET /api/v1/field-sync/catalog?syncToken</code>, que devuelve los lotes cambiados (con <code>polygon</code> y <code>stageId</code>), las reglas comerciales, la plantilla vigente del contrato preliminar y el nuevo <code>syncToken</code>. Traduce sus respuestas (aceptada, conflicto, error) a los métodos de dominio correspondientes, sin que el dominio conozca códigos HTTP.</td>
    </tr>
    <tr>
      <td><b>LocalPdfRenderer</b></td>
      <td>Infrastructure Service</td>
      <td>Renderiza en el dispositivo, sin conexión, la plantilla HTML del contrato preliminar con las variables inyectadas, usando el motor de impresión nativo de Android (<code>PdfDocument</code>). La plantilla y su versión se descargan con el catálogo y se guardan en la tabla local <code>contract_template</code>.</td>
    </tr>
    <tr>
      <td><b>ConnectivityStateMonitor</b></td>
      <td>Hardware Adapter</td>
      <td>Implementación específica del sistema operativo móvil (Android/iOS) que monitoriza el estado de la red y emite eventos de dominio cuando la conexión se pierde o se restablece.</td>
    </tr>
    <tr>
      <td><b>LocalEventBus</b></td>
      <td>Adaptador de eventos</td>
      <td>Sistema de publicación y suscripción de eventos interno de la aplicación móvil para comunicar de forma asíncrona la capa de infraestructura con la capa de aplicación.</td>
    </tr>
  </tbody>
</table>

#### 2.6.1.5. Bounded Context Software Architecture Component Level Diagrams

El diagrama de componentes descompone la aplicación móvil del Agente Comercial de Campo en los módulos internos de Gestión Comercial en Campo y sus dependencias: el sistema operativo móvil, la base de datos SQLite local y los Servicios RESTful de la nube consumidos únicamente cuando hay conectividad. Permite ubicar, dentro del contenedor "Aplicación Móvil" del diagrama de contenedores, qué componente resuelve cada acción de la interfaz.

La [Figura 2.40](#figura-2-40) presenta el diagrama de componentes de Gestión Comercial en Campo.

<a id="figura-2-40"></a>

**Figura 2.40**

*Diagrama de componentes de Gestión Comercial en Campo*

![Diagrama de componentes de Gestión Comercial en Campo](../assets/cap2/BC-Gestion-Comercial-en-Campo-Component.png)

#### 2.6.1.6. Bounded Context Software Architecture Code Level Diagrams

##### 2.6.1.6.1. Bounded Context Domain Layer Class Diagrams

El diagrama de clases detalla los agregados, value objects, identificadores, comandos, eventos y repositorios descritos en el Domain Layer, junto con las relaciones de dependencia y las transiciones de estado controladas por `Reservation` y `Lot`.

La [Figura 2.41](#figura-2-41) presenta el diagrama de clases del dominio de Gestión Comercial en Campo.

<a id="figura-2-41"></a>

**Figura 2.41**

*Diagrama de clases del dominio de Gestión Comercial en Campo*

![Diagrama de clases del dominio de Gestión Comercial en Campo](../assets/cap2/BC-Gestion-Comercial-en-Campo-Class-Diagram.png)

##### 2.6.1.6.2. Bounded Context Database Design Diagram

El diseño de base de datos corresponde al esquema SQLite embebido en el dispositivo móvil, que persiste el catálogo descargado —con el estado central (`central_status`) y su `version`, la ocupación local pendiente (`pending_reservation_id`), el polígono y la etapa de cada lote—, los prospectos (con su estado civil, su `version` y su propio `sync_status`) y las reservas generadas en campo, con las condiciones de financiamiento acordadas, hasta su sincronización. `sync_metadata` guarda el último `syncToken` del catálogo y la fecha de la última consulta de decisiones, y `contract_template` la plantilla vigente del contrato preliminar (US-13). Se añade una tabla de auditoría de sincronización para trazar reintentos y conflictos sin incorporar ese estado técnico al agregado de dominio.

La [Figura 2.42](#figura-2-42) presenta el diagrama de base de datos local de Gestión Comercial en Campo.

<a id="figura-2-42"></a>

**Figura 2.42**

*Diagrama de base de datos local de Gestión Comercial en Campo*

![Diagrama de base de datos local de Gestión Comercial en Campo](../assets/cap2/BC-Gestion-Comercial-en-Campo-Database-Design.png)

<a id="262-bounded-context-gestion-de-comprobantes"></a>

### 2.6.2. Bounded Context: Gestión de Comprobantes

Gestión de Comprobantes es el contexto encargado de la digitalización, procesamiento y verificación inicial de las evidencias de pago dentro de InmoNode. Tiene dos canales de origen con infraestructura propia cada uno: en campo reside en la aplicación móvil y utiliza capacidades de Machine Learning en el dispositivo (ML Kit) para realizar el Reconocimiento Óptico de Caracteres (OCR) sin depender de la nube; desde la web recibe comprobantes ya digitalizados que el comprador adjunta directamente al portal, sin necesidad de OCR. Su objetivo principal es erradicar los errores de digitación manual y garantizar que la evidencia de pago, sin importar su canal de origen, llegue completa y trazable a la verificación financiera.

En el Context Map, actúa como downstream de Gestión Comercial en Campo (evento *Lote separado*) y de Cotización y Separación Digital (evento *Solicitud de separación registrada*), traduciendo ambos eventos mediante su propia capa anticorrupción a un único concepto propio, la operación de separación, a la que se asocia el voucher. A su vez, actúa como proveedor (Customer/Supplier) hacia Control Financiero y Documental, enviando los vouchers y sus metadatos, extraídos por OCR o adjuntados directamente, para la conciliación final.

Su modelo gira en torno al agregado `Voucher`. Este agregado representa la evidencia de pago, capturada por el agente en campo o adjuntada por el comprador desde la web, y gestiona su propio ciclo de vida de procesamiento. Se separó de la `Reservation` porque el procesamiento de imágenes, la compresión, los umbrales de legibilidad y las correcciones manuales (Fallback) tienen reglas de negocio altamente especializadas que contaminarían el flujo comercial puro si estuvieran juntos. Su atributo `operationId` referencia, según el canal, la separación de campo o la solicitud web, ambas ya traducidas a ese mismo concepto por la capa anticorrupción del contexto.

#### 2.6.2.1. Domain Layer

La [Tabla 2.97](#tabla-2-97) permite identificar las entidades, reglas y responsabilidades del dominio.

<a id="tabla-2-97"></a>

**Tabla 2.97**

*Domain Layer — Bounded Context: Gestión de Comprobantes*

| Clase | Tipo | Propósito | Atributos y métodos principales |
| :--- | :--- | :--- | :--- |
| **Voucher** | Aggregate Root | Entidad principal que gestiona la evidencia de pago, su estado de legibilidad o recepción y los datos financieros extraídos o declarados. | `id`, `operationId`, `channel`, `imageBlob`, `extractedData`, <code>was<wbr>Manually<wbr>Corrected</code>, `status`, `reviewStatus`, `reviewReason`. <code>create(<wbr>operation<wbr>Id, imageBlob)</code> [factoría, canal FIELD, móvil], <code>create<wbr>From<wbr>Web(<wbr>operation<wbr>Id, fileUrl, declaredData)</code> [factoría, canal WEB], <code>create<wbr>From<wbr>Field<wbr>Sync(<wbr>voucher<wbr>Id, operationId, extractedData, fileReference)</code> [factoría, canal FIELD, backend — registra en el servidor, con el mismo `voucherId` generado en el dispositivo, un voucher ya procesado en el móvil], <code>process<wbr>Ocr(<wbr>ocr<wbr>Service)</code>, <code>recapture(<wbr>image<wbr>Blob)</code>, <code>confirm<wbr>Extraction(<wbr>)</code>, <code>apply<wbr>Manual<wbr>Fallback(<wbr>amount, date, code)</code>, `markAsSynced()`, <code>apply<wbr>Review<wbr>Decision(<wbr>decision, reason)</code> [móvil, refleja la decisión de Control Financiero y Documental]. |
| **ImageBlob** | Value Object | Representa el archivo fotográfico físico, encapsulando su peso (MB), resolución y formato para garantizar que cumpla con los umbrales de compresión. Conserva la ruta del original y, una vez preparada para la subida, la de la versión comprimida. | `originalPath`, `compressedPath`, `sizeInBytes`, `resolution`. `isLegible()`, `compress()`. |
| **Review<wbr>Status** | Enumeración | Resultado de la verificación financiera de un voucher FIELD, tal como lo informa Control Financiero y Documental. Es independiente de `VoucherStatus`: `SYNCED` solo indica que el servidor tiene el voucher, no que haya sido aprobado. | `NOT_REVIEWED` / `APPROVED` / `REJECTED`. |
| **OcrData** | Value Object | Estructura inmutable que contiene los metadatos financieros detectados por el motor de inteligencia artificial, o declarados manualmente cuando el canal es WEB. | `amount`, `operationDate`, `operationCode`, <code>confidence<wbr>Score</code>. <code>has<wbr>High<wbr>Confidence(<wbr>)</code>. |
| **Voucher<wbr>Status** | Enumeración | Estado de procesamiento y sincronización de la evidencia. `READY_TO_SYNC` significa que los datos ya fueron validados o corregidos por el agente y esperan su envío; `SYNCED` solo se asigna cuando el backend confirma haber registrado ese voucher. | `PENDING_OCR` / <code>RECAPTURE_<wbr>REQUIRED</code> / `EXTRACTED` / <code>MANUAL_<wbr>REVIEW_<wbr>NEEDED</code> / `READY_TO_SYNC` / `SYNCED`. |
| **Voucher<wbr>Channel** | Enumeración | Canal de origen de la evidencia; determina si la implementación de persistencia es local (SQLite) o remota (PostgreSQL). | `FIELD` / `WEB`. |
| **VoucherId**, **Operation<wbr>Id** | Value Object | Identificadores tipados. `VoucherId` se genera como UUID en el dispositivo cuando el canal es FIELD (y el backend lo conserva como clave de idempotencia al sincronizar), o en el servidor cuando es WEB. Una misma operación puede tener varios vouchers: el original y los sustitutos enviados tras un rechazo (US-25, US-54). `OperationId` es el concepto propio al que la capa anticorrupción traduce tanto `Lote separado` como `Solicitud de separación registrada`. | `value`. |
| **Voucher<wbr>Repository** | Repository (interfaz) | Abstracción para guardar y recuperar comprobantes procesados. Tiene dos implementaciones según dónde corre el código: una local para el dispositivo móvil (solo canal FIELD, previo a sincronizar) y otra remota en el backend, que persiste tanto los comprobantes WEB como los FIELD ya sincronizados. | `findById`, <code>find<wbr>By<wbr>Operation</code>, <code>find<wbr>Pending<wbr>Sync</code>, `save`. |
| **Process<wbr>Voucher<wbr>Command**, **Confirm<wbr>Extraction<wbr>Command**, **Apply<wbr>Fallback<wbr>Command**, **Receive<wbr>Web<wbr>Voucher<wbr>Command**, **Receive<wbr>Field<wbr>Voucher<wbr>Command** | Command (record) | Intenciones de captura, validación y modificación originadas por el Agente en el móvil (los tres primeros); de recepción originadas por el Comprador desde la web (el cuarto) o por el propio dispositivo del agente al sincronizar (el quinto). | `operationId`, `imagePath`; `voucherId`; `voucherId`, `manualAmount`, `manualDate`, `manualCode`; `operationId`, `fileUrl`, `fileType`, `declaredAmount`, <code>declared<wbr>Operation<wbr>Date</code>, <code>declared<wbr>Operation<wbr>Code</code>; arreglo de <code>{voucherId, operationId, amount, operationDate, operationCode, was<wbr>Manually<wbr>Corrected, fileReference}</code>. |
| **Voucher<wbr>Captured<wbr>Event**, **Ocr<wbr>Extraction<wbr>Failed<wbr>Event** | Domain Event | Hechos que el canal móvil registra. Disparan notificaciones en la UI para solicitar la intervención del agente si el OCR falla. | Identificadores del voucher, scores de confianza y fechas. |
| **Voucher<wbr>Synced<wbr>Event** | Domain Event | Confirma que la evidencia, sin importar su canal de origen, está disponible en el servidor para verificación financiera, con los datos completos que Control Financiero y Documental necesita para contrastarla. Es el evento que consume <code>Payment<wbr>Evidence<wbr>Received<wbr>Event<wbr>Handler</code>. | Identificador del voucher, `operationId`, `channel`, `amount`, `operationDate`, `operationCode`, `fileReference` y `fileType` (para que el back-office consulte el archivo), <code>was<wbr>Manually<wbr>Corrected</code> (la advertencia de US-10) y `receivedAt`. |

Las reglas de negocio del canal FIELD se concentran en `Voucher.processOcr()`. Al invocar este método, se evalúa primero la legibilidad de la imagen y luego el `confidenceScore` retornado por el servicio de dominio OCR. Si la foto es borrosa o el contraste del texto es inferior al 40 % de legibilidad, el estado cambia a `RECAPTURE_REQUIRED`: el procesamiento se interrumpe, la interfaz notifica "Imagen ilegible" y el agente debe tomar una nueva fotografía, que `recapture(imageBlob)` reemplaza y vuelve a dejar en `PENDING_OCR` (US-09, Escenario 2); con una imagen ilegible no se permite completar los datos a mano, porque la evidencia no sustentaría el pago ante el back-office. Si la imagen es legible y la confianza es alta, el estado cambia a `EXTRACTED` y el agente valida los datos en pantalla con `confirmExtraction()`. Si la imagen es legible pero el OCR no logra ubicar alguno de los tres campos, el estado cambia a `MANUAL_REVIEW_NEEDED` y el agente completa ese campo con `applyManualFallback()`. `applyManualFallback()` también puede invocarse sobre un voucher ya `EXTRACTED`, cuando el agente detecta que el OCR leyó mal un dígito (US-10). En ambos casos se añade la bandera de auditoría que indica que los datos fueron alterados por intervención humana. Tanto `confirmExtraction()` como `applyManualFallback()` dejan el voucher en `READY_TO_SYNC`, el único estado que la cola de subida toma; `markAsSynced()` lo pasa a `SYNCED` solo cuando el backend confirma haber registrado ese `voucherId`. El canal WEB no pasa por OCR: `Voucher.createFromWeb()` deja la evidencia directamente en `SYNCED`, porque el archivo ya llega digitalizado desde el portal y su verificación de contenido es responsabilidad de Control Financiero y Documental, no de este contexto.

La compresión ocurre en un único momento, el que define US-08: al preparar la subida, no antes del OCR. El OCR trabaja sobre la fotografía original, que tiene la mayor legibilidad. Al recuperar la conexión, `ImageUploadSyncService` comprime una copia por debajo de 2 MB y sube esa copia. El original se conserva en el dispositivo hasta que el backend confirma el voucher. Si la compresión falla o produce un archivo ilegible, se descarta la copia, el original queda intacto, el voucher sigue en `READY_TO_SYNC` y se alerta al agente (US-08, Escenario 2).

En el backend, cada voucher recibido se persiste junto con su `VoucherSyncedEvent` en la tabla `outbox_events`, en la misma transacción. Un publicador lee esa tabla y entrega el evento en el bus del monolito, reintentando hasta que el consumidor lo confirma. Si el proceso falla después de guardar el voucher, el evento no se pierde: se publica al reiniciar. Por eso un `voucherId` duplicado puede responderse como confirmado sin republicar el evento, porque su publicación ya está garantizada por el outbox.

#### 2.6.2.2. Interface Layer

La capa de interfaz tiene dos superficies, una por canal: los controladores de hardware (cámara) y flujos de pantalla del agente en el móvil, y un controller REST en el backend para la carga web del comprador.

La [Tabla 2.98](#tabla-2-98) permite relacionar las interfaces con sus operaciones y recursos.

<a id="tabla-2-98"></a>

**Tabla 2.98**

*Interface Layer — Bounded Context: Gestión de Comprobantes*

| Clase | Propósito | Endpoints / Acciones de UI |
| :--- | :--- | :--- |
| **Camera<wbr>Capture<wbr>Controller** | Gestiona la invocación del hardware de la cámara del dispositivo, los permisos del OS y la previsualización de la foto. | Acción: Capturar Voucher, Acción: Re-capturar. |
| **Ocr<wbr>Review<wbr>Controller** | Presenta los datos extraídos automáticamente sobre la imagen para que el agente los valide visualmente o los corrija. | Acción: Validar Extracción, Acción: Corregir Datos (Fallback). |
| **Voucher<wbr>Sync<wbr>Controller** | Muestra el estado de la cola de subida de imágenes pesadas al recuperar el internet, y la decisión financiera sobre cada voucher ya sincronizado, con el motivo cuando fue rechazado. | Acción: Monitorear Subida de Imágenes, Acción: Ver decisión de verificación, Acción: Enviar sustituto (US-54). |
| **Voucher<wbr>Capture<wbr>Dto**, **Extracted<wbr>Data<wbr>Dto** | DTOs para mover la información de la vista a la capa de aplicación en el móvil. | No aplica. |
| **Process<wbr>Voucher<wbr>Command<wbr>Assembler** | Transforma las interacciones de UI en comandos de dominio puros. | No aplica. |
| **Web<wbr>Voucher<wbr>Upload<wbr>Controller** | Recibe el comprobante que el Comprador e Inversionista adjunta desde el portal web para una solicitud de separación, junto con el monto, fecha y código de operación que el comprador declara en el mismo formulario (US-20). | POST /<wbr>api/<wbr>v1/<wbr>separation-<wbr>requests/<wbr>{separation<wbr>Request<wbr>Id}/<wbr>vouchers [Idempotency-<wbr>Key]. |
| **Web<wbr>Voucher<wbr>Upload<wbr>Dto** y su assembler | Recurso JSON con la referencia del archivo subido (vía URL pre-firmada, US-33) y los datos declarados del comprobante, y su transformación a <code>Receive<wbr>Web<wbr>Voucher<wbr>Command</code>. | No aplica. |
| **Field<wbr>Voucher<wbr>Sync<wbr>Controller** | Recibe, en un solo payload, el lote de comprobantes ya procesados por OCR (o corregidos manualmente) que el agente sincroniza desde el móvil, junto con la referencia de archivo ya subida al repositorio de archivos (US-11). | POST /<wbr>api/<wbr>v1/<wbr>field-<wbr>sync/<wbr>vouchers. |
| **Field<wbr>Voucher<wbr>Sync<wbr>Dto** y su assembler | Recurso JSON con el arreglo de comprobantes sincronizados y su transformación a <code>Receive<wbr>Field<wbr>Voucher<wbr>Command</code>. | No aplica. |

#### 2.6.2.3. Application Layer

En el móvil, la capa de aplicación coordina la captura, la invocación de la IA local, el almacenamiento y la subida asíncrona de los archivos multimedia. En el backend, coordina la recepción de comprobantes web y la habilitación de la operación a la que se asocian.

La [Tabla 2.99](#tabla-2-99) permite describir la coordinación de los casos de uso.

<a id="tabla-2-99"></a>

**Tabla 2.99**

*Application Layer — Bounded Context: Gestión de Comprobantes*

| Clase | Tipo | Responsabilidad |
| :--- | :--- | :--- |
| **ProcessVoucherCommandHandler** | Command Handler | `handle(ProcessVoucherCommand)`: Valida la imagen, crea el agregado `Voucher` (o invoca `recapture` si el voucher de esa operación estaba en `RECAPTURE_REQUIRED`), dispara el procesamiento OCR local sobre la imagen original y persiste el resultado final. No comprime: la compresión ocurre al preparar la subida (US-08). |
| **ConfirmExtractionCommandHandler** | Command Handler | `handle(ConfirmExtractionCommand)`: Recupera un voucher en `EXTRACTED` cuyos datos el agente validó sin cambios e invoca `confirmExtraction()`, dejándolo en `READY_TO_SYNC`. |
| **ApplyFallbackCommandHandler** | Command Handler | `handle(ApplyFallbackCommand)`: Recupera un voucher en estado `MANUAL_REVIEW_NEEDED` o `EXTRACTED` —el primero cuando la imagen es legible pero el OCR no ubicó algún campo, el segundo cuando sí extrajo datos pero el agente detecta un dígito erróneo (US-10)—, aplica los datos manuales del agente, agrega la bandera de auditoría y lo deja en `READY_TO_SYNC`. Nunca opera sobre un voucher en `RECAPTURE_REQUIRED`. |
| **ImageUploadSyncService** | App Service | Servicio en segundo plano que escucha la recuperación de red y se ejecuta después de `SyncOfflineDataService` en cada ciclo. Toma solo los vouchers locales en `READY_TO_SYNC` cuya reserva ya está en `SYNCED`; los de reservas todavía pendientes esperan al siguiente ciclo, y los de reservas en `CONFLICT` no se envían y quedan visibles para el agente. Para cada uno comprime una copia con `NativeImageCompressor` (si falla, conserva el original y alerta, US-08), sube la copia al repositorio de archivos mediante URL pre-firmada o *multipart/form-data*, y luego envía sus metadatos (`voucherId`, `operationId`, `amount`, `operationDate`, `operationCode`, la referencia del archivo y si fue corregido manualmente) en un solo lote a `FieldVoucherSyncController`, consistente con el envío por lotes de US-32. Invoca `markAsSynced()` únicamente sobre los `voucherId` que la respuesta del backend confirma como registrados, y solo entonces libera el original; los demás permanecen en `READY_TO_SYNC` para el siguiente ciclo. |
| **EvidenceDecisionSyncService** | App Service | En cada ciclo de conexión consulta `GET /api/v1/field-sync/evidence-decisions?updatedSince` de Control Financiero y Documental e invoca `applyReviewDecision` sobre cada voucher local por su `voucherId`. Cuando un voucher queda `REJECTED`, la pantalla de sincronización muestra el motivo, el plazo de subsanación y la acción "Enviar sustituto", que inicia una nueva captura con el mismo `operationId` (US-54). |
| **LotReservedOfflineEventHandler** | Event Handler (Anti-corruption Layer, móvil) | Escucha, dentro de la aplicación móvil, `LotReservedOfflineEvent` publicado por Gestión Comercial en Campo y traduce su `ReservationId` al `operationId` propio del contexto, habilitando la captura del voucher de esa separación aunque no haya conexión. |
| **VoucherCapturedEventHandler** | Event Handler | Escucha el evento de creación local e instruye a la interfaz gráfica a mostrar el loader de "Extrayendo datos...". |
| **ReceiveWebVoucherCommandHandler** | Command Handler | `handle(ReceiveWebVoucherCommand)`: crea el `Voucher` mediante `createFromWeb` con los datos declarados por el comprador y lo persiste en PostgreSQL junto con su `VoucherSyncedEvent` en `outbox_events`, en una sola transacción. Una petición repetida con la misma `Idempotency-Key` devuelve el mismo `voucherId`. |
| **ReceiveFieldVoucherCommandHandler** | Command Handler | `handle(ReceiveFieldVoucherCommand)`: por cada elemento del lote, crea el `Voucher` mediante `createFromFieldSync` con los datos ya extraídos en el móvil y lo persiste en PostgreSQL junto con su `VoucherSyncedEvent` en `outbox_events`, en la misma transacción. Para tolerar reintentos descarta duplicados por `voucherId`, no por `operationId`: un `voucherId` ya registrado se responde como confirmado sin volver a encolar el evento —el outbox ya garantiza su entrega—, mientras que un voucher nuevo para la misma operación (el sustituto de uno rechazado, US-54) se registra como una evidencia adicional. La respuesta devuelve el resultado por `voucherId`. |
| **SeparationRequestRegisteredEventHandler** | Event Handler (Anti-corruption Layer) | Escucha, en el mismo proceso, `SeparationRequestRegisteredEvent` publicado por Cotización y Separación Digital, y traduce su `requestId` al `operationId` propio del contexto, habilitando que el portal pueda adjuntarle un comprobante. |

#### 2.6.2.4. Infrastructure Layer

En el móvil, esta capa aloja las implementaciones tecnológicas nativas del dispositivo (cámara, compresión, modelos de Machine Learning y almacenamiento local). En el backend, aloja la persistencia de los vouchers de canal WEB y su integración con el bus de eventos interno del monolito modular.

La [Tabla 2.100](#tabla-2-100) permite documentar los adaptadores y mecanismos de persistencia.

<a id="tabla-2-100"></a>

**Tabla 2.100**

*Infrastructure Layer — Bounded Context: Gestión de Comprobantes*

| Clase | Tipo | Responsabilidad |
| :--- | :--- | :--- |
| **SqliteVoucherRepositoryImpl** | Repository (Room/SQLite) | Implementa la persistencia del agregado `Voucher` de canal FIELD, almacenando las rutas de los archivos (`imagePath`) y los datos financieros en la base local del móvil. |
| **MlKitOcrEngineAdapter** | Domain Service Adapter | Implementa la interfaz de dominio de OCR integrando la librería local Google ML Kit (Vision API) para procesar el texto de la imagen sin necesidad de internet. |
| **NativeImageCompressor** | Infrastructure Service | Utiliza librerías nativas del sistema operativo (Android Bitmap / iOS UIImage) para generar, al preparar la subida, una copia del archivo de menos de 2 MB, sin modificar el original; verifica que la copia siga siendo legible antes de entregarla. |
| **S3StorageApiClient** | Outbound Service | Cliente HTTP responsable de transmitir el blob binario de la imagen al repositorio de archivos (Supabase Storage, por su API compatible con S3) cuando la cola de sincronización detecta conectividad. |
| **VoucherRepositoryImpl** | Repository (JPA) | Implementa la persistencia del agregado `Voucher` sobre el esquema `voucher_management` en PostgreSQL, para ambos canales (WEB y FIELD una vez sincronizado). |
| **SeparationRequestRegisteredEventHandlerImpl** | Anti-corruption Layer (Event Handler) | Implementación en el mismo proceso del handler que escucha el evento publicado por Cotización y Separación Digital. |
| **OutboxEventPublisher** | Infrastructure Service | Lee periódicamente los registros pendientes de `outbox_events`, los publica en el bus de eventos interno del monolito y los marca como entregados cuando el consumidor confirma; reintenta con espera creciente los que fallan. |
| **EvidenceDecisionApiClient** | Outbound Service (móvil) | Cliente HTTP de `GET /api/v1/field-sync/evidence-decisions` usado por `EvidenceDecisionSyncService`. |

---

#### 2.6.2.5. Bounded Context Software Architecture Component Level Diagrams

El diagrama de componentes del canal FIELD descompone el módulo de Gestión de Comprobantes de la aplicación móvil. Muestra cómo los controladores de captura interactúan con los Handlers de aplicación, y cómo estos dependen de adaptadores de infraestructura pesados (como el motor de ML Kit para OCR y el compresor nativo) junto con la base de datos SQLite para mantener el flujo totalmente operativo en modo offline.

La [Figura 2.43](#figura-2-43) presenta el diagrama de componentes de Gestión de Comprobantes.

<a id="figura-2-43"></a>

**Figura 2.43**

*Diagrama de componentes de Gestión de Comprobantes*

![Diagrama de componentes de Gestión de Comprobantes](../assets/cap2/BC-Gestion-de-Comprobantes.png)

El canal WEB, en cambio, vive en el backend como un módulo más del monolito modular: `WebVoucherUploadController` recibe la referencia del archivo y los datos declarados por el comprador, `ReceiveWebVoucherCommandHandler` crea el `Voucher` directamente en `SYNCED` y lo persiste en PostgreSQL, mientras que `SeparationRequestRegisteredEventHandlerImpl` traduce en el mismo proceso el evento publicado por Cotización y Separación Digital para habilitar la operación a la que se asociará el comprobante. El canal FIELD también tiene presencia backend propia: `FieldVoucherSyncController` recibe el lote de comprobantes ya procesados en el móvil (con sus datos extraídos por OCR o corregidos manualmente) y `ReceiveFieldVoucherCommandHandler` los registra en PostgreSQL mediante `createFromFieldSync`. Ambos canales terminan publicando el mismo `VoucherSyncedEvent`, ahora con monto, fecha y código de operación incluidos, que consume Control Financiero y Documental.

La [Figura 2.44](#figura-2-44) presenta el diagrama de componentes de Gestión de Comprobantes — Canal Web.

<a id="figura-2-44"></a>

**Figura 2.44**

*Diagrama de componentes de Gestión de Comprobantes — Canal Web*

![Diagrama de componentes de Gestión de Comprobantes — Canal Web](../assets/cap2/BC-Gestion-de-Comprobantes-Web-Component.png)

La [Figura 2.45](#figura-2-45) presenta el diagrama de componentes de Gestión de Comprobantes — Canal Field (backend).

<a id="figura-2-45"></a>

**Figura 2.45**

*Diagrama de componentes de Gestión de Comprobantes — Canal Field (backend)*

![Diagrama de componentes de Gestión de Comprobantes — Canal Field (backend)](../assets/cap2/BC-Gestion-de-Comprobantes-Field-Component.png)

---

#### 2.6.2.6. Bounded Context Software Architecture Code Level Diagrams
##### 2.6.2.6.1. Bounded Context Domain Layer Class Diagrams

El diagrama de clases ilustra la estructura del agregado `Voucher` para el canal FIELD, aislado de la separación comercial. Se observa la relación inmutable con los Value Objects `OcrData` e `ImageBlob`, y cómo las reglas de transición de estado garantizan que un comprobante solo llegue a `READY_TO_SYNC` después de que el agente valide la extracción (`confirmExtraction`) o la corrija (`applyManualFallback`), y que una imagen ilegible exija recaptura en lugar de corrección manual. El canal WEB comparte el mismo agregado y el mismo atributo `operationId`, pero su factoría `createFromWeb` omite por completo el flujo de `OcrData` pendiente: el estado llega directamente a `SYNCED`.

La [Figura 2.46](#figura-2-46) presenta el diagrama de clases del dominio de Gestión de Comprobantes.

<a id="figura-2-46"></a>

**Figura 2.46**

*Diagrama de clases del dominio de Gestión de Comprobantes*

![Diagrama de clases del dominio de Gestión de Comprobantes](../assets/cap2/BC-Gestion-de-Comprobantes-Class-Diagram.png)

##### 2.6.2.6.2. Bounded Context Database Design Diagram

El diseño de la base de datos local para el canal FIELD se acopla mediante `operation_id` (llave foránea lógica) al contexto comercial. Persiste los datos extraídos (`amount`, `operation_date`, `operation_code`), las rutas físicas del original y de la copia comprimida en el almacenamiento interno del teléfono (`original_path`, `compressed_path`), el nivel de confianza de la IA (`confidence_score`), la bandera de corrección manual, el estado de la subida a la nube para garantizar una transmisión segura sin pérdida de bytes y la decisión financiera recibida (`review_status`, `review_reason`).

La [Figura 2.47](#figura-2-47) presenta el diagrama de base de datos local de Gestión de Comprobantes.

<a id="figura-2-47"></a>

**Figura 2.47**

*Diagrama de base de datos local de Gestión de Comprobantes*

![Diagrama de base de datos local de Gestión de Comprobantes](../assets/cap2/BC-Gestion-de-Comprobantes-Database-Design.png)

El esquema `voucher_management` tiene tres tablas. `outbox_events` guarda cada `VoucherSyncedEvent` pendiente de entrega, escrito en la misma transacción que su voucher, con su estado de entrega y número de intentos. `idempotency_keys` guarda las respuestas de las cargas web reintentables. `vouchers`, compartida por ambos canales, guarda el `operation_id` (sin clave foránea, porque la solicitud o separación pertenece a otro esquema), el `channel` de origen, el `amount`, `operation_date` y `operation_code` ya resueltos (declarados por el comprador o extraídos/corregidos en el móvil), la referencia del archivo en el repositorio de archivos, el tipo de archivo, si fue corregido manualmente y el estado, siempre `SYNCED` desde su creación en el backend.

La [Figura 2.48](#figura-2-48) presenta el diagrama de base de datos de Gestión de Comprobantes — Backend (Web y Field).

<a id="figura-2-48"></a>

**Figura 2.48**

*Diagrama de base de datos de Gestión de Comprobantes — Backend (Web y Field)*

![Diagrama de base de datos de Gestión de Comprobantes — Backend (Web y Field)](../assets/cap2/BC-Gestion-de-Comprobantes-Backend-Database-Design.png)

<a id="263-bounded-context-cotizacion-y-separacion-digital"></a>

### 2.6.3. Bounded Context: Cotización y Separación Digital

Cotización y Separación Digital es un contexto de soporte orientado al autoservicio: no es dueño del inventario de lotes ni de la disponibilidad, sino que consume esa información a través de una capa anticorrupción (Anti-corruption Layer) sobre el servicio de host abierto que expone Control Financiero y Documental, traduciendo cada respuesta a un value object propio de solo lectura (LotSnapshot) en lugar de adoptar tal cual el modelo upstream, según lo definido en el Context Map. Su modelo tiene dos agregados propios. **Quotation** es la simulación de financiamiento generada para un lote, con el cronograma proyectado que el comprador puede descargar. **SeparationRequest** es la solicitud formal de reserva iniciada desde el portal web, junto con el resultado del bloqueo temporal resuelto por el contexto upstream. El contexto no persiste el catálogo de proyectos ni de lotes: los lee en cada consulta a través de la capa anticorrupción `LotAvailabilityService`, de modo que la concurrencia sobre un mismo lote se resuelve en un único lugar, tal como fue decidido en el Context Mapping.

#### 2.6.3.1. Domain Layer

La [Tabla 2.101](#tabla-2-101) permite identificar las entidades, reglas y responsabilidades del dominio.

<a id="tabla-2-101"></a>

**Tabla 2.101**

*Domain Layer — Bounded Context: Cotización y Separación Digital*

<table>
  <colgroup><col width="24%"><col width="14%"><col width="28%"><col width="34%"></colgroup>
  <thead>
    <tr>
      <th>Clase</th>
      <th>Tipo</th>
      <th>Propósito</th>
      <th>Atributos y métodos principales</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Quotation</b></td>
      <td>Aggregate Root</td>
      <td>Simulación de financiamiento de un lote para un comprador, con el cronograma proyectado disponible para su descarga en PDF.</td>
      <td>id, lotId, buyerId, lotPrice, currency, initial<wbr>Payment, termMonths, interestRate, schedule, generatedAt, validUntil. simulate(<wbr>lot<wbr>Snapshot, initial<wbr>Payment, termMonths, rules), isValid(now), schedule<wbr>Total(<wbr>), agreedTerms().</td>
    </tr>
    <tr>
      <td><b>Separation<wbr>Request</b></td>
      <td>Aggregate Root</td>
      <td>Solicitud formal de separación de un lote desde el portal web, con el resultado del bloqueo consolidado por Control Financiero y Documental.</td>
      <td>id (requestId), lotId, buyerId, buyerProfile, quotationId, transactionId, status, requestedAt, lockExpiresAt, rejection<wbr>Reason. request(lotId, buyerId, buyerProfile, quotationId) [genera el requestId antes de solicitar el bloqueo], confirm<wbr>Block(<wbr>transaction<wbr>Id, lock<wbr>Expires<wbr>At), reject(<wbr>reason), expire(), reinstate(), isBlocked().</td>
    </tr>
    <tr>
      <td><b>Scheduled<wbr>Installment</b></td>
      <td>Entity</td>
      <td>Una cuota proyectada dentro del cronograma de una simulación; vive dentro de Quotation.</td>
      <td>number, dueDate, amount, principal, interest.</td>
    </tr>
    <tr>
      <td><b>InitialPayment</b></td>
      <td>Value Object</td>
      <td>Cuota inicial ingresada por el comprador para evaluar el financiamiento.</td>
      <td>amount, percentage<wbr>Of(<wbr>lot<wbr>Price), meets<wbr>Minimum(<wbr>rules).</td>
    </tr>
    <tr>
      <td><b>FinancingRules</b></td>
      <td>Value Object</td>
      <td>Reglas comerciales vigentes para simular: porcentaje mínimo de inicial (por defecto 20%), tasa de interés y plazo máximo.</td>
      <td>minimum<wbr>Initial<wbr>Percentage, interestRate, maxTermMonths.</td>
    </tr>
    <tr>
      <td><b>LotSnapshot</b></td>
      <td>Value Object</td>
      <td>Copia de solo lectura de los datos del lote y del proyecto, obtenida desde Control Financiero y Documental para exhibir el catálogo o correr una simulación. No es la fuente de verdad de la disponibilidad.</td>
      <td>lotId, projectId, stageId, code, area, price, currency, polygon, location, available<wbr>At<wbr>Query<wbr>Time, isSold.</td>
    </tr>
    <tr>
      <td><b>Separation<wbr>Status</b></td>
      <td>Enumeración</td>
      <td>Estados posibles de la solicitud desde la perspectiva de este contexto.</td>
      <td>REQUESTED / BLOCKED / REJECTED_<wbr>UNAVAILABLE / EXPIRED.</td>
    </tr>
    <tr>
      <td><b>Financing<wbr>Simulation<wbr>Service</b></td>
      <td>Domain Service</td>
      <td>Calcula el cronograma proyectado con el sistema de amortización francés (cuota fija) y valida que la cuota inicial cumpla el porcentaje mínimo antes de generar la simulación.</td>
      <td>simulate(<wbr>lot<wbr>Snapshot, initial<wbr>Payment, termMonths, rules), validate<wbr>Minimum<wbr>Initial(<wbr>initial<wbr>Payment, lotSnapshot, rules).</td>
    </tr>
    <tr>
      <td><b>Quotation<wbr>Repository,<br>Separation<wbr>Request<wbr>Repository</b></td>
      <td>Repository (interfaz)</td>
      <td>Persistencia de cada agregado.</td>
      <td>findById, findByBuyerId, save.</td>
    </tr>
    <tr>
      <td><b>Simulate<wbr>Financing<wbr>Command,<br>Download<wbr>Quotation<wbr>Command,<br>Request<wbr>Lot<wbr>Separation<wbr>Command</b></td>
      <td>Command</td>
      <td>Simular un financiamiento, solicitar su exportación en PDF y solicitar la separación formal de un lote.</td>
      <td>lotId, buyerId, initial<wbr>Payment, termMonths; quotationId; lotId, buyerId, buyerProfile (tipo y número de DNI/RUC, nombre completo, teléfono y referencia de la imagen del documento de identidad, subida por URL pre-firmada), quotationId.</td>
    </tr>
    <tr>
      <td><b>Get<wbr>Projects<wbr>Query,<br>GetLotsQuery,<br>Get<wbr>Quotation<wbr>Query</b></td>
      <td>Query</td>
      <td>Explorar el catálogo, filtrar lotes por dimensiones, precio o ubicación, y recuperar una simulación generada.</td>
      <td>filters (areaRange, priceRange, location); projectId; quotationId.</td>
    </tr>
    <tr>
      <td><b>Separation<wbr>Request<wbr>Registered<wbr>Event</b></td>
      <td>Domain Event</td>
      <td>Único evento que el contexto publica; Gestión de Comprobantes lo consume mediante su propia capa anticorrupción para habilitar la carga de un comprobante contra esta solicitud.</td>
      <td>requestId, lotId, buyerId, transactionId, occurredAt.</td>
    </tr>
    <tr>
      <td><b>Financing<wbr>Simulated<wbr>Event</b></td>
      <td>Domain Event</td>
      <td>Evento interno sin consumidores externos declarados; se conserva únicamente para trazabilidad y analítica de conversión.</td>
      <td>quotationId, lotId, buyerId, occurredAt.</td>
    </tr>
  </tbody>
</table>

Las reglas de negocio del canvas quedan repartidas así: el rechazo de una cuota inicial por debajo del mínimo vive en `FinancingSimulationService.validateMinimumInitial`, apoyado en `InitialPayment.meetsMinimum`; la validación de que el lote esté disponible al momento de solicitar la separación y la resolución de la concurrencia entre dos solicitudes simultáneas no se implementan en este contexto, sino que se delegan íntegramente a `LotAvailabilityService`, ya que Control Financiero y Documental es la única autoridad sobre el estado del lote.

#### 2.6.3.2. Interface Layer

La [Tabla 2.102](#tabla-2-102) permite relacionar las interfaces con sus operaciones y recursos.

<a id="tabla-2-102"></a>

**Tabla 2.102**

*Interface Layer — Bounded Context: Cotización y Separación Digital*

<table>
  <colgroup><col width="24%"><col width="34%"><col width="42%"></colgroup>
  <thead>
    <tr>
      <th>Clase</th>
      <th>Propósito</th>
      <th>Endpoints</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>ProjectsController</b></td>
      <td>Exploración del catálogo de proyectos y lotes, con filtros geométricos y de precio (US-15, US-16).</td>
      <td>GET /api/v1/projects,<br>GET /api/v1/projects/{projectId}/lots?area&price&location.</td>
    </tr>
    <tr>
      <td><b>QuotationsController</b></td>
      <td>Simulación de financiamiento y descarga documental de la cotización (US-17, US-18).</td>
      <td>POST /api/v1/lots/{lotId}/quotations,<br>GET /api/v1/quotations/{quotationId}/download.</td>
    </tr>
    <tr>
      <td><b>SeparationRequestsController</b></td>
      <td>Registro de la solicitud formal de separación desde el portal web (US-19).</td>
      <td>POST /api/v1/lots/{lotId}/separation-requests [Idempotency-Key].</td>
    </tr>
    <tr>
      <td><b>QuotationSnapshotPort</b></td>
      <td>Open Host Service invocado en el mismo proceso por Control Financiero y Documental para recuperar el plan de financiamiento completo de una cotización al emitir un contrato web.</td>
      <td>getFinancingPlan(quotationId): lotPrice, initialPayment, currency, termMonths, interestRate y el arreglo de cuotas (number, dueDate, amount, principal, interest).</td>
    </tr>
    <tr>
      <td><b>ProjectResource, LotResource, QuotationResource, SeparationRequestResource</b> y sus assemblers</td>
      <td>Recursos JSON y transformaciones entre recursos y comandos/consultas de dominio.</td>
      <td>No aplica.</td>
    </tr>
  </tbody>
</table>

#### 2.6.3.3. Application Layer

La [Tabla 2.103](#tabla-2-103) permite describir la coordinación de los casos de uso.

<a id="tabla-2-103"></a>

**Tabla 2.103**

*Application Layer — Bounded Context: Cotización y Separación Digital*

<table>
  <colgroup><col width="26%"><col width="16%"><col width="58%"></colgroup>
  <thead>
    <tr>
      <th>Clase</th>
      <th>Tipo</th>
      <th>Responsabilidad</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>CatalogQueryServiceImpl</b></td>
      <td>Query Service</td>
      <td>Resuelve GetProjectsQuery y GetLotsQuery leyendo LotSnapshot a través de LotAvailabilityService; marca como "Vendido Totalmente" un proyecto solo cuando el 100% de sus lotes tiene `isSold = true` (US-15), distinguiendo esa condición de la disponibilidad general: un proyecto con lotes `BLOCKED` o `PENDING_VERIFICATION` sigue sin aparecer como agotado, porque esas separaciones aún pueden caer y liberar el lote.</td>
    </tr>
    <tr>
      <td><b>QuotationCommandServiceImpl</b></td>
      <td>Command Service</td>
      <td>handle(SimulateFinancingCommand): obtiene el LotSnapshot, invoca FinancingSimulationService, guarda la Quotation y publica FinancingSimulatedEvent. handle(DownloadQuotationCommand): encola la generación asíncrona del PDF de solo lectura a través del broker de mensajes.</td>
    </tr>
    <tr>
      <td><b>SeparationRequestCommandServiceImpl</b></td>
      <td>Command Service</td>
      <td>handle(RequestLotSeparationCommand): verifica que la Quotation siga vigente y corresponda al mismo lote y comprador; crea y persiste la SeparationRequest en REQUESTED, lo que fija su requestId antes de cualquier llamada externa; luego invoca LotAvailabilityService.blockLot con ese requestId, el quotationId y las condiciones de la simulación (precio del lote, inicial, plazo y tasa, que desde ese momento quedan congeladas), con una vigencia de una hora. Un POST repetido con la misma Idempotency-Key devuelve la misma SeparationRequest sin crear otra. Si el bloqueo se confirma, invoca confirmBlock con el transactionId y la hora de vencimiento devueltos, pasa a BLOCKED y publica SeparationRequestRegisteredEvent; si el lote ya fue bloqueado por otro actor, invoca reject y queda en REJECTED_UNAVAILABLE sin publicar evento. Si la llamada falla por un error técnico, la solicitud queda en REQUESTED y el reintento reutiliza el mismo requestId: blockLot es idempotente por requestId, de modo que un reintento nunca crea un segundo bloqueo ni una segunda reserva.</td>
    </tr>
    <tr>
      <td><b>ReservationExpiredEventHandler</b></td>
      <td>Event Handler (Anti-corruption Layer)</td>
      <td>Escucha, en el mismo proceso, ReservationExpiredEvent y ReservationReinstatedEvent publicados por Control Financiero y Documental; si el canal es WEB, busca la SeparationRequest cuyo requestId coincide con el sourceEventId del evento e invoca expire() o reinstate() respectivamente, de modo que el portal muestre al comprador que su bloqueo venció o que se restableció porque su comprobante sí llegó a tiempo.</td>
    </tr>
    <tr>
      <td><b>QuotationSnapshotServiceImpl</b></td>
      <td>Query Service</td>
      <td>Implementa QuotationSnapshotPort: resuelve getFinancingPlan(quotationId) leyendo QuotationRepository.findById y devolviendo el precio, la moneda, la cuota inicial, el plazo, la tasa y el cronograma de ScheduledInstallment ya generado por la simulación. No exige que la cotización siga vigente: su vigencia solo se valida al solicitar la separación, momento en que las condiciones quedan congeladas.</td>
    </tr>
    <tr>
      <td><b>LotAvailabilityService</b></td>
      <td>Outbound Service (interfaz)</td>
      <td>Contrato de la capa anticorrupción hacia Control Financiero y Documental: findProjects(), findLots(projectId, filters), getLotSnapshot(lotId), blockLot(requestId, lotId, buyerId, buyerProfile, quotationId, agreedTerms, validityMinutes). Devuelve value objects propios de este contexto, nunca entidades del contexto upstream.</td>
    </tr>
  </tbody>
</table>

#### 2.6.3.4. Infrastructure Layer

La [Tabla 2.104](#tabla-2-104) permite documentar los adaptadores y mecanismos de persistencia.

<a id="tabla-2-104"></a>

**Tabla 2.104**

*Infrastructure Layer — Bounded Context: Cotización y Separación Digital*

<table>
  <colgroup><col width="26%"><col width="16%"><col width="58%"></colgroup>
  <thead>
    <tr>
      <th>Clase</th>
      <th>Tipo</th>
      <th>Responsabilidad</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>QuotationRepositoryImpl,<br>SeparationRequestRepositoryImpl</b></td>
      <td>Repository (JPA)</td>
      <td>Persistencia sobre el esquema `quoting_reservation`.</td>
    </tr>
    <tr>
      <td><b>FinancingSimulationServiceImpl</b></td>
      <td>Domain Service (implementación)</td>
      <td>Implementa la amortización francesa y expone el porcentaje mínimo de inicial y la tasa como propiedades configurables.</td>
    </tr>
    <tr>
      <td><b>LotAvailabilityServiceImpl</b></td>
      <td>Anti-corruption Layer</td>
      <td>Llama en el mismo proceso a los servicios de consulta y bloqueo que expone el módulo Control Financiero y Documental (monolito modular) y traduce sus respuestas a LotSnapshot; propaga el rechazo por concurrencia sin reintentos automáticos.</td>
    </tr>
    <tr>
      <td><b>QuotationPdfExportAdapter</b></td>
      <td>Adaptador asíncrono</td>
      <td>Publica el pedido de exportación en el broker de mensajes (RabbitMQ) y recupera el PDF ya renderizado con permisos de solo lectura para su descarga.</td>
    </tr>
  </tbody>
</table>

#### 2.6.3.5. Bounded Context Software Architecture Component Level Diagrams

La [Figura 2.49](#figura-2-49) presenta el diagrama de componentes de Cotización y Separación Digital.

<a id="figura-2-49"></a>

**Figura 2.49**

*Diagrama de componentes de Cotización y Separación Digital*

![Diagrama de componentes de Cotización y Separación Digital](../assets/cap2/C4-Components-Cotizacion-y-Separacion-Digital.png)

El contexto expone tres controllers de solo lectura y escritura ligera hacia el portal web. CatalogQueryService y QuotationCommandService dependen exclusivamente de LotAvailabilityService para conocer el estado del lote; ninguno de los dos escribe sobre el inventario. SeparationRequestCommandService es el único componente que invoca la operación de bloqueo del contexto upstream, y es también el único que publica el evento consumido por Gestión de Comprobantes; en sentido inverso, ReservationExpiredEventHandler recibe el vencimiento del bloqueo y actualiza la solicitud. La generación de PDF se delega al broker para no bloquear la respuesta de la API.

#### 2.6.3.6. Bounded Context Software Architecture Code Level Diagrams

##### 2.6.3.6.1. Bounded Context Domain Layer Class Diagrams

La [Figura 2.50](#figura-2-50) presenta el diagrama de clases del Domain Layer de Cotización y Separación Digital.

<a id="figura-2-50"></a>

**Figura 2.50**

*Diagrama de clases del Domain Layer de Cotización y Separación Digital*

![Diagrama de clases del Domain Layer de Cotización y Separación Digital](../assets/cap2/UML-Domain-Cotizacion-y-Separacion-Digital.png)

El diagrama muestra que Quotation agrupa cero o más ScheduledInstallment y que SeparationRequest referencia a Quotation únicamente por identificador (quotationId), no por objeto, para conservar la independencia de ciclo de vida entre ambos agregados. Ninguna clase del dominio referencia directamente a un Lot: toda lectura de disponibilidad pasa por el value object LotSnapshot, que se descarta después de cada consulta y nunca se persiste como entidad propia.

##### 2.6.3.6.2. Bounded Context Database Design Diagram

La [Figura 2.51](#figura-2-51) presenta el diagrama de base de datos de Cotización y Separación Digital.

<a id="figura-2-51"></a>

**Figura 2.51**

*Diagrama de base de datos de Cotización y Separación Digital*

![Diagrama de base de datos de Cotización y Separación Digital](../assets/cap2/DB-Cotizacion-y-Separacion-Digital.png)

El esquema `quoting_reservation` tiene cuatro tablas. `quotations` guarda la simulación con el precio del lote y su moneda al momento de simular, la cuota inicial, el plazo y la tasa aplicada (`numeric(7,4)`, la misma representación que Control Financiero y Documental); `quotation_installments` guarda una fila por cuota proyectada, con clave foránea a `quotations`. `separation_requests` guarda la solicitud con su `id` (el requestId que viaja como identificador de correlación hacia Control Financiero y Documental y Gestión de Comprobantes), el perfil declarado por el comprador (documento, nombre, teléfono y referencia de la imagen de su documento de identidad), el identificador de transacción devuelto por el bloqueo consolidado, la hora de vencimiento del bloqueo y su estado; el identificador del lote es un UUID sin clave foránea porque el inventario pertenece al esquema de Control Financiero y Documental. `idempotency_keys` guarda las respuestas de las solicitudes de separación reintentables.

<a id="264-bounded-context-control-financiero-y-documental"></a>

### 2.6.4. Bounded Context: Control Financiero y Documental

Control Financiero y Documental es el contexto que sostiene la trazabilidad posterior a la intención de compra y, por decisión tomada en el Context Mapping, concentra también la única autoridad sobre la disponibilidad del lote: tanto las separaciones sincronizadas desde el campo como las solicitudes generadas en el portal web se consolidan aquí, lo que resuelve la concurrencia en un solo lugar. Su modelo tiene siete agregados. **Lot** es el inventario canónico con su estado de disponibilidad. **Project** es una proyección de solo lectura del proyecto inmobiliario, mantenida a partir de los eventos de Catálogo Inmobiliario, sin autoridad propia sobre su alta ni activación. **Buyer** es la identidad canónica del comprador, única por documento (DNI/RUC), a la que se vinculan los prospectos captados en campo y la cuenta web de Identidad y Acceso. **AccountLinkRequest** es cada solicitud de vincular una cuenta web con un Buyer, con su evidencia y decisión. **Reservation** es la separación consolidada, originada en campo o desde la web, con las condiciones de financiamiento acordadas y la evidencia de pago asociada. **Contract** es el contrato preliminar y sus anexos. **AccountStatement** consolida el avance de pago de un comprador con sus cuotas. La capa anticorrupción está en los event handlers y adaptadores: traducen el comprobante recibido desde Gestión de Comprobantes, los registros sincronizados desde Gestión Comercial en Campo, la publicación de proyectos y lotes desde Catálogo Inmobiliario, y los eventos de la pasarela de pagos y del proveedor de firma electrónica a conceptos propios del seguimiento financiero.

#### 2.6.4.1. Domain Layer

La [Tabla 2.105](#tabla-2-105) permite identificar las entidades, reglas y responsabilidades del dominio.

<a id="tabla-2-105"></a>

**Tabla 2.105**

*Domain Layer — Bounded Context: Control Financiero y Documental*

<table>
  <colgroup><col width="24%"><col width="14%"><col width="28%"><col width="34%"></colgroup>
  <thead>
    <tr>
      <th>Clase</th>
      <th>Tipo</th>
      <th>Propósito</th>
      <th>Atributos y métodos principales</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Lot</b></td>
      <td>Aggregate Root</td>
      <td>Inventario canónico de un lote y su estado de disponibilidad; única autoridad sobre bloqueos y ventas. Es consultado y bloqueado en el mismo proceso por Cotización y Separación Digital. Se da de alta a partir del evento publicado por Catálogo Inmobiliario, de donde hereda su ficha técnica.</td>
      <td>id (el mismo lotId publicado por Catálogo Inmobiliario), projectId, stageId, code, area, price, polygon, status, current<wbr>Reservation<wbr>Id, blockedUntil, updatedAt, version. <code>onboard(lotId, projectId, stageId, code, area, price, polygon)</code> [factoría estática, a partir del evento de Catálogo Inmobiliario; conserva el lotId de origen], <code>block(<wbr>reservation<wbr>Id, holderId, channel, validity<wbr>Minutes)</code>, is<wbr>Block<wbr>Expired(<wbr>now), release<wbr>Expired<wbr>Block(<wbr>), move<wbr>To<wbr>Pending<wbr>Verification(<wbr>), mark<wbr>Reserved(<wbr>), markSold(), isAvailable().</td>
    </tr>
    <tr>
      <td><b>Project</b></td>
      <td>Aggregate Root</td>
      <td>Proyección de solo lectura del proyecto inmobiliario, mantenida a partir de los eventos de Catálogo Inmobiliario; este contexto no tiene autoridad sobre su alta ni su activación, solo refleja su estado para que el catálogo pueda listarlo y filtrarlo.</td>
      <td>id, name, location, stages (id, número y nombre de cada etapa, tal como los publica Catálogo Inmobiliario), status. <code>onboard(id, name, location, stages)</code> [factoría estática, a partir de Project<wbr>Created<wbr>Event], <code>activate()</code> [a partir de Project<wbr>Activated<wbr>Event], <code>stage<wbr>Of(<wbr>stage<wbr>Id)</code>.</td>
    </tr>
    <tr>
      <td><b>Reservation</b></td>
      <td>Aggregate Root</td>
      <td>Separación consolidada de un lote, originada en campo (offline) o desde la web, con las condiciones de financiamiento acordadas, el historial de evidencias de pago y su verificación.</td>
      <td>id, lotId, buyerId, originChannel, requester<wbr>User<wbr>Id, prospectId, agentId, quotationId, agreedTerms, sourceEventId, status, createdAt, verifiedAt, resubmission<wbr>Deadline, coOwner. from<wbr>Field<wbr>Sync(<wbr>lot<wbr>Id, buyerId, agentId, prospectId, agreedTerms, source<wbr>Event<wbr>Id), from<wbr>Web<wbr>Request(<wbr>lot<wbr>Id, buyerId, requester<wbr>User<wbr>Id, quotationId, agreedTerms, requestId), attach<wbr>Evidence(<wbr>evidence), verify(<wbr>reviewer<wbr>Id, note), reject(<wbr>reviewer<wbr>Id, reason), resubmit<wbr>Evidence(<wbr>evidence), expire(), reinstate(<wbr>evidence) [restablece una reserva expirada ante una evidencia puntual entregada tarde], has<wbr>Approved<wbr>Evidence(<wbr>), expected<wbr>Initial<wbr>Amount(<wbr>), add<wbr>Co<wbr>Owner(<wbr>co<wbr>Owner).</td>
    </tr>
    <tr>
      <td><b>Buyer</b></td>
      <td>Aggregate Root</td>
      <td>Identidad canónica del comprador, única por documento. Agrupa los prospectos captados por cualquier agente y, una vez verificada, la cuenta web, para que contratos y estados de cuenta se consoliden por persona y no por canal (US-27).</td>
      <td>id, document, fullName, phoneNumber, maritalStatus, userAccountId, field<wbr>Prospects. <code>{static} from<wbr>Document(<wbr>document, fullName, phoneNumber)</code>, register<wbr>Field<wbr>Prospect(<wbr>prospect<wbr>Id, agentId), link<wbr>User<wbr>Account(<wbr>user<wbr>Account<wbr>Id, linkRequestId) [solo al aprobarse una Account<wbr>Link<wbr>Request], is<wbr>Owned<wbr>By(<wbr>user<wbr>Account<wbr>Id).</td>
    </tr>
    <tr>
      <td><b>Field<wbr>Prospect<wbr>Link</b></td>
      <td>Entity</td>
      <td>Un prospecto sincronizado desde campo, con su UUID de dispositivo y el agente que lo captó; vive dentro de Buyer. Permite conservar prospectos sin reserva y reconocer a la misma persona registrada por dos agentes.</td>
      <td>prospectId, agentId, syncedAt.</td>
    </tr>
    <tr>
      <td><b>Payment<wbr>Evidence</b></td>
      <td>Entity</td>
      <td>Una evidencia de pago recibida para una Reservation, con su origen y el resultado de la revisión administrativa; vive dentro de Reservation.</td>
      <td>id (el voucherId de Gestión de Comprobantes, único), fileReference, fileType, was<wbr>Manually<wbr>Corrected, source, amount, operationDate, operationCode, status, reviewerNote, receivedAt, reviewedAt. approve(<wbr>reviewer<wbr>Id, note), reject(<wbr>reviewer<wbr>Id, reason).</td>
    </tr>
    <tr>
      <td><b>Contract</b></td>
      <td>Aggregate Root</td>
      <td>Contrato preliminar de compra-venta y sus anexos, emitidos por el back-office tras la verificación financiera.</td>
      <td>id, reservationId, buyerId, lotId, documentUrl (contrato preliminar), annexes, status, buyer<wbr>Acknowledged<wbr>At, digitally<wbr>Signed<wbr>At, signed<wbr>Document<wbr>Url, signed<wbr>Document<wbr>Hash, signedVersion, coOwner. issue(<wbr>document<wbr>Url, annexes), register<wbr>Buyer<wbr>Acknowledgment(<wbr>timestamp), register<wbr>Digital<wbr>Signature(<wbr>timestamp, signed<wbr>Document<wbr>Url, signed<wbr>Document<wbr>Hash), is<wbr>Available<wbr>To<wbr>Buyer(<wbr>).</td>
    </tr>
    <tr>
      <td><b>Account<wbr>Statement</b></td>
      <td>Aggregate Root</td>
      <td>Estado de cuenta consolidado de un comprador para un lote, con el cronograma real de cuotas y su avance de pago.</td>
      <td>id, contractId, buyerId, lotId, totalAmount, paidAmount, creditBalance, installments, payments, payment<wbr>Intents. generate(<wbr>contract, agreedTerms, schedule), open<wbr>Payment<wbr>Intent(<wbr>installment<wbr>Number, idempotency<wbr>Key), credit<wbr>Installment<wbr>Payment(<wbr>installment<wbr>Number, amount, sourceType, source<wbr>Reference, paidAt), notify<wbr>Upcoming<wbr>Installments(<wbr>as<wbr>Of<wbr>Date), mark<wbr>Overdue<wbr>Installments(<wbr>as<wbr>Of<wbr>Date), balance(), progress<wbr>Percentage(<wbr>), isFullyPaid().</td>
    </tr>
    <tr>
      <td><b>Installment</b></td>
      <td>Entity</td>
      <td>Una cuota real del estado de cuenta, con su vencimiento y estado; vive dentro de Account<wbr>Statement.</td>
      <td>id, number, dueDate, amount, status, paidAt, penalty, penaltyPaid. mark<wbr>Overdue(<wbr>as<wbr>Of<wbr>Date, penaltyRate), pay(amount, paidAt), outstanding().</td>
    </tr>
    <tr>
      <td><b>PaymentRecord</b></td>
      <td>Entity</td>
      <td>Movimiento de pago ya confirmado y acreditado a una cuota; vive dentro de Account<wbr>Statement. Es la única forma de cambiar el saldo, y su referencia de origen es única para que un reintento nunca acredite dos veces.</td>
      <td>id, installment<wbr>Number, amount, sourceType (GATEWAY / BANK_<wbr>TRANSFER), source<wbr>Reference (transactionId de la pasarela o código de operación bancaria), payment<wbr>Intent<wbr>Id (solo GATEWAY), creditedAt, creditedBy.</td>
    </tr>
    <tr>
      <td><b>PaymentIntent</b></td>
      <td>Entity</td>
      <td>Registro permanente de cada cobro de cuota abierto en la pasarela; vive dentro de Account<wbr>Statement. Fija, antes de que exista cualquier notificación del proveedor, a qué comprador, cuota, monto y moneda corresponde el cobro, para que el webhook se acredite contra esa correlación y no contra datos que envíe el propio proveedor.</td>
      <td>id (enviado a la pasarela como número de orden del comercio), buyerId, installment<wbr>Number, amount, currency, idempotency<wbr>Key, provider<wbr>Transaction<wbr>Id, status (OPEN / CONFIRMED / FAILED / EXPIRED), createdAt, expiresAt, confirmedAt. confirm(<wbr>provider<wbr>Transaction<wbr>Id, amount, currency), fail(reason), expire().</td>
    </tr>
    <tr>
      <td><b>Account<wbr>Link<wbr>Request</b></td>
      <td>Aggregate Root</td>
      <td>Solicitud identificable de vincular una cuenta web con un Buyer existente, con la evidencia aportada y la decisión del back-office. Vive aparte de Buyer para conservar el historial y para que una solicitud pendiente nunca altere una vinculación ya verificada.</td>
      <td>id, buyerId, userAccountId, document<wbr>Reference, status, requestedAt, decidedAt, reviewerId, reason. <code>{static} open(buyerId, userAccountId, document<wbr>Reference)</code>, approve(<wbr>reviewer<wbr>Id), reject(<wbr>reviewer<wbr>Id, reason).</td>
    </tr>
    <tr>
      <td><b>Money</b></td>
      <td>Value Object</td>
      <td>Monto con moneda; evita comparar decimales sueltos en precios, pagos y saldos.</td>
      <td>amount, currency. plus(other), minus(other), isZero().</td>
    </tr>
    <tr>
      <td><b>Verification<wbr>Decision</b></td>
      <td>Value Object</td>
      <td>Decisión administrativa sobre una evidencia de pago.</td>
      <td>reviewerId, note, decidedAt.</td>
    </tr>
    <tr>
      <td><b>CoOwner</b></td>
      <td>Value Object</td>
      <td>Datos del co-titular que el comprador asocia a su Reservation antes de que el contrato sea emitido, para incluirlo en la compilación legal (US-28).</td>
      <td>fullName, documentId.</td>
    </tr>
    <tr>
      <td><b>BuyerDocument</b></td>
      <td>Value Object</td>
      <td>Documento de identidad que hace única a la persona compradora.</td>
      <td>documentType (DNI / RUC), document<wbr>Number. <code>equals(other)</code>.</td>
    </tr>
    <tr>
      <td><b>Agreed<wbr>Financing<wbr>Terms</b></td>
      <td>Value Object</td>
      <td>Condiciones de financiamiento con las que se consolidó la separación: las que el agente acordó en campo o las de la Quotation simulada en el portal. Son la referencia contra la que se verifica el pago inicial y a partir de la cual se genera el cronograma real.</td>
      <td>agreedPrice (Money), initialAmount (Money), termMonths, interestRate (tasa efectiva anual, 4 decimales), source (FIELD_AGENT / WEB_<wbr>QUOTATION), source<wbr>Reference (agentId o quotationId). <code>financed<wbr>Amount(<wbr>)</code> = agreedPrice − initialAmount.</td>
    </tr>
    <tr>
      <td><b>LotStatus,<br>Reservation<wbr>Status,<br>Reservation<wbr>Channel,<br>Evidence<wbr>Source,<br>Evidence<wbr>Status,<br>Contract<wbr>Status,<br>Installment<wbr>Status,<br>Account<wbr>Link<wbr>Request<wbr>Status,<br>TermsSource,<br>Payment<wbr>Source<wbr>Type,<br>Payment<wbr>Intent<wbr>Status</b></td>
      <td>Enumeración</td>
      <td>Estados y clasificaciones del modelo.</td>
      <td>AVAILABLE / BLOCKED / PENDING_<wbr>VERIFICATION / RESERVED / SOLD; PENDING_SYNC / BLOCKED / PENDING_<wbr>VERIFICATION / VERIFIED / REJECTED / EXPIRED / CANCELLED_<wbr>BY_<wbr>CONFLICT; FIELD / WEB; VOUCHER / GATEWAY; PENDING / APPROVED / REJECTED; DRAFT / ISSUED; PENDING / PAID / OVERDUE; PENDING / APPROVED / REJECTED; FIELD_AGENT / WEB_QUOTATION; GATEWAY / BANK_TRANSFER; OPEN / CONFIRMED / FAILED / EXPIRED.</td>
    </tr>
    <tr>
      <td><b>Financial<wbr>Verification<wbr>Service</b></td>
      <td>Domain Service</td>
      <td>Contrasta una Payment<wbr>Evidence contra lo esperado por la Reservation —el monto de <code>expected<wbr>Initial<wbr>Amount(<wbr>)</code>, tomado de sus Agreed<wbr>Financing<wbr>Terms, y que la evidencia se haya recibido a tiempo: antes de <code>blockedUntil</code> si es la primera, o antes de <code>resubmission<wbr>Deadline</code> si es un sustituto— antes de habilitar su aprobación. El plazo se evalúa siempre con <code>receivedAt</code>, nunca con la hora de la revisión, de modo que una revisión tardía del back-office no invalida una evidencia que llegó a tiempo.</td>
      <td>validate(<wbr>evidence, reservation, rules).</td>
    </tr>
    <tr>
      <td><b>Lot<wbr>Conflict<wbr>Resolution<wbr>Service</b></td>
      <td>Domain Service</td>
      <td>Resuelve, en el único lugar donde existe autoridad sobre el lote, si una separación sincronizada desde campo puede consolidarse o entra en conflicto con una operación ya registrada. Recibe el Lot ya tomado con <code>find<wbr>By<wbr>Id<wbr>For<wbr>Update</code>, el mismo bloqueo de fila que usa el bloqueo web, de modo que una separación FIELD y una WEB sobre el mismo lote se resuelven en serie: la primera que obtiene el bloqueo deja el lote en BLOCKED y la segunda encuentra el lote ocupado.</td>
      <td>resolve(lot, incoming<wbr>Reservation).</td>
    </tr>
    <tr>
      <td><b>LotRepository,<br>Reservation<wbr>Repository,<br>Contract<wbr>Repository,<br>Account<wbr>Statement<wbr>Repository,<br>Project<wbr>Repository,<br>Buyer<wbr>Repository,<br>Account<wbr>Link<wbr>Request<wbr>Repository,<br>Unmatched<wbr>Evidence<wbr>Repository</b></td>
      <td>Repository (interfaz)</td>
      <td>Persistencia de cada agregado, verificación de idempotencia por sourceEventId, por voucherId de la evidencia y por la referencia de origen de cada pago, existencia de contrato por reservationId, resolución de la identidad canónica del comprador y retención de evidencias que llegaron antes que su reserva.</td>
      <td>findById, find<wbr>By<wbr>Id<wbr>For<wbr>Update, find<wbr>Available<wbr>By<wbr>Filters, find<wbr>Changed<wbr>Since, exists<wbr>By<wbr>Source<wbr>Event<wbr>Id, find<wbr>By<wbr>Source<wbr>Event<wbr>Id, findByBuyerId, findByAgentId, exists<wbr>Evidence(<wbr>voucher<wbr>Id), exists<wbr>By<wbr>Reservation<wbr>Id, exists<wbr>Payment<wbr>By<wbr>Source(<wbr>source<wbr>Type, source<wbr>Reference), find<wbr>Payment<wbr>Intent<wbr>By<wbr>Id, find<wbr>Open<wbr>Payment<wbr>Intent(<wbr>account<wbr>Statement<wbr>Id, installment<wbr>Number), find<wbr>By<wbr>Document, find<wbr>By<wbr>Field<wbr>Prospect<wbr>Id, find<wbr>By<wbr>User<wbr>Account<wbr>Id, find<wbr>Buyer<wbr>By<wbr>Id<wbr>For<wbr>Update, find<wbr>Pending<wbr>By<wbr>Buyer<wbr>And<wbr>Account, find<wbr>By<wbr>Operation<wbr>Id, findAll, save, delete.</td>
    </tr>
    <tr>
      <td><b>Onboard<wbr>Project<wbr>From<wbr>Catalog<wbr>Command,<br>Activate<wbr>Project<wbr>Command,<br>Onboard<wbr>Lot<wbr>From<wbr>Catalog<wbr>Command,<br>Block<wbr>Lot<wbr>Command,<br>Release<wbr>Expired<wbr>Blocks<wbr>Command,<br>Sync<wbr>Field<wbr>Records<wbr>Command,<br>Verify<wbr>Payment<wbr>Command,<br>Reject<wbr>Payment<wbr>Command,<br>Resubmit<wbr>Payment<wbr>Evidence<wbr>Command,<br>Add<wbr>Co<wbr>Owner<wbr>Command,<br>Issue<wbr>Contract<wbr>Command,<br>Register<wbr>Buyer<wbr>Acknowledgment<wbr>Command,<br>Register<wbr>Digital<wbr>Signature<wbr>Command,<br>Start<wbr>Installment<wbr>Payment<wbr>Command,<br>Credit<wbr>Installment<wbr>Payment<wbr>Command,<br>Notify<wbr>Upcoming<wbr>Installments<wbr>Command,<br>Mark<wbr>Overdue<wbr>Installments<wbr>Command,<br>Request<wbr>Account<wbr>Link<wbr>Command,<br>Decide<wbr>Account<wbr>Link<wbr>Command</b></td>
      <td>Command</td>
      <td>Intenciones de cambio sobre la proyección de proyectos, sobre el inventario (su alta, disponibilidad y expiración), la sincronización de campo, la verificación financiera (incluido el reenvío de evidencia tras un rechazo), la designación de co-titular antes de la emisión (US-28), la emisión contractual (conformidad preliminar y firma legal como hechos independientes), el seguimiento de pagos —distinguiendo <i>iniciar</i> un pago de cuota, que solo abre un cobro en la pasarela, de <i>acreditar</i> un pago ya confirmado— (alerta preventiva y mora como jobs independientes) y la vinculación verificada entre una cuenta web y la identidad canónica del comprador.</td>
      <td>Los datos necesarios por comando: id, name, location y etapas (id, número y nombre); projectId; lotId de Catálogo, projectId, stageId, code, area, price y polygon; requestId, lotId, buyerUserId, buyerProfile (documento, nombre, teléfono y referencia del documento de identidad), quotationId, condiciones acordadas y vigencia; (sin datos, job periódico); arreglo de prospectos pendientes y arreglo de reservas pendientes con sus condiciones acordadas (lote único); evidenceId y decisión; reservationId y nueva evidencia; reservationId y coOwner; documentUrl y anexos; timestamp; timestamp; account<wbr>Statement<wbr>Id, installment<wbr>Number e Idempotency-<wbr>Key (crea o reutiliza el PaymentIntent de esa cuota); account<wbr>Statement<wbr>Id, installment<wbr>Number, amount, sourceType y source<wbr>Reference (transactionId confirmado por la pasarela o código de operación bancaria registrado por FINANCE_<wbr>ADMIN); (sin datos, job periódico); fecha de corte; userAccountId, buyerDocument y referencia del documento de identidad adjunto; linkRequestId y decisión del revisor.</td>
    </tr>
    <tr>
      <td><b>FindLotsQuery,<br>Get<wbr>Lot<wbr>Availability<wbr>Query,<br>Get<wbr>Pending<wbr>Verifications<wbr>Query,<br>Get<wbr>Contract<wbr>Query,<br>Get<wbr>Account<wbr>Statement<wbr>Query,<br>Get<wbr>Payment<wbr>History<wbr>Query,<br>Generate<wbr>No<wbr>Debt<wbr>Certificate<wbr>Query,<br>Get<wbr>Portfolio<wbr>Summary<wbr>Query,<br>Get<wbr>Buyer<wbr>Reservations<wbr>Query,<br>Get<wbr>Reservation<wbr>Evidences<wbr>Query,<br>Get<wbr>Agent<wbr>Evidence<wbr>Decisions<wbr>Query,<br>Get<wbr>Field<wbr>Catalog<wbr>Changes<wbr>Query</b></td>
      <td>Query</td>
      <td>Catálogo y disponibilidad consumidos por Cotización y Separación Digital, cola de verificación del back-office, contrato, estado de cuenta, repositorio histórico de comprobantes validados (US-25), certificado de no adeudo (US-26), consolidado patrimonial multi-lote (US-27), reservas del comprador y evidencias de una reserva con su decisión y motivo, disponibles antes de que exista contrato (US-25, Escenario 2), decisiones de verificación sobre las separaciones del agente para que pueda enviar un sustituto (US-54) y cambios del catálogo para la descarga incremental (US-02).</td>
      <td>filters; lotId; (sin filtros, cola completa); contractId; account<wbr>Statement<wbr>Id; account<wbr>Statement<wbr>Id; account<wbr>Statement<wbr>Id; buyerId (resuelto desde el token); buyerId (resuelto desde el token); reservationId; agentId (resuelto desde el token) y updatedSince; projectId y syncToken.</td>
    </tr>
    <tr>
      <td><b>Lot<wbr>Awaiting<wbr>Financial<wbr>Verification<wbr>Event,<br>Contract<wbr>Issued<wbr>Event,<br>Installment<wbr>Due<wbr>Soon<wbr>Event,<br>Installment<wbr>Overdue<wbr>Event</b></td>
      <td>Domain Event</td>
      <td>Los eventos declarados en el Bounded Context Canvas y visibles para el Comprador e Inversionista. Installment<wbr>Due<wbr>Soon<wbr>Event (alerta preventiva, 5 días antes del vencimiento) e Installment<wbr>Overdue<wbr>Event (mora) son hechos independientes publicados por jobs diarios distintos: el primero no suprime ni retrasa al segundo.</td>
      <td>reservation<wbr>Id/<wbr>lot<wbr>Id; contractId; installmentId, account<wbr>Statement<wbr>Id, buyerId, installment<wbr>Number, dueDate; installmentId, account<wbr>Statement<wbr>Id, buyerId, installment<wbr>Number, dueDate, penalty.</td>
    </tr>
    <tr>
      <td><b>Field<wbr>Records<wbr>Synchronized<wbr>Event,<br>Lot<wbr>Conflict<wbr>Detected<wbr>Event</b></td>
      <td>Domain Event</td>
      <td>Respuesta de la consolidación hacia Gestión Comercial en Campo, según lo definido en la relación Customer/<wbr>Supplier del Context Map.</td>
      <td>reservationId, lotId, occurredAt.</td>
    </tr>
    <tr>
      <td><b>Reservation<wbr>Expired<wbr>Event</b></td>
      <td>Domain Event</td>
      <td>Vencimiento de un bloqueo sin evidencia de pago a tiempo, o del plazo de subsanación de una reserva rechazada. Lo consume Reservation<wbr>Expired<wbr>Event<wbr>Handler en Cotización y Separación Digital para pasar a EXPIRED la solicitud web correspondiente; para el canal FIELD no hay consumidor directo: el agente lo ve en la consulta de decisiones de verificación y el lote vuelve a aparecer disponible en la siguiente descarga incremental del catálogo.</td>
      <td>reservationId, lotId, originChannel, sourceEventId, occurredAt.</td>
    </tr>
    <tr>
      <td><b>Reservation<wbr>Reinstated<wbr>Event</b></td>
      <td>Domain Event</td>
      <td>Restablecimiento de una reserva expirada porque llegó tarde, por un retraso de entrega, una evidencia recibida dentro del plazo. Lo consume el mismo Reservation<wbr>Expired<wbr>Event<wbr>Handler de Cotización y Separación Digital para revertir la solicitud web a BLOCKED.</td>
      <td>reservationId, lotId, originChannel, sourceEventId, evidenceId, occurredAt.</td>
    </tr>
    <tr>
      <td><b>Payment<wbr>Verified<wbr>Event,<br>Payment<wbr>Rejected<wbr>Event,<br>Contract<wbr>Acknowledged<wbr>Event,<br>Contract<wbr>Digitally<wbr>Signed<wbr>Event,<br>Installment<wbr>Paid<wbr>Event,<br>Lot<wbr>Fully<wbr>Paid<wbr>Event</b></td>
      <td>Domain Event</td>
      <td>Eventos internos sin consumidores externos declarados; se conservan para auditoría y para que Account<wbr>Statement y Lot reaccionen entre sí dentro del mismo contexto. Payment<wbr>Rejected<wbr>Event habilita en pantalla el botón de sustituto (US-25). Contract<wbr>Acknowledged<wbr>Event (checkbox preliminar, US-22) y Contract<wbr>Digitally<wbr>Signed<wbr>Event (callback del proveedor de firma, US-30) son hechos independientes: el segundo no depende del primero ni lo reemplaza.</td>
      <td>lot<wbr>Id/<wbr>reservation<wbr>Id; reservationId, evidenceId, reason, resubmission<wbr>Deadline; contractId; contractId; payment<wbr>Record<wbr>Id, account<wbr>Statement<wbr>Id, installment<wbr>Number, amount; lotId, fullyPaidAt.</td>
    </tr>
  </tbody>
</table>

La identidad del comprador no depende del canal: toda `Reservation`, `Contract` y `AccountStatement` guarda el `buyerId` de un `Buyer`, único por `BuyerDocument`. En campo, `handle(SyncFieldRecordsCommand)` resuelve cada prospecto recibido con `BuyerRepository.findByDocument(dni)`: si la persona ya existe —porque otro agente la captó antes o porque compró desde la web— invoca `registerFieldProspect(prospectId, agentId)` sobre ese mismo `Buyer`; si no, crea uno nuevo con `Buyer.fromDocument(...)`. Así, dos UUID de prospecto generados por agentes distintos para la misma persona terminan en un único `buyerId`, y un prospecto sin reserva queda igualmente persistido. En la web, `blockLot()` recibe el `userAccountId` del token y el `buyerProfile` que el comprador completa en el formulario de su primera separación: documento, nombre completo, teléfono y la imagen de su documento de identidad, subida por URL pre-firmada. Identidad y Acceso solo registra correo y contraseña, por lo que estos datos llegan siempre por este camino. Si ya hay un `Buyer` vinculado a esa cuenta, se usa ese, siempre que el documento declarado coincida, y el portal precarga el perfil en las separaciones siguientes. Si no, la reserva se asocia al `Buyer` de ese documento —creándolo con `Buyer.fromDocument(document, fullName, phoneNumber)` si no existe— y se abre una `AccountLinkRequest` en `PENDING` con la referencia de la imagen del documento como evidencia. Una vinculación nunca se confirma solo porque el documento coincida: cada solicitud es un registro propio, con solicitante, documento de identidad adjunto, decisión, revisor y fechas, que el back-office aprueba o rechaza por su `linkRequestId` (`DecideAccountLinkCommand`). Solo al aprobarse se invoca `Buyer.linkUserAccount`. Tres reglas evitan ambigüedades: solo puede haber una solicitud `PENDING` por par comprador–cuenta, y repetirla devuelve la existente; una solicitud pendiente nunca altera la vinculación vigente, que se conserva hasta que otra solicitud se apruebe; y si el `Buyer` ya está vinculado a otra cuenta, la nueva solicitud se rechaza automáticamente con ese motivo y queda en la cola solo para revisión manual. Como dos cuentas pueden haber abierto solicitudes antes de existir una vinculación, la aprobación toma el `Buyer` con bloqueo de fila y vuelve a comprobar su vinculación: la primera aprobación gana y la segunda se rechaza con HTTP 409. Mientras no haya vinculación aprobada, la cuenta web solo accede a las reservas que ella misma solicitó (`requesterUserId`); una vez aprobada, accede a todo lo asociado a su `Buyer`, incluidos los lotes comprados en campo. Ese mismo `buyerId` es el que consolida el portafolio de US-27.

Las condiciones de financiamiento llegan a `Reservation` en el momento de su creación, como `AgreedFinancingTerms`, por ambos canales. En campo, el agente las acuerda con el prospecto al separar el lote; viajan en el payload de sincronización (`agreedPrice`, `initialAmount`, `currency`, `termMonths`, `interestRate`) y `fromFieldSync` las guarda con `source = FIELD_AGENT`. En la web, Cotización y Separación Digital las toma de la `Quotation` vigente y las envía en `blockLot()` junto con el `quotationId`; `fromWebRequest` las guarda con `source = WEB_QUOTATION`. Desde ese momento las condiciones quedan congeladas en la `Reservation`: ni el vencimiento posterior de la `Quotation` ni un cambio de precio en el catálogo las alteran, por lo que una revisión administrativa tardía nunca impide emitir el contrato de una separación ya pagada. `FinancialVerificationService` compara cada evidencia contra `expectedInitialAmount()`, que sale de esas condiciones. Al generar el `AccountStatement` de un contrato emitido, `AccountStatementServiceImpl` parte de las mismas condiciones: para `WEB`, `FinancingPlanServiceImpl` (Infrastructure Layer) recupera en el mismo proceso, mediante `QuotationSnapshotPort.getFinancingPlan(quotationId)` —que devuelve el plan de una cotización aunque ya no esté vigente—, el cronograma ya simulado y verifica que su precio, inicial, plazo y tasa coincidan con los guardados; de ese cronograma conserva, por número de cuota, el importe, el capital y el interés, pero descarta sus fechas simuladas y recalcula cada vencimiento desde la emisión del contrato, de modo que una cotización de septiembre contratada en octubre no arrastra vencimientos de septiembre; para `FIELD`, que no pasa por una simulación previa, el cronograma se calcula con amortización francesa a partir de `AgreedFinancingTerms`, la misma regla que usa la simulación web. Ambos contextos usan la misma representación: la tasa es efectiva anual con cuatro decimales (`numeric(7,4)`), los montos llevan su moneda, cada cuota se redondea a dos decimales con redondeo bancario (HALF_EVEN) y la diferencia de redondeo se ajusta en la última cuota; la primera cuota vence un mes después de la emisión del contrato, que es la fecha base del cronograma real.

Una misma operación se identifica igual en los tres contextos que participan de ella. Para `WEB`, Cotización y Separación Digital genera el `requestId` al crear la `SeparationRequest`, antes de pedir el bloqueo; `blockLot()` lo recibe y `fromWebRequest` lo guarda como `sourceEventId`, que es único en `reservations`, por lo que un reintento del bloqueo con el mismo `requestId` devuelve la reserva ya creada en lugar de crear otra. Ese mismo `requestId` viaja en `SeparationRequestRegisteredEvent` y Gestión de Comprobantes lo adopta como `operationId`. Para `FIELD`, el `ReservationId` generado en el dispositivo cumple el mismo papel: es el `sourceEventId` de `fromFieldSync` y el `operationId` de los vouchers de esa separación. `PaymentEvidenceReceivedEventHandler` localiza la reserva con `ReservationRepository.findBySourceEventId(operationId)`, sin necesidad de conocer el canal.

La [Tabla 2.106](#tabla-2-106) relaciona los identificadores usados por los contextos en cada canal.

<a id="tabla-2-106"></a>

**Tabla 2.106**

*Correspondencia de identificadores entre los canales WEB y FIELD*

| Canal | Cotización y Separación Digital / Gestión Comercial en Campo | Control Financiero y Documental | Gestión de Comprobantes |
| :--- | :--- | :--- | :--- |
| WEB | `SeparationRequest.id` (requestId) | `Reservation.sourceEventId` | `Voucher.operationId` |
| FIELD | `Reservation.id` del dispositivo | `Reservation.sourceEventId` | `Voucher.operationId` |

La designación de co-titular (US-28) vive en `Reservation`, no en `Contract`: `Reservation.addCoOwner(coOwner)` está disponible durante todo el ciclo previo a la emisión, y `handle(IssueContractCommand)` copia ese `coOwner` al `Contract` en el momento de emitirlo. Una vez que `ContractRepository.existsByReservationId` confirma que el contrato ya existe, `handle(AddCoOwnerCommand)` rechaza cualquier intento posterior de añadir o modificar el co-titular, remitiendo al usuario a una adenda legal a través de servicio al cliente.

El seguimiento de cuotas corre con dos jobs diarios independientes, no uno solo: `NotifyUpcomingInstallmentsCommand` revisa qué `Installment` en estado `PENDING` vence dentro de los próximos 5 días y publica `InstallmentDueSoonEvent` (US-24, Escenario 1) para que el dashboard web resalte la cuota próxima a vencer y `BrevoEmailAdapter` despache el recordatorio; por separado, `MarkOverdueInstallmentsCommand` revisa las que ya vencieron sin pago y publica `InstallmentOverdueEvent` (US-24, Escenario 2). Una cuota puede recibir ambos eventos en momentos distintos de su ciclo de vida: la alerta preventiva nunca reemplaza ni retrasa la clasificación como vencida si el pago no llega a tiempo. Ambos eventos identifican la cuota por `installmentId` y `accountStatementId`, y llevan el `buyerId`, para resolver al destinatario sin ambigüedad, porque el número de cuota y la fecha se repiten entre compradores.

Pagar una cuota y acreditarla son dos pasos distintos. El comprador solo puede *iniciar* el pago (`StartInstallmentPaymentCommand`). Antes de llamar a la pasarela, `AccountStatement.openPaymentIntent` crea y persiste un `PaymentIntent` que fija comprador, cuota, monto (el pendiente de esa cuota más su mora) y moneda. Su `id` se envía a la pasarela como número de orden del comercio, sin tocar el saldo. Solo puede haber una intención `OPEN` por cuota: iniciar de nuevo, con la misma `Idempotency-Key` o con otra, devuelve la abierta mientras no venza (`expiresAt`, 30 minutos). El saldo cambia únicamente con `CreditInstallmentPaymentCommand`, que tiene dos orígenes autorizados. El primero es el webhook de la pasarela: `PaymentGatewayServiceImpl` valida la firma, localiza el `PaymentIntent` por el número de orden, consulta el estado del cobro en la pasarela y comprueba que monto y moneda coincidan con los de la intención; solo entonces la confirma e invoca el comando con el `transactionId` como `sourceReference` y la cuota fijada en la intención, nunca con una cuota que envíe el proveedor. El segundo es el registro manual de una transferencia bancaria por un usuario `FINANCE_ADMIN`, con su código de operación. Cada acreditación crea un `PaymentRecord` cuya pareja (`sourceType`, `sourceReference`) es única: si el webhook se reintenta o el administrador repite el registro, `existsPaymentBySource` detecta el duplicado y el comando responde con el pago ya acreditado sin volver a sumarlo. Un cobro confirmado por el proveedor siempre se acredita, porque el dinero ya fue cobrado, aunque llegue tarde: si su intención ya había vencido, o si la cuota ya fue pagada por otro medio, el monto se aplica a la siguiente cuota pendiente y, si no queda ninguna, se registra como `creditBalance` a favor del comprador para su devolución.

El estado de cuenta usa una sola base para sus tres cifras: el importe programado de las cuotas, que incluye capital e interés. `totalAmount` es la suma de las cuotas del cronograma. `balance()` es la suma, sobre las cuotas no pagadas, de su importe pendiente más la mora acumulada no pagada; la cuota inicial no entra porque ya fue verificada antes de emitir el contrato. Un pago se aplica primero a la mora de la cuota, luego a su interés y por último a su capital, de modo que la cuota solo pasa a `PAID` cuando su importe completo está cubierto. `progressPercentage()` es lo pagado a cuotas, sin contar la mora, sobre `totalAmount`, por lo que nunca supera el 100 %. `financedAmount()` (precio menos inicial) solo se usa como capital para calcular el cronograma; no es la base del avance. `isFullyPaid()` es verdadero solo cuando `balance()` es exactamente cero, mora incluida, que es la condición que habilita el certificado de no adeudo (US-26).

El ciclo de vida de `Lot.blockedUntil` y el de `Reservation` quedan cerrados con tres reglas. Primero, la puntualidad de una evidencia la decide su `receivedAt` —la hora en que Gestión de Comprobantes la guardó junto con su evento en el outbox—, no la hora en que Control Financiero y Documental procesa ese evento. Entre ambos momentos puede haber un retraso de entrega, y la expiración se coordina con él de dos formas. La primera es un margen de entrega: el job `ReleaseExpiredBlocksCommand` solo expira una reserva cuando `now > blockedUntil + deliveryGrace` (15 minutos, configurable y siempre mayor que el retraso máximo tolerado del outbox, cuyo publicador alerta si lo supera) y no hay en `unmatched_evidences` ninguna evidencia retenida para esa operación. Al expirar, invoca `Lot.releaseExpiredBlock()` —dejando el lote `AVAILABLE`— y `Reservation.expire()`, y publica `ReservationExpiredEvent`. La segunda es el criterio del consumidor: al recibir una evidencia, `PaymentEvidenceReceivedEventHandler` toma la fila del `Lot` con bloqueo pesimista (`LotRepository.findByIdForUpdate`, el mismo que usa el job) y evalúa `Lot.isBlockExpired(receivedAt)`, nunca `now`. Si `receivedAt` es anterior a `blockedUntil` y la reserva sigue en `BLOCKED`, la adjunta aunque el plazo ya haya pasado a la hora del procesamiento. Si `receivedAt` es posterior, la evidencia es tardía: el handler ejecuta él mismo la expiración, con el mismo efecto y el mismo evento que el job. Como ambos toman el mismo bloqueo, el primero que lo obtiene decide y el segundo encuentra el resultado ya aplicado.

Segundo, una evidencia puntual nunca pierde la reserva por un retraso de entrega. Si el outbox sufre una caída más larga que `deliveryGrace` y una evidencia con `receivedAt` anterior al plazo llega cuando la reserva ya está `EXPIRED`, el handler la restablece. Si el lote sigue `AVAILABLE`, vuelve a bloquearlo para esa misma reserva y la deja en `PENDING_VERIFICATION`, publicando `ReservationReinstatedEvent`, que Cotización y Separación Digital usa para revertir la solicitud web a `BLOCKED`. Si el lote ya fue tomado por otro comprador, conserva la evidencia y abre un caso de revisión prioritaria para devolver el pago. Una evidencia realmente tardía (`receivedAt` posterior al plazo), o una sobre una reserva cancelada por conflicto, se conserva para auditoría sin reabrir nada y queda marcada para revisión manual del back-office. Tercero, el rechazo abre un plazo de subsanación y nunca deja el lote retenido indefinidamente. Cuando el back-office rechaza un comprobante, `handle(RejectPaymentCommand)` marca esa `PaymentEvidence` como rechazada y solo mueve la `Reservation` a `REJECTED` si no queda ninguna otra evidencia de la reserva en `PENDING` o `APPROVED`. Al hacerlo fija `resubmissionDeadline = rejectedAt + plazo de subsanación` (24 horas, configurable) y publica `PaymentRejectedEvent`, lo que habilita el botón de sustituto (US-25, US-54). El lote permanece en `PENDING_VERIFICATION` durante ese plazo. Un sustituto recibido antes del plazo invoca `Reservation.resubmitEvidence(evidence)` y devuelve la reserva a `PENDING_VERIFICATION` sin perder el historial. Si el plazo vence sin sustituto, el mismo job `ReleaseExpiredBlocksCommand` —que también busca reservas `REJECTED` con `resubmissionDeadline + deliveryGrace` vencido y sin evidencias retenidas— invoca `Reservation.expire()` y `Lot.releaseExpiredBlock()` bajo el mismo bloqueo de fila y publica `ReservationExpiredEvent`. En sentido inverso, en cuanto una evidencia aprobada cubre `expectedInitialAmount()`, la reserva pasa a `VERIFIED` y ninguna decisión posterior sobre otras evidencias de la misma reserva la cambia: un rechazo tardío solo queda registrado en esa evidencia.

Una evidencia puede llegar antes que su reserva, porque el móvil sincroniza reservas y vouchers en ciclos distintos. Dos mecanismos lo cubren. En el origen, `ImageUploadSyncService` solo envía vouchers cuya reserva local ya está en `SYNCED`. En el destino, si `findBySourceEventId(operationId)` no encuentra la reserva, `PaymentEvidenceReceivedEventHandler` guarda el evento en `unmatched_evidences` en lugar de descartarlo. Cuando `fromFieldSync` o `fromWebRequest` crean la reserva con ese `sourceEventId`, el mismo servicio adjunta las evidencias retenidas en la misma transacción, usando como `receivedAt` la hora original de recepción. Una evidencia retenida más de 7 días sin reserva se marca para revisión manual. La entrega del evento está garantizada por un outbox en Gestión de Comprobantes (ver 2.6.2), y el consumidor es idempotente porque `PaymentEvidence.id` es el `voucherId`: un evento repetido no crea una segunda evidencia.

La tabla siguiente cierra la máquina de estados del lote. Cada transición se ejecuta en una sola transacción que toma el `Lot` con `findByIdForUpdate` y cambia lote y reserva juntos.

La [Tabla 2.107](#tabla-2-107) describe los disparadores, condiciones y cambios de estado de lotes y reservas.

<a id="tabla-2-107"></a>

**Tabla 2.107**

*Transiciones de estado de lotes y reservas*

| Disparador | Guarda | Lot | Reservation |
| :--- | :--- | :--- | :--- |
| <code>Block<wbr>Lot<wbr>Command</code> (WEB) o consolidación de una reserva FIELD | Lot en `AVAILABLE` | `AVAILABLE` → `BLOCKED`, fija `blockedUntil` y <code>current<wbr>Reservation<wbr>Id</code> | nueva en `BLOCKED` |
| Separación FIELD sobre un lote ocupado | Lot distinto de `AVAILABLE` | sin cambio | nueva en <code>CANCELLED_<wbr>BY_<wbr>CONFLICT</code>; se publica <code>Lot<wbr>Conflict<wbr>Detected<wbr>Event</code> |
| Evidencia recibida a tiempo (`attachEvidence`) | Reservation en `BLOCKED` y `receivedAt < blockedUntil` | `BLOCKED` → <code>PENDING_<wbr>VERIFICATION</code> | `BLOCKED` → <code>PENDING_<wbr>VERIFICATION</code> |
| Evidencia rechazada sin otra evidencia vigente | Reservation en <code>PENDING_<wbr>VERIFICATION</code> | sin cambio (<code>PENDING_<wbr>VERIFICATION</code>) | → `REJECTED`, fija <code>resubmission<wbr>Deadline</code> |
| Sustituto recibido a tiempo (<code>resubmit<wbr>Evidence</code>) | Reservation en `REJECTED` y <code>receivedAt &lt; resubmission<wbr>Deadline</code> | sin cambio | `REJECTED` → <code>PENDING_<wbr>VERIFICATION</code> |
| Evidencia aprobada que cubre la inicial (`verify`) | Reservation en <code>PENDING_<wbr>VERIFICATION</code> | <code>PENDING_<wbr>VERIFICATION</code> → `RESERVED` | → `VERIFIED` |
| Vencimiento del bloqueo o del plazo de subsanación | `BLOCKED` con `blockedUntil + deliveryGrace` vencido, o `REJECTED` con <code>resubmission<wbr>Deadline + deliveryGrace</code> vencido, y sin evidencias retenidas para la operación | → `AVAILABLE`, limpia <code>current<wbr>Reservation<wbr>Id</code> | → `EXPIRED`; se publica <code>Reservation<wbr>Expired<wbr>Event</code> |
| Restablecimiento por evidencia puntual entregada tarde | Reservation en `EXPIRED`, evidencia con `receivedAt` anterior al plazo y Lot en `AVAILABLE` | `AVAILABLE` → <code>PENDING_<wbr>VERIFICATION</code>, fija <code>current<wbr>Reservation<wbr>Id</code> | `EXPIRED` → <code>PENDING_<wbr>VERIFICATION</code>; se publica <code>Reservation<wbr>Reinstated<wbr>Event</code> |
| <code>Contract<wbr>Digitally<wbr>Signed<wbr>Event</code> | Lot en `RESERVED` | `RESERVED` → `SOLD` | sin cambio (`VERIFIED`) |

`SOLD` es la condición que Cotización y Separación Digital usa para declarar un proyecto "Vendido Totalmente" (US-15); la liquidación total de cuotas es un atributo del `AccountStatement` y no cambia el estado del lote (US-23).

#### 2.6.4.2. Interface Layer

La [Tabla 2.108](#tabla-2-108) permite relacionar las interfaces con sus operaciones y recursos.

<a id="tabla-2-108"></a>

**Tabla 2.108**

*Interface Layer — Bounded Context: Control Financiero y Documental*

<table>
  <colgroup><col width="24%"><col width="34%"><col width="42%"></colgroup>
  <thead>
    <tr>
      <th>Clase</th>
      <th>Propósito</th>
      <th>Endpoints</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Field<wbr>Sync<wbr>Controller</b></td>
      <td>Recibe en un solo payload los prospectos y las separaciones pendientes sincronizados desde la aplicación móvil del Agente de Campo (US-04, US-11, US-12); expone el catálogo consolidado de proyectos y lotes para su descarga inicial o incremental en modo offline (US-02); y devuelve las decisiones de verificación sobre las separaciones del propio agente, con estado, motivo e historial de cada evidencia, para que pueda enviar un sustituto (US-54).</td>
      <td>POST /<wbr>api/<wbr>v1/<wbr>field-<wbr>sync/<wbr>reservations,<br>GET /<wbr>api/<wbr>v1/<wbr>field-<wbr>sync/<wbr>catalog?project<wbr>Id&amp;sync<wbr>Token,<br>GET /<wbr>api/<wbr>v1/<wbr>field-<wbr>sync/<wbr>evidence-<wbr>decisions?updated<wbr>Since.</td>
    </tr>
    <tr>
      <td><b>Verification<wbr>Controller</b></td>
      <td>Expone la cola de verificación financiera del back-office y registra su decisión sobre una evidencia de pago (US-54) o sobre una solicitud de vinculación entre una cuenta web y un comprador existente.</td>
      <td>GET /<wbr>api/<wbr>v1/<wbr>verifications/<wbr>pending,<br>POST /<wbr>api/<wbr>v1/<wbr>verifications/<wbr>{evidence<wbr>Id}/<wbr>approve,<br>POST /<wbr>api/<wbr>v1/<wbr>verifications/<wbr>{evidence<wbr>Id}/<wbr>reject,<br>POST /<wbr>api/<wbr>v1/<wbr>verifications/<wbr>account-<wbr>links/<wbr>{link<wbr>Request<wbr>Id}/<wbr>approve,<br>POST /<wbr>api/<wbr>v1/<wbr>verifications/<wbr>account-<wbr>links/<wbr>{link<wbr>Request<wbr>Id}/<wbr>reject.</td>
    </tr>
    <tr>
      <td><b>Contracts<wbr>Controller</b></td>
      <td>Emisión del contrato preliminar por parte del back-office, registro de la conformidad del comprador (US-21, US-22) y designación de co-titular antes de la emisión (US-28).</td>
      <td>POST /<wbr>api/<wbr>v1/<wbr>reservations/<wbr>{reservation<wbr>Id}/<wbr>contracts,<br>POST /<wbr>api/<wbr>v1/<wbr>reservations/<wbr>{reservation<wbr>Id}/<wbr>co-<wbr>owner,<br>POST /<wbr>api/<wbr>v1/<wbr>contracts/<wbr>{contract<wbr>Id}/<wbr>acknowledgment,<br>GET /<wbr>api/<wbr>v1/<wbr>contracts/<wbr>{contract<wbr>Id}.</td>
    </tr>
    <tr>
      <td><b>Account<wbr>Statement<wbr>Controller</b></td>
      <td>Estado de cuenta, inicio del pago de una cuota por el comprador (sin acreditarla), acreditación manual de una transferencia bancaria por FINANCE_ADMIN, historial de comprobantes validados (US-23, US-25), certificado de no adeudo (US-26) y consolidado patrimonial multi-lote (US-27).</td>
      <td>GET /<wbr>api/<wbr>v1/<wbr>account-<wbr>statements/<wbr>{account<wbr>Statement<wbr>Id},<br>POST /<wbr>api/<wbr>v1/<wbr>account-<wbr>statements/<wbr>{account<wbr>Statement<wbr>Id}/<wbr>installments/<wbr>{number}/<wbr>payment-<wbr>intents [BUYER, Idempotency-<wbr>Key],<br>POST /<wbr>api/<wbr>v1/<wbr>account-<wbr>statements/<wbr>{account<wbr>Statement<wbr>Id}/<wbr>installments/<wbr>{number}/<wbr>bank-<wbr>transfer-<wbr>credits [FINANCE_<wbr>ADMIN],<br>GET /<wbr>api/<wbr>v1/<wbr>account-<wbr>statements/<wbr>{account<wbr>Statement<wbr>Id}/<wbr>payment-<wbr>history,<br>GET /<wbr>api/<wbr>v1/<wbr>account-<wbr>statements/<wbr>{account<wbr>Statement<wbr>Id}/<wbr>no-<wbr>debt-<wbr>certificate,<br>GET /<wbr>api/<wbr>v1/<wbr>account-<wbr>statements.</td>
    </tr>
    <tr>
      <td><b>Buyer<wbr>Reservations<wbr>Controller</b></td>
      <td>Reservas del comprador autenticado y sus evidencias de pago con la decisión y el motivo del back-office, disponibles desde el primer comprobante, antes de que exista contrato o estado de cuenta (US-25, Escenario 2); y solicitud de vinculación de la cuenta web con un comprador ya registrado en campo.</td>
      <td>GET /<wbr>api/<wbr>v1/<wbr>buyers/<wbr>me/<wbr>reservations,<br>GET /<wbr>api/<wbr>v1/<wbr>reservations/<wbr>{reservation<wbr>Id}/<wbr>payment-<wbr>evidences,<br>POST /<wbr>api/<wbr>v1/<wbr>buyers/<wbr>me/<wbr>account-<wbr>link-<wbr>requests,<br>GET /<wbr>api/<wbr>v1/<wbr>buyers/<wbr>me/<wbr>account-<wbr>link-<wbr>requests.</td>
    </tr>
    <tr>
      <td><b>Payment<wbr>Gateway<wbr>Webhook<wbr>Controller</b></td>
      <td>Recibe las notificaciones asíncronas de la pasarela sobre cobros de cuota. Solo procesa notificaciones auténticas: verifica la firma del proveedor cuando la incluye y, en todo caso, Payment<wbr>Gateway<wbr>Service<wbr>Impl confirma el cobro consultándolo en la pasarela antes de traducirlo en Credit<wbr>Installment<wbr>Payment<wbr>Command.</td>
      <td>POST /<wbr>api/<wbr>v1/<wbr>payment-<wbr>gateway/<wbr>webhooks.</td>
    </tr>
    <tr>
      <td><b>Lot<wbr>Availability<wbr>Port</b></td>
      <td>Open Host Service invocado en el mismo proceso por Cotización y Separación Digital para consultar el catálogo y solicitar el bloqueo de un lote; es la única puerta de entrada a la autoridad de disponibilidad.</td>
      <td>find<wbr>Projects(<wbr>), find<wbr>Lots(<wbr>project<wbr>Id, filters), get<wbr>Lot<wbr>Availability(<wbr>lot<wbr>Id), block<wbr>Lot(<wbr>request<wbr>Id, lotId, buyerUserId, buyerProfile, quotationId, agreedTerms, validity<wbr>Minutes) [idempotente por requestId].</td>
    </tr>
    <tr>
      <td><b>LotResource, Reservation<wbr>Resource, Contract<wbr>Resource, Account<wbr>Statement<wbr>Resource</b> y sus assemblers</td>
      <td>Recursos JSON y transformaciones entre recursos y comandos/<wbr>consultas de dominio.</td>
      <td>No aplica.</td>
    </tr>
  </tbody>
</table>

El endpoint `GET /api/v1/field-sync/catalog` es distinto de `GET /api/v1/projects` (`ProjectsController`, 2.6.3.2): el primero entrega el catálogo completo optimizado para la sincronización offline del Agente Comercial de Campo, con soporte de descarga incremental; el segundo atiende consultas paginadas y filtradas del portal web para el Comprador e Inversionista. La descarga incremental se apoya en `lots.updated_at` y `lots.version`, que cada transición de la tabla de estados actualiza. Sin `syncToken`, el servidor devuelve el catálogo completo; con él, devuelve los lotes cuyo `updated_at` es posterior al token. En ambos casos responde un nuevo `syncToken`, igual a la hora del servidor tomada antes de leer *menos* un solape (`syncOverlap`, 5 minutos). El solape cubre las transacciones que ya asignaron `updated_at` pero todavía no confirmaron cuando se tomó el token: como la base de datos aborta toda sentencia o transacción que supere los 5 minutos (`statement_timeout` e `idle_in_transaction_session_timeout` por debajo de `syncOverlap`), ningún cambio confirmado puede tener un `updated_at` anterior al token y aparecer después de la descarga. El costo del solape es que algunos lotes llegan repetidos, y el móvil los descarta: solo aplica un lote si su `version` es mayor que la que ya tiene, de modo que reaplicar la misma versión no cambia nada. Como red de seguridad, el móvil hace una vez por semana una descarga completa sin token, que reconcilia cualquier diferencia. Esta descarga nunca se sirve desde el caché: siempre lee PostgreSQL, para que el token corresponda exactamente a los datos entregados. Los lotes que dejan de ofrecerse se envían como registros de baja con su estado, nunca se omiten, para que el móvil los retire. Cada lote incluye `polygon` y `stageId`, que el móvil necesita para dibujar el plano por etapa (US-05).

#### 2.6.4.3. Application Layer

La [Tabla 2.109](#tabla-2-109) permite describir la coordinación de los casos de uso.

<a id="tabla-2-109"></a>

**Tabla 2.109**

*Application Layer — Bounded Context: Control Financiero y Documental*

<table>
  <colgroup><col width="26%"><col width="16%"><col width="58%"></colgroup>
  <thead>
    <tr>
      <th>Clase</th>
      <th>Tipo</th>
      <th>Responsabilidad</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Reservation<wbr>Sync<wbr>Command<wbr>Service<wbr>Impl</b></td>
      <td>Command Service</td>
      <td>handle(<wbr>Sync<wbr>Field<wbr>Records<wbr>Command): valida estructuralmente el lote completo (todo prospecto o reserva debe referenciar un lote o datos existentes); si algún elemento falla esta validación, rechaza el lote entero sin persistir nada y devuelve el índice del elemento problemático. Si el lote es estructuralmente válido, resuelve cada prospecto contra la identidad canónica: lo registra como Field<wbr>Prospect<wbr>Link del Buyer que ya tiene ese documento, o crea un Buyer nuevo. El registro distingue alta, reenvío y actualización por prospectId y version: si el prospectId no existe, lo registra; si existe y la versión recibida es igual o menor que la guardada, ignora el elemento y lo responde como confirmado (reenvío idempotente); si la versión recibida es mayor, actualiza los datos de contacto y el estado civil del Buyer y guarda la nueva versión en field_<wbr>prospects. Gana la versión más alta, y un cambio de DNI sobre un prospecto ya sincronizado se rechaza como error estructural, porque cambiaría la identidad del Buyer. Luego concilia cada reserva de forma individual: toma su Lot con find<wbr>By<wbr>Id<wbr>For<wbr>Update, lo pasa a Lot<wbr>Conflict<wbr>Resolution<wbr>Service y la crea con fromFieldSync, el buyerId resuelto y sus Agreed<wbr>Financing<wbr>Terms, descartando duplicados mediante exists<wbr>By<wbr>Source<wbr>Event<wbr>Id; en la misma transacción adjunta las evidencias retenidas en unmatched_<wbr>evidences con ese sourceEventId. Publica Field<wbr>Records<wbr>Synchronized<wbr>Event o Lot<wbr>Conflict<wbr>Detected<wbr>Event por cada reserva según su resultado, y devuelve en la respuesta el resultado individual de cada prospecto y de cada reserva. La validación estructural (todo o nada) y la resolución de conflictos de disponibilidad (por reserva) son pasos distintos: la primera protege la integridad del lote recibido, mientras que la segunda resuelve una condición de negocio esperada en el flujo offline-first.</td>
    </tr>
    <tr>
      <td><b>Verification<wbr>Command<wbr>Service<wbr>Impl</b></td>
      <td>Command Service</td>
      <td>Las operaciones sobre evidencias (verificar, rechazar, reenviar) toman primero el Lot con find<wbr>By<wbr>Id<wbr>For<wbr>Update y aplican la tabla de transiciones del Domain Layer; la decisión sobre una vinculación de cuenta, que puede no involucrar ningún lote, toma en cambio el Buyer. handle(<wbr>Verify<wbr>Payment<wbr>Command): invoca Financial<wbr>Verification<wbr>Service.<wbr>validate y aprueba la Payment<wbr>Evidence; si la evidencia aprobada cubre expected<wbr>Initial<wbr>Amount(<wbr>), mueve la Reservation a VERIFIED y el Lot a RESERVED y publica Payment<wbr>Verified<wbr>Event. handle(<wbr>Reject<wbr>Payment<wbr>Command): rechaza la Payment<wbr>Evidence; si la reserva ya está VERIFIED no cambia su estado; si no queda otra evidencia PENDING o APPROVED, la mueve a REJECTED con su resubmission<wbr>Deadline y publica Payment<wbr>Rejected<wbr>Event. handle(<wbr>Resubmit<wbr>Payment<wbr>Evidence<wbr>Command): invoca Reservation.<wbr>resubmit<wbr>Evidence con la nueva evidencia si llegó antes de resubmission<wbr>Deadline, devolviéndola a PENDING_<wbr>VERIFICATION. handle(<wbr>Decide<wbr>Account<wbr>Link<wbr>Command): aprueba o rechaza una Account<wbr>Link<wbr>Request identificada por su linkRequestId tras contrastar el documento de identidad adjunto. Para aprobar, toma el Buyer con Buyer<wbr>Repository.<wbr>find<wbr>By<wbr>Id<wbr>For<wbr>Update y vuelve a comprobar, dentro de esa transacción, que no tenga ya una cuenta vinculada; solo entonces invoca Buyer.<wbr>link<wbr>User<wbr>Account. Si dos solicitudes de cuentas distintas para el mismo comprador se aprueban a la vez, la segunda encuentra la vinculación ya hecha: responde HTTP 409 y deja su solicitud en REJECTED con el motivo "comprador ya vinculado a otra cuenta".</td>
    </tr>
    <tr>
      <td><b>Buyer<wbr>Identity<wbr>Service<wbr>Impl</b></td>
      <td>Command/Query Service</td>
      <td>Resuelve el Buyer canónico para cada canal, según las reglas descritas en el Domain Layer: por documento al sincronizar prospectos de campo y por cuenta web más documento al recibir blockLot. handle(<wbr>Request<wbr>Account<wbr>Link<wbr>Command): abre una Account<wbr>Link<wbr>Request con la cuenta solicitante y la referencia del documento de identidad adjunto, o devuelve la que ya esté PENDING para el mismo par comprador–cuenta, y la envía a la cola de verificación. Resuelve Get<wbr>Buyer<wbr>Reservations<wbr>Query y Get<wbr>Reservation<wbr>Evidences<wbr>Query: devuelve las reservas del Buyer de la cuenta autenticada y, para cada una, sus Payment<wbr>Evidence con estado, motivo de rechazo y fecha de revisión, aunque todavía no exista contrato. Resuelve Get<wbr>Agent<wbr>Evidence<wbr>Decisions<wbr>Query: devuelve, para las reservas cuyo agentId coincide con el del token, el estado de la reserva, el resubmission<wbr>Deadline y cada evidencia con su voucherId, decisión y motivo, cambiados desde updatedSince.</td>
    </tr>
    <tr>
      <td><b>Contract<wbr>Command<wbr>Service<wbr>Impl</b></td>
      <td>Command Service</td>
      <td>handle(<wbr>Add<wbr>Co<wbr>Owner<wbr>Command): verifica con Contract<wbr>Repository.<wbr>exists<wbr>By<wbr>Reservation<wbr>Id que todavía no exista un Contract para esa Reservation; si ya existe, rechaza la operación indicando que requiere una adenda legal a través de servicio al cliente (US-28, Escenario 2); si no existe, invoca Reservation.<wbr>add<wbr>Co<wbr>Owner(<wbr>co<wbr>Owner). handle(<wbr>Issue<wbr>Contract<wbr>Command): toma el buyerId canónico de la Reservation, copia el coOwner de la Reservation si fue designado, emite el Contract tras la verificación financiera con las Agreed<wbr>Financing<wbr>Terms congeladas en la Reservation y publica Contract<wbr>Issued<wbr>Event. A partir de ese momento Reservation.<wbr>add<wbr>Co<wbr>Owner(<wbr>) queda bloqueado por el guard anterior (US-28, Escenario 1). handle(<wbr>Register<wbr>Buyer<wbr>Acknowledgment<wbr>Command): registra la conformidad preliminar del comprador (checkbox, US-22) y publica Contract<wbr>Acknowledged<wbr>Event. handle(<wbr>Register<wbr>Digital<wbr>Signature<wbr>Command): registra la firma legal confirmada por el proveedor externo (US-30) junto con la referencia, el hash y la versión del documento firmado, que desde entonces es el que se entrega al comprador; el preliminar se conserva como registro histórico. Pasa el Lot de RESERVED a SOLD bajo find<wbr>By<wbr>Id<wbr>For<wbr>Update y publica Contract<wbr>Digitally<wbr>Signed<wbr>Event, como un hecho independiente de la conformidad preliminar.</td>
    </tr>
    <tr>
      <td><b>Account<wbr>Statement<wbr>Service<wbr>Impl</b></td>
      <td>Command/Query Service</td>
      <td>Genera el Account<wbr>Statement a partir de las Agreed<wbr>Financing<wbr>Terms de la reserva: para contratos de canal WEB obtiene el cronograma simulado de Financing<wbr>Plan<wbr>Service<wbr>Impl a partir del quotationId, comprueba que coincida con esas condiciones y conserva sus importes por cuota, pero recalcula las fechas de vencimiento desde la emisión del contrato; para canal FIELD calcula el cronograma con amortización francesa a partir de las mismas condiciones. handle(<wbr>Start<wbr>Installment<wbr>Payment<wbr>Command): invoca Account<wbr>Statement.<wbr>open<wbr>Payment<wbr>Intent, que persiste el PaymentIntent con comprador, cuota, monto y moneda (o devuelve el OPEN vigente de esa cuota), y después abre el cobro en la pasarela mediante Payment<wbr>Gateway<wbr>Service<wbr>Impl con el id de la intención como número de orden; devuelve el token de pago al portal sin modificar el saldo. handle(<wbr>Credit<wbr>Installment<wbr>Payment<wbr>Command): verifica con exists<wbr>Payment<wbr>By<wbr>Source que la pareja (sourceType, source<wbr>Reference) no haya sido acreditada; si es nueva, invoca Account<wbr>Statement.<wbr>credit<wbr>Installment<wbr>Payment, que crea el PaymentRecord, aplica el monto a la mora, luego al interés y luego al capital de la cuota, y pasa el excedente a la siguiente cuota pendiente o a creditBalance, y publica Installment<wbr>Paid<wbr>Event, además de Lot<wbr>Fully<wbr>Paid<wbr>Event cuando isFullyPaid() pasa a verdadero; si ya existía, responde con el PaymentRecord acreditado sin volver a sumarlo. handle(<wbr>Notify<wbr>Upcoming<wbr>Installments<wbr>Command): job diario independiente que evalúa qué installments vencen dentro de los próximos 5 días y publica Installment<wbr>Due<wbr>Soon<wbr>Event por cada uno. handle(<wbr>Mark<wbr>Overdue<wbr>Installments<wbr>Command): job diario que evalúa la fecha de corte y publica Installment<wbr>Overdue<wbr>Event. Resuelve Get<wbr>Account<wbr>Statement<wbr>Query y Get<wbr>Payment<wbr>History<wbr>Query. Resuelve Generate<wbr>No<wbr>Debt<wbr>Certificate<wbr>Query: si Account<wbr>Statement.<wbr>is<wbr>Fully<wbr>Paid(<wbr>) es verdadero invoca Certificate<wbr>Pdf<wbr>Generator<wbr>Service para compilar el PDF (US-26, Escenario 1); si no, rechaza la generación exponiendo Account<wbr>Statement.<wbr>balance(<wbr>) como el monto exacto faltante (US-26, Escenario 2). Resuelve Get<wbr>Portfolio<wbr>Summary<wbr>Query: con el buyerId canónico del Buyer vinculado a la cuenta autenticada, agrega con Account<wbr>Statement<wbr>Repository.<wbr>find<wbr>By<wbr>Buyer<wbr>Id todos sus Account<wbr>Statement —sin importar si el lote se separó en campo o en la web— y totaliza inversión y deuda global por lote (US-27).</td>
    </tr>
    <tr>
      <td><b>Lot<wbr>Query<wbr>Service<wbr>Impl,<br>Lot<wbr>Blocking<wbr>Service<wbr>Impl,<br>Lot<wbr>Catalog<wbr>Sync<wbr>Service<wbr>Impl</b></td>
      <td>Query/Command Service</td>
      <td>Los dos primeros implementan Lot<wbr>Availability<wbr>Port: resuelven Find<wbr>Projects<wbr>Query (leyendo la proyección de Project), FindLotsQuery y Get<wbr>Lot<wbr>Availability<wbr>Query, ejecutan Block<wbr>Lot<wbr>Command en el mismo proceso que invoca Cotización y Separación Digital: si ya existe una Reservation con ese requestId como sourceEventId, devuelven su resultado sin volver a bloquear; si no, resuelven el Buyer con Buyer<wbr>Identity<wbr>Service<wbr>Impl, crean la Reservation con fromWebRequest e invocan Lot.block. También manejan handle(<wbr>Release<wbr>Expired<wbr>Blocks<wbr>Command): job periódico que toma con find<wbr>By<wbr>Id<wbr>For<wbr>Update los Lot en BLOCKED con blockedUntil + deliveryGrace vencido y los que tienen una reserva REJECTED con resubmission<wbr>Deadline + deliveryGrace vencido, en ambos casos solo si no hay evidencias retenidas para esa operación, invoca Lot.<wbr>release<wbr>Expired<wbr>Block(<wbr>) y Reservation.<wbr>expire(<wbr>) sobre la reserva asociada, y publica Reservation<wbr>Expired<wbr>Event. Lot<wbr>Query<wbr>Service<wbr>Impl resuelve además Get<wbr>Field<wbr>Catalog<wbr>Changes<wbr>Query con el protocolo de syncToken descrito en el Interface Layer. Lot<wbr>Catalog<wbr>Sync<wbr>Service<wbr>Impl maneja Onboard<wbr>Project<wbr>From<wbr>Catalog<wbr>Command, Activate<wbr>Project<wbr>Command y Onboard<wbr>Lot<wbr>From<wbr>Catalog<wbr>Command: Lot.onboard recibe el mismo lotId que publicó Catálogo Inmobiliario, de modo que todo el ecosistema referencia el lote con un único identificador, y antes de invocarlo verifica por ese id que el lote no exista todavía, para tolerar que el evento se reciba más de una vez sin duplicar el inventario.</td>
    </tr>
  </tbody>
</table>

#### 2.6.4.4. Infrastructure Layer

La [Tabla 2.110](#tabla-2-110) permite documentar los adaptadores y mecanismos de persistencia.

<a id="tabla-2-110"></a>

**Tabla 2.110**

*Infrastructure Layer — Bounded Context: Control Financiero y Documental*

<table>
  <colgroup><col width="26%"><col width="16%"><col width="58%"></colgroup>
  <thead>
    <tr>
      <th>Clase</th>
      <th>Tipo</th>
      <th>Responsabilidad</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Lot<wbr>Repository<wbr>Impl,<br>Reservation<wbr>Repository<wbr>Impl,<br>Contract<wbr>Repository<wbr>Impl,<br>Account<wbr>Statement<wbr>Repository<wbr>Impl,<br>Project<wbr>Repository<wbr>Impl,<br>Buyer<wbr>Repository<wbr>Impl,<br>Account<wbr>Link<wbr>Request<wbr>Repository<wbr>Impl,<br>Unmatched<wbr>Evidence<wbr>Repository<wbr>Impl</b></td>
      <td>Repository (JPA)</td>
      <td>Persistencia sobre el esquema <code>financial_<wbr>document_<wbr>control</code>.</td>
    </tr>
    <tr>
      <td><b>Financial<wbr>Verification<wbr>Service<wbr>Impl,<br>Lot<wbr>Conflict<wbr>Resolution<wbr>Service<wbr>Impl</b></td>
      <td>Domain Service (<wbr>implementación)</td>
      <td>Reglas de contraste de evidencias contra lo esperado y de resolución de conflictos de disponibilidad, como única autoridad sobre el lote.</td>
    </tr>
    <tr>
      <td><b>Payment<wbr>Evidence<wbr>Received<wbr>Event<wbr>Handler</b></td>
      <td>Anti-<wbr>corruption Layer (Event Handler)</td>
      <td>Traduce el evento de comprobante recibido, publicado por Gestión de Comprobantes, en una Payment<wbr>Evidence —con el voucherId como id, la referencia y tipo de archivo y la bandera de corrección manual (US-10)— asociada a la Reservation que devuelve find<wbr>By<wbr>Source<wbr>Event<wbr>Id(<wbr>operation<wbr>Id). Si ya existe una evidencia con ese voucherId, ignora el evento (<wbr>idempotencia). Si la reserva todavía no existe, guarda el evento en unmatched_<wbr>evidences para adjuntarlo cuando se cree. Antes de decidir, toma el Lot con find<wbr>By<wbr>Id<wbr>For<wbr>Update. Todas las comparaciones de plazo usan el receivedAt del evento —la hora en que Gestión de Comprobantes guardó el voucher—, nunca la hora de procesamiento. Si la Reservation está en BLOCKED y Lot.<wbr>is<wbr>Block<wbr>Expired(<wbr>received<wbr>At) es falso, o si está en PENDING_<wbr>VERIFICATION, invoca attach<wbr>Evidence(<wbr>). Si está en BLOCKED pero la evidencia se recibió después del plazo, ejecuta la expiración (<wbr>Lot.<wbr>release<wbr>Expired<wbr>Block(<wbr>), Reservation.<wbr>expire(<wbr>), Reservation<wbr>Expired<wbr>Event) y trata la evidencia como tardía. Si está en REJECTED y la evidencia llegó antes de resubmission<wbr>Deadline, invoca resubmit<wbr>Evidence(<wbr>) (sustituto, US-25). Si está en VERIFIED, conserva la evidencia sin cambiar el estado. Si está en EXPIRED y la evidencia se recibió antes del plazo, restablece la reserva cuando el lote sigue AVAILABLE (<wbr>Reservation.<wbr>reinstate(<wbr>), Reservation<wbr>Reinstated<wbr>Event) o, si ya fue tomado, abre un caso prioritario de devolución. Si la evidencia es realmente tardía, o la reserva está en CANCELLED_<wbr>BY_<wbr>CONFLICT, la conserva para auditoría sin reabrir la reserva y marca el caso para revisión manual del back-office.</td>
    </tr>
    <tr>
      <td><b>Lot<wbr>Published<wbr>To<wbr>Catalog<wbr>Event<wbr>Handler<wbr>Impl</b></td>
      <td>Anti-<wbr>corruption Layer (Event Handler)</td>
      <td>Escucha, en el mismo proceso, el evento Lot<wbr>Published<wbr>To<wbr>Catalog<wbr>Event publicado por Catálogo Inmobiliario, y lo traduce en un Onboard<wbr>Lot<wbr>From<wbr>Catalog<wbr>Command que Lot<wbr>Catalog<wbr>Sync<wbr>Service<wbr>Impl ejecuta.</td>
    </tr>
    <tr>
      <td><b>Project<wbr>Catalog<wbr>Event<wbr>Handler<wbr>Impl</b></td>
      <td>Anti-<wbr>corruption Layer (Event Handler)</td>
      <td>Escucha, en el mismo proceso, Project<wbr>Created<wbr>Event y Project<wbr>Activated<wbr>Event publicados por Catálogo Inmobiliario, y los traduce en Onboard<wbr>Project<wbr>From<wbr>Catalog<wbr>Command o Activate<wbr>Project<wbr>Command que Lot<wbr>Catalog<wbr>Sync<wbr>Service<wbr>Impl ejecuta.</td>
    </tr>
    <tr>
      <td><b>Financing<wbr>Plan<wbr>Service<wbr>Impl</b></td>
      <td>Anti-<wbr>corruption Layer</td>
      <td>Llama en el mismo proceso a Quotation<wbr>Snapshot<wbr>Port.<wbr>get<wbr>Financing<wbr>Plan(<wbr>quotation<wbr>Id), que expone Cotización y Separación Digital, para obtener el precio, la inicial, el plazo, la tasa y el cronograma de una Quotation, y los traduce a los Installment propios de este contexto: toma de cada cuota simulada su número, importe, capital e interés, y asigna como dueDate la fecha de emisión del contrato más tantos meses como el número de cuota.</td>
    </tr>
    <tr>
      <td><b>Caffeine<wbr>Catalog<wbr>Cache<wbr>Adapter</b></td>
      <td>Adaptador de caché</td>
      <td>Sirve desde un caché en memoria (Caffeine) el listado de proyectos y lotes que consulta Cotización y Separación Digital para el portal, con una expiración de 5 minutos por clave (US-41). La descarga de catálogo de campo no pasa por el caché, porque su syncToken debe corresponder a los datos realmente leídos. Se suscribe, después del commit, a cada transición de la tabla de estados del lote y a la publicación de lotes, y purga la clave del lote y la del listado de su proyecto. Solo acelera lecturas de exhibición: Block<wbr>Lot<wbr>Command, la consolidación FIELD y la verificación leen siempre de PostgreSQL con find<wbr>By<wbr>Id<wbr>For<wbr>Update, de modo que un dato desactualizado en caché nunca autoriza un bloqueo.</td>
    </tr>
    <tr>
      <td><b>Payment<wbr>Gateway<wbr>Service<wbr>Impl</b></td>
      <td>Adaptador ACL</td>
      <td>Abre cada cobro de cuota en la pasarela Stripe, en modo de prueba, como un PaymentIntent de Stripe que lleva en su metadata el id del PaymentIntent ya persistido y lo usa en su clave de idempotencia. Al recibir un webhook, comprueba su autenticidad con la cabecera Stripe-Signature, localiza el PaymentIntent por el id del cobro en Stripe (o por esa metadata, si el evento llega antes de guardar el id), consulta el estado del cobro en la pasarela y comprueba que monto y moneda coincidan con los de la intención; solo entonces confirma la intención e invoca Credit<wbr>Installment<wbr>Payment<wbr>Command con el transactionId confirmado y la cuota fijada en la intención. Un webhook no auténtico se rechaza, y uno de un cobro desconocido o con monto distinto se registra y se descarta; uno confirmado sobre una intención vencida se acredita según la regla de cobros tardíos.</td>
    </tr>
    <tr>
      <td><b>Electronic<wbr>Signature<wbr>Service<wbr>Impl</b></td>
      <td>Adaptador ACL</td>
      <td>Envía el contrato emitido al proveedor de firma electrónica con el contractId como referencia del documento, reintentando con espera creciente si el proveedor falla (US-56). Recibe el webhook de "Firmado exitosamente" (US-30), valida su firma, localiza el contrato por esa referencia, descarga del proveedor el PDF firmado y lo guarda en el repositorio de archivos como un objeto distinto del preliminar (<wbr>contracts/<wbr>{contract<wbr>Id}/<wbr>signed-<wbr>v{n}.<wbr>pdf, con su hash SHA-256), y solo entonces lo traduce en Register<wbr>Digital<wbr>Signature<wbr>Command sobre digitally<wbr>Signed<wbr>At y signed<wbr>Document<wbr>Url, sin tocar documentUrl ni buyer<wbr>Acknowledged<wbr>At. Si la descarga falla, reintenta con espera creciente y no registra la firma hasta tener el archivo: la firma legal cualificada y la conformidad preliminar del comprador son registros independientes. Un callback repetido para un contrato ya firmado se ignora.</td>
    </tr>
    <tr>
      <td><b>Brevo<wbr>Email<wbr>Adapter</b></td>
      <td>Adaptador Conformist</td>
      <td>Envía por correo electrónico, a través de Brevo (SMTP), tanto el recordatorio preventivo (<wbr>Installment<wbr>Due<wbr>Soon<wbr>Event, US-24 Escenario 1) como la alerta de mora (<wbr>Installment<wbr>Overdue<wbr>Event, US-24 Escenario 2).</td>
    </tr>
    <tr>
      <td><b>Certificate<wbr>Pdf<wbr>Generator<wbr>Service</b></td>
      <td>Adaptador ACL</td>
      <td>Llama al servicio de renderizado HTML a PDF (US-45), desacoplado de la API por el broker de mensajes, para compilar el certificado de no adeudo con la firma digital representativa (US-26).</td>
    </tr>
  </tbody>
</table>

#### 2.6.4.5. Bounded Context Software Architecture Component Level Diagrams

La [Figura 2.52](#figura-2-52) presenta el diagrama de componentes de Control Financiero y Documental.

<a id="figura-2-52"></a>

**Figura 2.52**

*Diagrama de componentes de Control Financiero y Documental*

![Diagrama de componentes de Control Financiero y Documental](../assets/cap2/C4-Components-Control-Financiero-y-Documental.png)

El módulo recibe cuatro flujos de entrada: el alta de inventario publicada por Catálogo Inmobiliario, la sincronización de campo desde la aplicación móvil, las decisiones del back-office sobre verificación y emisión, y las consultas de autoservicio del Comprador e Inversionista. `LotPublishedToCatalogEventHandlerImpl` consume, como capa anticorrupción, el evento que publica Catálogo Inmobiliario, dando de alta el lote antes de que cualquier otro flujo pueda bloquearlo o venderlo; `ProjectCatalogEventHandlerImpl` hace lo propio con la proyección de proyectos, para que `findProjects()` tenga de dónde leer. `PaymentEvidenceReceivedEventHandler` consume, también como capa anticorrupción, el evento que publica Gestión de Comprobantes, mientras que `LotAvailabilityPort` expone en el mismo proceso el Open Host Service que consume Cotización y Separación Digital para leer disponibilidad y bloquear un lote, evitando así cualquier duplicidad en la autoridad sobre el inventario. La dependencia también ocurre en sentido inverso para la emisión de contratos web: `FinancingPlanServiceImpl` consume en el mismo proceso el `QuotationSnapshotPort` de Cotización y Separación Digital para recuperar el plan simulado al generar el estado de cuenta, y `ReservationExpiredEvent` informa a Cotización y Separación Digital del vencimiento de un bloqueo web. Los cuatro Command/Query Services dependen de los Domain Services (`FinancialVerificationService`, `LotConflictResolutionService`) y persisten a través de los repositorios JPA sobre el esquema `financial_document_control`. Hacia afuera, cuatro adaptadores traducen la integración con la pasarela de pagos (Stripe), el proveedor de firma electrónica (DocuSeal), el servicio de correo (Brevo) y el servicio de generación de PDF para el certificado de no adeudo.

#### 2.6.4.6. Bounded Context Software Architecture Code Level Diagrams

##### 2.6.4.6.1. Bounded Context Domain Layer Class Diagrams

La [Figura 2.53](#figura-2-53) presenta el diagrama de clases del Domain Layer de Control Financiero y Documental.

<a id="figura-2-53"></a>

**Figura 2.53**

*Diagrama de clases del Domain Layer de Control Financiero y Documental*

![Diagrama de clases del Domain Layer de Control Financiero y Documental](../assets/cap2/UML-Domain-Control-Financiero-y-Documental.png)

El diagrama ubica a Lot como el agregado del cual dependen, por identificador, los demás agregados del contexto: Reservation referencia a Lot mediante lotId, Contract a Reservation mediante reservationId, y AccountStatement a Contract mediante contractId, conservando cada uno su propio ciclo de vida. Lot nace mediante `onboard()`, invocado por la capa anticorrupción que traduce el evento de Catálogo Inmobiliario, y nunca mediante un constructor directo. PaymentEvidence vive dentro de Reservation e Installment dentro de AccountStatement, ambas como entidades hijas sin repositorio propio. LotConflictResolutionService es el único componente del dominio con autoridad para resolver conflictos sobre Lot, mientras que FinancialVerificationService contrasta cada PaymentEvidence antes de habilitar su aprobación, apoyado en el value object VerificationDecision.

##### 2.6.4.6.2. Bounded Context Database Design Diagram

La [Figura 2.54](#figura-2-54) presenta el diagrama de base de datos de Control Financiero y Documental.

<a id="figura-2-54"></a>

**Figura 2.54**

*Diagrama de base de datos de Control Financiero y Documental*

![Diagrama de base de datos de Control Financiero y Documental](../assets/cap2/DB-Control-Financiero-y-Documental.png)

El esquema `financial_document_control` tiene catorce tablas. `projects` guarda la proyección de solo lectura mantenida a partir de los eventos de Catálogo Inmobiliario, incluidas sus etapas (`stages`, jsonb con id, número y nombre). `lots` referencia a `projects` mediante `project_id`, usa como clave primaria el mismo `id` publicado por Catálogo Inmobiliario y guarda el inventario canónico con su estado, la ficha técnica heredada (`stage_id`, `area`, `price`, `polygon`), el `current_reservation_id` que apunta al bloqueo vigente, y `updated_at` y `version` para la descarga incremental. `buyers` guarda la identidad canónica del comprador con `document_type` y `document_number` como clave única, su estado civil y el `user_account_id` de la cuenta web vinculada (sin clave foránea, porque pertenece al esquema `identity_access`). `field_prospects` guarda un registro por cada prospecto sincronizado desde campo, con su `prospect_id` de dispositivo como clave primaria, el `agent_id`, la última `version` aplicada y la clave foránea a `buyers`, de modo que un prospecto sin reserva queda persistido. `account_link_requests` guarda cada solicitud de vinculación con su solicitante, la referencia del documento adjunto, el estado, el revisor y las fechas, con una restricción que impide dos solicitudes `PENDING` para el mismo par comprador–cuenta. `reservations` referencia a `lots` y a `buyers`, y guarda el canal de origen, el `requester_user_id` o el `prospect_id` y `agent_id` según corresponda, el `quotation_id` en las web, las condiciones acordadas (`agreed_price`, `agreed_initial_amount`, `currency`, `term_months`, `interest_rate numeric(7,4)`, `terms_source`), el `resubmission_deadline` y el `source_event_id` como clave única: el requestId para `WEB` y el UUID de dispositivo para `FIELD`, lo que garantiza la idempotencia en ambos canales. `payment_evidences` referencia a `reservations`, usa el `voucher_id` como clave primaria y conserva la referencia y el tipo del archivo, la bandera de corrección manual, `received_at` y el resultado de la revisión administrativa. `unmatched_evidences` retiene, por `operation_id`, los eventos de comprobante que llegaron antes que su reserva. `contracts` tiene clave foránea única hacia `reservations` (relación uno a uno) y guarda por separado la referencia del contrato preliminar y la del documento firmado, con su hash y versión; `account_statements` tiene, a su vez, clave foránea única hacia `contracts` y guarda el saldo a favor (`credit_balance`). `installments` guarda una fila por cuota real, con su mora acumulada y pagada, y clave foránea a `account_statements`. `payment_records` guarda cada pago acreditado, con clave foránea a `account_statements`, el número de cuota y una clave única sobre (`source_type`, `source_reference`) que impide acreditar dos veces el mismo cobro. `payment_intents` guarda de forma permanente cada cobro abierto en la pasarela, con su comprador, cuota, monto, moneda, clave de idempotencia, transacción del proveedor y estado, y una restricción que impide dos intenciones `OPEN` para la misma cuota. `idempotency_keys` guarda, por usuario y clave, la respuesta de los POST que el cliente puede reintentar en este módulo, durante 24 horas.

<a id="265-bounded-context-catalogo-inmobiliario"></a>

### 2.6.5. Bounded Context: Catálogo Inmobiliario

Catálogo Inmobiliario es el contexto que sostiene el origen del inventario de InmoNode: da de alta proyectos y lotes con su ficha técnica comercial y geoespacial, y los publica para que el resto del sistema pueda consultarlos o tomarlos como referencia de disponibilidad. En el Context Map actúa como *upstream* en una relación Open Host Service / Published Language hacia Control Financiero y Documental, que consume el evento `Lote publicado en catálogo` para dar de alta el lote como inventario canónico, y los eventos `ProjectCreatedEvent` y `ProjectActivatedEvent` para mantener su proyección de proyectos, sin que Catálogo Inmobiliario participe en decisiones de disponibilidad, bloqueo o venta posteriores a la publicación.

Su modelo gira en torno a dos agregados. **Project** representa un proyecto inmobiliario con su nombre, ubicación y etapas; es el contenedor organizativo bajo el cual se registran los lotes. **Lot** es la ficha técnica de un terreno en proceso de alta: dimensiones, precio base y polígono catastral, con un ciclo de vida propio de creación y publicación, independiente del ciclo de vida comercial que ese mismo lote tendrá después en Control Financiero y Documental. Se separaron en agregados distintos porque un proyecto puede existir con cero lotes cargados, y porque la validez de un proyecto (nombre, ubicación, etapas) no depende de la validez geoespacial de sus lotes.

A diferencia de los demás contextos, Catálogo Inmobiliario no es offline-first ni, por ahora, necesita resolver concurrencia: el alta de catálogo es una operación administrativa de bajo volumen y conectividad garantizada, por lo que sus identificadores pueden generarse en el servidor en lugar de en el dispositivo.

#### 2.6.5.1. Domain Layer

La [Tabla 2.111](#tabla-2-111) permite identificar las entidades, reglas y responsabilidades del dominio.

<a id="tabla-2-111"></a>

**Tabla 2.111**

*Domain Layer — Bounded Context: Catálogo Inmobiliario*

<table>
  <colgroup><col width="22%"><col width="13%"><col width="27%"><col width="38%"></colgroup>
  <thead>
    <tr>
      <th>Clase</th>
      <th>Tipo</th>
      <th>Propósito</th>
      <th>Atributos y métodos principales</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Project</b></td>
      <td>Aggregate Root</td>
      <td>Proyecto inmobiliario bajo el cual se registran lotes.</td>
      <td>id, name, location, stages (lista de etapas, cada una con id, número y nombre), status, createdAt. <code>create(name, location, stages)</code> [factoría estática], <code>activate()</code>, <code>hasStage(stageId)</code>.</td>
    </tr>
    <tr>
      <td><b>Lot</b></td>
      <td>Aggregate Root</td>
      <td>Ficha técnica de un lote en proceso de alta, con su información comercial y geoespacial, hasta su publicación al catálogo.</td>
      <td>id, projectId, stageId, code, dimensions, price, polygon, status, publishedAt. <code>create(projectId, stageId, code, dimensions, price, polygon)</code> [factoría estática; exige que la etapa pertenezca al proyecto], <code>publish()</code>, <code>isPublishable()</code>.</td>
    </tr>
    <tr>
      <td><b>GeoPolygon</b></td>
      <td>Value Object</td>
      <td>Conjunto de coordenadas georreferenciadas que delimitan la forma y ubicación del lote.</td>
      <td>points (lista de coordenadas). <code>isClosed()</code>, <code>isValid()</code>.</td>
    </tr>
    <tr>
      <td><b>LotDimensions</b></td>
      <td>Value Object</td>
      <td>Medidas del terreno (frente, fondo, área total) que forman parte de su ficha técnica.</td>
      <td>front, depth, totalArea.</td>
    </tr>
    <tr>
      <td><b>Money</b></td>
      <td>Value Object</td>
      <td>Precio base del lote, de forma inmutable.</td>
      <td>amount, currency. <code>isPositive()</code>.</td>
    </tr>
    <tr>
      <td><b>ProjectStatus</b></td>
      <td>Enumeración</td>
      <td>Estado del proyecto.</td>
      <td>DRAFT / ACTIVE.</td>
    </tr>
    <tr>
      <td><b>LotStatus</b></td>
      <td>Enumeración</td>
      <td>Estado de alta del lote en este contexto; no debe confundirse con el estado comercial que administra Control Financiero y Documental tras la publicación.</td>
      <td>DRAFT / PUBLISHED.</td>
    </tr>
    <tr>
      <td><b>ProjectId,<br>LotId</b></td>
      <td>Value Object</td>
      <td>Identificadores tipados, generados por el repositorio al crearse.</td>
      <td>value.</td>
    </tr>
    <tr>
      <td><b>ProjectRepository,<br>LotRepository</b></td>
      <td>Repository (interfaz)</td>
      <td>Abstracción de persistencia de cada agregado.</td>
      <td>findById, findByProjectId, existsByCode, save.</td>
    </tr>
    <tr>
      <td><b>CreateProjectCommand,<br>CreateLotCommand,<br>PublishLotCommand</b></td>
      <td>Command (record)</td>
      <td>Intenciones de alta y publicación originadas por el administrador.</td>
      <td>name, location, stages (número y nombre de cada etapa); projectId, stageId, code, dimensions, price, polygon; lotId.</td>
    </tr>
    <tr>
      <td><b>ProjectCreatedEvent,<br>LotCreatedEvent,<br>LotPublishedToCatalogEvent,<br>ProjectActivatedEvent</b></td>
      <td>Domain Event</td>
      <td>Hechos que el contexto registra. El primero, el tercero y el cuarto son consumidos fuera del contexto por Control Financiero y Documental: el primero y el cuarto mantienen su proyección de proyectos y el tercero da de alta el lote con el mismo identificador; el segundo es interno.</td>
      <td>ProjectCreatedEvent: projectId, name, location y stages (id, número y nombre de cada etapa, para que el consumidor las identifique); LotPublishedToCatalogEvent: lotId (que Control Financiero y Documental conserva como id canónico), projectId, stageId, code, dimensiones, price, polygon, publishedAt; ProjectActivatedEvent: projectId, activatedAt.</td>
    </tr>
  </tbody>
</table>

Las reglas de negocio quedan repartidas así: `Lot.create()` exige que el `projectId` corresponda a un proyecto existente, validación que la capa de aplicación resuelve con `ProjectRepository.findById` antes de invocar la factoría; `Lot.publish()` es el único punto de entrada para publicar y falla si `polygon`, `price` o `projectId` están incompletos, dejando el lote en `PUBLISHED` solo cuando su ficha técnica está completa. Un proyecto nace en `DRAFT` y pasa a `ACTIVE` mediante `Project.activate()` la primera vez que se publica uno de sus lotes: `PublishLotCommandHandler` consulta si es el primer `Lot` en `PUBLISHED` del proyecto y, de ser así, invoca `activate()` antes de persistir; un proyecto sin lotes publicados nunca aparece como activo en el catálogo, consistente con US-15. Ninguna regla de este contexto decide disponibilidad comercial: esa autoridad pertenece exclusivamente a Control Financiero y Documental una vez recibido el evento de publicación.

#### 2.6.5.2. Interface Layer

La [Tabla 2.112](#tabla-2-112) permite relacionar las interfaces con sus operaciones y recursos.

<a id="tabla-2-112"></a>

**Tabla 2.112**

*Interface Layer — Bounded Context: Catálogo Inmobiliario*

<table>
  <colgroup><col width="24%"><col width="34%"><col width="42%"></colgroup>
  <thead>
    <tr>
      <th>Clase</th>
      <th>Propósito</th>
      <th>Endpoints</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>CatalogManagementController</b></td>
      <td>Alta de proyectos y lotes, y publicación de lotes al catálogo, por parte del Administrador / Back-office de Catálogo (US-51, US-52, US-53).</td>
      <td>POST /api/v1/catalog/projects,<br>POST /api/v1/catalog/projects/{projectId}/lots,<br>PUT /api/v1/catalog/lots/{lotId}/publish.</td>
    </tr>
    <tr>
      <td><b>ProjectResource, LotResource</b> y sus assemblers</td>
      <td>Recursos JSON y transformaciones entre recursos y comandos de dominio.</td>
      <td>No aplica.</td>
    </tr>
  </tbody>
</table>

#### 2.6.5.3. Application Layer

La [Tabla 2.113](#tabla-2-113) permite describir la coordinación de los casos de uso.

<a id="tabla-2-113"></a>

**Tabla 2.113**

*Application Layer — Bounded Context: Catálogo Inmobiliario*

<table>
  <colgroup><col width="26%"><col width="16%"><col width="58%"></colgroup>
  <thead>
    <tr>
      <th>Clase</th>
      <th>Tipo</th>
      <th>Responsabilidad</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>CreateProjectCommandHandler</b></td>
      <td>Command Handler</td>
      <td><code>handle(CreateProjectCommand)</code>: crea el <code>Project</code>, lo persiste y publica <code>ProjectCreatedEvent</code>.</td>
    </tr>
    <tr>
      <td><b>CreateLotCommandHandler</b></td>
      <td>Command Handler</td>
      <td><code>handle(CreateLotCommand)</code>: valida que el proyecto exista y que la etapa indicada pertenezca a él (<code>Project.hasStage(stageId)</code>) mediante <code>ProjectRepository</code>, crea el <code>Lot</code> en estado <code>DRAFT</code>, lo persiste y publica <code>LotCreatedEvent</code>.</td>
    </tr>
    <tr>
      <td><b>PublishLotCommandHandler</b></td>
      <td>Command Handler</td>
      <td><code>handle(PublishLotCommand)</code>: obtiene el <code>Lot</code>, invoca <code>Lot.publish()</code>, lo persiste y publica <code>LotPublishedToCatalogEvent</code> hacia Control Financiero y Documental. Si es el primer lote publicado del proyecto, invoca <code>Project.activate()</code>, lo persiste y publica <code>ProjectActivatedEvent</code> para que Control Financiero y Documental actualice su proyección del proyecto.</td>
    </tr>
  </tbody>
</table>

#### 2.6.5.4. Infrastructure Layer

La [Tabla 2.114](#tabla-2-114) permite documentar los adaptadores y mecanismos de persistencia.

<a id="tabla-2-114"></a>

**Tabla 2.114**

*Infrastructure Layer — Bounded Context: Catálogo Inmobiliario*

<table>
  <colgroup><col width="26%"><col width="20%"><col width="54%"></colgroup>
  <thead>
    <tr>
      <th>Clase</th>
      <th>Tipo</th>
      <th>Responsabilidad</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>ProjectRepositoryImpl,<br>LotRepositoryImpl</b></td>
      <td>Repository (JPA)</td>
      <td>Persistencia sobre el esquema <code>catalog_management</code>.</td>
    </tr>
    <tr>
      <td><b>LotPublishedEventPublisherImpl</b></td>
      <td>Outbound Service (Open Host Service)</td>
      <td>Publica <code>LotPublishedToCatalogEvent</code>, <code>ProjectCreatedEvent</code> y <code>ProjectActivatedEvent</code> en el bus de eventos interno del monolito modular, consumidos en el mismo proceso por los handlers de Control Financiero y Documental.</td>
    </tr>
  </tbody>
</table>

#### 2.6.5.5. Bounded Context Software Architecture Component Level Diagrams

La [Figura 2.55](#figura-2-55) presenta el diagrama de componentes de Catálogo Inmobiliario.

<a id="figura-2-55"></a>

**Figura 2.55**

*Diagrama de componentes de Catálogo Inmobiliario*

![Diagrama de componentes de Catálogo Inmobiliario](../assets/cap2/BC-Catalogo-Inmobiliario-Component.png)

El contexto expone un único controller administrativo sobre los tres command handlers. `CreateLotCommandHandler` depende de `ProjectRepository` para validar la existencia del proyecto antes de crear el lote. `LotPublishedEventPublisherImpl` es el único punto de salida del contexto hacia Control Financiero y Documental, y lo invocan dos handlers: `CreateProjectCommandHandler`, que publica `ProjectCreatedEvent`, y `PublishLotCommandHandler`, que publica `LotPublishedToCatalogEvent` y, con el primer lote publicado de un proyecto, `ProjectActivatedEvent`.

#### 2.6.5.6. Bounded Context Software Architecture Code Level Diagrams

##### 2.6.5.6.1. Bounded Context Domain Layer Class Diagrams

La [Figura 2.56](#figura-2-56) presenta el diagrama de clases del Domain Layer de Catálogo Inmobiliario.

<a id="figura-2-56"></a>

**Figura 2.56**

*Diagrama de clases del Domain Layer de Catálogo Inmobiliario*

![Diagrama de clases del Domain Layer de Catálogo Inmobiliario](../assets/cap2/BC-Catalogo-Inmobiliario-Class-Diagram.png)

El diagrama muestra que `Lot` referencia a `Project` únicamente por identificador (`projectId`), no por objeto, de modo que la creación de un proyecto no obliga a cargar sus lotes. Ninguna clase de este contexto referencia al `Lot` de Control Financiero y Documental: una vez publicado, ese contexto construye su propia instancia a partir de los datos del evento, sin dependencia de objetos ni de código de Catálogo Inmobiliario.

##### 2.6.5.6.2. Bounded Context Database Design Diagram

La [Figura 2.57](#figura-2-57) presenta el diagrama de base de datos de Catálogo Inmobiliario.

<a id="figura-2-57"></a>

**Figura 2.57**

*Diagrama de base de datos de Catálogo Inmobiliario*

![Diagrama de base de datos de Catálogo Inmobiliario](../assets/cap2/BC-Catalogo-Inmobiliario-Database-Design.png)

El esquema `catalog_management` tiene tres tablas. `projects` guarda nombre, ubicación y estado. `project_stages` guarda cada etapa del proyecto con su número y nombre. `lots` referencia a `projects` mediante `project_id` y a su etapa mediante `stage_id`, y guarda el código, las dimensiones, el precio base, el polígono catastral (serializado como GeoJSON) y el estado de publicación; no tiene relación de clave foránea hacia ninguna tabla del esquema `financial_document_control`, porque ambos esquemas pertenecen a bounded contexts distintos y se comunican únicamente por eventos publicados: `Lote publicado en catálogo`, `ProjectCreatedEvent` y `ProjectActivatedEvent`.
