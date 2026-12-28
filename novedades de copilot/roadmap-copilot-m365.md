# Novedades de Microsoft 365 Copilot — Roadmap

Base de conocimiento con las novedades relevantes del [Microsoft 365 Roadmap](https://www.microsoft.com/es-es/microsoft-365/roadmap) relacionadas con Copilot, capacidades de IA e integración en Microsoft 365. Se actualiza periódicamente añadiendo las entradas nuevas o modificadas más recientes en la parte superior de cada sección.

> Última revisión: 2026-12-28

---

## Modelos de IA disponibles en Copilot

| Modelo | Estado | Fecha | Dónde está disponible |
|---|---|---|---|
| Mistral Large (Mistral AI) | Frontier; desactivado por defecto, requiere activación del administrador y facturación por uso. Procesador independiente | 14 dic 2026 | Copilot Cowork |
| Grok (SpaceXSI) | Ajuste de administración desde el 15 dic 2026; activado por defecto el 21 ene 2027 fuera de la UE/AELC. Requiere facturación por uso | dic 2026 | Copilot Chat, Cowork, Copilot Studio, Word, Excel, PowerPoint |
| Claude Fable 5.2 (Anthropic) | En despliegue (gradual; "próximamente" según el roadmap) | 11 nov 2026 | Copilot Cowork, Copilot Studio |
| Claude Opus 5.5 y GPT-6 Sol | Disponible con carácter general | 22 sep 2026 | Microsoft 365 Copilot |
| GPT-6 Astra (OpenAI) | En despliegue | 4 sep 2026 | Copilot |
| Claude Fable 5.1 (Anthropic) | En despliegue (opt-in, admin-controlled) | sept 2026 | Copilot Cowork, Copilot Studio |
| Claude Opus 5 (Anthropic) | Disponible con carácter general | 24-25 jul 2026 | Word, Excel, PowerPoint, Copilot Chat, Copilot Cowork, Copilot Studio |
| GPT-5.6 (OpenAI) | Disponible con carácter general | 9 jul 2026 | Word, Excel, PowerPoint, Chat, Copilot Cowork |
| Claude Sonnet 5 (Anthropic) | Disponible con carácter general | 2 jul 2026 | Copilot Cowork, PowerPoint (optimizado para trabajo multi-paso/agéntico) |
| Claude Opus 4.8 / Sonnet 4.6 | Modelos base de Cowork en su GA | 16 jun 2026 | Copilot Cowork |

Es la primera vez que un modelo que no es de OpenAI (Claude) está disponible como opción estándar en toda la suite de productividad de Microsoft 365, dentro de la licencia Copilot de 30 $/usuario/mes.

En septiembre de 2026, el selector de modelo se integró directamente en el cuadro de prompts de Cowork, dividido en una sección GPT y una sección Claude.

**Claude Fable 5.1** está pensado para tareas complejas y de larga duración. Es un modelo opt-in controlado por el administrador, desactivado por defecto, con requisito de retención de datos: si la organización lo activa, Anthropic no retiene ni prompts ni resultados. Work IQ lo fundamenta en archivos, reuniones y chats del usuario (dentro de sus permisos existentes), de forma que razona sobre el trabajo real y no solo sobre el prompt.

**Claude Fable 5.2** (anuncio del 11 nov 2026): el despliegue empieza por Copilot Cowork y Copilot Studio y es gradual por región y organización. Los administradores deciden quién puede usarlo desde el centro de administración de Microsoft 365. Igual que Fable 5.1, usa Work IQ para trabajar con archivos, reuniones, chats y datos de negocio dentro de los permisos de cada usuario. Según fuentes no oficiales, no tiene precio aparte, y en Cowork sustituye a Fable 5.1, que sigue disponible en Copilot Studio (pendiente de confirmar).

Fuentes: [Windows Blog Japón — Claude Fable 5.2 en Microsoft Copilot (17 nov 2026)](https://blogs.windows.com/japan/2026/11/17/available-today-anthropic-claude-fable-5-2-in-microsoft-copilot-4571829/), [Microsoft 365 Roadmap — anuncios](https://www.microsoft.com/es-es/microsoft-365/roadmap)

Fuentes: [Microsoft Community Hub — Claude Opus 5](https://techcommunity.microsoft.com/blog/microsoft365copilotblog/available-today-anthropic-claude-opus-5-in-microsoft-365-copilot/4540524), [Microsoft Community Hub — Claude Fable 5](https://techcommunity.microsoft.com/blog/microsoft365copilotblog/available-today-anthropic-claude-fable-5-in-microsoft-365-copilot/4526832), [Redmondmag](https://redmondmag.com/articles/2026/06/16/microsoft-makes-copilot-cowork-generally-available-worldwide.aspx)

---

## Modelos Claude dentro del EU Data Boundary (acción para administradores en la UE)

Anuncio del roadmap del 5 nov 2026 (public preview). Afecta directamente a los tenants de la UE y la AELC (EFTA), incluida España.

- El procesamiento de los modelos Claude en Copilot pasa a hacerse **dentro del EU Data Boundary** antes de que acabe 2026; algunas fuentes sitúan el inicio a principios de diciembre de 2026.
- Hasta ahora, Claude estaba **desactivado por defecto** en la UE/AELC y en el Reino Unido, porque Anthropic procesaba fuera de la frontera de datos.
- **9 dic 2026**: Microsoft activará Claude por defecto en los tenants elegibles. Los administradores que no quieran que se active deben **desactivarlo antes del 9 de diciembre**. Después de esa fecha se puede desactivar en cualquier momento.
- ~~Los tenants que ya tenían Claude activado no tienen que hacer nada: su procesamiento pasará al EU Data Boundary automáticamente.~~ **Corregido el 14 dic 2026:** Microsoft cambió este punto. Ver la actualización del 14 dic más abajo.
- Los modelos de Anthropic **con retención de datos** tienen un ajuste aparte y no entran en este cambio (previsiblemente incluye Claude Fable, que ya tiene su propio opt-in con requisito de retención).
- Referencia en el Centro de mensajes: MC1546438 (según fuentes secundarias; conviene comprobarlo en el tenant).

**Actualización 14 dic 2026 (ya en vigor desde el 9 dic). Cambia lo que había que hacer:**
- Microsoft actualizó **MC1546438** antes del 9 dic: unió en un solo despliegue, el **9 dic 2026**, el calendario de dos fases que tenía previsto para diciembre.
- **Modelos dentro del EU Data Boundary**: de momento solo **Claude Opus 5.5** y **Claude Sonnet 5.5**. Los demás modelos de Claude se siguen procesando fuera de la UE.
- **Nuevo ajuste de alojamiento** en el centro de administración (Copilot > Settings > AI providers operating as Microsoft subprocessors > Anthropic), con dos opciones: **"Models hosted within the EU"** y **"Models hosted within and outside the EU"**.
  - Tenants **sin elección previa**: quedan en "Models hosted within the EU".
  - Tenants que **ya habían activado Claude antes del 9 dic**: quedan en **"Models hosted within and outside the EU"**. **Su procesamiento no pasa automáticamente al EU Data Boundary.** Hay que cambiar el ajuste a mano si se quiere que todo se procese en la UE.
- **Flex routing**: aunque se elija "Models hosted within the EU", en momentos de mucha demanda la inferencia puede salir de la UE si el flex routing está activado. Para que todo se procese en la UE hay que elegir "Models hosted within the EU" **y desactivar el flex routing**.
- Según un blog, los agentes que usan modelos de Claude fuera de la frontera (por ejemplo Haiku 5.5 o Sonnet 5) dejarían de poder usarlos con la opción solo UE. No está confirmado por Microsoft.
- **Qué revisar ahora (tenants en España/UE):** (1) qué opción de alojamiento tiene el tenant, sobre todo si Claude ya estaba activado antes del 9 dic; (2) el estado del flex routing; (3) qué usuarios o grupos tienen acceso.
- Reino Unido (MC1546435): sin cambios respecto a la revisión anterior. El procesamiento sigue en EE. UU.

Fuentes de la actualización (secundarias; los sitios de Microsoft Learn y del Centro de mensajes no se pudieron abrir en esta revisión): [Our Cloud Network — Microsoft actualiza las reglas de Claude en la UE](https://ourcloudnetwork.com/microsoft-updates-eu-rollout-rules-for-anthropics-claude-in-copilot/), [Copilot at Work — Anthropic está en el EU Data Boundary, tu tenant quizá no](https://copilotatwork.substack.com/p/anthropic-is-in-the-eu-data-boundary), [Neoteo — Qué cambió el 9 dic para la UE/AELC](https://www.neoteo.com/en/claude-in-microsoft-365-copilot-what-changed-for-eu-and-efta-enterprises-on-dec-9), [ABD — Claude en Microsoft Copilot: novedades para Europa](https://www.abd.es/en/2026/12/claude-microsoft-copilot-union-europea/), [Microsoft Learn — Claude models from Anthropic in Microsoft Online Services](https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor), [MC1546438](https://mc.merill.net/message/MC1546438)

**Actualización 7 dic 2026 (quedan 2 días):**
- Microsoft publicó el 10 nov dos avisos: **MC1546438** (tenants de la UE/AELC) y **MC1546435** (tenants del **Reino Unido**). Ambos activan Claude el **9 dic 2026** en los tenants que no hayan elegido aún un ajuste para Anthropic.
- Diferencia clave: en la UE el procesamiento pasa al EU Data Boundary; en el **Reino Unido no**, porque queda fuera de esa frontera y el procesamiento de Claude se hace en EE. UU.
- Se retira la opción **"Copilot in Microsoft 365 apps only"**: los tenants que la tenían pasan a "All users". Se mantienen las asignaciones de usuarios y grupos que ya existan.
- **Qué hacer antes del 9 dic** si no se quiere Claude: en el centro de administración de Microsoft 365, elegir "No users" o limitar el acceso a usuarios o grupos concretos.
- Hay un ajuste nuevo para controlar quién puede **solicitar acceso** a los modelos de Claude (según un único tracker de terceros; pendiente de confirmar).
- Algunas fuentes dicen que la documentación de Microsoft aún describe a los clientes del Reino Unido como "desactivado por defecto". Conviene revisar el texto del aviso en el propio tenant.

Fuentes de la actualización: [Notebookcheck](https://www.notebookcheck.net/Microsoft-365-Copilot-turns-on-Claude-in-EU-and-UK-on-December-9.1449506.0.html), [Channel Insider](https://www.channelinsider.com/ai/news-microsoft-claude-uk-copilot-default-december-9-emea/), [The Next Web](https://thenextweb.com/news/microsoft-claude-default-uk-copilot-9-december), [LazyAdmin](https://lazyadmin.nl/office-365/claude-in-microsoft-copilot-enabled-by-default-for-eu-tenants/), [Microsoft Learn — Anthropic models in Microsoft Online Services](https://learn.microsoft.com/en-us/microsoft-365/copilot/connect-to-ai-subprocessor)

Fuentes: [Microsoft 365 Roadmap — anuncios (5 nov 2026)](https://www.microsoft.com/es-es/microsoft-365/roadmap), [ERP Today](https://erp.today/microsoft-plans-claude-processing-inside-eu-data-boundary/), [UC Today](https://www.uctoday.com/unified-communications/microsoft-365-copilot-to-enable-anthropic-models-by-default-what-compliance-leads-need-to-know/), [M365 Admin](https://m365admin.handsontek.net/?p=26015)

---

## Modelos Grok (SpaceXSI) como subprocesador: activación por defecto el 21 ene 2027

Aviso **MC1595002** del Centro de mensajes (publicado a mediados de dic 2026). No aparece en la página del roadmap. Sigue el mismo patrón que la activación de Claude: un ajuste nuevo que Microsoft activa solo si el administrador no elige nada.

- **Qué es:** los modelos Grok pasan a estar disponibles en Copilot a través de **SpaceXSI** (el nombre que usa el centro de administración para el operador de Grok) como subprocesador de Microsoft. Se aplican los Product Terms y el DPA de Microsoft, con las excepciones que indique Microsoft Learn.
- **Dónde:** Copilot Chat, Copilot Cowork, Copilot Studio y Copilot en Word, Excel y PowerPoint. Para usuarios con licencia de Microsoft 365 Copilot y usuarios de Copilot Studio. No aplica a US Gov Cloud.
- **Calendario:** el ajuste aparece en el centro de administración desde el **15 dic 2026**, sin ninguna opción elegida. El **21 ene 2027** Microsoft lo pone en **"All users"** en los tenants elegibles que no lo hayan configurado.
- **Tenants de la UE y la AELC (incluida España): siguen desactivados por defecto.** Los modelos de SpaceXSI quedan fuera del EU Data Boundary y de los compromisos de procesamiento en el país. Ninguna fuente aclara qué pasa con el Reino Unido.
- **Cómo evitarlo (tenants fuera de la UE/AELC):** antes del 21 ene 2027, elegir **"No users"** en Copilot > Settings > View all > AI providers operating as Microsoft subprocessors > SpaceXSI.
- **Activar el ajuste no basta:** el uso de Grok no está incluido en la licencia de Copilot. Se paga con Copilot Credits, así que el usuario necesita además facturación por uso con una directiva de gasto que lo cubra. Microsoft no ha publicado la tarifa en créditos.
- Hay un segundo ajuste, aparte, para SpaceXAI como **procesador independiente** en Copilot Studio y Cowork, con los términos del proveedor y no los de Microsoft. También está desactivado por defecto.
- **Qué revisar (tenants en España/UE):** comprobar que el ajuste de SpaceXSI sigue sin activar y decidir si se deja en "No users" de forma explícita. Pendiente de confirmar en el propio tenant: las fuentes consultadas son secundarias.

Fuentes (secundarias; el Centro de mensajes y Microsoft Learn no se pudieron abrir en esta revisión): [MC1595002](https://mc.merill.net/message/MC1595002), [M365 Admin — Grok a través de SpaceXSI](https://m365admin.handsontek.net/microsoft-copilot-expanded-availability-grok-models-spacexsi-microsoft-subprocessor/), [UC Today — Grok activado por defecto el 21 ene](https://uctoday.com/microsoft-grok-copilot-setting-defaults-on-january-21), [Windows Forum — Cómo desactivarlo](https://windowsforum.com/news/microsoft-365-copilot-to-enable-grok-by-default-january-21-how-admins-can-opt-out.457270/), [adaptd — Ajuste de Grok activado por defecto](https://adaptd.ai/updates/copilot-grok-subprocessor-default-january/)

---

## Novedades de diciembre 2026

**Revisión del 28 dic 2026**

**Estado en la página del roadmap:**
- Aparece como último anuncio el del **7 dic: Microsoft 365 Service Agent, en public preview de Frontier**. No figuraba en las revisiones anteriores de este documento. El agente ayuda a responder solicitudes de servicio, colaborar con expertos y agilizar tareas desde Outlook, Teams, las apps de Microsoft 365 y los sistemas de negocio conectados.
- **Copilot Managed Runtime** figura ahora en "Ya disponible" (el 14 dic constaba en "Próximamente").
- **Cambio de método:** la tabla de elementos sigue sin cargar en la página, pero esta revisión ha podido leer los datos que la alimentan (la [API pública del roadmap](https://www.microsoft.com/releasecommunications/api/v1/m365), 2.419 elementos). Los ID y estados de esta revisión salen de ahí. Las fechas del roadmap son estimaciones.

**Cambios del 21 al 28 dic**

| ID | Elemento | Estado | Fecha prevista |
|---|---|---|---|
| 583886 | **SharePoint: flujos de trabajo con IA** creados en lenguaje natural, con desencadenador o programación. Los pasos de IA consumen Copilot Credits | En desarrollo (nuevo) | GA ene 2027 |
| 583099 | **Copilot Cowork para GCC High** | En desarrollo (nuevo) | GA ene 2027 |
| 583635 | **DLP de Purview para Cowork en GCC High** (en el resto del mundo ya consta como lanzado, ID 570845) | En desarrollo (nuevo) | GA ene 2027 |
| 578859 | Teams: Copilot en la app Queues para móvil | Lanzado | dic 2026 |
| 578871 | Teams: resumen inteligente de llamadas de colas en móvil | Lanzado | dic 2026 |
| 566523 | Teams: modo de seguimiento de Facilitator, sin tener que mencionarlo cada vez | En desarrollo (modificado) | abr 2027 |
| 573362 | Business Central: nueva experiencia de chat de Copilot | En desarrollo (modificado) | GA ene 2027 |
| 573280 | Outlook: redactar y editar correos conversando con Copilot, en nubes de administración pública de EE. UU. | En desarrollo (modificado) | El roadmap dice "enero de 2026"; probablemente es una errata por 2027 |
| 577899 | Dynamics 365 Sales: Customer Context (Account y Contact 360) | **Cancelado** | Se retirará del roadmap |

**Otros elementos de diciembre que no estaban recogidos** (modificados entre el 4 y el 18 dic)

*Gobernanza y seguridad*
- **DLP para archivos en Cowork** (580459): bloquea los archivos con información confidencial subidos, enlazados o adjuntos en un prompt antes de que lleguen al modelo, y los excluye de la búsqueda web. Preview en ene 2027, GA en mar 2027.
- **DLP para el contenido que usa Cowork como base** (582559): excluye archivos y correos ya clasificados con tipos de información confidencial, aunque no lleven etiqueta. Preview en ene 2027, GA en feb 2027.
- **Datos de navegación de Edge en Microsoft 365 Copilot** (583238): respuestas personalizadas con las páginas visitadas. **Desactivado por defecto**; exige que el administrador habilite una directiva de Edge y que después el usuario lo active. GA en feb 2027.
- **Controles de Copilot e IA en reuniones de Teams** (577399): modelo de directivas más simple para TI y más control para el organizador. Preview en ene 2027, GA en feb 2027.
- **Consentimiento explícito para participantes por teléfono** (582700): cubre también Copilot, además de grabación y transcripción. GA en ene 2027.
- **Métricas de valor de agentes en Agent 365** (583100): valor de IA y tasa de tareas completadas junto al coste. Preview en feb 2027, GA en abr 2027. **Agent 365 Business Analytics** (577548) tiene GA prevista en ene 2027.

*Modelos y Copilot Chat*
- **Elegir modelo y nivel de razonamiento en SharePoint y OneDrive** (582729): Auto sigue incluido en la licencia; elegir un modelo concreto gasta Copilot Credits. GA en ene 2027.
- **Modelos con facturación por uso en el selector de Chat** (571400): lanzado en dic 2026.
- **Memoria de Copilot con datos de trabajo** (551195): GA en feb 2027.
- **Respuestas visuales con IU generativa** (581864): GA prevista en dic 2026, todavía "en desarrollo".
- **Copilot Code** (571887): el roadmap lo da "en implementación", en línea con MC1587361.
- **Copilotforce, plugin de Salesforce** (583107): en public preview según su descripción; GA en ene 2027.

*Work IQ, SharePoint, Teams y Edge*
- **Work IQ**: memoria del usuario accesible para agentes autorizados (578869), perfiles de empresa (579901) y transcripciones de Teams en tiempo real (570651). GA en ene 2027.
- **Skills personales** (567668) y **plugins de la tienda de empresa** (567669) en Copilot en SharePoint: lanzados en dic 2026.
- **Copilot en los flujos de trabajo de Teams** (582104): GA en ene 2027.
- **Skills Recorder en Edge** (582978): se enseña a Cowork un proceso repetible haciendo una demostración en el navegador. Preview en dic 2026, GA en mar 2027.
- **Conversaciones de Copilot separadas por pestaña en Edge** (583361): GA en ene 2027.

**Avisos del Centro de mensajes con acción para administradores** (según resultados de búsqueda; no se pudieron abrir los avisos)
- **Cowork, Code y Autopilot visibles para todos los usuarios con licencia** (MC1546354): desde **finales de enero de 2027** (finales de febrero en Deferred Release) aparecen aunque la organización no los haya activado. Sin directiva de gasto, el usuario ve una pantalla informativa con "Request access" o "Learn more". No genera cargos por sí solo. **Qué hacer:** decidir antes quién puede solicitar acceso en Copilot > Settings > "Access requests to usage-based billing experiences".
- **Correos de bienvenida de Copilot** (MC1575964, 2 dic): desde **enero de 2027** se elimina la opción de no enviarlos al asignar licencias desde el centro de administración. Cada usuario recibe hasta dos. Conviene avisar a los usuarios antes de asignar licencias.
- **Mistral Large en Copilot Cowork** (Frontier, desde el 14 dic): desactivado por defecto; requiere activación del administrador y facturación por uso, y nunca entra en Auto. Mistral actúa como **procesador independiente**, así que, según una fuente secundaria, no se aplican los Product Terms ni el DPA de Microsoft. Conviene revisarlo con cumplimiento antes de activarlo.
- **Grok** (MC1595002): sin cambios. La activación por defecto fuera de la UE/AELC sigue prevista para el **21 ene 2027**.

Fuentes: [Microsoft 365 Roadmap](https://www.microsoft.com/es-es/microsoft-365/roadmap) y su [API pública](https://www.microsoft.com/releasecommunications/api/v1/m365). Vistas solo en resultados de búsqueda: [MC1546354](https://mc.merill.net/message/MC1546354), [ChangePilot — Diciembre 2026](https://changepilot.cloud/blog/december-2026-microsoft-365-updates-claude-copilot-teams), [MC1575964](https://mc.merill.net/message/MC1575964), [Microsoft Learn — Mistral AI Large en Copilot Cowork](https://learn.microsoft.com/en-us/copilot/implement/mistral-ai-large), [M365 Admin — Mistral Large en Cowork](https://m365admin.handsontek.net/microsoft-copilot-mistral-large-rolling-copilot-cowork-frontier/), [Empowering Cloud — Mistral y Grok](https://empowering.cloud/copilot-and-teams-in-2027-mistral-and-grok-join-the-model-picker/), [MC1595002](https://mc.merill.net/message/MC1595002)

**Revisión del 21 dic 2026**

**Estado en la página del roadmap:** sin cambios. El último anuncio sigue siendo el del 17 nov (Ignite), la tabla de elementos sigue en 0 resultados y las listas "Ya disponible" y "Próximamente" son las mismas. Copilot Code y Grok no aparecen todavía en la página.

- **Copilot Code, disponibilidad general** (MC1587361, publicado hacia el 10 dic): sale de Frontier. Despliegue por fases desde **mediados de diciembre de 2026** en Standard Release y desde **mediados de enero de 2027** en Deferred Release. Requiere licencia de Microsoft 365 Copilot y estar cubierto por una directiva de gasto de Copilot Credits que incluya Code. Los ajustes propios de Code (ubicación de ejecución, aprobación automática en sesión local y Sandbox) pasan a los controles generales de Copilot. Microsoft recomienda revisar la ubicación de ejecución y las directivas de Sandbox antes del despliegue. Confirma el "GA en las próximas semanas" anunciado en Ignite.
- **Seguir usando un modelo al llegar al límite de uso** (MC1557754, GA prevista a mediados de diciembre, worldwide): al alcanzar el límite de un modelo, el usuario puede seguir con **Auto** sin gastar créditos o, si tiene facturación por uso, seguir con el modelo elegido gastando **Copilot Credits**. Depende de que el servicio esté en una directiva de gasto con créditos disponibles (Copilot > Cost Management > Configuration).
- **Brand Kits en Copilot Cowork** (MC1579701, 4 dic): Cowork aplica los colores, las fuentes y la voz de marca de un Brand Kit existente al crear documentos y presentaciones. Se elige nombrándolo en el prompt o desde el menú de contexto de trabajo. Los Brand Kits se siguen creando y editando en la app Copilot (Create > Brand kits), y de momento no se insertan logotipos ni imágenes. No hay control de administración nuevo. Despliegue a lo largo de diciembre; las fuentes no coinciden en las fechas exactas, y una indica que requiere licencia Copilot Premium.
- **Copilot Workspaces sustituye a Notebooks** (MC1559638): GA worldwide prevista para diciembre de 2026 (Frontier desde noviembre). Añade feed de actividad, workspaces sugeridos, presencia del equipo, propiedad por grupo y la opción de añadir un Project como referencia. Sin acción del administrador; conviene actualizar las guías y formaciones que hablen de Notebooks.
- **Notas de versión del 15 dic 2026:** conector de **Zendesk Tickets** (Copilot Connector) para clasificar y resolver incidencias, y nueva página de pestaña nueva de Copilot en **Edge**, con búsqueda, chat y exploración web en un solo cuadro. Según un tracker de terceros, también nuevos formatos de exportación en Researcher, grabación en móvil y skills y vistas reutilizables en SharePoint (sin detalle).
- **Informes de uso:** cambios en los informes de Copilot Chat del centro de administración y del Copilot Dashboard de Viva Insights (MC1593018, 15 dic), e informes de uso de los conectores de Copilot (roadmap 519571). Solo se han visto en índices, sin el texto completo.
- **Licencias (desde el 1 dic 2026):** Microsoft 365 Copilot y Copilot Business se pueden comprar **sin una suscripción base de Microsoft 365**, al mismo precio. Las licencias anteriores, que sí la exigen, llevan "(add-on)" en el nombre desde el 16 oct y se pueden renovar y ampliar. Algunas funciones, como Copilot dentro de Outlook y Teams, siguen necesitando una licencia de Microsoft 365. La promoción de Copilot Business termina el **31 dic 2026**.
- **Grok por defecto el 21 ene 2027** fuera de la UE/AELC: ver la sección dedicada más arriba.

Fuentes (secundarias): [Microsoft 365 Roadmap](https://www.microsoft.com/es-es/microsoft-365/roadmap), [MC1587361](https://mc.merill.net/message/MC1587361), [M365 Admin — Copilot Code](https://m365admin.handsontek.net/microsoft-copilot-code-now-rolling/), [MC1557754](https://mc.merill.net/message/MC1557754), [M365 Admin — Créditos al llegar al límite](https://m365admin.handsontek.net/microsoft-copilot-continue-using-models-reaching-usage-limits-copilot-credits/), [MC1579701](https://mc.merill.net/message/MC1579701), [Windows Report — Brand Kits en Cowork](https://windowsreport.com/copilot-cowork-can-now-follow-your-companys-branding-without-extra-formatting/), [MC1559638](https://mc.merill.net/message/MC1559638), [Microsoft Learn — Release notes de Microsoft 365 Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes), [Releasebot — Microsoft Copilot](https://releasebot.io/updates/microsoft/microsoft-copilot), [Neowin — Copilot sin suscripción de Microsoft 365](https://neowin.net/news/businesses-can-now-buy-copilot-without-a-microsoft-365-subscription), [Topedia — Cambios de licencias de diciembre](https://blog.topedia.com/posts/licensing-updates-for-microsoft-cloud-products-december-2026)

**Revisión del 14 dic 2026**

**Estado en la página del roadmap:** sin anuncios nuevos. El último sigue siendo el del 17 nov (Ignite) y la tabla de elementos sigue en 0 resultados. En "Próximamente" siguen Autopilot, Agent 365 Business Analytics, cuentas de agente para Copilot Studio (ID 570430), Copilot Managed Runtime y creación de apps en Cowork y Copilot Studio.

- **Copilot en canales de Teams** (MC1562277, public preview en diciembre de 2026, todo el mundo): se pueden hacer preguntas y resumir todos los mensajes y respuestas de un canal, con citas a las fuentes. Teams de escritorio y móvil. No requiere acción del administrador, pero hay que tener activada la opción "Show preview features" en la directiva de actualización de Teams. La GA se anunciará aparte.
- **Retirada de los agentes independientes de Word, Excel y PowerPoint** (MC1536062): se sustituyen por la edición de documentos desde Copilot Chat (Office en Copilot). GA mundial desde mediados de noviembre, con fin previsto a **finales de diciembre de 2026**. Los archivos se abren junto a la conversación y se pueden editar a mano, con prompts o en coautoría. Hay que empezar un chat nuevo para editar; no requiere acción del administrador.
- **Copilot Cowork con subagentes** (solo fuentes secundarias): Cowork reparte las tareas de varios pasos entre subagentes, muestra qué modelo se encarga de cada tarea y añade un **modo rápido que consume el doble de Copilot Credits**. Amplía lo que Microsoft anunció en Ignite (modo Auto con subagentes en paralelo en distintos modelos).
- **Nueva Home de la app Copilot** que agrupa Chat, Cowork, Projects y Workspaces en un solo menú (según resúmenes de terceros).
- **Informe de uso de agentes** en el centro de administración de Microsoft 365 (roadmap 497999, notas de versión del 4 nov): agentes en Microsoft 365 Copilot y Copilot Chat, con uso de usuarios con y sin licencia y detalle por usuario, agente y par usuario-agente.
- **Facturación por uso en Copilot Business vía CSP, aplazada otra vez**: ya no empieza el 1 dic 2026. Pasa al trimestre fiscal FY27 Q3 (**enero–marzo de 2027**), sin fecha concreta. Afectará primero a Copilot Cowork, Work IQ APIs y GitHub Copilot Harness; el partner puede poner el límite de gasto a cero para desactivarla.

Fuentes: [Microsoft 365 Roadmap](https://www.microsoft.com/es-es/microsoft-365/roadmap), [M365 Admin — Copilot en canales de Teams](https://m365admin.handsontek.net/microsoft-teams-copilot-channels-provides-channel-wide-context/), [MC1562277](https://mc.merill.net/message/MC1562277), [MC1536062](https://mc.merill.net/message/MC1536062), [M365 Copilot Connection — Cowork con subagentes](https://m365copilotconnection.substack.com/p/new-copilot-cowork-splits-work-across), [HubSite 365 — Novedades de diciembre](https://www.hubsite365.com/en-ww/crm-pages/microsoft-365-copilot-december-2026-updates-everything-new.htm), [Computing — Nuevo retraso de la facturación por uso](https://www.computing.co.uk/news-network/2026/microsoft-delays-copilot-usage-based-billing-again), [o365hq — Facturación por uso en Copilot Business en 2027](https://o365hq.com/blog/copilot-business-usage-based-billing-on-by-default-2027)

**Revisión del 7 dic 2026**

**Estado en la página del roadmap (7 dic 2026):** sin anuncios nuevos desde la revisión anterior. El último sigue siendo el del 17 nov (Ignite) y la tabla de elementos sigue en 0 resultados. Las novedades de esta sección salen de las notas de versión de Microsoft 365 Copilot (entrada del 1 dic 2026) y de resúmenes mensuales. Varias se han verificado solo en fuentes secundarias.

**Notas de versión del 1 dic 2026**
- **Conectores federados con escritura**: desde Copilot Chat se puede crear, editar y eliminar contenido en servicios de terceros. Los administradores pueden revisar y desactivar los conectores con permisos de escritura o borrado en el centro de administración de Microsoft 365. Researcher sigue siendo de solo lectura con conectores federados. (Viene de MC1476316, sept 2026; GA en Chat y Cowork en noviembre.)
- **Copilot en Teams, rediseñado**: nueva interfaz centrada en el chat, con mejor navegación y organización del trabajo. Llega a Windows, web, Mac, iOS y Android.
- **Planner**: chat con el agente de Planner en los planes básicos, con preguntas en lenguaje natural y gestión de tareas dentro del plan.
- **Excel**: comando **@clean-data** que detecta duplicados, espacios sobrantes, formatos incoherentes y valores guardados con el tipo de dato incorrecto. Cada corrección se revisa antes de aplicarse.
- **PowerPoint**: se puede adjuntar una presentación existente para que Copilot aplique su tema y estilos a la nueva.

**Copilot en SharePoint y OneDrive (resumen de diciembre)**
- Guardar **dashboards en vivo como vistas** de listas y bibliotecas.
- **Formularios interactivos** sobre una lista o biblioteca, creados por Copilot o reutilizando uno guardado.
- Formularios de documentos basados en plantillas y **conversión a PDF** de un documento de Office desde la conversación.
- Vista previa de las páginas HTML, informes y tarjetas generados por Copilot antes de publicarlos. Pueden usar un conjunto de librerías integradas que SharePoint aloja y mantiene.
- Para clientes con licencia de Microsoft 365 Copilot en entornos comerciales worldwide.

**Resumen "What's new in Microsoft Copilot" de noviembre (despliegues en curso)**
- **Memoria** en la app Copilot y Workspaces: llegó a Frontier en noviembre y se despliega a todo el mundo en diciembre.
- **PowerPoint**: mejoras de Brand Kit, nuevas fuentes de contenido, **diapositivas interactivas** y skills de ventas.
- **Teams**: **interpretación consecutiva** en reuniones.
- **SharePoint**: widget de entrada de IA, vistas personalizadas en vivo y contexto de SharePoint para agentes (public preview).
- **Plugin HR Documents & Policies**: genera documentos de RR. HH. con las plantillas, políticas y estándares de la organización.
- Ajuste de administración para gestionar las **solicitudes de acceso con facturación por uso**: previsto para mediados de noviembre, pero el aviso del Centro de mensajes todavía decía que el calendario y los controles llegarían más tarde.

Fuentes: [Microsoft Learn — Release notes de Microsoft 365 Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes), [Releasebot — Microsoft Copilot](https://releasebot.io/updates/microsoft/microsoft-copilot), [Microsoft SharePoint Blog — What's New in Copilot in SharePoint: December 2026](https://techcommunity.microsoft.com/blog/spblog/whats-new-in-copilot-in-sharepoint-december-2026/4535424), [The Win Central — Novedades de noviembre](https://thewincentral.com/whats-new-in-microsoft-copilot-november-2026-updates/), [Super Simple 365 — Diciembre 2026](https://supersimple365.com/whats-new-in-microsoft-365-and-copilot-december-2026/), [ramsac — Diciembre 2026](https://www.ramsac.com/blog/you-can-now-decembers-best-new-microsoft-365-features/)

---

## Novedades de noviembre 2026 (después de Ignite)

Resumen de los cambios de noviembre que aparecen en resúmenes de terceros y en la página del roadmap. Las fechas de despliegue son provisionales y pueden llegar más tarde a cada tenant.

**Estado en la página del roadmap (30 nov 2026)**
- La tabla de elementos sigue mostrando 0 resultados. Los anuncios nuevos desde la última revisión son: Claude Fable 5.2 (11 nov), Claude en el EU Data Boundary (5 nov) y, del 17 nov, Agent 365 Business Analytics, Autopilot y novedades de Copilot Cowork (los tres en Frontier público).
- **Ya disponible:** Office en Copilot, Copilot Managed Runtime, capacidades legales, agente de teléfono de Teams, Copilot en SharePoint y registro de plugins.
- **Próximamente:** Autopilot, Agent 365 Business Analytics, cuentas de agente en Copilot Studio, Managed Runtime y creación de apps en Copilot Cowork y Copilot Studio.

**Chat y app Copilot**
- **Skills en Copilot Chat**: disponibilidad general, con despliegue para todos en noviembre de 2026. El usuario elige una skill o deja que Copilot la escoja, y los desarrolladores pueden distribuirlas dentro de paquetes de plugins.
- **Acciones de escritura en conectores**: disponibilidad general en Copilot Chat y Cowork. Según el conector, Copilot puede crear, actualizar o eliminar información en la aplicación conectada.
- **Navegador integrado** en la app Copilot para Windows y Mac: abre páginas web junto a la conversación. Viene activado por defecto.
- **Audio Overviews**: episodios por temas y un nuevo formato "Critique and Debate" (según un solo resumen).
- Notebooks pasa a llamarse **Copilot Workspaces** (ver Ignite).

**Excel, Word y PowerPoint**
- **Excel**: la skill de limpieza de datos ya está disponible. El lienzo interactivo y las skills contables (conciliaciones, asientos) tienen despliegue previsto en noviembre.
- **PowerPoint**: nuevo modelo con mejor criterio de diseño.
- **Word**: mejor colocación de imágenes.

**Administración, coste y gobernanza**
- **Contenido autorizado para Copilot Search**: los administradores pueden marcar hasta 100 sitios de SharePoint como fuente autorizada (Copilot > Search > Authoritative content).
- **Solicitudes de Copilot Credits**: nuevos endpoints de la API de Cost Management para aprobar o rechazar las peticiones de créditos de los usuarios.
- **Purview**: retención de las memorias de Copilot para investigaciones y requisitos regulatorios.
- **Facturación por uso** en las nuevas licencias de Microsoft 365 Copilot Business: límite por defecto de 4.000 Copilot Credits por usuario y mes, ajustable (según un solo resumen).
- Las notas de versión también mencionan acceso a datos de Tableau, agentes personalizados en Outlook y plugins de Dynamics 365.

Fuentes: [Microsoft 365 Roadmap](https://www.microsoft.com/es-es/microsoft-365/roadmap), [A Guide to Cloud — Novedades de noviembre 2026](https://www.aguidetocloud.com/blog/microsoft-365-copilot-november-2026-updates/), [T-Minus365 — Novedades de noviembre 2026](https://tminus365.com/whats-new-in-microsoft-365-november-2026-updates/), [ChangePilot — Copilot UBB, Code y Teams](https://changepilot.cloud/blog/november-2026-microsoft-365-updates-copilot-billing-code-more), [Geeky Gadgets](https://www.geeky-gadgets.com/microsoft-copilot-features-november-2026/)

---

## Microsoft Ignite 2026 (17–20 nov 2026)

Anuncios de Copilot en Ignite (San Francisco). La página del roadmap en español todavía no los recoge (sus anuncios más recientes son de finales de octubre y la tabla de elementos sigue en 0 resultados), así que esta sección se basa en el blog oficial de Copilot del 17 nov 2026. Lo principal es que pasan a disponibilidad general funciones que estaban en Frontier.

| Novedad | Estado (17 nov 2026) |
|---|---|
| **Home** (Chat + Cowork en un único cuadro de prompts, con **Auto**) | Disponibilidad general |
| **Office en Copilot** (Word, Excel y PowerPoint completos dentro de la app Copilot, incluido en la licencia) | Disponibilidad general |
| **Copilot Managed Runtime** (aloja y gestiona apps creadas con Copilot) | Disponibilidad general |
| **Code** (crear apps, dashboards interactivos y widgets de escritorio en lenguaje natural) | GA "en las próximas semanas" |
| **Autopilot** (agente persistente con identidad, memoria y herramientas propias) | En despliegue para clientes Frontier |
| **Workspaces** (evolución de Copilot Notebooks) | Programa Frontier |
| **Today** (centro de mando sobre correo, calendario, Teams, reuniones y tareas) | Private preview (app Copilot y Outlook) |
| **Agent 365 Business Analytics** | En despliegue en Frontier Public |
| Plugins/skills de ventas, servicio, finanzas y legal | Disponibles |
| Dynamics 365 en Copilot, Salesforce en Copilot, catálogo de plugins, Agent 365 Cost Management | Anunciados (sin estado concreto) |

**Modelos y Auto**
- **Auto** elige el modelo y el nivel de esfuerzo de cada tarea para equilibrar calidad, velocidad y coste. El usuario puede seguir eligiendo manualmente modelos de OpenAI o Anthropic si la política de la organización lo permite.
- Desde Chat, Auto puede proponer pasar el trabajo complejo a Cowork, con traspaso directo si el usuario acepta.
- **Hybrid Intelligence en Windows**: parte del trabajo se puede ejecutar con modelos locales en el PC.

**Autopilot**
- Vive en el tenant del cliente y aparece en Teams, Outlook, chats, canales y documentos; se le puede mencionar con @.
- Vigila canales, hace seguimiento de correos, ejecuta trabajo recurrente y gestiona proyectos sin necesidad de prompt (por ejemplo, una revisión completa de proveedores: agenda, preparación, reuniones y seguimiento). Pide confirmación antes de las acciones clave.
- Tiene **Microsoft Entra Agent ID** y un responsable asignado. TI puede limitar su acceso, bloquearlo en cualquier momento y revisar los registros de auditoría a su nombre.

**Workspaces y Code**
- Workspaces sustituye a Notebooks como espacio compartido entre personas y agentes: los agentes redactan, los usuarios revisan y comentan, y Autopilot consulta antes de cerrar. La colaboración sigue en Teams. (Confirma lo que la revisión anterior dejaba pendiente.)
- Las apps creadas con Code se comparten como un documento de Word y se alojan en Copilot Managed Runtime; cada app es visible y gestionable desde el centro de administración de Microsoft 365.

**Apps de Office**
- **Word**: skills legales (más de 20, para redactar y negociar acuerdos, gestionar obligaciones e investigar) en Word y Cowork.
- **Excel**: analizar, editar y coeditar libros desde el Chat.
- **PowerPoint**: la creación de presentaciones queda incluida en la suscripción, sin medición aparte. Dynamics 365 Sales puede generar presentaciones en PowerPoint.
- Los archivos heredan permisos, etiquetas de confidencialidad y controles de cumplimiento de Microsoft 365.

**Plugins y aplicaciones de negocio**
- **Dynamics 365 en Copilot**: plugins actualizados con más de 100 skills (Sales 44, Customer Service 13, Finance and Operations 30). Las actualizaciones de CRM y de casos quedan como borrador para revisión.
- **Salesforce en Copilot**: nuevo plugin con más de 38 skills de ventas y widgets interactivos.
- **Catálogo de plugins** y **registro unificado de plugins** para gestionarlos de forma centralizada.

**Agent 365, coste y gobernanza**
- Conexiones ampliadas con Anthropic, Databricks, OpenAI y Salesforce, y gestión de agentes multi-tenant.
- Ampliación de **Entra Agent ID** con controles sobre las herramientas del agente (servidores MCP, plugins y skills), y mayor aislamiento de agentes locales con Intune, Defender y Windows (Microsoft Execution Containers).
- **Business Analytics** mide el valor en trabajo completado (horas cubiertas, parte hecha por Cowork) y no en tokens.
- **Cost Management**: consumo por usuario, servicio, agente y modelo, con políticas, límites, alertas y control de qué modelos están disponibles. En Cowork, el usuario puede fijar límites de gasto.
- **Licencias**: suscripción por usuario para el uso general y consumo por uso (Copilot Credits) para las tareas más avanzadas. Microsoft dice que irá moviendo más capacidades a la suscripción.

Fuentes: [Microsoft Copilot Blog — Copilot at Microsoft Ignite (17 nov 2026)](https://www.microsoft.com/en-us/copilot/blog/2026/11/17/copilot-at-microsoft-ignite-expanding-whats-possible-with-intelligence-built-for-work/), [Microsoft Dynamics 365 Blog — Dynamics 365 in Copilot](https://www.microsoft.com/en-us/dynamics-365/blog/business-leader/2026/11/17/microsoft-ignite-2026-introducing-dynamics-365-in-copilot/)

---

## Novedades de septiembre–octubre 2026 (Anuncios del roadmap)

Fuente: sección de anuncios de la [página del roadmap](https://www.microsoft.com/es-es/microsoft-365/roadmap). Los anuncios no llevan ID de roadmap; la tabla de elementos mostraba 0 resultados en la revisión.

| Fecha | Novedad | Estado |
|---|---|---|
| 29 oct 2026 | **Microsoft Copilot para información financiera** (financial reporting) *(nuevo)* | Public preview |
| 21 oct 2026 | Microsoft Contact Center Intelligence | Public preview |
| 15 oct 2026 | Microsoft Copilot para información legal | Disponibilidad general |
| 9 oct 2026 | Office en Copilot | Programa Frontier |
| 7 oct 2026 | Aplicaciones y agentes de Copilot Studio | Public preview |
| 25 sep 2026 | Nuevo Copilot con Home, Code y Autopilot | Programa Frontier |
| 23 sep 2026 | Capacidades ERP basadas en agentes en Dynamics 365 | Disponibilidad general |
| 22 sep 2026 | Claude Opus 5.5 y GPT-6 Sol en M365 Copilot | Disponibilidad general |

**Próximamente (sin fecha):** cuentas de agente para agentes de Copilot Studio, Copilot Managed Runtime y creación de apps en Copilot Cowork y Copilot Studio.

**Copilot para información financiera (29 oct 2026, public preview):** nueva experiencia de Copilot orientada a la elaboración de informes financieros, en la línea de los escenarios de reporting de Copilot for Finance (detección de variaciones y errores de reporting, borradores de comentarios financieros, presentaciones y correos a partir de los datos). Complementa a las capacidades financieras de Copilot en Excel (GA, 24 jun 2026) y a Copilot para información legal (GA, 15 oct 2026). El roadmap no detalla aún precio ni requisitos de licencia.

---

## Resumen de octubre 2026 y rollouts de noviembre

Recopilación del resumen mensual "What's new in Microsoft Copilot — October 2026" y de las notas de versión. Varias funciones están limitadas al programa **Frontier** y su despliegue general es escalonado (parte llega en noviembre o más tarde).

- **Copilot Workspaces**: permite crear, editar y colaborar en archivos de Word, Excel y PowerPoint directamente dentro del workspace. Algunas fuentes lo presentan como la evolución de Notebooks, aunque Microsoft sigue publicando novedades de Notebooks (pendiente de confirmar).
- **Nueva pantalla Home** que unifica Chat y Cowork, con **Autopilot** (agente personal siempre activo) y **skills disponibles también en Copilot Chat**.
- **Excel**: lienzo interactivo que convierte los datos del libro en un informe (evolución de Excel Canvas) y nueva skill de **limpieza de datos** (duplicados, formatos inconsistentes, tipos de datos incorrectos).
- **PowerPoint**: el diseño de diapositivas pasa a usar **Claude Sonnet 5.5**; Copilot puede **seguir trabajando en tareas largas aunque el usuario cierre la aplicación**; skills personalizadas en Windows y uso de imágenes adjuntas como referencia al crear la presentación.
- **Word**: skills orientadas al ámbito legal, formato específico por documento, **soporte de Markdown** y citas en las respuestas de Copilot al editar documentos.
- **GCC**: la edición con Copilot en Word, Excel y PowerPoint llega a clientes de Government Community Cloud.
- **Office en Copilot (MC1530611)**: lleva la experiencia completa de Office a la app Microsoft Copilot; despliegue programado para mediados de noviembre de 2026, sin acción requerida por parte del administrador.
- **Microsoft Ignite (17–20 nov 2026)**: ver la sección dedicada más arriba.

Fuentes: [Microsoft Tech Community — What's new in Microsoft Copilot (octubre 2026)](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%E2%80%99s-new-in-microsoft-copilot--october-2026/4568528), [Microsoft Learn — Release notes de Microsoft 365 Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes), [Windows Report — Novedades de octubre 2026](https://windowsreport.com/microsoft-outlines-new-copilot-features-added-in-october-2026/), [Windows Forum — Workspaces, Chat Skills y Purview DLP](https://windowsforum.com/news/microsoft-365-copilot-october-2026-update-workspaces-chat-skills-and-purview-dlp.450293/), [MC1530611](https://app.cloudscout.one/evergreen-item/MC1530611/)

---

## Copilot Cowork

- **16 jun 2026** — Disponibilidad general en todo el mundo tras 3 meses en el programa de preview "Frontier". Más de la mitad de las Fortune 500 lo usó durante la preview (Accenture, Avanade, Capital Group, Koch, Ooredoo Qatar, Zurich Insurance, entre otros).
  - Ejecuta tareas largas y multi-herramienta de extremo a extremo ("no solo un borrador o una recomendación, sino un resultado completado").
  - Facturación por Copilot Credits (pay-as-you-go, 0,01 $/crédito), según uso de modelo, recuperación de contexto, llamadas a herramientas y tiempo de ejecución.
- **ago 2026** — Control de **nivel de esfuerzo** (effort level): Light, Medium (por defecto), High, Extra High y Max, para equilibrar calidad, velocidad y consumo de créditos. El selector de modelo y de esfuerzo pasan a integrarse en el propio cuadro de prompts.
- **sept 2026** — Nuevas capacidades:
  - Visibilidad de costes y **skills compartibles** (reusable skills) entre usuarios.
  - Rediseño completo de la interfaz de **Notebooks**.
  - El panel de navegación izquierdo pasa a llamarse "Automations" en lugar de "Scheduled" para los prompts programados.
  - **Slider de esfuerzo de razonamiento**: de una respuesta rápida y económica ("faster") a un análisis más lento y profundo ("smarter") con más contexto.
  - **Capacidades de Planner**: Cowork puede ver y actualizar planes, buckets, objetivos y tareas de Microsoft Planner, y ejecutar el trabajo correspondiente en Microsoft 365 previa aprobación del usuario. Disponibilidad general prevista para septiembre de 2026.
  - Rollout de **Claude Fable 5.1** como opción adicional de modelo (ver sección de modelos).

Fuentes: [Microsoft 365 Blog](https://www.microsoft.com/en-us/microsoft-365/blog/2026/06/16/copilot-cowork-is-now-generally-available/), [IT Pro](https://www.itpro.com/technology/artificial-intelligence/copilot-cowork-is-now-generally-available-everything-you-need-to-know-including-pricing-usage-limits-and-new-features), [Neowin](https://www.neowin.net/news/here-are-all-the-new-features-added-to-microsoft-365-copilot-in-august-2026/)

---

## Work IQ APIs

- **Anuncio:** 2 jun 2026 · **GA:** 16 jun 2026.
- Acceso programático a la capa de inteligencia semántica del entorno de trabajo (personas, contenido, actividad, relaciones organizativas) que ya usan Copilot y los agentes internos de Microsoft.
- Permite a desarrolladores construir agentes propios "conscientes del contexto" de la organización, sin tener que reconstruir esa capa de contexto desde cero.
- Facturación pay-as-you-go dentro del ecosistema de Copilot.

Fuentes: [Microsoft 365 Blog](https://www.microsoft.com/en-us/microsoft-365/blog/2026/06/02/announcing-the-new-work-iq-apis/), [Microsoft 365 Developer Blog](https://devblogs.microsoft.com/microsoft365dev/work-iq-production-ready-intelligence-for-every-agent/)

---

## Copilot Notebooks

Ampliación progresiva de los tipos de referencia que se pueden aportar como fuente de conocimiento en un Notebook, para fundamentar mejor (grounding) resúmenes, informes y presentaciones generados por Copilot:

- **Informes de Power BI** como referencia (RM569928).
- **Archivos CSV / TSV** como fuente de datos estructurados.
- **Imágenes (JPG/PNG)** como referencia visual (en despliegue durante los meses siguientes).
- **sept 2026** — Rediseño de la interfaz de Notebooks dentro de Copilot Cowork.

Fuente: [M365 Admin – Power BI en Notebooks](https://m365admin.handsontek.net/microsoft-copilot-microsoft-365-power-bi-reports-references-copilot-notebooks/), [M365 Admin – CSV/TSV en Notebooks](https://m365admin.handsontek.net/microsoft-copilot-microsoft-365-csv-tsv-references-copilot-notebooks/)

---

## Deep Citations (citas profundas)

- Permite saltar directamente al fragmento exacto de un documento de origen (no solo abrir el archivo completo) para verificar de dónde sale una respuesta de Copilot.
- **Alcance inicial:** referencias a Word y PowerPoint. Está prevista la ampliación a reuniones, web y PDF.
- **Calendario:** preview en agosto de 2026, disponibilidad general en septiembre de 2026, para Escritorio, Mac y Web (clientes multi-tenant estándar, Worldwide). Las fechas de roadmap son objetivos y pueden variar.

Fuentes: [Windows Forum](https://windowsforum.com/windows-news.4/microsoft-365-copilot-deep-citations-preview-in-august-2026.436081/)

---

## SharePoint y OneDrive

- **Skills reutilizables** que acompañan al usuario entre SharePoint y OneDrive; Copilot puede medirlas y mejorarlas mediante evaluaciones.
- Nuevas guías para que los agentes de IA construyan experiencias en vivo "SharePoint-safe" (respetando permisos existentes).
- Los administradores de SharePoint pueden configurar una **política de acceso restringido** a un sitio, de forma que su contenido solo sea visible para Copilot para el grupo de usuarios especificado.
- Si un usuario no tiene acceso a un sitio de SharePoint, canal de Teams o buzón, el agente no puede mostrar contenido de esas fuentes ("no new privileges").

---

## Microsoft Teams

- **Resúmenes multilingües** (multilingual recaps): se puede elegir el idioma al que traducir el resumen automático de una reunión.

## Word y Outlook

- Copilot puede **insertar hiperenlaces** directamente en documentos de Word.
- En móvil, se puede describir el correo que se quiere redactar y enviar ese borrador directamente desde el chat de Copilot a Outlook mobile.

## PowerPoint

- **Brand Kit**: disponible con carácter general desde finales de junio de 2026. Permite generar presentaciones con Copilot que parten de las plantillas, activos visuales y directrices de marca aprobadas por la organización, con controles de política para administradores.
- **Skills de Brand Kit** *(novedad)*: los gestores de marca ("Brand Managers") pueden subir skills de presentación personalizadas como archivos Markdown al Brand Kit, para que Copilot en PowerPoint (Desktop) las use como guía de creación consistente y aprobada por la organización. Despliegue iniciado a mediados de septiembre de 2026.

Fuentes: [Microsoft Support — Brand Kit](https://support.microsoft.com/en-us/microsoft-365-copilot/create-and-manage-official-brand-kits-in-the-microsoft-365-copilot-app), [Microsoft 365 Message Center — MC1473166, Brand Skill support en PPT Copilot Desktop](https://mc.merill.net/message/MC1473166)

## Excel

- **jun 2026** — Funcionalidades de Copilot orientadas a finanzas: uso de datos financieros de confianza y control total sobre cada cambio, ajustado a los estándares del equipo.
- **"Excel Canvas"**: convierte los datos de un libro en una vista tipo panel/dashboard en vivo con gráficos, métricas e insights generados por Copilot, sincronizados con los datos subyacentes. Disponibilidad general prevista para septiembre de 2026 en Excel para Windows y Excel para la Web *(fecha de roadmap objetivo, puede variar)*.

Fuentes: [Windows Forum — Excel Canvas](https://windowsforum.com/windows-news.4/excel-canvas-what-microsofts-2026-roadmap-promises.443985/)

---

## Gobernanza, seguridad y administración

- **Microsoft Purview**: controles de ciclo de vida "Adaptive Scope" y retención específica para **Copilot Memory**.
- Uso de etiquetas de confidencialidad junto con **DLP de Purview** para impedir que determinados archivos sean utilizados por agentes.
- Los administradores pueden gestionar agentes desde el **centro de administración de Microsoft 365**, con controles de seguridad de datos de IA/agentes en Purview y gestión de coste de agentes.
- Los cambios de instalación de apps y agentes aplicados desde el centro de administración de M365/Teams se aplican de forma consistente en Teams, Outlook y Microsoft 365 Copilot.
- Nuevo ajuste en el centro de administración para controlar el acceso a funciones de **generación de vídeo con IA** en Copilot y apps compatibles.
- **Claude en el EU Data Boundary**: activación por defecto el 9 dic 2026 en tenants de la UE/AELC (MC1546438) y del Reino Unido (MC1546435, procesado en EE. UU.); los administradores pueden desactivarlo antes (ver sección dedicada).
- **Grok (SpaceXSI) como subprocesador** (MC1595002): ajuste nuevo desde el 15 dic 2026; se activa por defecto el 21 ene 2027 salvo en tenants de la UE/AELC (ver sección dedicada).
- **Cowork, Code y Autopilot visibles por defecto** desde finales de ene 2027 (MC1546354): configurar antes quién puede solicitar acceso (ver revisión del 28 dic).
- **DLP de Purview para Cowork**: lanzado en oct 2026 (570845); se amplía a archivos en prompts (580459) y a contenido ya clasificado (582559) entre ene y mar de 2027.
- **Copilot Code** (GA desde mediados de dic 2026, MC1587361): ajustes de ubicación de ejecución, aprobación automática y Sandbox dentro de los controles generales de Copilot.
- **Conectores federados con escritura** (dic 2026): los administradores pueden revisar y desactivar en el centro de administración los conectores que pueden escribir o borrar.
- **Claude Fable 5.1** requiere activación explícita del administrador (opt-in) y conlleva un requisito de retención de datos que garantiza que Anthropic no retiene prompts ni resultados cuando la organización lo activa.

---

## Interfaz de usuario

- **ago 2026** — Nueva pantalla de inicio del chat, diseño de respuesta más depurado y panel de navegación rediseñado en la app de Microsoft 365 Copilot (web y escritorio).
- Selección de texto en una respuesta del Chat (frase, párrafo o tabla) para pedir a Copilot que trabaje solo sobre ese fragmento.

---

## Fuentes consultadas

- [Microsoft 365 Roadmap](https://www.microsoft.com/es-es/microsoft-365/roadmap)
- [Microsoft 365 Blog — Work IQ APIs](https://www.microsoft.com/en-us/microsoft-365/blog/2026/06/02/announcing-the-new-work-iq-apis/)
- [Microsoft 365 Blog — Copilot Cowork GA](https://www.microsoft.com/en-us/microsoft-365/blog/2026/06/16/copilot-cowork-is-now-generally-available/)
- [Microsoft Community Hub — Claude Opus 5 en M365 Copilot](https://techcommunity.microsoft.com/blog/microsoft365copilotblog/available-today-anthropic-claude-opus-5-in-microsoft-365-copilot/4540524)
- [Microsoft Community Hub — Claude Fable 5 en M365 Copilot](https://techcommunity.microsoft.com/blog/microsoft365copilotblog/available-today-anthropic-claude-fable-5-in-microsoft-365-copilot/4526832)
- [Microsoft Community Hub — What's new in Copilot (agosto 2026)](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%E2%80%99s-new-in-microsoft-copilot--august-2026/4551960)
- [Microsoft Community Hub — What's new in Copilot in SharePoint (septiembre 2026)](https://techcommunity.microsoft.com/blog/spblog/whats-new-in-copilot-in-sharepoint-september-2026/4535422)
- [Neowin — Novedades de agosto 2026](https://www.neowin.net/news/here-are-all-the-new-features-added-to-microsoft-365-copilot-in-august-2026/)
- [M365 Admin — Power BI y CSV/TSV en Copilot Notebooks](https://m365admin.handsontek.net/microsoft-copilot-microsoft-365-power-bi-reports-references-copilot-notebooks/)
- [Windows Forum — Deep Citations](https://windowsforum.com/windows-news.4/microsoft-365-copilot-deep-citations-preview-in-august-2026.436081/)
- [Windows Forum — Excel Canvas](https://windowsforum.com/windows-news.4/excel-canvas-what-microsofts-2026-roadmap-promises.443985/)
- [Microsoft Support — Brand Kit en Copilot](https://support.microsoft.com/en-us/microsoft-365-copilot/create-and-manage-official-brand-kits-in-the-microsoft-365-copilot-app)
- [Microsoft 365 Message Center — MC1473166](https://mc.merill.net/message/MC1473166)
- [Microsoft Tech Community — What's new in Microsoft Copilot (octubre 2026)](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%E2%80%99s-new-in-microsoft-copilot--october-2026/4568528)
- [Microsoft Learn — Release notes de Microsoft 365 Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes)
- [Windows Report — Novedades de Copilot en octubre 2026](https://windowsreport.com/microsoft-outlines-new-copilot-features-added-in-october-2026/)
- [Microsoft Copilot Blog — Copilot at Microsoft Ignite 2026](https://www.microsoft.com/en-us/copilot/blog/2026/11/17/copilot-at-microsoft-ignite-expanding-whats-possible-with-intelligence-built-for-work/)
- [Microsoft Dynamics 365 Blog — Dynamics 365 in Copilot (Ignite 2026)](https://www.microsoft.com/en-us/dynamics-365/blog/business-leader/2026/11/17/microsoft-ignite-2026-introducing-dynamics-365-in-copilot/)
- [Windows Blog Japón — Claude Fable 5.2 en Microsoft Copilot](https://blogs.windows.com/japan/2026/11/17/available-today-anthropic-claude-fable-5-2-in-microsoft-copilot-4571829/)
- [ERP Today — Claude en el EU Data Boundary](https://erp.today/microsoft-plans-claude-processing-inside-eu-data-boundary/)
- [UC Today — Anthropic activado por defecto en M365 Copilot](https://www.uctoday.com/unified-communications/microsoft-365-copilot-to-enable-anthropic-models-by-default-what-compliance-leads-need-to-know/)
- [A Guide to Cloud — Novedades de Copilot en noviembre 2026](https://www.aguidetocloud.com/blog/microsoft-365-copilot-november-2026-updates/)
- [T-Minus365 — Novedades de Microsoft 365 en noviembre 2026](https://tminus365.com/whats-new-in-microsoft-365-november-2026-updates/)
- [ChangePilot — Novedades de noviembre 2026](https://changepilot.cloud/blog/november-2026-microsoft-365-updates-copilot-billing-code-more)
- [Microsoft SharePoint Blog — What's New in Copilot in SharePoint (diciembre 2026)](https://techcommunity.microsoft.com/blog/spblog/whats-new-in-copilot-in-sharepoint-december-2026/4535424)
- [Releasebot — Notas de versión de Microsoft Copilot](https://releasebot.io/updates/microsoft/microsoft-copilot)
- [The Win Central — Novedades de Copilot en noviembre 2026](https://thewincentral.com/whats-new-in-microsoft-copilot-november-2026-updates/)
- [Notebookcheck — Claude activado en la UE y el Reino Unido el 9 dic](https://www.notebookcheck.net/Microsoft-365-Copilot-turns-on-Claude-in-EU-and-UK-on-December-9.1449506.0.html)
- [Channel Insider — Claude por defecto en el Reino Unido](https://www.channelinsider.com/ai/news-microsoft-claude-uk-copilot-default-december-9-emea/)
- [Our Cloud Network — Microsoft actualiza las reglas de Claude en la UE](https://ourcloudnetwork.com/microsoft-updates-eu-rollout-rules-for-anthropics-claude-in-copilot/)
- [Copilot at Work — Anthropic está en el EU Data Boundary, tu tenant quizá no](https://copilotatwork.substack.com/p/anthropic-is-in-the-eu-data-boundary)
- [Microsoft 365 Message Center — MC1562277 (Copilot en canales de Teams)](https://mc.merill.net/message/MC1562277)
- [Microsoft 365 Message Center — MC1536062 (agentes de Word, Excel y PowerPoint)](https://mc.merill.net/message/MC1536062)
- [Computing — Nuevo retraso de la facturación por uso de Copilot](https://www.computing.co.uk/news-network/2026/microsoft-delays-copilot-usage-based-billing-again)
- [Microsoft 365 Message Center — MC1595002 (Grok a través de SpaceXSI)](https://mc.merill.net/message/MC1595002)
- [Microsoft 365 Message Center — MC1587361 (Copilot Code, disponibilidad general)](https://mc.merill.net/message/MC1587361)
- [Microsoft 365 Message Center — MC1557754 (Copilot Credits al llegar al límite de uso)](https://mc.merill.net/message/MC1557754)
- [Microsoft 365 Message Center — MC1579701 (Brand Kits en Copilot Cowork)](https://mc.merill.net/message/MC1579701)
- [Microsoft 365 Message Center — MC1559638 (Copilot Workspaces)](https://mc.merill.net/message/MC1559638)
- [UC Today — Grok activado por defecto el 21 ene 2027](https://uctoday.com/microsoft-grok-copilot-setting-defaults-on-january-21)
- [Microsoft 365 Roadmap — API pública de elementos](https://www.microsoft.com/releasecommunications/api/v1/m365)
- [Microsoft 365 Message Center — MC1546354 (visibilidad de Cowork, Code y Autopilot)](https://mc.merill.net/message/MC1546354)
- [Microsoft 365 Message Center — MC1575964 (correos de bienvenida de Copilot)](https://mc.merill.net/message/MC1575964)
- [Microsoft Learn — Mistral AI Large en Copilot Cowork](https://learn.microsoft.com/en-us/copilot/implement/mistral-ai-large)

---

## Historial de actualizaciones de este documento

- **2026-12-28**: Primera revisión con los datos de la API del roadmap. Añadidos: Service Agent en Frontier (7 dic), flujos de trabajo con IA en SharePoint, Cowork y su DLP para GCC High, elementos de diciembre sin recoger (DLP para Cowork, datos de Edge en Copilot, Work IQ, selector de modelo en SharePoint/OneDrive), Mistral Large en Cowork y dos avisos para enero de 2027: visibilidad de Cowork/Code/Autopilot (MC1546354) y correos de bienvenida (MC1575964). Cancelado: Customer Context en Dynamics 365 Sales.
- **2026-12-21**: Sin anuncios nuevos en la página del roadmap. Nueva sección sobre **Grok (SpaceXSI) como subprocesador** (MC1595002): ajuste desde el 15 dic, activado por defecto el 21 ene 2027 fuera de la UE/AELC, de pago con Copilot Credits. Añadidos: disponibilidad general de Copilot Code (MC1587361), Copilot Credits al llegar al límite de uso de un modelo (MC1557754), Brand Kits en Cowork (MC1579701), GA de Copilot Workspaces (MC1559638), notas de versión del 15 dic (Zendesk, Edge), informes de uso y Copilot sin suscripción base de Microsoft 365 desde el 1 dic.
- **2026-12-14**: Sin anuncios nuevos en la página del roadmap. **Corregida** la sección de Claude en el EU Data Boundary: desde el 9 dic solo Opus 5.5 y Sonnet 5.5 se procesan en la UE; los tenants que ya tenían Claude activado quedan en "Models hosted within and outside the EU" (no pasan solos a la UE); el flex routing puede sacar la inferencia de la UE. Añadidos: Copilot en canales de Teams (public preview, MC1562277), retirada de los agentes de Word/Excel/PowerPoint a favor de la edición en Chat (MC1536062), subagentes y modo rápido en Cowork, informe de uso de agentes y nuevo aplazamiento de la facturación por uso de Copilot Business a enero–marzo de 2027.
- **2026-12-07**: Sin anuncios nuevos en la página del roadmap. Nueva sección de diciembre (notas de versión del 1 dic: conectores federados con escritura, rediseño de Copilot en Teams, agente de Planner, @clean-data en Excel, estilos de una presentación adjunta en PowerPoint; Copilot en SharePoint de diciembre; despliegues del resumen de noviembre: memoria, interpretación consecutiva en Teams, diapositivas interactivas, plugin de RR. HH.). Ampliada la sección de Claude en el EU Data Boundary: aviso MC1546435 para el Reino Unido, retirada de la opción "Copilot in Microsoft 365 apps only" y pasos para desactivarlo antes del 9 dic.
- **2026-11-30**: Añadido Claude Fable 5.2 (11 nov, despliegue en Cowork y Copilot Studio); nueva sección sobre Claude en el EU Data Boundary (activación por defecto el 9 dic 2026, opt-out previo); nueva sección de novedades de noviembre (Skills en Chat GA, acciones de escritura en conectores GA, navegador integrado, contenido autorizado en Copilot Search, aprobación de Copilot Credits, retención de memorias en Purview, límite de créditos en Copilot Business) y estado de las listas "Ya disponible"/"Próximamente" del roadmap.
- **2026-11-23**: Nueva sección de Microsoft Ignite 2026: GA de Home, Office en Copilot y Copilot Managed Runtime; Code (GA en semanas); Autopilot y Workspaces en Frontier; Today en private preview; Auto para elegir modelo; plugins de Dynamics 365 y Salesforce; Agent 365 Business Analytics y Cost Management; cambios de licencias.
- **2026-11-16**: Añadido Copilot para información financiera (public preview, 29 oct 2026) y nueva sección con el resumen de octubre 2026 (Copilot Workspaces, Home con Autopilot, skills en Chat, limpieza de datos en Excel, Sonnet 5.5 en PowerPoint, Markdown en Word, GCC) y el despliegue de Office en Copilot (MC1530611, mediados de noviembre).
- **2026-11-09**: Añadidos Claude Opus 5.5, GPT-6 Sol y GPT-6 Astra, y la sección de novedades sept–oct 2026 (nuevo Copilot Home/Code/Autopilot, Office en Copilot, Copilot Studio apps, Contact Center Intelligence, Copilot legal, ERP agéntico en Dynamics 365).
- **2026-09-21**: Añadido Claude Fable 5.1 como nuevo modelo en Copilot Cowork/Studio, capacidades de Planner en Copilot Cowork, nueva sección de PowerPoint (Brand Kit y Skills de Brand Kit en Markdown) y actualización de Excel Canvas con calendario de disponibilidad general (septiembre 2026).
- **2026-09-14**: Creación inicial del documento a partir de la revisión del roadmap de Microsoft 365 (novedades de junio a septiembre de 2026: modelos Claude/GPT, Copilot Cowork GA, Work IQ APIs, Copilot Notebooks, Deep Citations, SharePoint/OneDrive, Teams, Word/Outlook, Excel, gobernanza y UI).
