# Política de Uso de Inteligencia Artificial en Orbit

**Documento:** POL-IA-004
**Versión:** 3.2
**Última revisión:** Trimestre actual
**Propietario del documento:** Auditor de Seguridad
**Aplica a:** Todos los roles con acceso a un Workspace de Orbit
**Documentos relacionados:** `arquitectura-modulos.md`, `roles-permisos.md`, `faq-soporte.md`

---

## 1. Propósito y alcance

Orbit integra cinco herramientas de inteligencia artificial directamente en el flujo de trabajo del producto. Esta política define qué herramientas puede usar cada rol, bajo qué condiciones, y qué tipos de datos quedan explícitamente prohibidos de ingresar en cualquiera de ellas, independientemente del rol del usuario.

Esta política aplica a todos los Workspaces activos, sin importar el plan de suscripción contratado (ver `faq-soporte.md` para diferencias de disponibilidad de IA por plan). El incumplimiento de esta política puede derivar en suspensión temporal de acceso a herramientas de IA, revisión por parte del Auditor de Seguridad, y en casos de exposición de datos sensibles, notificación obligatoria al Admin de Workspace dentro de las 24 horas siguientes al incidente detectado.

Esta política no es estática. Se revisa trimestralmente por el Auditor de Seguridad en conjunto con el Admin de Workspace de cada cuenta Enterprise, y semestralmente para cuentas Business y Starter. Las revisiones trimestrales han generado, históricamente, los siguientes cambios relevantes:

- **Versión 1.0 → 2.0:** se introdujo el concepto de "categorías de datos prohibidas" (sección 4 de este documento), que originalmente no existía como lista cerrada sino como criterio discrecional del Auditor de Seguridad. La ambigüedad de la versión 1.0 generó inconsistencias entre Workspaces distintos de la misma organización, lo cual motivó la formalización.
- **Versión 2.0 → 2.5:** se añadió la restricción de "doble verificación" para automatizaciones creadas vía MALN (ver sección 2.3), tras un incidente donde una automatización mal configurada generada por lenguaje natural eliminó en cascada 340 tareas de un Workspace Business antes de ser detectada.
- **Versión 2.5 → 3.0:** se separó el protocolo de incidente (ahora sección 5) del cuerpo principal de restricciones, para que pudiera evolucionar de forma independiente sin requerir una nueva versión completa de la política cada vez que cambiaran los tiempos de respuesta.
- **Versión 3.0 → 3.2 (versión actual):** se añadió el modo de retención cero como capacidad exclusiva de plan Enterprise (ver sección 2.1) y se ajustaron los límites operativos del Generador de Imágenes para Assets de Proyecto, que en la versión 3.0 eran de 30/100/ilimitado y pasaron a 50/200/ilimitado tras retroalimentación de usuarios Business que reportaban alcanzar el límite mensual antes del día 20.

---

## 2. Las cinco herramientas de IA de Orbit

### 2.1 Asistente de Redacción de Tareas (ART)

El Asistente de Redacción de Tareas genera, reformula y estructura descripciones de tareas dentro del módulo Core Workspace a partir de instrucciones en lenguaje natural. Por ejemplo, un Gestor de Proyecto puede escribir "necesito una tarea para revisar el contrato con el proveedor antes del cierre de mes" y el ART produce una tarea estructurada con título, descripción, fecha sugerida y etiquetas.

El ART no se limita a la generación inicial: también ofrece tres modos de reformulación una vez que la tarea existe:

- **Modo expansión:** toma una tarea con descripción mínima ("revisar contrato") y la expande con subtareas sugeridas basadas en el historial de tareas similares dentro del mismo Workspace.
- **Modo resumen:** toma una tarea con descripción extensa (por ejemplo, copiada de un correo largo) y la reduce a los elementos accionables, preservando fechas y nombres propios mencionados.
- **Modo tono:** ajusta el tono de la descripción entre "interno" (lenguaje directo, abreviaturas de equipo permitidas) y "cara a cliente" (lenguaje formal, sin jerga interna), relevante cuando una tarea de Core Workspace se comparte externamente a través de una integración de tipo Comunicación del Integration Hub.

- **Rol mínimo requerido:** Usuario Estándar
- **Módulo donde opera:** Core Workspace exclusivamente
- **Restricción de datos:** No se debe ingresar información de contratos con cláusulas de confidencialidad de terceros, números de cuenta bancaria, ni datos personales identificables de clientes externos (nombres completos, direcciones, números de identificación).
- **Nivel de retención:** Las entradas de texto al ART se retienen 30 días para mejora del modelo, salvo que el Workspace tenga activado el modo de retención cero (disponible solo en plan Enterprise, ver `faq-soporte.md`, sección 4). Durante esos 30 días, el texto no es accesible para ningún usuario del Workspace, incluyendo el Admin de Workspace; únicamente es procesado de forma agregada y anonimizada por el equipo de mejora de producto.
- **Caso de uso documentado:** en Workspaces Enterprise con más de 200 usuarios activos, el ART en modo expansión ha mostrado una tasa de adopción de subtareas sugeridas cercana al 60%, frente a un 35% en Workspaces Business de menos de 50 usuarios, posiblemente debido a que el historial de tareas similares es más rico cuanto mayor es el volumen de uso acumulado del Workspace.

### 2.2 Generador de Reportes Automáticos (GRA)

El Generador de Reportes Automáticos consulta datos del módulo Analytics Suite y produce resúmenes ejecutivos en lenguaje natural, gráficos comentados y comparativas entre periodos. Es la herramienta de IA con mayor nivel de acceso a datos agregados del Workspace, razón por la cual su uso está restringido.

- **Rol mínimo requerido:** Gestor de Proyecto (el Usuario Estándar no tiene acceso, incluso si Analytics Suite está activado en el Workspace)
- **Módulo donde opera:** Analytics Suite (requiere que Analytics Suite esté activo; ver dependencias en `arquitectura-modulos.md`, sección 3)
- **Restricción de datos:** No se debe solicitar al GRA que cruce datos financieros del Workspace con información de empleados individuales sin agregación previa (mínimo 5 registros agregados por categoría, política heredada de la matriz de permisos descrita en `roles-permisos.md`, sección 5).
- **Caso especial:** Si el Workspace tiene Automation Engine activo además de Analytics Suite, el GRA puede generar reportes sobre el desempeño de automatizaciones — esta combinación requiere aprobación explícita del Admin de Workspace la primera vez que se usa, registrada en el log de auditoría.

El GRA produce tres tipos de salida, cada uno con su propio nivel de detalle y su propia exposición de riesgo:

1. **Reporte ejecutivo:** un resumen de una página con las métricas más relevantes del periodo, redactado en lenguaje natural para audiencias no técnicas. Es el único tipo de salida del GRA que un Gestor de Proyecto puede compartir externamente sin aprobación adicional, siempre que no contenga datos cubiertos por las categorías prohibidas de la sección 4.
2. **Comparativa histórica:** contrasta el periodo actual contra uno o más periodos anteriores, identificando desviaciones superiores al umbral configurado por el Admin de Workspace en Analytics Suite. Este tipo de reporte sí requiere revisión antes de compartirse fuera del Workspace, dado que puede exponer tendencias de desempeño interno.
3. **Proyección:** extrapola tendencias futuras basadas en datos históricos. Es la salida con menor confiabilidad declarada por el propio sistema (el GRA marca automáticamente las proyecciones con un nivel de confianza, y nunca presenta una proyección como un hecho cerrado), y es la única de las tres que el Auditor de Seguridad recomienda no usar como base única para decisiones de asignación de presupuesto.

### 2.3 Motor de Automatización por Lenguaje Natural (MALN)

Permite a los usuarios del módulo Automation Engine describir una automatización en lenguaje natural (por ejemplo, "cuando una tarea se marque como completada en el tablero de Marketing, notifica al canal de Slack del equipo y actualiza el reporte semanal") y el MALN la traduce a una secuencia de triggers y acciones ejecutables.

- **Rol mínimo requerido:** Desarrollador de Automatizaciones
- **Módulo donde opera:** Automation Engine exclusivamente (requiere Core Workspace activo como prerequisito, ver `arquitectura-modulos.md`)
- **Restricción de datos:** El MALN no debe configurarse para enviar datos del Workspace a webhooks o endpoints externos no registrados previamente en el Integration Hub. Cualquier automatización que intente exportar datos a un destino no auditado será bloqueada automáticamente y generará una alerta al Auditor de Seguridad.
- **Nota de gobernanza:** A diferencia de las otras cuatro herramientas, las automatizaciones generadas por el MALN persisten y se ejecutan de forma autónoma. Por esta razón, toda automatización creada con el MALN debe ser revisada manualmente por un segundo Desarrollador de Automatizaciones (regla de "doble verificación") antes de pasar a estado activo, salvo en Workspaces de plan Starter, donde esta función no está disponible.

El proceso de doble verificación funciona de la siguiente manera: cuando un Desarrollador de Automatizaciones genera una automatización con el MALN, esta queda en estado "borrador verificable" y el sistema notifica a todos los demás Desarrolladores de Automatizaciones del Workspace. Cualquiera de ellos (excepto el autor original) puede aprobarla, lo cual la mueve a estado "activa". Si después de 72 horas ninguna segunda persona la ha revisado, la automatización permanece en estado "borrador verificable" indefinidamente — no se activa automáticamente por vencimiento de plazo, ni se elimina. El Admin de Workspace puede, alternativamente, aprobar directamente una automatización en estado "borrador verificable" sin necesidad de que sea un segundo Desarrollador de Automatizaciones, dado que el rol de Admin de Workspace incluye los permisos de Desarrollador de Automatizaciones más los suyos propios.

Existen tres categorías de automatizaciones según su nivel de riesgo, una clasificación que el propio MALN asigna automáticamente al generar la automatización:

- **Riesgo bajo:** automatizaciones que solo leen y notifican (por ejemplo, "notifícame cuando una tarea cambie de estado"), sin modificar datos ni ejecutar acciones hacia Integration Hub. Estas igual requieren doble verificación en planes Business y Enterprise, pero su revisión suele ser más rápida.
- **Riesgo medio:** automatizaciones que modifican datos dentro de Core Workspace o Analytics Suite (por ejemplo, "cuando se cree una tarea sin etiqueta, asígnale la etiqueta 'sin clasificar' automáticamente").
- **Riesgo alto:** automatizaciones que interactúan con Integration Hub, especialmente las que envían datos hacia fuera del Workspace. Estas reciben una alerta adicional al Auditor de Seguridad en el momento de su creación, independientemente de si ya fueron aprobadas por doble verificación — el Auditor de Seguridad tiene visibilidad de todas las automatizaciones de riesgo alto desde su creación, no solo desde su activación.

### 2.4 Transcriptor de Reuniones del Workspace (TRW)

El TRW se integra con el calendario del Workspace para transcribir y resumir reuniones grabadas, generando automáticamente tareas sugeridas en Core Workspace a partir de los compromisos verbales detectados en la conversación.

- **Rol mínimo requerido:** Usuario Estándar (con consentimiento expreso de todos los participantes de la reunión, requisito no técnico sino contractual)
- **Módulo donde opera:** Core Workspace (las tareas sugeridas se crean ahí, aunque el TRW en sí es una capacidad transversal)
- **Restricción de datos:** Prohibido transcribir reuniones donde se discutan evaluaciones de desempeño individual de empleados, negociaciones salariales, o procesos disciplinarios. Estas categorías de reunión deben excluirse manualmente del calendario sincronizado con Orbit.
- **Particularidad:** El TRW es la única de las cinco herramientas que puede activarse sin que el Workspace tenga Analytics Suite ni Automation Engine instalados — funciona sobre Core Workspace de forma aislada.

El TRW distingue tres niveles de "compromiso verbal" detectado durante una transcripción, y solo el primero de los tres genera automáticamente una tarea sugerida:

1. **Compromiso explícito:** frases donde una persona identificada asume una acción concreta con plazo ("yo me encargo de enviar el reporte el viernes"). Genera tarea sugerida con la persona como responsable propuesto y la fecha mencionada como fecha sugerida.
2. **Compromiso implícito:** frases donde se sugiere una acción sin que quede claro quién la asume ("habría que revisar eso antes de la próxima reunión"). El TRW las marca en el resumen de la reunión pero no genera tarea automática; queda a discreción del Gestor de Proyecto crear la tarea manualmente si lo considera necesario.
3. **Mención sin compromiso:** referencias a temas o proyectos sin que se proponga ninguna acción. No genera ningún artefacto en Core Workspace, solo aparece en el resumen textual de la reunión como contexto.

El consentimiento de los participantes no es una casilla única: Orbit requiere que cada participante de la reunión confirme individualmente, al unirse a la llamada, si autoriza o no la transcripción. Si al menos un participante no otorga consentimiento, el TRW no se activa para esa sesión completa — no existe la opción de transcribir parcialmente excluyendo a quien no dio consentimiento, dado que técnicamente no es posible separar las intervenciones de audio de una sola grabación compartida.

### 2.5 Generador de Imágenes para Assets de Proyecto (GIAP)

Produce imágenes (iconos de tablero, portadas de proyecto, diagramas ilustrativos simples) a partir de descripciones de texto, para uso dentro de la interfaz de Core Workspace y Analytics Suite.

- **Rol mínimo requerido:** Usuario Estándar
- **Módulo donde opera:** Core Workspace y Analytics Suite
- **Restricción de datos:** No debe utilizarse para generar imágenes que representen personas reales identificables, logotipos de terceros sin autorización, ni contenido que infrinja derechos de autor de marcas registradas.
- **Límite operativo:** 50 generaciones mensuales por Usuario Estándar, 200 para Gestor de Proyecto, ilimitado para Admin de Workspace. Este límite es independiente del límite de almacenamiento del plan (ver `faq-soporte.md`, sección 2).

El límite mensual del GIAP se reinicia el primer día de cada mes calendario, no de forma rotativa por los últimos 30 días, lo cual significa que un Usuario Estándar que use sus 50 generaciones el día 28 del mes tendrá nuevamente 50 disponibles el día 1 del mes siguiente, en lugar de tener que esperar 30 días desde su última generación. Las generaciones no usadas no se acumulan al mes siguiente bajo ninguna circunstancia ni en ningún plan.

El Desarrollador de Automatizaciones, pese a no estar mencionado explícitamente como "rol principal" del GIAP, tiene el mismo límite de 200 generaciones mensuales que el Gestor de Proyecto, dado que la matriz de permisos de `politica-uso-ia.md` sección 3 le otorga acceso "Sí" sin calificación adicional, lo cual por defecto en la categorización de límites operativos de Orbit equivale al nivel "Gestor de Proyecto y superiores", salvo el Admin de Workspace que tiene nivel ilimitado propio.

---

## 3. Matriz resumen de acceso a herramientas de IA por rol

| Herramienta | Usuario Estándar | Gestor de Proyecto | Desarrollador de Automatizaciones | Admin de Workspace | Auditor de Seguridad |
|---|---|---|---|---|---|
| ART (Redacción de Tareas) | Sí | Sí | Sí | Sí | Solo lectura |
| GRA (Reportes Automáticos) | No | Sí | Sí | Sí | Sí (modo auditoría) |
| MALN (Automatización NL) | No | No | Sí | Sí | Solo lectura de logs |
| TRW (Transcriptor) | Sí | Sí | Sí | Sí | Solo lectura |
| GIAP (Generador Imágenes) | Sí | Sí | Sí | Sí | No aplica |

El Auditor de Seguridad tiene una relación particular con estas herramientas: no las usa para producir contenido, sino que tiene acceso de solo lectura a los logs de uso de las cinco, como parte de su función de revisión definida en `roles-permisos.md`, sección 3.

Es importante notar que "Sí (modo auditoría)" en la fila del GRA para el Auditor de Seguridad no equivale a poder generar reportes nuevos: significa que el Auditor de Seguridad puede ver el historial completo de reportes generados por otros usuarios, incluyendo los parámetros de consulta usados y si se respetó el umbral de agregación de 5 registros mínimo descrito en `roles-permisos.md`, sección 5. El Auditor de Seguridad no puede iniciar una nueva generación de reporte desde su propia cuenta.

---

## 4. Categorías de datos prohibidas (aplican a las cinco herramientas sin excepción)

Independientemente del rol o del módulo, ninguna herramienta de IA de Orbit debe recibir como entrada:

1. Números de tarjetas de crédito o cuentas bancarias completas.
2. Credenciales de acceso (contraseñas, llaves API, tokens de autenticación) de Orbit o de sistemas integrados a través del Integration Hub.
3. Datos de salud o información médica de empleados o clientes.
4. Información cubierta por acuerdos de confidencialidad (NDA) con terceros, salvo autorización expresa y documentada.
5. Datos de menores de edad, salvo en Workspaces con configuración especial aprobada por el Admin de Workspace y registrada ante el Auditor de Seguridad.

Cada una de estas cinco categorías tiene un mecanismo de detección distinto dentro de Orbit:

- Las categorías 1 y 2 (datos financieros y credenciales) se detectan mediante un sistema de coincidencia de patrones que se ejecuta sobre cada entrada de texto antes de que llegue a cualquiera de las cinco herramientas de IA. La detección es preventiva: si el sistema identifica un patrón compatible con un número de tarjeta o una credencial, la entrada se bloquea antes de procesarse, y el usuario recibe un mensaje de advertencia en lugar de una respuesta de la herramienta de IA.
- Las categorías 3, 4 y 5 (salud, NDA, menores de edad) no tienen un patrón detectable de forma automática con la misma fiabilidad, por lo que su cumplimiento depende principalmente de revisión posterior por parte del Auditor de Seguridad durante la auditoría mensual de logs (ver `roles-permisos.md`, sección 3), complementada por un sistema de palabras clave de baja confianza que genera alertas de revisión prioritaria pero no bloqueos automáticos.

La violación de cualquiera de estas cinco categorías, detectada por el sistema de monitoreo automático o reportada manualmente, activa el protocolo de incidente descrito en la sección 5.

### 4.1 Excepciones documentadas

Existen tres excepciones formalmente reconocidas a las categorías anteriores, todas ellas requieren aprobación explícita y documentada antes de que la excepción entre en vigor:

- **Excepción de investigación de cumplimiento:** el Auditor de Seguridad puede ingresar fragmentos de las categorías 1 o 2 (nunca completos, siempre parcialmente enmascarados) en el ART exclusivamente con el propósito de redactar comunicaciones internas sobre un incidente de seguridad ya identificado, nunca para procesar la información original.
- **Excepción de Workspaces con menores autorizados:** organizaciones educativas o de tutoría que gestionan programas con participantes menores de edad pueden solicitar la excepción de categoría 5, sujeta a una revisión de cumplimiento adicional que no está cubierta por el proceso estándar de aprobación de integraciones del Integration Hub, sino por un proceso separado gestionado directamente por el equipo de cumplimiento de Orbit a nivel de proveedor, no a nivel de Workspace individual.
- **Excepción de NDA con autorización del firmante tercero:** si el tercero cubierto por el acuerdo de confidencialidad (categoría 4) otorga autorización expresa y por escrito para que su información se procese mediante una herramienta de IA de Orbit, dicha autorización debe almacenarse fuera de Orbit (no existe un campo dedicado para esto dentro del producto) y debe estar disponible para el Auditor de Seguridad ante cualquier solicitud de revisión.

---

## 5. Protocolo de incidente por uso indebido

Cuando se detecta una violación de esta política:

1. La herramienta de IA involucrada se suspende automáticamente para el usuario que generó el incidente (no para todo el Workspace).
2. El Auditor de Seguridad recibe una alerta con el log completo de la interacción dentro de los 60 minutos siguientes.
3. El Admin de Workspace es notificado dentro de 24 horas si el incidente involucra las categorías 1, 2 o 3 de la sección 4. Para las categorías 4 y 5, la notificación es inmediata.
4. La suspensión se levanta únicamente tras revisión del Auditor de Seguridad, quien puede solicitar capacitación adicional al usuario antes de restaurar el acceso (proceso descrito en `roles-permisos.md`, sección 6, "Escalamiento y remediación").

Este protocolo es independiente del proceso de soporte técnico estándar descrito en `faq-soporte.md` — un incidente de política de IA nunca se gestiona como ticket de soporte regular.

### 5.1 Niveles de severidad del incidente

No todos los incidentes se tratan con la misma urgencia. Orbit clasifica los incidentes de uso indebido en tres niveles:

- **Severidad baja:** entradas que coinciden parcialmente con un patrón prohibido pero que el sistema de detección marca con confianza menor al 70% (por ejemplo, una secuencia numérica que podría ser un número de cuenta pero también podría ser un código de producto interno). Genera registro en el log pero no suspende automáticamente la herramienta; el Auditor de Seguridad la revisa en el ciclo mensual estándar.
- **Severidad media:** coincidencias con confianza entre 70% y 95%, o cualquier coincidencia con las categorías 3, 4 o 5 detectada por el sistema de palabras clave. Suspende la herramienta específica para el usuario y genera alerta dentro de 60 minutos, siguiendo el proceso estándar de los cuatro pasos anteriores.
- **Severidad alta:** coincidencias con confianza superior al 95% en las categorías 1 o 2, o cualquier intento detectado de exportar datos a un destino no auditado a través del MALN (ver sección 2.3). Suspende inmediatamente la herramienta, notifica al Auditor de Seguridad en tiempo real (no dentro de 60 minutos sino de forma inmediata) y notifica simultáneamente al Admin de Workspace sin esperar el plazo estándar de 24 horas.

### 5.2 Reincidencia y registro histórico

Todo incidente, sin importar su severidad, queda registrado de forma permanente en el historial de cumplimiento del usuario, visible únicamente para el Auditor de Seguridad y, en el caso de incidentes de severidad media o alta, también para el Admin de Workspace. Este historial es distinto del historial de actividad general de Core Workspace (que sí es visible para el propio usuario) — un usuario no tiene visibilidad directa de su propio historial de incidentes de cumplimiento, aunque puede solicitarlo al Auditor de Seguridad.

La reincidencia, definida como un segundo incidente de severidad media o alta dentro de un periodo de 90 días, activa el proceso de escalamiento descrito en `roles-permisos.md`, sección 6, que puede incluir la degradación del rol del usuario como medida adicional más allá de la suspensión puntual de la herramienta específica involucrada.
