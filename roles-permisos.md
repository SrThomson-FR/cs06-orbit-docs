# Roles y Permisos en Orbit

**Documento:** ROL-PERM-007
**Versión:** 5.1
**Última revisión:** Trimestre actual
**Propietario del documento:** Admin de Workspace
**Aplica a:** Gobernanza de acceso de todos los Workspaces
**Documentos relacionados:** `politica-uso-ia.md`, `arquitectura-modulos.md`, `faq-soporte.md`

---

## 1. Los cinco roles de Orbit

Orbit define cinco roles con permisos diferenciados. Todo usuario de un Workspace tiene exactamente un rol asignado a la vez, aunque un usuario puede tener distintos roles en distintos Workspaces si pertenece a más de uno.

El sistema de cinco roles no siempre existió en su forma actual. La versión 1.0 de Orbit contaba únicamente con tres roles (Usuario, Administrador, y un rol combinado de "Gestor" que abarcaba lo que hoy son Gestor de Proyecto y Desarrollador de Automatizaciones). La separación de ese rol combinado en dos roles independientes ocurrió en la versión 3.0 del producto, motivada por la observación de que el 70% de los usuarios con el rol combinado nunca usaban las capacidades de automatización, lo cual generaba una superficie de permisos innecesariamente amplia para la mayoría de los casos de uso reales. El rol de Auditor de Seguridad se introdujo posteriormente, en la versión 4.0, como respuesta directa a requisitos de cumplimiento de clientes Enterprise que necesitaban una función de supervisión separada de la función de administración operativa.

### 1.1 Usuario Estándar

Rol de menor privilegio. Puede crear y gestionar sus propias tareas dentro de Core Workspace, consultar dashboards de Analytics Suite en modo solo lectura (si el módulo está activo), y usar tres de las cinco herramientas de IA: ART, TRW y GIAP (ver `politica-uso-ia.md`, sección 3, para la matriz completa).

No tiene acceso a Automation Engine ni a Integration Hub bajo ninguna circunstancia, ni siquiera en modo de solo lectura.

Dentro de Core Workspace, el Usuario Estándar puede editar libremente las tareas que él mismo creó o que le fueron asignadas como responsable, pero no puede editar tareas creadas por otros usuarios donde no figura como responsable, aunque sí puede comentar en cualquier tarea visible del Workspace al que pertenece. Esta distinción entre "editar" y "comentar" es relevante porque varias automatizaciones predefinidas de Automation Engine (cuando este módulo está activo, aunque el Usuario Estándar no pueda configurarlas) usan los comentarios de tareas como posible trigger, lo cual significa que un Usuario Estándar puede, indirectamente, disparar una automatización sin tener ningún permiso sobre Automation Engine en sí.

Es el único rol que, en planes Starter, puede coexistir en cantidad sin límite contractual adicional: el plan Starter no cobra por número de Usuarios Estándar, a diferencia de los otros cuatro roles que sí tienen un costo incremental por asiento en todos los planes, incluido Starter.

### 1.2 Gestor de Proyecto

Opera Core Workspace de forma completa y es el rol principal de Analytics Suite. Puede generar reportes con el GRA, configurar dashboards y exportar datos. Tiene visibilidad de solo lectura sobre el estado de Automation Engine (puede ver qué automatizaciones están activas, pero no crearlas ni editarlas).

El Gestor de Proyecto es también el rol responsable de aprobar las tareas sugeridas que el Transcriptor de Reuniones del Workspace (TRW) genera automáticamente a partir de reuniones — estas tareas quedan en estado "pendiente de aprobación" hasta que un Gestor de Proyecto las confirma o las descarta.

A diferencia del Usuario Estándar, el Gestor de Proyecto puede editar cualquier tarea dentro de los proyectos donde tiene asignación, independientemente de quién la haya creado o quién figure como responsable actual, lo cual es necesario para su función de reorganización y priorización de trabajo a nivel de proyecto completo, no solo a nivel de tareas individuales propias.

Un caso particular del rol de Gestor de Proyecto es su relación con dashboards compartidos entre múltiples proyectos: si un Workspace tiene varios proyectos activos simultáneamente, un Gestor de Proyecto puede estar asignado a uno, varios, o todos los proyectos, y su acceso a Analytics Suite se filtra automáticamente para mostrar únicamente datos de los proyectos donde tiene asignación, salvo que el Admin de Workspace le otorgue explícitamente la bandera de "vista de Workspace completo", que es una configuración individual por usuario, no una característica automática del rol.

### 1.3 Desarrollador de Automatizaciones

Rol especializado en Automation Engine. Es el único rol, junto con Admin de Workspace, que puede crear y editar automatizaciones, tanto mediante el editor visual como mediante el Motor de Automatización por Lenguaje Natural (MALN).

Tiene acceso de lectura a Core Workspace (para entender qué eventos puede usar como triggers) pero no tiene permisos de edición sobre tareas que no haya creado él mismo, salvo que también tenga asignado el rol de Gestor de Proyecto en ese Workspace específico (los roles no son mutuamente excluyentes entre Workspaces, pero dentro de un mismo Workspace cada usuario tiene un único rol activo).

El Desarrollador de Automatizaciones es el único rol, además del Admin de Workspace, que puede aprobar automatizaciones ajenas en el proceso de doble verificación descrito en `politica-uso-ia.md`, sección 2.3 y `arquitectura-modulos.md`, sección 4.1, con una restricción adicional importante: no puede aprobar una automatización que él mismo creó, incluso si técnicamente tiene el permiso de aprobación — el sistema bloquea la autoaprobación de forma estructural, independientemente de cuántos Desarrolladores de Automatizaciones existan en el Workspace. Si un Workspace tiene un único Desarrollador de Automatizaciones y ningún Admin de Workspace adicional dispuesto a revisar, sus automatizaciones de riesgo medio o alto permanecerán indefinidamente en estado "borrador verificable" hasta que se incorpore una segunda persona con permiso de aprobación.

### 1.4 Admin de Workspace

Rol de máximo privilegio operativo. Configura qué módulos están activos, asigna roles a los demás usuarios, autoriza integraciones del Integration Hub (en conjunto con la revisión obligatoria del Auditor de Seguridad) y tiene acceso completo a las cinco herramientas de IA sin restricciones de límite, salvo el límite operativo de generación de imágenes que comparte categoría con Gestor de Proyecto y Desarrollador de Automatizaciones (200 mensuales, ver `politica-uso-ia.md`, sección 2.5) — aunque cabe aclarar que el Admin de Workspace sí tiene su propio límite ilimitado documentado en la matriz de la política de uso de IA, lo cual hace que esta excepción mencionada no aplique en la práctica al Admin de Workspace, solo a los otros tres roles con acceso al GIAP.

El Admin de Workspace es el único rol que puede desactivar Core Workspace, y solo después de desactivar los tres módulos opcionales según el orden de dependencias descrito en `arquitectura-modulos.md`, sección 2.

Puede existir más de un Admin de Workspace por Workspace, sin límite documentado de cantidad, aunque la práctica recomendada de Orbit (no una restricción técnica) sugiere mantener entre 2 y 4 Admins de Workspace por cuenta para balancear continuidad operativa (evitar que la salida de un único Admin deje al Workspace sin nadie con permisos de configuración) contra superficie de riesgo (cada Admin adicional es una cuenta más con capacidad de modificar la configuración completa del Workspace).

Cuando dos o más Admins de Workspace realizan cambios de configuración simultáneos sobre el mismo módulo (por ejemplo, ambos intentando activar Integration Hub al mismo tiempo desde sesiones distintas), Orbit aplica la regla de "última escritura gana" sin advertencia previa al segundo Admin sobre el cambio del primero, lo cual ha sido documentado como una fuente ocasional de confusión operativa, aunque no constituye un error del sistema.

### 1.5 Auditor de Seguridad

Rol transversal de supervisión, no de operación. No crea tareas, no genera reportes, no construye automatizaciones. Su función es de revisión y control:

- Acceso de solo lectura a los logs de las cinco herramientas de IA (ver `politica-uso-ia.md`, sección 3).
- Aprobación obligatoria de cualquier integración nueva en Integration Hub, en cualquiera de sus cuatro categorías, antes de que pase a estado activo.
- Receptor de las alertas del protocolo de incidente por uso indebido de IA (ver `politica-uso-ia.md`, sección 5).
- Autoridad para suspender temporalmente el acceso de cualquier usuario a cualquier herramienta de IA, incluso por encima del Admin de Workspace, en caso de incidente de seguridad activo.

El Auditor de Seguridad es el único rol que puede existir sin tener asignado ningún módulo operativo — su acceso es de supervisión transversal a los cuatro módulos simultáneamente, independientemente de cuáles estén activos en el Workspace.

A diferencia de los otros cuatro roles, que se asignan típicamente a empleados que forman parte del equipo operativo del Workspace, el rol de Auditor de Seguridad puede asignarse a una persona externa al equipo de trabajo diario (por ejemplo, alguien del equipo central de cumplimiento de la organización que supervisa múltiples Workspaces distintos), lo cual es una de las razones por las que el Auditor de Seguridad no tiene asignación a "proyectos" específicos como sí ocurre con el Gestor de Proyecto: su alcance es siempre el Workspace completo, sin posibilidad de limitarlo a un subconjunto de proyectos.

En Workspaces Starter, donde no existe la función de doble verificación de automatizaciones (ver `arquitectura-modulos.md`, sección 4.1), el rol de Auditor de Seguridad sigue existiendo y sigue teniendo todas sus funciones de supervisión sobre las herramientas de IA, pero pierde la función específica de revisión de automatizaciones de riesgo alto descrita en `politica-uso-ia.md`, sección 2.3, dado que dicha función depende de la existencia del proceso de doble verificación, ausente en ese plan.

---

## 2. Matriz de permisos por módulo

| Acción | Usuario Estándar | Gestor de Proyecto | Desarrollador de Automatizaciones | Admin de Workspace | Auditor de Seguridad |
|---|---|---|---|---|---|
| Crear tareas (Core Workspace) | Sí | Sí | Sí (limitado) | Sí | No |
| Ver dashboards (Analytics Suite) | Solo lectura | Sí | No | Sí | Sí (modo auditoría) |
| Generar reportes (Analytics Suite) | No | Sí | No | Sí | No |
| Crear automatizaciones | No | No | Sí | Sí | No |
| Ver automatizaciones activas | No | Solo lectura | Sí | Sí | Sí (logs) |
| Configurar integraciones | No | No | No | Sí (propone) | Sí (aprueba) |
| Asignar roles a otros usuarios | No | No | No | Sí | No |
| Desactivar módulos | No | No | No | Sí | No |
| Suspender acceso a herramientas de IA | No | No | No | Sí (preventivo) | Sí (por incidente) |

La columna "Crear tareas (Core Workspace)" para Desarrollador de Automatizaciones está marcada como "Sí (limitado)" porque, aunque técnicamente puede crear tareas, el sistema le exige que toda tarea creada por este rol incluya una etiqueta de origen ("creada manualmente" vs "creada por automatización"), una restricción que no aplica a ningún otro rol, introducida específicamente para que el historial de actividad de Core Workspace permita distinguir con claridad qué tareas se originaron de una acción humana directa del Desarrollador de Automatizaciones frente a las que se originaron de una automatización que él mismo configuró previamente.

---

## 3. Función de revisión del Auditor de Seguridad

A diferencia de los otros cuatro roles, el Auditor de Seguridad no "opera" un módulo en el sentido de uso diario, sino que ejerce una función de control que atraviesa los cuatro módulos. Esto incluye:

1. **Revisión periódica de logs de IA:** revisión mensual obligatoria de los registros de uso de las cinco herramientas de IA, con foco especial en GRA y MALN por su mayor nivel de acceso a datos y capacidad de ejecución autónoma respectivamente. Esta revisión mensual tiene una duración estimada documentada de entre 2 y 6 horas dependiendo del volumen de uso del Workspace, y debe completarse dentro de los primeros 10 días hábiles de cada mes para Workspaces Enterprise (plazo contractual), siendo solo una recomendación de buenas prácticas, no una obligación contractual, para Workspaces Business y Starter.
2. **Aprobación de integraciones:** ninguna integración del Integration Hub, en ninguna de sus cuatro categorías, puede pasar de estado "propuesta" a estado "activa" sin aprobación explícita del Auditor de Seguridad, independientemente del plan de suscripción del Workspace. El proceso de aprobación de una integración de categoría CRM o Contabilidad (las dos categorías de mayor revisión, ver `arquitectura-modulos.md`, secciones 5.1 y 5.4) tiene un tiempo estimado documentado de 3 a 5 días hábiles, frente a 1 a 2 días hábiles para las categorías Comunicación y Almacenamiento.
3. **Gestión de incidentes:** recepción y resolución de alertas del protocolo de incidente descrito en `politica-uso-ia.md`, sección 5.

### 3.1 Herramientas de trabajo del Auditor de Seguridad

El Auditor de Seguridad cuenta con una vista dedicada dentro de Orbit, distinta de las vistas operativas de los demás roles, que consolida en una sola pantalla: el historial de incidentes de cumplimiento de IA (ver `politica-uso-ia.md`, sección 5.2), el estado de todas las integraciones activas y pendientes de Integration Hub clasificadas por categoría, y un resumen de automatizaciones de riesgo alto creadas en los últimos 30 días, independientemente de si ya fueron aprobadas por doble verificación o siguen en estado "borrador verificable". Esta vista consolidada no existe para ningún otro rol, ni siquiera para el Admin de Workspace, que debe consultar cada una de estas tres fuentes de información por separado desde sus respectivas secciones del producto.

---

## 4. Cambios de rol y reasignación

Un Admin de Workspace puede reasignar el rol de cualquier usuario en cualquier momento, con dos excepciones:

- No puede reasignarse a sí mismo a un rol distinto de Admin de Workspace si es el único Admin del Workspace (debe existir al menos un Admin de Workspace activo en todo momento).
- No puede modificar el rol del Auditor de Seguridad sin que quede un registro de auditoría visible para cualquier Auditor de Seguridad de otro Workspace de la misma organización, como salvaguarda contra conflictos de interés.

Cuando un usuario cambia de rol, conserva el historial de acciones realizadas bajo su rol anterior (visible en el historial de actividad de Core Workspace), pero pierde inmediatamente los permisos asociados al rol que dejó de tener.

### 4.1 Casos particulares de reasignación

- **De Desarrollador de Automatizaciones a Usuario Estándar:** las automatizaciones que el usuario haya creado previamente no se eliminan ni se desactivan automáticamente; permanecen activas bajo la autoría original, pero el usuario reasignado pierde la capacidad de editarlas. Si esas automatizaciones requieren mantenimiento futuro, debe asumirlo otro Desarrollador de Automatizaciones o el Admin de Workspace.
- **De Gestor de Proyecto a Desarrollador de Automatizaciones:** las tareas pendientes de aprobación del TRW que el usuario tenía asignadas para revisar (ver sección 1.2) se reasignan automáticamente a otro Gestor de Proyecto del mismo proyecto; si no existe otro Gestor de Proyecto en ese proyecto específico, las tareas pendientes quedan sin revisor asignado hasta que el Admin de Workspace designe uno manualmente.
- **A Auditor de Seguridad desde cualquier otro rol:** es el único cambio de rol que requiere, además de la acción del Admin de Workspace, una confirmación adicional del propio usuario aceptando las responsabilidades del rol, dado que el Auditor de Seguridad tiene implicaciones de responsabilidad de cumplimiento que Orbit considera necesario que el usuario reconozca explícitamente antes de asumir el rol.

---

## 5. Reglas de agregación de datos para reportes (referencia cruzada)

La política de uso de IA establece, en su sección 2.2, que el Generador de Reportes Automáticos no puede cruzar datos financieros del Workspace con información de empleados individuales sin un mínimo de 5 registros agregados por categoría. Esta regla nace de la matriz de permisos: dado que el Usuario Estándar no tiene acceso a Analytics Suite más allá de modo lectura, y dado que el Gestor de Proyecto sí puede generar reportes pero no necesariamente tiene autorización de Recursos Humanos para ver datos individuales de compensación, el umbral de 5 registros agregados actúa como salvaguarda automática independiente del rol que solicita el reporte.

El umbral de 5 registros no es configurable por el Admin de Workspace ni por ningún otro rol — es un valor fijo a nivel de plataforma que aplica de forma idéntica a los tres planes de suscripción (Starter, Business, Enterprise), a diferencia de la mayoría de los demás límites operativos documentados en `faq-soporte.md`, que sí varían por plan. La justificación documentada de esta excepción es que se trata de una salvaguarda de privacidad y no de una capacidad comercial diferenciable por nivel de suscripción.

---

## 6. Escalamiento y remediación

Cuando el Auditor de Seguridad suspende el acceso de un usuario a una herramienta de IA por incidente (ver `politica-uso-ia.md`, sección 5), el proceso de restitución de acceso sigue estos pasos:

1. El usuario suspendido recibe notificación con el motivo específico del incidente.
2. Si el incidente corresponde a una violación de las categorías 1, 2 o 3 de datos prohibidos (`politica-uso-ia.md`, sección 4), el Auditor de Seguridad puede restituir el acceso directamente tras confirmar que el usuario comprende la política.
3. Si el incidente corresponde a las categorías 4 o 5 (confidencialidad de terceros o datos de menores), la restitución de acceso requiere aprobación conjunta del Auditor de Seguridad y el Admin de Workspace, sin excepción.
4. En caso de reincidencia del mismo usuario dentro de un periodo de 90 días, el Admin de Workspace puede degradar el rol del usuario (por ejemplo, de Gestor de Proyecto a Usuario Estándar) como medida adicional, más allá de la suspensión de la herramienta específica.

Este proceso de escalamiento es independiente del sistema de soporte técnico estándar — un ticket de soporte regular (ver `faq-soporte.md`) nunca deriva en cambios de rol ni en suspensión de acceso a herramientas de IA.

### 6.1 Diferencia entre suspensión de herramienta y degradación de rol

Es importante no confundir estos dos mecanismos, que operan en capas distintas del sistema de permisos:

- **Suspensión de herramienta:** afecta únicamente a una herramienta de IA específica (por ejemplo, solo el ART) para un usuario específico. El usuario conserva su rol completo y todos sus demás permisos, incluyendo el acceso a las otras cuatro herramientas de IA para las que su rol lo habilita.
- **Degradación de rol:** afecta el conjunto completo de permisos del usuario, no solo el acceso a herramientas de IA. Un Gestor de Proyecto degradado a Usuario Estándar pierde, además de las restricciones específicas de IA que hayan motivado la degradación, el acceso a generar reportes con el GRA, la capacidad de editar tareas ajenas dentro de sus proyectos, y la responsabilidad de aprobar tareas sugeridas del TRW — todo esto incluso si el incidente original que motivó la degradación se relacionaba únicamente con una de las cinco herramientas de IA.

La degradación de rol es, por diseño, una medida más severa y de mayor alcance que la suspensión de herramienta, y por esa razón está reservada exclusivamente a casos de reincidencia dentro del periodo de 90 días, nunca como respuesta a un primer incidente, sin importar la severidad de ese primer incidente según la clasificación de `politica-uso-ia.md`, sección 5.1.
