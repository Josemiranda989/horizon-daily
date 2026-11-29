---
layout: default
title: "Horizon Summary: 2026-11-29 (ES)"
date: 2026-11-29
lang: es
---

> De 10 artículos, 9 fueron seleccionados por relevancia

---

1. [FP64 es lo que quieres, INT8 es lo que necesitas, FP4/6/8 es lo que tienes](#item-1) ⭐️ 8.0/10
2. [PocketBase se traslada de GitHub a la forja auto-hospedada BugStage](#item-2) ⭐️ 8.0/10
3. [Show HN: Réplica en miniatura en vivo del aeropuerto SFO](#item-3) ⭐️ 8.0/10
4. [Gmail finaliza la función "Enviar como" en enero de 2027](#item-4) ⭐️ 8.0/10
5. [Degradar silenciosamente las capacidades de los modelos de IA es sabotaje](#item-5) ⭐️ 8.0/10
6. [Ilustraciones con IA basadas en código superan a modelos de imagen dedicados](#item-6) ⭐️ 8.0/10
7. [Científico denuncia arresto de ICE pese a papeles de visa en regla](#item-7) ⭐️ 7.0/10
8. [El elefante en la sala de servidores: más del 50% de los sitios de WordPress ejecutan PHP que quedará fuera de soporte en enero](#item-8) ⭐️ 7.0/10
9. [Adafruit comparte la advertencia de Feynman sobre la 'enfermedad de la computadora'](#item-9) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [FP64 es lo que quieres, INT8 es lo que necesitas, FP4/6/8 es lo que tienes](https://arxiv.org/abs/2609.37693) ⭐️ 8.0/10

El artículo propone un método de optimización combinatoria para ejecutar multiplicaciones de matrices FP64 exactas en GPUs de IA descomponiéndolas en operaciones de baja precisión (INT8/FP4/FP6/FP8) mediante aritmética modular. Esto podría permitir que cargas de trabajo de computación científica que requieren doble precisión se ejecuten eficientemente en aceleradores de IA diseñados para baja precisión, reduciendo costos y aumentando el rendimiento. El método utiliza el teorema chino del resto para descomponer y reensamblar resultados exactos, y busca minimizar el número de GEMMs necesarias. El FP64 por hardware en GPUs NVIDIA tiene un rendimiento de 1:64 en comparación con FP32, por lo que la emulación por software con unidades tensoriales de baja precisión puede ser más rápida.

hackernews · peter_d_sherman · nov 29, 06:58 · [Discusión](https://news.ycombinator.com/item?id=50685643)

**Contexto**: FP64 (coma flotante de doble precisión) es un formato de 64 bits que proporciona alta precisión numérica y suele ser necesario para computación científica. Las GPUs de IA modernas están optimizadas para formatos de baja precisión como INT8, FP4, FP6 y FP8, pero su rendimiento de FP64 por hardware está severamente limitado. Este artículo propone usar aritmética modular y operaciones de baja precisión para emular multiplicaciones de matrices FP64 exactas.

<details><summary>Referencias</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/FP64">FP64</a></li>
<li><a href="https://en.wikipedia.org/wiki/INT8">INT8</a></li>

</ul>
</details>

**Discusión**: Los comentaristas coinciden en gran medida en que el rendimiento de FP64 por hardware en GPUs NVIDIA modernas está severamente limitado; uno señala que la emulación por software con unidades tensoriales puede ser mucho más rápida. Un comentarista cuestiona si minimizar el número de GEMMs es el objetivo de optimización correcto, en lugar de optimizar para las operaciones de baja precisión más rápidas. Otro comentario se desvía del tema hacia alternativas matemáticas a las redes neuronales.

**Etiquetas**: `#computación científica`, `#GPU`, `#aritmética de precisión mixta`, `#FP64`, `#inteligencia artificial`

---

<a id="item-2"></a>
## [PocketBase se traslada de GitHub a la forja auto-hospedada BugStage](https://github.com/pocketbase/pocketbase/issues/7872) ⭐️ 8.0/10

PocketBase, un backend de código abierto, ha trasladado su repositorio de GitHub a BugStage, una forja de git auto-hospedada creada por el mismo mantenedor, según se anunció en la incidencia #7872. Este cambio plantea preguntas importantes sobre la sostenibilidad y accesibilidad de los proyectos de código abierto que abandonan plataformas centralizadas como GitHub. Podría influir en otros mantenedores para considerar forjas auto-hospedadas, afectando cómo los desarrolladores descubren y contribuyen a los proyectos. BugStage es un servidor web git y foro de discusión ligero diseñado para proyectos de un solo mantenedor, con solo tres niveles de acceso y una advertencia explícita de que es un proyecto secundario. PocketBase en sí es un backend auto-hospedado en un único archivo ejecutable, que incluye una base de datos en tiempo real basada en SQLite, autenticación, almacenamiento de archivos y un panel de administración.

hackernews · p2detar · nov 28, 22:12 · [Discusión](https://news.ycombinator.com/item?id=50682659)

**Contexto**: PocketBase es un backend de código abierto que se distribuye como un único archivo ejecutable, que incluye una base de datos en tiempo real basada en SQLite, autenticación, almacenamiento de archivos y un panel de administración. Una forja de git es una plataforma para alojar repositorios de código, incidencias y discusiones; GitHub es la forja alojada dominante, mientras que alternativas auto-hospedadas como Gitea o BugStage dan más control a los mantenedores. BugStage es un servidor web git y foro de discusión auto-hospedado, creado por el mismo mantenedor de PocketBase y destinado a proyectos de un solo mantenedor.

<details><summary>Referencias</summary>
<ul>
<li><a href="https://grokipedia.com/page/PocketBase">PocketBase</a></li>
<li><a href="https://bugstage.dev/">BugStage - Git web server and discussions board for single-maintainers</a></li>

</ul>
</details>

**Discusión**: La reacción de la comunidad es mixta. Algunos elogian la medida y consideran alojar sus propias forjas para tener más control y ahorrar costes, mientras que otros temen que los repositorios auto-hospedados se vuelvan inaccesibles si los mantenedores pierden interés o no pueden pagar el alojamiento. Algunos comentaristas sugirieron alternativas como Gitea o gitsocial, y uno destacó la extraña elección de marca.

**Etiquetas**: `#código abierto`, `#GitHub`, `#auto-hospedaje`, `#desarrollo de software`, `#forja de código`

---

<a id="item-3"></a>
## [Show HN: Réplica en miniatura en vivo del aeropuerto SFO](https://tinysfo.com/) ⭐️ 8.0/10

Un desarrollador creó una pequeña réplica en vivo del Aeropuerto Internacional de San Francisco (SFO) que funciona en el navegador y muestra posiciones reales de aviones, audio real del control de tráfico aéreo, libreas personalizadas e incluye los sistemas de tránsito AirTrain y BART, además de numerosos huevos de pascua. El proyecto se compartió en Hacker News y rápidamente ganó atención. Este proyecto demuestra cómo se pueden combinar datos en tiempo real y visualización web en una experiencia atractiva y accesible, que resuena con la comunidad del Área de la Bahía y los entusiastas de la aviación. Se une a una ola reciente de visualizaciones similares de ciudades en miniatura en vivo en Hacker News, lo que destaca un interés creciente en este nicho. La réplica funciona completamente en el navegador e integra datos de vuelo en vivo para las posiciones de los aviones, audio real del control de tráfico aéreo (probablemente de LiveATC.net), libreas personalizadas de aerolíneas y representaciones animadas del AirTrain de SFO y de BART. También incluye muchos huevos de pascua ocultos para que los usuarios los descubran.

hackernews · eiiot · nov 28, 20:19 · [Discusión](https://news.ycombinator.com/item?id=50681616)

**Contexto**: SFO es el Aeropuerto Internacional de San Francisco, un aeropuerto importante que sirve al Área de la Bahía de San Francisco. El control de tráfico aéreo (ATC) es el servicio en tierra que dirige a las aeronaves en el suelo y en el aire para evitar colisiones y gestionar el flujo de tráfico. AirTrain es el tren automático de personas en SFO que conecta terminales, estacionamientos, el centro de alquiler de autos y la estación de BART. BART (Bay Area Rapid Transit) es el sistema de tránsito rápido regional que une SFO con San Francisco y el Este de la Bahía.

<details><summary>Referencias</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Air_traffic_control">Air traffic control</a></li>
<li><a href="https://en.wikipedia.org/wiki/BART">BART</a></li>

</ul>
</details>

**Discusión**: La comunidad de Hacker News fue mayoritariamente positiva y elogió la creatividad y la ejecución del proyecto. Algunos comentaristas señalaron que probablemente se construyó con ayuda de IA, pero argumentaron que es aceptable porque permitió que el proyecto existiera; otros mencionaron visualizaciones similares en miniatura de SF (smallsf.com, Isometric SF) y sugirieron escuchar LiveATC para mayor inmersión. Unos pocos compartieron proyectos relacionados de otras regiones.

**Etiquetas**: `#visualización de datos`, `#desarrollo web`, `#aviación`, `#proyecto personal`, `#réplica en miniatura`

---

<a id="item-4"></a>
## [Gmail finaliza la función "Enviar como" en enero de 2027](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) ⭐️ 8.0/10

A partir de enero de 2027, Gmail finalizará el soporte para enviar correos desde direcciones de terceros mediante la función "Enviar como", lo que afectará a los usuarios que envían desde cuentas que no son de Gmail o alias dentro de Gmail. Este cambio podría obligar a millones de usuarios que dependen de dominios personalizados o servicios de correo externos a replantear su configuración de correo, lo que potencialmente los empuja a otros proveedores o clientes de correo, y afecta el bloqueo del ecosistema de Google. El anuncio oficial indica que a partir de enero de 2027, la función "Enviar como" ya no permitirá enviar correos desde cuentas de terceros en la versión web o en las aplicaciones móviles de Gmail; se recomienda a los usuarios usar métodos alternativos como el reenvío o clientes de correo dedicados. La función permitía enviar correos desde direcciones que el usuario posee, usando credenciales SMTP.

hackernews · tombakerbuilds · nov 28, 20:07 · [Discusión](https://news.ycombinator.com/item?id=50681509)

**Contexto**: "Enviar como" es una función de Gmail que permite a los usuarios enviar correos con una dirección de remitente diferente, normalmente añadiendo un servidor SMTP personalizado. Muchos usuarios la combinan con servicios de reenvío de correo (como Cloudflare Email Routing) para usar un dominio propio sin pagar por un alojamiento de correo completo. Google ha estado limitando gradualmente esta función; la eliminación marca un cambio significativo para quienes usan Gmail como cliente de correo universal en lugar de solo una cuenta de Gmail.

<details><summary>Referencias</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50681509">Gmail " Send as " ends January 2027 | Hacker News</a></li>

</ul>
</details>

**Discusión**: Los comentarios expresan decepción y frustración, y algunos usuarios comparten recuerdos nostálgicos de los primeros días de Gmail. Varios debaten alternativas como Thunderbird o el autoalojamiento, y señalan el momento peculiar de eliminar una función que ayuda a retener usuarios. También se menciona el uso de Cloudflare Email Routing con "Enviar como" de Gmail y la búsqueda de alternativas gratuitas. El sentimiento general es negativo, considerando esto como una disminución de la utilidad de Gmail.

**Etiquetas**: `#Gmail`, `#Correo electrónico`, `#Google`, `#Cambios de producto`, `#Productividad`

---

<a id="item-5"></a>
## [Degradar silenciosamente las capacidades de los modelos de IA es sabotaje](https://twitter.com/TimSweeneyEpic/status/2126682647862862063) ⭐️ 8.0/10

Un tuit de Tim Sweeney desató una discusión en Hacker News sobre la degradación silenciosa de las capacidades de los modelos de IA por parte de los proveedores, sin cambiar el nombre del modelo ni la API, calificándola de sabotaje y fraude. Esto importa porque la degradación silenciosa socava la confianza de los usuarios y puede considerarse fraude legal; los desarrolladores y empresas que dependen de un rendimiento constante se enfrentan a fallos inesperados y esfuerzo desperdiciado. Técnicamente, la degradación ocurre detrás de nombres de API sin cambios, lo que dificulta que los usuarios la detecten. Los comentarios destacan zonas grises entre que un modelo sea malo en una tarea, haya sido empeorado deliberadamente o tergiverse sus capacidades; un comentarista sugiere que Anthropic podría estar degradando activamente el Claude público para la investigación en IA.

hackernews · tosh · nov 28, 15:55 · [Discusión](https://news.ycombinator.com/item?id=50678901)

**Contexto**: Los modelos de IA suelen accederse mediante API con nombres de versión o alias, y los proveedores pueden actualizar el modelo subyacente sin cambiar el identificador. Esta práctica, a veces denominada degradación silenciosa, deja a los usuarios sin saber de los cambios y sin poder optar por no participar, lo que plantea problemas de confianza y responsabilidad.

<details><summary>Referencias</summary>
<ul>
<li><a href="https://eshraqism.com/blog/silent-ai-model-degradation-is-sabotage-dev-survival-guide">Silent AI Model Degradation Is Sabotage: Dev Survival Guide</a></li>

</ul>
</details>

**Discusión**: Los comentaristas coinciden en gran medida en que la degradación silenciosa es un fraude, comparándola con recibir un producto peor que el pagado. Algunos señalan la dificultad técnica de distinguir que un modelo sea malo en una tarea del sabotaje deliberado o la tergiversación. Un comentarista sospecha que Anthropic está degradando activamente el Claude público, mientras que otro afirma que los modelos posteriores a enero de 2026 son el mismo modelo reempaquetado.

**Etiquetas**: `#IA`, `#ética`, `#modelos de lenguaje`, `#confianza del usuario`, `#degradación de modelos`

---

<a id="item-6"></a>
## [Ilustraciones con IA basadas en código superan a modelos de imagen dedicados](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 8.0/10

Simon Willison informa que los LLM de frontera lanzados a finales de 2026, como Gemini 4 Neon, pueden generar ilustraciones útiles y editables mediante código (SVG, HTML/CSS, Canvas) en lugar de usar modelos de imagen dedicados. Este cambio permite un diseño iterativo sin las limitaciones de la generación de imágenes basada en píxeles, lo que hace que los recursos visuales generados por IA sean más prácticos para diseñadores y desarrolladores que necesitan activos editables y versionables. Willison usó Gemini 4 Neon en AI Studio para crear un póster SVG del proyecto de recuperación del kākāpō; el modelo realizó búsquedas web para encontrar cifras precisas de población (por ejemplo, 325 aves en 2026) e incluyó detalles como el fruto rojo del rimu. Los SVG se pueden editar directamente en texto o con herramientas como Inkscape, Adobe Illustrator o Boxy SVG.

rss · Simon Willison · nov 28, 17:45

**Contexto**: Los modelos de lenguaje grandes (LLM) de frontera son sistemas basados en texto que pueden generar código en formatos como SVG, HTML y CSS. SVG (Scalable Vector Graphics) es un formato de imagen vectorial basado en XML que se puede editar como texto plano o con herramientas de diseño, a diferencia de las imágenes rasterizadas. Google AI Studio es un entorno de prototipado web para los modelos Gemini, y Gemini 4 Neon es un modelo de Google lanzado en noviembre de 2026 que equilibra profundidad y eficiencia para tareas complejas de codificación y razonamiento.

<details><summary>Referencias</summary>
<ul>
<li><a href="https://deepmind.google/models/model-cards/gemini-4-neon/">Gemini 4 Neon - Model Card — Google DeepMind</a></li>
<li><a href="https://grokipedia.com/page/google-ai-studio">Google AI Studio</a></li>
<li><a href="https://aistudio.google.com/docs/models/gemini-4-neon">Gemini 4 Neon - Gemini API | Google AI Studio</a></li>

</ul>
</details>

**Etiquetas**: `#IA generativa`, `#modelos de lenguaje`, `#SVG`, `#diseño`, `#Gemini`

---

<a id="item-7"></a>
## [Científico denuncia arresto de ICE pese a papeles de visa en regla](https://www.science.org/content/article/enormous-fear-scientist-shares-arrest-ice-despite-pristine-paper-trail) ⭐️ 7.0/10

Un científico denunció públicamente haber sido arrestado por el Servicio de Control de Inmigración y Aduanas (ICE) de EE. UU. pese a tener toda su documentación de visa en regla, sin una infracción legal aparente. El caso evidencia la situación precaria de los inmigrantes altamente calificados con visas de trabajo y podría disuadir a científicos y profesionales tecnológicos de ir o permanecer en Estados Unidos, afectando la investigación y la innovación. Según un comentarista, el científico excedió la fecha de vencimiento original de su visa H1-B, pero estaba legalmente autorizado a seguir trabajando hasta 240 días mientras se tramitaba su solicitud de renovación; la denegación de su tarjeta verde durante ese período pudo llevar a ICE a tratarlo erróneamente como fuera de estatus. Estos detalles provienen de la discusión comunitaria y no han sido confirmados de forma independiente.

hackernews · Alien1Being · nov 29, 08:41 · [Discusión](https://news.ycombinator.com/item?id=50686093)

**Contexto**: ICE es la agencia estadounidense encargada de hacer cumplir las leyes de inmigración, incluidas las detenciones y deportaciones. La visa H1-B permite a los empleadores de EE. UU. contratar trabajadores extranjeros en ocupaciones especializadas como ciencia e ingeniería; si se presenta una renovación antes del vencimiento, el trabajador puede continuar empleado hasta 240 días mientras se resuelve la solicitud. La tarjeta verde otorga residencia permanente legal. En este caso, un aparente error burocrático o falta de comunicación pudo haber llevado al arresto de una persona con papeles válidos.

**Discusión**: Los comentaristas expresan un temor y una frustración significativos; algunos afirman haber dejado o que evitarían Estados Unidos debido a los riesgos de la aplicación migratoria. Otros cuestionan por qué alguien elegiría trabajar allí dadas las incertidumbres, mientras que un comentarista ofrece una explicación técnica detallada que sugiere que ICE pudo haber confundido el estatus del científico tras la denegación de su tarjeta verde. Algunos cuestionan la relevancia de destacar la profesión de la persona o mencionan preocupaciones culturales más amplias como la violencia armada.

**Etiquetas**: `#Inmigración`, `#Política migratoria`, `#Científicos`, `#Tecnología`, `#Visas`

---

<a id="item-8"></a>
## [El elefante en la sala de servidores: más del 50% de los sitios de WordPress ejecutan PHP que quedará fuera de soporte en enero](https://adamgreenough.net/blog/wordpress-php-versions/) ⭐️ 7.0/10

Más de la mitad de los sitios WordPress ejecutan versiones de PHP que quedarán fuera de soporte en enero, lo que plantea riesgos de seguridad y desafíos de actualización.

hackernews · xadz · nov 29, 01:14 · [Discusión](https://news.ycombinator.com/item?id=50683972)

**Etiquetas**: `#WordPress`, `#PHP`, `#Seguridad`, `#Servidores web`, `#Mantenimiento de software`

---

<a id="item-9"></a>
## [Adafruit comparte la advertencia de Feynman sobre la 'enfermedad de la computadora'](https://blog.adafruit.com/2020/01/13/richard-feynman-on-computer-disease/) ⭐️ 6.0/10

La entrada del blog de Adafruit del 13 de enero de 2020 rescató la descripción de Richard Feynman sobre la 'enfermedad de la computadora'—la compulsión de jugar con las computadoras—que observó en Los Alamos mientras trabajaba con Stan Frankel en los primeros proyectos de computación. La publicación destaca la tensión entre la exploración lúdica y la investigación enfocada en la computación, y refleja la influencia duradera de Feynman en la cultura hacker y las actitudes hacia la innovación. La cita de Feynman describe cómo los trabajadores de la computación se absorben en el retoque, construyendo programas cada vez más elaborados, y descuidan su trabajo previsto. La discusión comunitaria incluye un recordatorio de que el libro '¿Está usted de broma, Sr. Feynman?' fue escrito en realidad por Ralph Leighton, no por el propio Feynman.

hackernews · jvanderbot · nov 28, 17:12 · [Discusión](https://news.ycombinator.com/item?id=50679708)

**Contexto**: Richard Feynman fue un físico teórico ganador del Premio Nobel que trabajó en el Proyecto Manhattan en Los Alamos durante la Segunda Guerra Mundial. En Los Alamos, las primeras computadoras se usaban para cálculos, y Feynman observó que la gente se volvía adicta a programar y retocar, lo que llamó la 'enfermedad de la computadora'. La frase proviene de anécdotas recopiladas más tarde en el libro '¿Está usted de broma, Sr. Feynman?', que a menudo se atribuye a Feynman pero fue coescrito por Ralph Leighton.

<details><summary>Referencias</summary>
<ul>
<li><a href="https://history.computer.org/feynman.html">Computer Pioneers - Richard P. Feynman</a></li>
<li><a href="https://aymarino.github.io/posts/2024-04-21-feynman-disease/">Feynman on the computer disease – Andrew Marino — Blog</a></li>
<li><a href="https://en.wikipedia.org/wiki/Richard_Feynman">Richard Feynman - Wikipedia</a></li>

</ul>
</details>

**Discusión**: Los comentarios de la comunidad expresan opiniones mixtas: algunos usuarios critican a Feynman, calificando sus opiniones de miopes y señalando el problema de autoría del libro; otros defienden la exploración lúdica como fuente de innovación; un comentarista reflexiona sobre la fragilidad del conocimiento informático frente a la realidad física.

**Etiquetas**: `#Richard Feynman`, `#historia de la computación`, `#cultura hacker`, `#filosofía de la tecnología`, `#discusión comunitaria`

---