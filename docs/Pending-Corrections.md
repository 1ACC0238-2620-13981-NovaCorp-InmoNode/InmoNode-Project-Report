# Pendientes de las observaciones del informe

Revisión documental: 29 de noviembre de 2026, rama `feature/sprint-3`. Esta lista distingue una corrección de redacción de la evidencia necesaria para cerrar la observación. No declara realizadas entrevistas, publicaciones ni auditorías externas.

| Observación | Estado de esta revisión | Evidencia o acción pendiente |
|:---|:---|:---|
| 1. Sustento de cifras | Corrección documental aplicada: se retiraron las cifras sin fuente y se incorporaron referencias con localizador. | Mantener esas citas en el PDF final. No reutilizar Gartner o ASEI sin una referencia concreta que respalde la afirmación. |
| 2. Criterios de hipótesis | Protocolo documentado en la Tabla 1.7; se aclaró que las líneas base todavía no son resultados medidos. | Medir en la agencia piloto y registrar valores, fechas, cohortes y responsables antes de evaluar el cumplimiento de las metas. |
| 3. Perfil de participantes | Abierta. Se corrigió la afirmación de que la inclusión ya estaba sustentada. | Completar la experiencia o intención real de inversión de las entrevistadas 4–6 con una referencia verificable, o ampliar la muestra con participantes de 28–60 años. Registrar la selección y los resultados de las nuevas sesiones. |
| 4. Alcance de conclusiones | Corregido a comprensión, aceptación y facilidad de uso. | Mantener el mismo alcance en la exposición y el video. No afirmar efectividad operativa sin medición. |
| 5. App evaluada en entrevistas | Abierta. Se diferenció la reconstrucción del historial de la evidencia de ejecución. | Obtener por sesión fecha, versión/commit del binario instalado, modelo y sistema operativo o navegador, entorno, cuenta de prueba y origen de los datos. Confirmar cómo se cargó el portafolio y qué operaciones llegaron al backend con registros o identificadores. |
| 6. Distribución Android | La verificación de T46 está registrada como pendiente; no se declara recepción. | Registrar testers, invitación aceptada e instalación de la release, con fecha y versión. Adjuntar captura o exportación verificable de Firebase. Hacer lo mismo para las entregas T93 y T96 del Sprint 3. |
| 7. Requisitos del enunciado | Cumplimiento parcial. C01–C03 ya figuran como trabajo adicional pendiente. | El equipo debe asignar y estimar traducción, términos y accesibilidad; implementar y actualizar el Anexo B con commit, capturas y evaluación por producto. |
| 8. Aportes del equipo | Trazabilidad parcial; una contribución nueva de Flutter está identificada en el Sprint 3. | Completar evidencia de tareas y entregables de cada integrante, especialmente los aportes sin registro. Relacionar PR, revisor y pruebas. No adjudicar retroactivamente tareas del Sprint 2 a partir de commits del Sprint 3. |
| 9. Tiempos de videos | Se distingue el video individual de 04:55 y el extracto de 02:43 de la entrevista 3. | Contrastar los límites con el recopilatorio reproducido y confirmar que cada enlace lleva al video correcto. La revisión textual no certifica el montaje audiovisual. |
| 10. Legibilidad de tablas | Pendiente de comprobación en PDF. | Exportar con la herramienta usada para entregar, inspeccionar tablas largas a escala de lectura y ajustar anchos o dividirlas. Usar orientación horizontal cuando sea necesario. Reducir fuentes o aplicar nowrap no basta para acreditar legibilidad. |
| 11. Páginas en blanco | Se quitaron saltos iniciales redundantes; falta comprobación del resultado. | Revisar todas las páginas del PDF exportado y eliminar páginas vacías accidentales. La numeración original puede haber cambiado. |
| 12. Profesor y nombre del archivo | Profesor corregido y nomenclatura 202620 documentada. | Comprobar el nombre y la portada del archivo efectivamente entregado: upc-pre-202620-1acc0238-13981-NovaCorp-report-<entrega>.pdf. No basta con indicar la convención en el README. |

## Evidencia nueva del Sprint 3 pendiente de cierre

- Registrar la integración de Flutter `266aaff` mediante PR y revisión de otro integrante.
- Completar los escenarios de pruebas de las historias nuevas y su ejecución BDD; el resultado local de 201 pruebas no acredita toda la aceptación del Sprint 3.
- Ejecutar y capturar los flujos de comprador y administración contra el entorno de integración, incluida descarga en dispositivo, almacenamiento, CORS, webhooks de pago y firma.
- Acordar el contrato de datos personales de la primera separación de T67 y completar la implementación correspondiente.
- Adjuntar OpenAPI de la revisión desplegada y evidencia de respuestas y permisos de los servicios nuevos.
- Registrar el deployment de Vercel y las entregas Firebase con su revisión, versión y recepción. Una compilación local exitosa no acredita publicación.
- Completar los videos App Validation, About-the-Product y About-the-Team y verificar los enlaces de la entrega.

## Registro recomendado para cerrar cada pendiente

Anotar responsable, fecha, revisión del código o documento, enlace al artefacto y resultado de verificación. Conservar el pendiente abierto mientras falte evidencia. Los datos de entrevistas deben obtenerse de los participantes o del responsable de la sesión; no deben completarse por inferencia del historial Git.
