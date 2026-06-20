# Arquitectura de Módulos de Orbit

**Documento:** ARQ-MOD-011
**Versión:** 4.0
**Última revisión:** Trimestre actual
**Propietario del documento:** Admin de Workspace
**Aplica a:** Configuración técnica de todos los Workspaces
**Documentos relacionados:** `politica-uso-ia.md`, `roles-permisos.md`, `faq-soporte.md`

---

## 1. Visión general de la arquitectura

Orbit está construido sobre un módulo base obligatorio (Core Workspace) del cual se desprenden tres módulos opcionales que pueden activarse de forma independiente entre sí, pero que comparten dependencias técnicas y de permisos. Esta sección documenta la jerarquía completa, las dependencias de activación, y qué rol opera cada módulo según lo establecido en `roles-permisos.md`.

La regla general de activación es: **ningún módulo opcional puede activarse sin que Core Workspace esté activo**, y dentro de los módulos opcionales existen dependencias cruzadas que se detallan a continuación.

La arquitectura de Orbit se diseñó originalmente, en su versión 1.0, como un monolito sin separación modular: todas las capacidades actuales de Analytics Suite, Automation Engine e Integration Hub estaban disponibles para cualquier Workspace sin distinción de plan ni posibilidad de desactivación selectiva. Esta versión inicial generó dos problemas documentados que motivaron la migración a la arquitectura modular actual (versión 4.0):

- **Sobrecarga de interfaz:** Workspaces pequeños con necesidades simples (equivalentes al actual plan Starter) reportaban que el 80% de las funcionalidades visibles en la interfaz nunca se usaban, generando fricción de adopción para nuevos usuarios.
- **Imposibilidad de segmentar permisos por capacidad:** sin separación modular, no era posible otorgar acceso a Analytics Suite sin otorgar también acceso a Automation Engine, lo cual chocaba directamente con la necesidad de tener roles diferenciados como Gestor de Proyecto y Desarrollador de Automatizaciones con responsabilidades distintas (ver `roles-permisos.md`, sección 1).

La migración a arquitectura modular ocurrió en dos fases: primero se separaron Analytics Suite y Automation Engine como módulos independientes (versión 2.0), y posteriormente se introdujo Integration Hub con su ramificación en cuatro categorías (versión 3.0), que a su vez se refinó en la versión 4.0 actual con la introducción de dependencias de "mejora" entre módulos (no obligatorias pero sí funcionalmente relevantes), descritas en la sección 6 de este documento.

---

## 2. Core Workspace (módulo base, obligatorio)

Core Workspace es el módulo fundacional de Orbit. Contiene la gestión de tareas, tableros, calendario compartido y la base de datos de proyectos sobre la cual operan todos los demás módulos.

- **Dependencias:** Ninguna. Es el punto de partida de cualquier Workspace.
- **Roles que lo operan:** Todos los roles tienen algún nivel de acceso a Core Workspace, incluso el Usuario Estándar (acceso de consumo y creación de tareas propias).
- **Herramientas de IA disponibles:** Asistente de Redacción de Tareas (ART), Transcriptor de Reuniones del Workspace (TRW), Generador de Imágenes para Assets de Proyecto (GIAP) — las tres operan parcial o totalmente sobre este módulo (ver `politica-uso-ia.md`, secciones 2.1, 2.4 y 2.5).

### 2.1 Componentes internos de Core Workspace

- **Tableros Kanban y vista de lista:** representación dual de las mismas tareas subyacentes; cambiar de vista no duplica datos, simplemente cambia la presentación. Un Workspace puede tener múltiples tableros, cada uno asociado a un proyecto, pero todos comparten el mismo espacio de etiquetas y prioridades a nivel de Workspace.
- **Calendario compartido del Workspace:** sincroniza fechas de vencimiento de tareas y reuniones programadas. Es el componente con el que se integra directamente el TRW (Transcriptor de Reuniones), dado que necesita acceso a qué reuniones están programadas para ofrecer la opción de transcripción.
- **Sistema de etiquetas y prioridades:** las etiquetas son de texto libre definidas por cualquier usuario con permiso de creación de tareas, mientras que las prioridades son un conjunto cerrado de cuatro niveles (Baja, Media, Alta, Crítica) que no puede ampliarse ni siquiera por el Admin de Workspace, dado que varias automatizaciones predefinidas de Automation Engine dependen de esta estructura fija de cuatro niveles.
- **Historial de actividad:** registro inmutable, no editable, de cada cambio realizado sobre cualquier tarea del Workspace (creación, edición, cambio de estado, eliminación, asignación de responsable). Este historial es la fuente de datos que usa el Auditor de Seguridad para sus revisiones de cumplimiento, y también es la fuente que consulta el ART en su modo expansión para sugerir subtareas basadas en patrones históricos del Workspace (ver `politica-uso-ia.md`, sección 2.1).

No es posible desactivar Core Workspace mientras existan módulos opcionales activos: desactivarlo primero requiere desactivar Automation Engine, Analytics Suite e Integration Hub, en ese orden o en cualquier orden, pero todos antes que Core Workspace. En la práctica, desactivar Core Workspace equivale a archivar el Workspace completo, dado que ningún otro módulo puede funcionar de forma aislada sin él — por esta razón, la acción de "desactivar Core Workspace" en la interfaz de Orbit está etiquetada como "Archivar Workspace" y no aparece como una opción independiente de configuración de módulos.

---

## 3. Analytics Suite (módulo opcional)

Analytics Suite añade tableros de métricas, reportes históricos y proyecciones sobre los datos generados en Core Workspace.

- **Dependencias:** Requiere Core Workspace activo. No tiene dependencia obligatoria con Automation Engine, pero si Automation Engine está activo simultáneamente, Analytics Suite gana la capacidad adicional de generar reportes sobre el desempeño de automatizaciones (esta combinación se documenta también en `politica-uso-ia.md`, sección 2.2, como caso especial del Generador de Reportes Automáticos).
- **Roles que lo operan:** Gestor de Proyecto es el rol principal de operación. Admin de Workspace tiene acceso completo de configuración. Usuario Estándar tiene acceso de solo lectura a los dashboards, pero no puede generar reportes nuevos.
- **Herramientas de IA disponibles:** Generador de Reportes Automáticos (GRA), con restricción de rol mínimo Gestor de Proyecto (ver `politica-uso-ia.md`, sección 2.2). También tiene disponible el Generador de Imágenes (GIAP) para ilustrar dashboards.

### 3.1 Componentes internos de Analytics Suite

- **Dashboards configurables:** cada dashboard se compone de "widgets" individuales (gráficos de barra, líneas de tendencia, tablas resumen, indicadores numéricos simples) que el Gestor de Proyecto o el Admin de Workspace pueden añadir, reorganizar o eliminar. Un Workspace Business puede tener hasta 15 dashboards distintos; un Workspace Enterprise no tiene límite documentado de dashboards, aunque sí un límite práctico de rendimiento cercano a los 50 dashboards simultáneos antes de que el tiempo de carga se degrade de forma perceptible.
- **Exportación de reportes:** los reportes generados, ya sea manualmente o vía GRA, pueden exportarse en formato editable. La exportación conserva los datos numéricos subyacentes, no solo una imagen estática del dashboard, lo cual permite que quien recibe el reporte exportado pueda reconstruir o ajustar visualizaciones si tiene acceso a una herramienta externa compatible.
- **Comparativas entre periodos:** comparación automática entre el trimestre actual y el anterior, o el año actual contra el anterior, calculando variación porcentual y marcando visualmente las métricas con una variación superior al umbral configurado.
- **Alertas de desviación:** el Admin de Workspace configura, por métrica individual, un umbral de variación porcentual que dispara una alerta visible en el dashboard correspondiente. Por ejemplo, si el umbral configurado para "tareas completadas por semana" es del 20%, una caída del 25% respecto a la semana anterior generará una alerta visual, mientras que una caída del 15% no la generará. Estas alertas son puramente informativas dentro de Analytics Suite — no generan notificaciones automáticas fuera del dashboard a menos que exista una automatización específica de Automation Engine configurada para reaccionar a ellas, lo cual requiere que ambos módulos estén activos simultáneamente.

### 3.2 Relación entre Analytics Suite y el límite de agregación de datos

Como se detalla en `roles-permisos.md`, sección 5, cualquier reporte generado por el GRA que cruce datos financieros con información de empleados individuales debe respetar un mínimo de 5 registros agregados por categoría. Este umbral se aplica también, aunque de forma menos estricta, a los dashboards configurados manualmente: Analytics Suite muestra una advertencia visual (no un bloqueo) cuando un widget configurado manualmente expondría datos de menos de 5 registros agregados, dejando la decisión final de continuar o no a criterio del Gestor de Proyecto o Admin de Workspace que configura el widget, a diferencia del GRA donde el umbral sí es un bloqueo duro sin posibilidad de anularlo manualmente.

---

## 4. Automation Engine (módulo opcional)

Automation Engine permite crear reglas de automatización entre eventos de Core Workspace (y, si están activos, de Integration Hub) sin necesidad de programación tradicional.

- **Dependencias:** Requiere Core Workspace activo. No depende de Analytics Suite ni de Integration Hub para activarse, pero su utilidad se amplía significativamente si Integration Hub está activo, ya que permite automatizar acciones hacia sistemas externos.
- **Roles que lo operan:** Desarrollador de Automatizaciones es el único rol con permiso de creación y edición de automatizaciones. Admin de Workspace puede crear, editar y además aprobar automatizaciones que requieran doble verificación. Gestor de Proyecto puede ver el estado de las automatizaciones activas pero no modificarlas.
- **Herramientas de IA disponibles:** Motor de Automatización por Lenguaje Natural (MALN), restringido a Desarrollador de Automatizaciones y Admin de Workspace (ver `politica-uso-ia.md`, sección 2.3).

### 4.1 Componentes internos de Automation Engine

- **Editor visual de triggers y acciones:** alternativa no basada en IA al MALN. Permite construir automatizaciones mediante una interfaz de bloques conectables, donde cada bloque representa un trigger (evento que inicia la automatización) o una acción (resultado que se ejecuta). A diferencia del MALN, las automatizaciones creadas con el editor visual no pasan por el proceso de doble verificación de forma obligatoria — solo lo requieren si su nivel de riesgo calculado (ver sección 4.2) es "alto", el mismo sistema de clasificación que usa el MALN.
- **Registro de ejecuciones:** cada vez que una automatización activa se dispara, queda un registro con timestamp, trigger que la activó, y resultado de la acción (éxito, fallo, fallo parcial). Este registro es la base del log de auditoría que el Auditor de Seguridad revisa mensualmente.
- **Límite de automatizaciones activas simultáneas:** varía según plan, ver `faq-soporte.md`, sección 3, para el detalle completo (5 en Starter, 50 en Business, ilimitadas en Enterprise).
- **Sistema de "doble verificación":** obligatorio para automatizaciones creadas vía MALN en planes Business y Enterprise, opcional (activable manualmente por el Admin de Workspace) para automatizaciones creadas con el editor visual que el sistema clasifique como riesgo alto. No existe en plan Starter bajo ninguna modalidad.

### 4.2 Clasificación de riesgo de automatizaciones

Tanto las automatizaciones creadas vía MALN como las creadas vía editor visual reciben una clasificación automática de riesgo (bajo, medio, alto) descrita con detalle en `politica-uso-ia.md`, sección 2.3. Esta clasificación no es estática: si una automatización existente se edita posteriormente (por ejemplo, se le añade una acción nueva que antes no tenía), Orbit recalcula su nivel de riesgo en el momento de guardar la edición, y si el nuevo nivel de riesgo es superior al original, la automatización vuelve a estado "borrador verificable" aunque ya estuviera activa previamente, requiriendo una nueva ronda de doble verificación antes de reactivarse con los cambios aplicados.

### 4.3 Relación con Integration Hub

Cuando Integration Hub está activo junto con Automation Engine, las automatizaciones ganan acceso a un conjunto adicional de acciones posibles: enviar notificaciones a sistemas de Comunicación externos, crear registros en sistemas de CRM externos, archivar documentos en sistemas de Almacenamiento externos, o generar entradas en sistemas de Contabilidad externos, dependiendo de qué categorías de Integration Hub estén activas en el Workspace (ver sección 5 de este documento para el detalle de cada categoría). Toda automatización que utilice una de estas acciones externas se clasifica automáticamente como riesgo alto, sin excepción, independientemente de cuán simple parezca la acción en sí misma.

**Advertencia de gobernanza:** las automatizaciones de Automation Engine son la única funcionalidad de Orbit que ejecuta acciones de forma autónoma y persistente sin intervención humana directa en cada ejecución individual. Por esta razón concentra el mayor número de controles cruzados con el Auditor de Seguridad de los cuatro módulos.

---

## 5. Integration Hub (módulo opcional, ramificado)

Integration Hub conecta Orbit con sistemas externos. A diferencia de los otros dos módulos opcionales, no es un bloque único sino que se ramifica en cuatro categorías de integración, cada una activable de forma independiente.

- **Dependencias:** Requiere Core Workspace activo. No depende de Analytics Suite ni de Automation Engine para activarse, pero las integraciones de tipo Comunicación se vuelven significativamente más útiles si Automation Engine está activo (permite, por ejemplo, automatizar notificaciones salientes hacia los sistemas conectados).
- **Roles que lo operan:** Admin de Workspace configura y autoriza cada integración individual. Auditor de Seguridad debe revisar y aprobar cualquier integración antes de que quede operativa — ninguna integración puede pasar a estado activo sin esta revisión, sin excepción de plan.
- **Herramientas de IA disponibles:** Ninguna herramienta de IA opera directamente sobre Integration Hub, pero el módulo es el único canal autorizado por el cual el Motor de Automatización por Lenguaje Natural (MALN) puede enviar datos a destinos externos (ver `politica-uso-ia.md`, sección 2.3, restricción de datos).

### 5.1 Categoría CRM

Conecta Orbit con sistemas de gestión de relaciones con clientes externos. Es la categoría con mayor exigencia de revisión por parte del Auditor de Seguridad debido al volumen de datos de clientes que circula a través de ella. El proceso de revisión de una integración CRM incluye, de forma adicional a la revisión estándar de cualquier integración, una verificación específica de que los campos de datos sincronizados no incluyan ninguna de las cinco categorías de datos prohibidas listadas en `politica-uso-ia.md`, sección 4, dado que un CRM externo típicamente almacena información de contacto que podría solaparse con datos personales identificables.

Una integración CRM activa permite, entre otras capacidades, sincronizar el estado de tareas de Core Workspace relacionadas con un cliente específico hacia el registro de ese cliente en el sistema CRM externo, de forma que el equipo de ventas o atención al cliente que usa el CRM externo pueda ver el progreso del proyecto sin necesidad de tener una cuenta de Orbit.

### 5.2 Categoría Comunicación

Conecta Orbit con plataformas de mensajería y notificaciones de equipo. Es la categoría más usada en combinación con Automation Engine, ya que permite que las reglas de automatización generen notificaciones salientes automáticas.

A diferencia de la categoría CRM, la revisión de seguridad de una integración de Comunicación se centra menos en datos sensibles (las notificaciones suelen ser metadatos de tareas, no contenido completo) y más en el volumen y frecuencia de mensajes salientes, dado que existe un riesgo documentado de que una automatización mal configurada genere un volumen excesivo de notificaciones hacia el sistema externo conectado, lo cual puede resultar en throttling o suspensión temporal por parte del proveedor de comunicación externo.

### 5.3 Categoría Almacenamiento

Conecta Orbit con sistemas externos de almacenamiento de archivos, permitiendo adjuntar documentos a tareas de Core Workspace sin duplicar el archivo dentro de Orbit. Esta categoría tiene la particularidad de que Orbit nunca almacena una copia del archivo en sus propios servidores — únicamente almacena una referencia (enlace) al archivo en el sistema externo, lo cual significa que el límite de almacenamiento del plan (ver `faq-soporte.md`, sección 2) no se ve afectado por la cantidad de archivos adjuntados a través de esta integración, a diferencia de las imágenes generadas por el GIAP que sí consumen almacenamiento de Orbit una vez guardadas.

### 5.4 Categoría Contabilidad

Conecta Orbit con sistemas financieros externos. Junto con la categoría CRM, requiere el nivel más alto de revisión de seguridad, y es la única categoría de integración que el plan Starter no tiene disponible bajo ninguna circunstancia (ver `faq-soporte.md`, sección 3). La razón documentada de esta restricción de plan es que la categoría Contabilidad es la única de las cuatro que permite la creación automática de registros financieros (no solo lectura o notificación), lo cual Orbit considera una capacidad de riesgo suficientemente alto como para reservarla a planes con acceso garantizado a doble verificación de automatizaciones (Business y Enterprise).

---

## 6. Tabla resumen de dependencias entre módulos

| Módulo | Requiere | Mejora si coexiste con | Rol operador principal |
|---|---|---|---|
| Core Workspace | Ninguno | — | Todos los roles |
| Analytics Suite | Core Workspace | Automation Engine | Gestor de Proyecto |
| Automation Engine | Core Workspace | Integration Hub | Desarrollador de Automatizaciones |
| Integration Hub (CRM) | Core Workspace | Automation Engine | Admin de Workspace |
| Integration Hub (Comunicación) | Core Workspace | Automation Engine | Admin de Workspace |
| Integration Hub (Almacenamiento) | Core Workspace | — | Admin de Workspace |
| Integration Hub (Contabilidad) | Core Workspace | — | Admin de Workspace |

Esta tabla debe leerse junto con la matriz de permisos de `roles-permisos.md`, sección 2, que detalla qué acciones específicas puede ejecutar cada rol dentro de cada módulo, más allá de quién es el "operador principal".

### 6.1 Orden recomendado de activación para un Workspace nuevo

Aunque técnicamente los tres módulos opcionales pueden activarse en cualquier orden una vez que Core Workspace está activo, la documentación de incorporación de Orbit recomienda el siguiente orden para Workspaces Business y Enterprise que planean usar los tres módulos:

1. **Core Workspace** (obligatorio, automático al crear el Workspace).
2. **Analytics Suite**, para empezar a acumular historial de métricas desde el primer día, dado que las comparativas entre periodos pierden utilidad si se activan tardíamente y no hay suficiente historial previo.
3. **Automation Engine**, una vez que el equipo ya tiene un volumen de tareas suficiente en Core Workspace como para que valga la pena automatizar patrones repetitivos identificables.
4. **Integration Hub**, en último lugar, dado que su proceso de aprobación por el Auditor de Seguridad suele ser el más largo de los tres, y conviene que el Workspace ya esté operando con normalidad antes de introducir conexiones a sistemas externos.

Este orden es una recomendación operativa, no una restricción técnica del sistema: un Admin de Workspace puede activar Integration Hub el primer día si así lo necesita, sin que el sistema lo impida.
