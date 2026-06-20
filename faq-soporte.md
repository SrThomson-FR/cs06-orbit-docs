# Preguntas Frecuentes — Soporte y Operación de Orbit

**Documento:** FAQ-SUP-019
**Versión:** 2.4
**Última revisión:** Trimestre actual
**Propietario del documento:** Equipo de Soporte (escalamiento a Admin de Workspace si aplica)
**Aplica a:** Consultas operativas frecuentes de todos los roles
**Documentos relacionados:** `politica-uso-ia.md`, `arquitectura-modulos.md`, `roles-permisos.md`

---

## 1. Planes de suscripción

Orbit tiene tres planes: **Starter**, **Business** y **Enterprise**. La disponibilidad de módulos y herramientas de IA varía entre ellos.

**¿Qué módulos incluye cada plan?**

- **Starter:** Core Workspace obligatorio, más la opción de activar un único módulo opcional adicional (Analytics Suite, Automation Engine, o una sola categoría de Integration Hub, a elección del Admin de Workspace). No puede combinar más de un módulo opcional simultáneamente.
- **Business:** Core Workspace más los tres módulos opcionales completos (Analytics Suite, Automation Engine, Integration Hub con sus cuatro categorías disponibles).
- **Enterprise:** Igual que Business, más el modo de retención cero para las herramientas de IA (ver `politica-uso-ia.md`, sección 2.1) y soporte prioritario con tiempo de respuesta garantizado de 4 horas.

**¿Puedo activar la categoría Contabilidad de Integration Hub en plan Starter?**

No. La categoría Contabilidad de Integration Hub es la única categoría de integración que el plan Starter no puede activar bajo ninguna circunstancia, incluso si el Admin de Workspace elige Integration Hub como su único módulo opcional permitido (ver `arquitectura-modulos.md`, sección 5.4). Esta restricción no aplica a las otras tres categorías (CRM, Comunicación, Almacenamiento), que sí están disponibles en Starter como la única elección de módulo opcional.

**¿Puedo cambiar de plan después de contratar Orbit, y qué pasa con mi configuración actual?**

Sí, es posible actualizar de Starter a Business, de Business a Enterprise, o degradar en sentido contrario, en cualquier momento desde el panel de facturación, acción reservada al Admin de Workspace. Al actualizar de un plan inferior a uno superior, todos los módulos previamente inactivos por restricción de plan quedan disponibles para activación inmediata, pero no se activan automáticamente — el Admin de Workspace debe activarlos manualmente según el orden recomendado descrito en `arquitectura-modulos.md`, sección 6.1.

Al degradar de un plan superior a uno inferior, el comportamiento es distinto y requiere atención: si el Workspace tenía, por ejemplo, los tres módulos opcionales activos en Business y se degrada a Starter, el sistema no elige automáticamente cuál de los tres módulos conservar bajo el límite de "un único módulo opcional" de Starter. En su lugar, todos los módulos opcionales pasan a estado "suspendido" (no eliminado) y el Admin de Workspace tiene un plazo de 14 días para elegir manualmente cuál reactivar bajo las nuevas condiciones del plan Starter; transcurrido ese plazo sin elección, el sistema reactiva automáticamente el módulo que tuviera mayor actividad registrada en los últimos 30 días antes de la degradación.

**¿Existe un plan intermedio entre Business y Enterprise?**

No. Orbit mantiene únicamente los tres planes documentados. Solicitudes de capacidades específicas de Enterprise (como el modo de retención cero) sin el resto del paquete Enterprise no están disponibles como complemento independiente para cuentas Business.

---

## 2. Límites de almacenamiento y uso

**¿Cuál es el límite de almacenamiento por plan?**

- Starter: 10 GB por Workspace
- Business: 100 GB por Workspace
- Enterprise: almacenamiento configurable, sin límite fijo predeterminado

**¿El límite de generación de imágenes del GIAP consume almacenamiento?**

No directamente. El límite de 50 generaciones mensuales para Usuario Estándar y 200 para Gestor de Proyecto y Desarrollador de Automatizaciones (ver `politica-uso-ia.md`, sección 2.5) es un límite operativo independiente del límite de almacenamiento del plan. Sin embargo, las imágenes generadas que se adjuntan a tareas sí consumen espacio de almacenamiento una vez guardadas, por lo que ambos límites pueden afectarse mutuamente en Workspaces con uso intensivo.

**¿Qué ocurre si un Workspace Starter alcanza su límite de 10 GB?**

El sistema bloquea nuevas subidas de archivos y nuevas generaciones de imágenes guardadas del GIAP, pero no elimina ni bloquea el acceso a contenido ya almacenado. Las tareas, comentarios y datos de Analytics Suite (si el módulo opcional activo de Starter es Analytics Suite) no se ven afectados por este límite, dado que consumen una cantidad de almacenamiento considerada despreciable frente a archivos adjuntos e imágenes. La única forma de continuar subiendo archivos en un Workspace Starter que alcanzó su límite es liberar espacio eliminando archivos existentes o actualizar a plan Business.

**¿El almacenamiento se mide por Workspace o por organización completa si tengo varios Workspaces?**

Por Workspace individual. Una organización con tres Workspaces Starter tiene 10 GB disponibles en cada uno de los tres, de forma independiente — no existe un límite agregado a nivel de organización ni la posibilidad de transferir espacio no usado de un Workspace a otro.

---

## 3. Límites de Automation Engine por plan

**¿Cuántas automatizaciones activas puedo tener simultáneamente?**

- Starter: hasta 5 automatizaciones activas (y sin la función de doble verificación obligatoria, ver `arquitectura-modulos.md`, sección 4)
- Business: hasta 50 automatizaciones activas, con doble verificación obligatoria para automatizaciones creadas vía MALN
- Enterprise: automatizaciones activas ilimitadas, con doble verificación obligatoria y registro extendido de auditoría (12 meses de historial frente a 3 meses en Business)

**¿Por qué mi automatización creada con el Motor de Automatización por Lenguaje Natural no se activa de inmediato?**

Si el Workspace es plan Business o Enterprise, toda automatización creada vía MALN requiere revisión de un segundo Desarrollador de Automatizaciones antes de pasar a estado activo (regla de doble verificación, ver `politica-uso-ia.md`, sección 2.3). Esto es esperado y no constituye un error del sistema. Si el Workspace es plan Starter, esta regla no aplica y la automatización debería activarse inmediatamente — si no lo hace, es un caso válido para abrir un ticket de soporte técnico estándar.

**¿Las automatizaciones "borrador verificable" cuentan contra el límite de automatizaciones activas del plan?**

No. Únicamente las automatizaciones en estado "activa" cuentan contra el límite numérico del plan (5, 50, o ilimitado según corresponda). Una automatización en estado "borrador verificable" esperando segunda revisión no consume espacio del límite, lo cual significa que un Workspace Business puede tener, en teoría, sus 50 automatizaciones activas al máximo y aun así seguir creando automatizaciones adicionales en estado "borrador verificable" indefinidamente, aunque estas últimas nunca podrán activarse hasta que se libere espacio desactivando alguna automatización existente o hasta que se actualice a plan Enterprise.

**¿Qué pasa con las automatizaciones activas si degrado de Business a Starter y tengo más de 5?**

El sistema no elimina automatizaciones automáticamente. Las automatizaciones que excedan el nuevo límite del plan (en este ejemplo, las que excedan las primeras 5) pasan a estado "suspendida por límite de plan", distinto del estado "borrador verificable", y no se ejecutan mientras permanezcan en este estado. El Admin de Workspace o cualquier Desarrollador de Automatizaciones puede elegir manualmente cuáles 5 automatizaciones mantener activas y cuáles dejar suspendidas, sin plazo límite para tomar esta decisión, a diferencia del proceso de elección de módulo opcional descrito en la sección 1 de este documento, que sí tiene un plazo de 14 días.

---

## 4. Retención de datos y privacidad

**¿Qué es el modo de retención cero y cómo lo activo?**

El modo de retención cero impide que las entradas de texto enviadas a las herramientas de IA (particularmente el Asistente de Redacción de Tareas) se conserven más allá de la sesión activa. Está disponible exclusivamente en plan Enterprise. Para activarlo, el Admin de Workspace debe solicitarlo a través del panel de configuración avanzada; la activación no es inmediata y puede tardar hasta 48 horas en aplicarse completamente a las cinco herramientas de IA.

**¿El modo de retención cero afecta a las cuatro categorías de Integration Hub?**

No. El modo de retención cero aplica únicamente a las herramientas de IA descritas en `politica-uso-ia.md`. Los datos que circulan a través de Integration Hub tienen sus propias políticas de retención, definidas por cada integración individual y sujetas a aprobación del Auditor de Seguridad como parte del proceso de activación de cualquier integración.

**¿Puedo activar el modo de retención cero solo para algunas de las cinco herramientas de IA y no para todas?**

No. El modo de retención cero es una configuración a nivel de Workspace completo que aplica simultáneamente a las cinco herramientas; no existe la posibilidad de activarlo de forma selectiva por herramienta. Esta es una limitación de diseño documentada, no una omisión técnica: el equipo de producto de Orbit considera que la activación parcial generaría confusión sobre qué datos están realmente protegidos en cada momento.

**Si desactivo el modo de retención cero después de haberlo activado, ¿qué pasa con los datos que se generaron mientras estaba activo?**

Los datos generados durante el periodo de retención cero nunca se almacenaron en primer lugar (esa es la función del modo), por lo que no hay nada que recuperar ni que eliminar retroactivamente. Sin embargo, cualquier entrada nueva enviada después de la desactivación vuelve a seguir la política estándar de retención de 30 días descrita en `politica-uso-ia.md`, sección 2.1, sin periodo de transición ni retroactividad.

---

## 5. Problemas comunes de acceso

**Mi cuenta tiene rol de Usuario Estándar pero necesito generar un reporte en Analytics Suite. ¿Qué hago?**

El Generador de Reportes Automáticos (GRA) requiere rol mínimo de Gestor de Proyecto (ver `politica-uso-ia.md`, sección 2.2, y `roles-permisos.md`, sección 2). Un Usuario Estándar no puede generar reportes nuevos, solo consultar dashboards existentes en modo lectura. Si necesitas esta capacidad de forma recurrente, solicita al Admin de Workspace una reasignación de rol — este es un cambio de rol administrativo, no un ticket de soporte técnico, y sigue el proceso descrito en `roles-permisos.md`, sección 4.

**Se suspendió mi acceso a una herramienta de IA y no sé por qué.**

Esto no se gestiona desde el sistema de soporte estándar. Las suspensiones de acceso a herramientas de IA son competencia exclusiva del Auditor de Seguridad, como parte del protocolo de incidente descrito en `politica-uso-ia.md`, sección 5. Deberías haber recibido una notificación con el motivo específico; si no la recibiste, contacta directamente al Auditor de Seguridad de tu Workspace, no al equipo de soporte técnico.

**Intenté activar Automation Engine pero el sistema no me lo permite.**

Verifica primero que Core Workspace esté activo — es un prerequisito obligatorio para cualquier módulo opcional (ver `arquitectura-modulos.md`, sección 4). Si Core Workspace está activo y aun así no puedes activar Automation Engine, verifica tu plan: en Starter, solo puedes tener un módulo opcional activo a la vez, así que si ya tienes Analytics Suite o Integration Hub activos, deberás desactivarlo primero o actualizar a plan Business.

**¿Por qué no puedo ver las automatizaciones activas si soy Usuario Estándar?**

El Usuario Estándar no tiene ningún nivel de acceso a Automation Engine, ni siquiera de solo lectura (ver `roles-permisos.md`, sección 1.1 y sección 2). Esto es una restricción de diseño, no un error. El Gestor de Proyecto sí tiene visibilidad de solo lectura sobre automatizaciones activas, aunque no puede crearlas ni editarlas.

**Soy Desarrollador de Automatizaciones y no puedo aprobar mi propia automatización en doble verificación, aunque el sistema me muestra el botón de aprobar.**

Esto es el comportamiento esperado, no un error de interfaz. El botón de aprobación puede mostrarse visualmente, pero el sistema bloquea la acción de autoaprobación a nivel de backend, devolviendo un mensaje de error si se intenta (ver `roles-permisos.md`, sección 1.3). Necesitas que un segundo Desarrollador de Automatizaciones o el Admin de Workspace realicen la aprobación.

**Quiero ver el historial completo de incidentes de cumplimiento de mi propia cuenta y no encuentro dónde.**

Esta información no está disponible de forma directa para el propio usuario. El historial de incidentes de cumplimiento es visible únicamente para el Auditor de Seguridad y, en incidentes de severidad media o alta, para el Admin de Workspace (ver `politica-uso-ia.md`, sección 5.2). Si necesitas conocer tu propio historial, debes solicitarlo directamente al Auditor de Seguridad de tu Workspace; el equipo de soporte técnico estándar no tiene acceso a esta información y no puede proporcionarla aunque la solicites a través de un ticket.

---

## 6. Tiempos de respuesta de soporte

| Plan | Tiempo de respuesta garantizado | Canal disponible |
|---|---|---|
| Starter | 48 horas hábiles | Correo electrónico únicamente |
| Business | 24 horas hábiles | Correo electrónico y chat en horario laboral |
| Enterprise | 4 horas, cualquier día | Correo, chat y línea directa prioritaria |

Los incidentes relacionados con la política de uso de IA (sección 5 de `politica-uso-ia.md`) y los incidentes de seguridad de integraciones quedan fuera de esta tabla: ambos tienen tiempos de respuesta propios gestionados directamente por el Auditor de Seguridad, independientemente del plan de suscripción del Workspace, ya que se consideran asuntos de gobernanza y no de soporte técnico estándar.

**¿El tiempo de respuesta garantizado significa que mi problema se resuelve en ese plazo?**

No necesariamente. El tiempo de respuesta garantizado se refiere al plazo máximo en que el equipo de soporte realiza el primer contacto sustantivo con quien abrió el ticket, no al plazo de resolución completa del problema. Problemas complejos, especialmente los relacionados con configuración de Integration Hub o con automatizaciones de riesgo alto, pueden requerir varios intercambios y, en consecuencia, un tiempo de resolución mayor al tiempo de primera respuesta, sin que esto constituya un incumplimiento del compromiso de tiempo de respuesta.

**¿Puedo escalar un ticket de soporte si no estoy conforme con la resolución?**

Sí, todo ticket cerrado puede reabrirse dentro de los 7 días posteriores al cierre solicitando escalamiento, disponible en los tres planes sin diferenciación. El escalamiento mueve el ticket a un nivel de soporte superior dentro del propio equipo de soporte técnico, lo cual es un proceso distinto e independiente del escalamiento de incidentes de cumplimiento de IA gestionado por el Auditor de Seguridad descrito en `roles-permisos.md`, sección 6 — ambos usan la palabra "escalamiento" pero se refieren a flujos completamente separados dentro de Orbit.

---

## 7. Preguntas sobre el Transcriptor de Reuniones (TRW)

**¿Las tareas que genera el TRW se crean automáticamente o requieren aprobación?**

Las tareas sugeridas por el TRW quedan en estado "pendiente de aprobación" y deben ser confirmadas o descartadas por un Gestor de Proyecto antes de aparecer como tareas activas en Core Workspace (ver `roles-permisos.md`, sección 1.2). Esto aplica incluso si quien organizó la reunión transcrita tiene rol de Usuario Estándar.

**¿Puedo usar el TRW para una reunión de evaluación de desempeño?**

No. Esta es una de las restricciones explícitas de la política de uso de IA (ver `politica-uso-ia.md`, sección 2.4): el TRW no debe usarse para transcribir reuniones de evaluación de desempeño individual, negociaciones salariales, ni procesos disciplinarios. Estas reuniones deben excluirse manualmente del calendario sincronizado con Orbit antes de que ocurran.

**¿Qué pasa si un participante de la reunión no otorga consentimiento para la transcripción?**

Si al menos un participante no otorga consentimiento al unirse a la llamada, el TRW no se activa para esa sesión completa (ver `politica-uso-ia.md`, sección 2.4). No es posible transcribir parcialmente excluyendo solo las intervenciones de quien no dio consentimiento, dado que técnicamente no es posible separar las voces de una grabación de audio compartida una vez capturada.

**¿Los "compromisos implícitos" detectados por el TRW se pierden si no se convierten en tarea?**

No se pierden completamente. Aunque un compromiso implícito (ver `politica-uso-ia.md`, sección 2.4) no genera una tarea sugerida automática en Core Workspace, sí queda registrado en el resumen textual completo de la reunión, el cual permanece accesible para cualquier participante de la reunión con cuenta de Orbit, independientemente de su rol, durante el tiempo de retención estándar de contenido de Core Workspace, que no caduca salvo eliminación manual.

---

## 8. Preguntas sobre facturación y asientos de usuario

**¿Cómo se calcula el costo por asiento de cada rol?**

El costo por asiento varía según el rol asignado, no según el plan del Workspace de forma aislada — es una combinación de ambos factores. El Usuario Estándar no genera costo incremental por asiento en ningún plan, como se menciona en `roles-permisos.md`, sección 1.1. Los otros cuatro roles (Gestor de Proyecto, Desarrollador de Automatizaciones, Admin de Workspace, Auditor de Seguridad) sí tienen costo por asiento, con el Auditor de Seguridad típicamente facturado a una tarifa reducida respecto a los otros tres roles con costo, en reconocimiento de que su uso del sistema es de supervisión y no de operación diaria intensiva.

**Si un usuario tiene roles distintos en dos Workspaces distintos de la misma organización, ¿se factura dos veces?**

Sí. La facturación de Orbit es por asiento y por Workspace, no por persona física a nivel de organización. Un mismo individuo con rol de Gestor de Proyecto en un Workspace y rol de Usuario Estándar en otro Workspace de la misma organización genera el costo de asiento correspondiente a Gestor de Proyecto en el primer Workspace, y ningún costo adicional en el segundo (dado que el Usuario Estándar no tiene costo de asiento), pero estos se gestionan y facturan como entradas independientes, no consolidadas automáticamente en una sola factura por persona.
