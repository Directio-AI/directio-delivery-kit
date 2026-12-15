# Implementación y operación de <cliente> · <proceso>

Una ficha por intervención del [mapa](mapa-proceso.md). Conserve la versión cuando cambien permisos, reglas o responsables. Use referencias autorizadas en lugar de copiar datos o credenciales.

## 1. Elegir qué trabajo eliminar

- Área, responsable, usuario y revisor: <roles>. [Piloto](propuesta-piloto.md), mapa e ID: <referencias y versión>.
- Entrega y carga actual: <volumen, minutos de trabajo y revisión, errores, esperas y fuente>. ¿Qué paso se puede eliminar o simplificar antes de automatizar?
- Resultado aceptable y motivo para detenerse: <criterio medible, error inadmisible y quién decide>.

## 2. Diseñar el reparto de responsabilidades

Directio elige con el equipo qué resuelve una regla, qué aporta un modelo y qué exige criterio humano. Si una regla basta, documente esa elección. Registre las dos direcciones cuando haya agente.

| Interacción | Completar antes de configurar |
|---|---|
| Persona → agente | <quién inicia, tarea, fuentes permitidas, resultado esperado y cómo comprobarlo> |
| Agente → persona | <evento, evidencia, destinatario autorizado, decisión solicitada y acción en pausa> |
| Respuesta y cierre | <aprobar, corregir o rechazar, revalidar, registrar y retomar>. Sin respuesta, mantener la pausa y avisar a <responsable>. |

**Ejemplo sintético.** Una coordinadora pide preparar un despacho. La regla detecta dos destinos. El agente presenta ambas referencias y pide confirmación. La coordinadora corrige el destino y el sistema vuelve a validarlo. Preparar el borrador no autoriza el envío.

## 3. Instalar y comprobar antes de capacitar

Directio configura la solución con el responsable técnico del cliente. Mientras falten permisos, use una versión de prueba con datos sintéticos. Evalúe el entorno local, interno, externo o híbrido según las reglas de datos y los permisos vigentes.

- [ ] Registrar versión, entorno, clase y recorrido de datos, permisos por rol, registros, retención y aprobaciones. Si falta autorización, bloquear la conexión afectada.
- [ ] Probar con el rol previsto un caso normal, una excepción y un acceso denegado. Anotar resultado esperado, observado y evidencia por caso. Verificar que un fallo no active una acción externa.
- [ ] Ensayar la vía manual y la recuperación de la versión previa. Registrar soporte, responsable de mantenimiento y canal de incidentes.
- [ ] El responsable confirma que la tarea funciona en el entorno indicado. Registrar nombre, fecha, versión y evidencia. Si falla algún control, Directio corrige y repite antes de capacitar.

Estado: <pendiente / apto para práctica sintética / autorizado para operación>. La práctica no concede acceso a datos reales ni autorización de producción. Para producción se requiere la aprobación humana prevista por el kit y el cliente.

## 4. Practicar, medir y mejorar

Con la herramienta disponible, use [adopción](adopcion.md) y [capacitación](capacitacion-champions.md). La persona ejecuta una tarea, verifica una fuente, responde a una excepción y explica cómo detener el proceso. Directio mantiene la implementación. El equipo puede explorar otras funciones autorizadas sin programar.

- Cadencia acordada: <presencial, remota o mixta>. Una opción es observar en sitio cada semana, construir entre visitas y volver con una mejora para probar.
- Comparación: <períodos y volumen equivalentes, tiempo total incluido retrabajo, errores, excepciones y ayuda requerida>. Separe instalación y capacitación. Nunca atribuya ahorro real a una simulación.
- Decisión del responsable: <continuar, ajustar o detener, evidencia y fecha>. Próxima pregunta del equipo: <idea, dueño y prueba>. Actualice el mapa y repita los controles antes de ampliar.
