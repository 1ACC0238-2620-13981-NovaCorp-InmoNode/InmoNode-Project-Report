# Pendientes de las observaciones del informe

Revisión documental: 29 de noviembre de 2026, rama `feature/sprint-3`. Esta lista distingue una corrección de redacción de la evidencia necesaria para cerrar la observación. No declara realizadas entrevistas, publicaciones ni auditorías externas.

| Observación | Estado de esta revisión | Evidencia o acción pendiente |
|:---|:---|:---|
| 1. Sustento de cifras | Corrección documental aplicada: se retiraron las cifras sin fuente y se incorporaron referencias con localizador. | Mantener esas citas en el PDF final. No reutilizar Gartner o ASEI sin una referencia concreta que respalde la afirmación. |
| 2. Criterios de hipótesis | Protocolo documentado en la Tabla 1.7; se aclaró que las líneas base todavía no son resultados medidos. | Medir en la agencia piloto y registrar valores, fechas, cohortes y responsables antes de evaluar el cumplimiento de las metas. |
| 3. Perfil de participantes | Abierta. Se corrigió la afirmación de que la inclusión ya estaba sustentada. | Completar la experiencia o intención real de inversión de las entrevistadas 4–6 con una referencia verificable, o ampliar la muestra con participantes de 28–60 años. Registrar la selección y los resultados de las nuevas sesiones. |
| 4. Alcance de conclusiones | Corregido a comprensión, aceptación y facilidad de uso. | Mantener el mismo alcance en la exposición y el video. No afirmar efectividad operativa sin medición. |
| 5. App evaluada en entrevistas | Abierta. Se diferenció la reconstrucción del historial de la evidencia de ejecución. | Obtener por sesión fecha, versión/commit del binario instalado, modelo y sistema operativo o navegador, entorno, cuenta de prueba y origen de los datos. Confirmar cómo se cargó el portafolio y qué operaciones llegaron al backend con registros o identificadores. |
| 6. Distribución Android | La verificación de T46 está registrada como pendiente; no se declara recepción. T93 y T96 del Sprint 3 se cerraron el 2026-11-29 con la verificación confirmada por el equipo. | Para T46, registrar testers, invitación aceptada e instalación de la release, con fecha y versión. Para T93 y T96, completar en la sección 4.2.3.8 el ID y la fecha de la release, los testers y la captura de la consola de Firebase. |
| 7. Requisitos del enunciado | Cumplimiento parcial. C01–C03 ya figuran como trabajo adicional pendiente. | El equipo debe asignar y estimar traducción, términos y accesibilidad; implementar y actualizar el Anexo B con commit, capturas y evaluación por producto. |
| 8. Aportes del equipo | Trazabilidad parcial; una contribución nueva de Flutter está identificada en el Sprint 3. | Completar evidencia de tareas y entregables de cada integrante, especialmente los aportes sin registro. Relacionar PR, revisor y pruebas. No adjudicar retroactivamente tareas del Sprint 2 a partir de commits del Sprint 3. |
| 9. Tiempos de videos | Se distingue el video individual de 04:55 y el extracto de 02:43 de la entrevista 3. | Contrastar los límites con el recopilatorio reproducido y confirmar que cada enlace lleva al video correcto. La revisión textual no certifica el montaje audiovisual. |
| 10. Legibilidad de tablas | Pendiente de comprobación en PDF. | Exportar con la herramienta usada para entregar, inspeccionar tablas largas a escala de lectura y ajustar anchos o dividirlas. Usar orientación horizontal cuando sea necesario. Reducir fuentes o aplicar nowrap no basta para acreditar legibilidad. |
| 11. Páginas en blanco | Se quitaron saltos iniciales redundantes; falta comprobación del resultado. | Revisar todas las páginas del PDF exportado y eliminar páginas vacías accidentales. La numeración original puede haber cambiado. |
| 12. Profesor y nombre del archivo | Profesor corregido y nomenclatura 202620 documentada. | Comprobar el nombre y la portada del archivo efectivamente entregado: upc-pre-202620-1acc0238-13981-NovaCorp-report-<entrega>.pdf. No basta con indicar la convención en el README. |

## Evidencia del Sprint 3

Las 50 tareas del Sprint Backlog 3 figuran en Done al 2026-11-29 (Tabla 4.35 y Figura 4.65). Estado de la evidencia:

- **Integración de Flutter `266aaff`.** Cerrada: se integró en `develop` con el PR #7 el 2026-11-28. Sigue abierta la revisión por otro integrante: los 57 PR del Sprint 3 los abrió MRMpro13, y los PR consultados (#7 de Flutter y #38 del backend) no registran revisiones.
- **Pruebas y aceptación BDD.** Cerrada: Flutter CI aprobó 304 pruebas y 28 escenarios BDD, Backend CI ejecutó 649 pruebas sin fallos y la suite local de Mobile, 203 (sección 4.2.3.5).
- **Ejecución contra el entorno desplegado (T87 y T92).** Confirmada por el equipo. Falta adjuntar en la sección 4.2.3.6 las capturas o el video de cada escenario.
- **Datos personales de la primera separación (T67).** Cerrada: el PR #11 de Flutter y el PR #48 del backend, del 2026-11-28, piden los datos del comprador antes de la primera separación.
- **OpenAPI de los servicios nuevos.** Pendiente: adjuntar el OpenAPI de la revisión desplegada y la evidencia de respuestas y permisos (sección 4.2.3.7).
- **Despliegues (T93 a T96).** Vercel sirve la versión 0.3.1+4 y Render responde `UP`, ambos comprobados el 2026-11-29. Las entregas de Firebase quedaron documentadas el 2026-12-01 con su ID, versión, commit, fecha y grupo (Tabla 4.41, sección 4.2.3.8): InmoNode Campo 1.2.1 (4) y InmoNode Portal 0.3.0 (3) y 0.3.1 (4). Las capturas de la consola son las Figuras 4.94 y 4.95: el único verificador del grupo descargó la 1.2.1 y la 0.3.1.
- **Videos.** Pendiente: completar App Validation, About-the-Product y About-the-Team y verificar los enlaces de la entrega.

## Registro recomendado para cerrar cada pendiente

Anotar responsable, fecha, revisión del código o documento, enlace al artefacto y resultado de verificación. Conservar el pendiente abierto mientras falte evidencia. Los datos de entrevistas deben obtenerse de los participantes o del responsable de la sesión; no deben completarse por inferencia del historial Git.

## Notas de trabajo retiradas del cuerpo del informe

Estas notas se conservan fuera del documento de entrega para seguimiento interno. Las notas de las secciones 4.2.3.4 a 4.2.3.9 describen el estado anterior al cierre del Sprint 3; las secciones del informe se alinearon con el cierre el 2026-11-29.

**Trabajo adicional para atender el enunciado (observación 7).** El plan original T47–T96 conserva sus 50 tareas y 272 horas como registro del Sprint Planning. Los siguientes trabajos quedan visibles en el backlog como pendientes de asignación y estimación; no se suman al compromiso original ni se consideran implementados.

| Trabajo | Alcance y criterio de aceptación | Responsable y estimación | Estado |
|:---|:---|:---|:---|
| C01. Internacionalización | Revisar Landing Page, Flutter, Android y mensajes del backend frente a los locales exigidos en_US y es_419; implementar las traducciones y acreditar selección de idioma, persistencia y flujos de registro, catálogo y errores con capturas y pruebas. | Por acordar en el equipo. | Pendiente |
| C02. Términos y condiciones | Preparar el texto correspondiente, mostrar un enlace legible en los productos aplicables y exigir aceptación explícita en el registro; acreditar la versión aceptada, su persistencia y el rechazo de registros sin aceptación. | Por acordar en el equipo. | Pendiente |
| C03. Accesibilidad | Auditar teclado y lector de pantalla en Web y TalkBack en Android, nombres de controles, foco, contraste y escalado de texto; corregir las incidencias y registrar dispositivo, herramienta, resultado y evidencias por flujo. No declarar conformidad WCAG sin una evaluación suficiente. | Por acordar en el equipo. | Pendiente |

El cierre de estos trabajos debe actualizar el [Anexo B](Conclusions-Bibliography-Annexes.md#anexo-b-estado-de-internacionalizacion-terminos-y-condiciones-y-accesibilidad) con la revisión de código y la evidencia de cada producto.


<details>
<summary>Notas de revisión de la sección 4.2.3.4</summary>

##### 4.2.3.4. Development Evidence for Sprint Review

**Incremento de Flutter disponible en una rama de trabajo.** El commit [266aaff](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/266aaff6d7378b99d81e75d5b8c23e9c28a3d856), del 27 de noviembre de 2026, incorpora el autoservicio del comprador y la verificación financiera en `feature/sprint-3`. La referencia identifica código publicado en esa rama; no acredita su integración en `develop`, el despliegue ni la aceptación de las historias.

| Historias o tareas | Implementación identificable en el commit | Límite de la evidencia |
|:---|:---|:---|
| US-16, US-42 | `LotMap` representa polígonos GeoJSON, la ficha filtra área mínima, precio máximo y estado, y `ProjectEvents` recibe cambios de disponibilidad. | Los filtros trabajan sobre los lotes descargados. Falta validar selección y actualización contra el backend desplegado. |
| US-18, US-19 | `QuotationActions` ofrece descarga autenticada del cronograma y solicitud de separación con `quotationId`; las referencias recientes se guardan por cuenta. | El contrato actual de la API no incluye los datos personales de primera separación de T67. No se da por cerrada esa tarea. |
| US-20 a US-28 | Páginas de comprobantes, contrato y conformidad, estado de cuenta, cuotas, recibos, certificado condicionado a `fullyPaid`, activos agrupados por moneda y co-propietario con DNI. | Falta la validación funcional con cuentas y reservas de prueba; la designación implementada solo admite DNI. |
| US-54, US-46 | Bandeja de verificaciones y recibos con paginación, aprobación y rechazo con motivo. | Falta validar autorización, decisiones concurrentes y resultados persistidos en el entorno de integración. |
| US-55 | Formulario Stripe para Web y Payment Sheet para Android, clave de idempotencia y consulta del estado al backend. | El código no acredita un cobro ni su confirmación por webhook. |
| US-57 | Carga de JPG/PNG hasta 5 MB desde el catálogo y visualización de la galería. | Falta probar las URL firmadas y CORS del almacenamiento; no se implementaron eliminación ni reordenamiento de fotos. |

El [README de esa revisión](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/blob/266aaff6d7378b99d81e75d5b8c23e9c28a3d856/README.md) describe el alcance y sus dependencias. La aplicación de campo, OCR y cifrado Room pertenecen a InmoNode-Mobile y no quedan acreditados por este commit de Flutter.


</details>

<details>
<summary>Notas de revisión de la sección 4.2.3.5</summary>

##### 4.2.3.5. Testing Suite Evidence for Sprint Review

**Verificación local del incremento Flutter.** El registro local conservado para la revisión `266aaff` termina con **201 pruebas aprobadas**. El [extracto del resultado](../assets/sprint3/flutter-test-summary.txt) permite revisar el conteo y su procedencia; no corresponde a una ejecución de GitHub Actions ni a una prueba contra producción.

La revisión agrega cinco pruebas en [test/features/separations](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/tree/266aaff6d7378b99d81e75d5b8c23e9c28a3d856/test/features/separations): envío del `quotationId` y propagación de un conflicto 409, rechazo de JSON al descargar un PDF, respuesta vacía 204 en conformidad, conservación de vértices GeoJSON irregulares y aislamiento de separaciones recientes entre cuentas. Las pruebas HTTP utilizan `MockClient` y la de almacenamiento usa el doble de FlutterSecureStorage.

Este resultado comprueba esos casos y la regresión automatizada existente. No acredita cobertura completa de T89–T90, ni los escenarios de aceptación de todas las historias nuevas. Siguen pendientes las pruebas BDD del Sprint 3, los flujos de permisos y descarga en dispositivo, las cargas a almacenamiento y el pago y la firma con sus callbacks reales. T92 requiere una ejecución de extremo a extremo registrada por separado.


</details>

<details>
<summary>Notas de revisión de la sección 4.2.3.6</summary>

##### 4.2.3.6. Execution Evidence for Sprint Review

**Pendiente de validación funcional.** La compilación y las pruebas automatizadas del incremento Flutter no sustituyen su ejecución con usuarios de prueba y los servicios desplegados. No se reutilizan las capturas del Sprint 2 como evidencia de las nuevas historias.

Para cerrar esta sección se debe registrar, por escenario: fecha y hora, commit y versión del binario, dispositivo o navegador y su versión, rol de la cuenta, entorno del backend, datos de entrada, resultado esperado y observado, identificadores de las operaciones y captura o tramo de video. Los datos personales y tokens deben ocultarse en los anexos públicos.

| Escenario pendiente | Resultado que debe acreditarse |
|:---|:---|
| Simular, descargar y separar | PDF legible, reserva con vencimiento y rechazo de un lote ocupado o cotización caducada. |
| Adjuntar y verificar comprobante | Carga persistida, decisión financiera visible y motivo de rechazo con posibilidad de sustitución dentro del plazo. |
| Consultar y aceptar contrato | Documento de la reserva correcta, confirmación explícita y persistencia de la conformidad. |
| Pagar cuota y consultar activos | Confirmación del backend tras el webhook, saldo actualizado y ausencia de doble acreditación al reintentar. |
| Galería, plano y disponibilidad | Fotografía real del proyecto, geometría GeoJSON y cambio de estado visible en otra sesión. |


</details>

<details>
<summary>Notas de revisión de la sección 4.2.3.7</summary>

##### 4.2.3.7. Services Documentation Evidence for Sprint Review

**Contratos consumidos por el incremento Flutter.** La implementación de referencia es [BuyerApi](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/blob/266aaff6d7378b99d81e75d5b8c23e9c28a3d856/lib/features/separations/infrastructure/buyer_api.dart), utilizada desde las páginas del comprador y de verificación. Las rutas siguientes son relativas a `/api/v1` y describen solicitudes presentes en el código; no se presentan como respuestas observadas en producción.

| Grupo | Solicitudes presentes en Flutter | Evidencia de contrato pendiente |
|:---|:---|:---|
| Separación y cotización | POST `lots/{lotId}/separation-requests`; GET `quotations/{id}/download`. | Esquema de primera separación, vigencia y errores de concurrencia; PDF o documento aún en preparación. |
| Comprobantes | POST `vouchers/upload-url` y `vouchers`; GET `reservations/{transactionId}/payment-evidences`. | Tipos y tamaño del archivo, vencimiento de la URL firmada y formato paginado de recibos. |
| Contrato y co-propietario | GET `reservations/{transactionId}/contract`; POST `contracts/{id}/acknowledgment` y `reservations/{transactionId}/co-owner`. | Acceso por propietario, estados del contrato, firma y validación documental. |
| Cuenta y pagos | GET `account-statements`, `reservations/{transactionId}/account-statement` y `account-statements/{id}/no-debt-certificate`; POST y GET de `account-statements/{id}/installments/{number}/payment-intents`. | Importe calculado por el servidor, idempotencia, estados confirmados por webhook y restricción del certificado sin saldo pendiente. |
| Verificación y galería | GET `verifications/pending`; POST de aprobación o rechazo; POST `projects/{id}/images/upload-url` y `projects/{id}/images`. | Roles financieros y de catálogo, paginación, rechazo motivado y registro de imágenes. |

Falta adjuntar el documento OpenAPI de la revisión desplegada y capturas de Swagger que acrediten esquemas, roles y respuestas de estas operaciones. Las capturas de servicios del Sprint 2 conservan su alcance original.


</details>

<details>
<summary>Notas de revisión de la sección 4.2.3.8</summary>

##### 4.2.3.8. Software Deployment Evidence for Sprint Review

**Compilación local disponible; publicación pendiente de acreditar.** La revisión Flutter `266aaff` tiene un [registro local de compilación web de release exitosa](../assets/sprint3/flutter-web-build-summary.txt). El resultado `build/web` es un artefacto local y no acredita que Vercel sirva esa revisión.

| Entrega | Evidencia disponible | Pendiente para cerrar |
|:---|:---|:---|
| Flutter Web, T95 | Código de `feature/sprint-3` publicado en GitHub y compilación local exitosa. | ID y fecha del deployment, revisión servida, URL y comprobación de rutas, CORS y flujos nuevos. |
| Flutter Android, T96 | Releases Firebase `5gkmlhdcpcco0` (0.3.0, build 3) y `10mcea6ul3rog` (0.3.1, build 4) del 2026-11-28 para el grupo NovaCorp; la 0.3.1 es la versión ejecutada en la sección 4.2.3.6. Captura en la Figura 4.95: el único verificador descargó la 0.3.1. | Cerrado. |
| Campo Android, T93 | Release Firebase `18uvcfage3gio` (1.2.1, versionCode 4, commit `e40ac57`) del 2026-11-30 para el grupo NovaCorp. Captura en la Figura 4.94: el único verificador la descargó. | Cerrado. Las capturas de la sección 4.2.3.6 son de la 1.2.0, pero siguen siendo válidas: la 1.2.1 solo cambia el ícono de lanzador y el número de versión (comparación `ef41327...e40ac57`). |
| Integraciones, T94 | La interfaz utiliza los datos que devuelve el backend para pagos, firma y almacenamiento. | Verificar configuración de los proveedores sin publicar secretos, salud del servicio y callbacks de prueba. |

La release 0.2.0 (2) de Firebase descrita en el Sprint 2 no acredita la distribución del incremento del Sprint 3; las releases del Sprint 3 se consultaron el 2026-12-01 y se documentan en la Tabla 4.41. T94 y T95 conservan su estado pendiente mientras no se documenten sus entregas.


</details>

<details>
<summary>Notas de revisión de la sección 4.2.3.9</summary>

##### 4.2.3.9. Team Collaboration Insights during Sprint

**Evidencia incorporada en esta revisión.** Becker Caisahuana (`becker693`) es el autor Git del commit [266aaff](https://github.com/1ACC0238-2620-13981-NovaCorp-InmoNode/InmoNode-Flutter/commit/266aaff6d7378b99d81e75d5b8c23e9c28a3d856) en `feature/sprint-3` de Flutter, con el incremento descrito en la sección 4.2.3.4. Esto acredita una contribución de código en el Sprint 3; no modifica la atribución histórica del Sprint 2 ni demuestra por sí solo revisión por otro integrante o aceptación de todas sus tareas.

La comparación de responsabilidades y ejecución sigue abierta: el cierre del Sprint debe relacionar cada tarea con su entregable y commit, la PR de integración, el revisor y el resultado de las pruebas o validaciones. No se atribuyen aportes nuevos a otros integrantes sin un registro verificable. Las revisiones verbales o el trabajo en pareja deben documentarse con fecha, participantes y referencia al cambio revisado antes de usarlos como evidencia de colaboración.


</details>
