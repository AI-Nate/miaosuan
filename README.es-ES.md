

# 庙算 Miaosuan

![miaosuan — antigua estrategia, decisiones diarias](docs/images/miaosuan-card.png)

> "El general que gana la batalla realiza muchos cálculos en su templo antes de que se libre la batalla." —— *El Arte de la Guerra, Sun Tzu, Capítulo: Planificación*
>
> *"The general who wins the battle makes many calculations in his temple before the battle is fought."*

**Un sistema (harness) de revisión estratégica diaria de código abierto para agentes de IA.**
**Un harness de revisión estratégica de código abierto que te obliga a tomar decisiones cada día.**

Este **no es** otro paquete de prompts del Arte de la Guerra. Es un *harness* funcional: un ciclo diario que lee lo que realmente sucedió, lo interpreta a través de una doctrina estratégica enchufable, fuerza que cada insight se convierta en una acción y comprime tus decisiones estancadas en una tarjeta de decisión de 30 segundos. Los Siete Clásicos Militares (武经七书) se incluyen como su primer paquete de doctrinas.

Esto **no es** otro paquete de prompts de táctica militar. Es un harness que realmente funciona: lee lo que ocurrió diariamente → lo interpreta línea por línea con una doctrine enchufable → obliga a que cada interpretación se convierta en acción → comprime las decisiones pendientes en una tarjeta de 30 segundos para tomar una decisión final. Los Siete Clásicos Militares son el primer doctrine incluido de fábrica.

---

## ¿Cómo se ve?

Cuando una decisión se estanca por más de 3 días, el harness deja de analizar y te entrega esto — respondible con una sola palabra:

![decision digest card](docs/images/digest-card-example.png)

*(Ejemplo completamente ficticio. Observa lo que hace: triaje honesto — te indica que esta decisión NO debe forzarse hoy, y pide la única palabra que realmente se necesita.)*

## ¿Por qué un harness y no un prompt?

Pídele a cualquier LLM "analyze my company with Sun Tzu" y obtendrás un ensayo. Los ensayos no dirigen empresas. Lo que genera intereses compuestos es un **bucle**:

```mermaid
flowchart LR
    A["1 · GATHER<br/>window activity"] --> B["2 · INTERPRET<br/>doctrine lenses"]
    B --> C["3 · FORCE<br/>每条解读必落<br/>所以应该 action"]
    C --> D["4 · UPDATE<br/>five rolling<br/>strategy files"]
    D --> E["5 · ESCALATE<br/>stalled decisions →<br/>30-second digest"]
    E -->|"human replies<br/>in one word"| A
```

Preguntarle casualmente al modelo "analiza mi empresa con El Arte de la Guerra" te da un ensayo. Los ensayos no gestionan empresas. Lo que se acumula es este **ciclo** de arriba: las interpretaciones se fuerzan a convertirse en acciones, las acciones se asientan en archivos estratégicos rotativos, las decisiones estancadas se comprimen en tarjetas de 30 segundos, y la respuesta de una palabra del humano se alimenta de nuevo al siguiente ciclo.

## ¿Qué incluye el paquete?

| Path | Qué es |
|---|---|
| `SKILL.md` | La habilidad de revisión estratégica diaria (compatible con Claude Code / OpenClaw) |
| `templates/strategy/` | Los cinco archivos estratégicos rotativos: Situación · Impulso principal · Pendiente · Líneas rojas · Registro de cambios |
| `templates/digest.md` | El formato de tarjeta de decisión "N decisiones · 30 segundos" |
| `doctrines/wujing/` | ★ Paquete insignia: Siete Clásicos Militares destilados en 35 lentes operativos |
| `books/` | La capa de origen: notas de estudio completas por capítulo de los siete clásicos (114 archivos) |
| `doctrines/` | Especificación de plugin — escribe tu propio paquete (¿Estoico? ¿Munger? ¿Boyd?) |
| `examples/` | Un ejemplo ficticio completo: revisión diaria + resumen de decisiones |
| `docs/` | Guías de configuración |

## Inicio rápido (≤5 min)

**La ruta más rápida: deja que tu agente lo instale.** Clona el repositorio, abre tu agente de código en tu espacio de trabajo y pega:

```
I cloned https://github.com/AI-Nate/miaosuan to ./miaosuan.
Install it: copy SKILL.md + doctrines/ + templates/ into this workspace's
skills location (.claude/skills/miaosuan/ for Claude Code), bootstrap
strategy/ from templates/strategy/, then walk me through filling in my
fronts and bets. Finally run a first review over this week.
```

Tu agente lee la documentación y hace el resto. Clona el repositorio, pícale el texto anterior a tu agente; él mismo lo instalará y te guiará en tu primera revisión.

**Ruta manual:**

1. Clona este repositorio.
2. Copia `templates/strategy/` en el espacio de trabajo de tu agente como `strategy/`.
3. Instala `SKILL.md` como una habilidad — guías por plataforma: [`docs/setup-claude-code.md`](docs/setup-claude-code.md) · [`docs/setup-openclaw.md`](docs/setup-openclaw.md) · [`docs/setup-any-agent.md`](docs/setup-any-agent.md) (Cursor, Codex CLI, aider, cualquier herramienta que lea markdown).
4. Ejecútalo una vez manualmente: *"Run miaosuan over what happened this week."*
5. Conéctalo a un cron diario. A partir de ahora, tu agente te informará como un oficial de estado mayor, no como un chatbot.

## Los cinco archivos estratégicos

Archivos rotativos, actualizados en cada revisión — la memoria institucional del agente sobre la *estrategia*, separada de su memoria de *hechos*:

- **Situación (态势)** — dónde se encuentra cada frente en este momento
- **Impulso principal (主攻)** — las 1–3 apuestas a las que sirve todo lo demás
- **Pendiente (未决)** — decisiones en espera de la intervención humana, con contadores de antigüedad
- **Líneas rojas (红线)** — cosas que el agente nunca debe hacer o recomendar
- **Registro de cambios (变更记录)** — cada cambio estratégico, con fecha, en una línea

## Paquetes de doctrina

Un paquete de doctrina = una carpeta de **lentes**. Cada lente: una cita de origen, una reformulación en lenguaje sencillo, *situaciones detonantes* y una plantilla de acción de "por lo tanto, debería". El harness selecciona los lentes que coinciden con los eventos del día — nunca te volcará todo el libro.

Contribuye con tu propio paquete vía PR: `doctrines/<tu-paquete>/`. Especificación en [`doctrines/README.md`](doctrines/README.md). Buscados: `stoic/`, `munger/`, `boyd-ooda/`.

## Preguntas frecuentes

**¿Necesita claves API o cuentas?** No. Es markdown + tu entorno de ejecución de agente existente.
**¿Se envían mis datos a algún lado?** No. Todo permanece en tu espacio de trabajo. El harness lee lo que le proporcionas.
**¿Por qué clásicos militares chinos?** Son la literatura más densa sobre toma de decisiones jamás escrita para operar bajo incertidumbre con recursos limitados — y son de dominio público.

## 道 (Dao) · Ética y uso responsable

El primero de los cinco factores de Sun Tzu es **道 (dao)** — la alineación moral que hace que las personas se muevan como una sola. Viene *antes* del terreno, el clima, el mando y el método (天·地·将·法). Un cálculo sin esto ya es perdedor, sin importar cuántas sumas realices.

En los cinco asuntos de Sun Tzu, **道** ocupa el primer lugar — anterior a cielo, tierra, general y método. Sin dao, por más que calcules, el resultado será la derrota.

Por lo tanto, el propósito de miaosuan es estrecho y deliberado:

- **Construir, no dañar.** Este harness existe para ayudarte a optimizar tu propia vida y trabajo — y, a través de ello, hacer el mundo un poco mejor para las personas a tu alrededor. **No es** una herramienta para dañar, engañar o tender trampas a nadie.
- **El bien es la estrategia más fuerte — para ti.** Si alguna vez te tentas a usarlo contra alguien, recuerda lo que realmente enseñan los clásicos: 得道多助,失道寡助. El camino legítimo y constructivo no es la opción "amable"; es la *ganadora*. La confianza, la reputación y la buena voluntad generan intereses compuestos; sus opuestos colapsan y te arrastran con ellos. Dañar es una operación a corto plazo que te cobra con intereses.
- **El harness mantiene esta línea.** Su doctrina predeterminada lee tu situación a través del 道 primero. Si le pides que te ayude a hacer algo malo, no redactará el plan — te mostrará, en términos sencillos, por qué la mejor jugada es también el mejor negocio.

El uso de miaosuan es acotado y claro: ayudarte a mejorar tu vida y trabajo, y con ello hacer el mundo circundante un poco mejor — no para dañar, engañar o tender trampas. Si surge esa idea, recuerda la enseñanza de los clásicos: **得道多助,失道寡助**. Hacer el bien no es una "opción amable", es **la ruta más rentable para ti mismo** — la reputación, la confianza y la bondad generan intereses compuestos; lo contrario colapsa y te arrastra consigo.

## ¿Quién lo creó?

miaosuan es la versión destilada y anonimizada del ciclo de revisión estratégica diaria detrás de la empresa real de una sola persona de **[AI Nate](https://ai-nate.com)** — el harness que lee la actividad diaria, la interpreta a través de una doctrina, fuerza que cada lectura se convierta en acción y comprime las decisiones estancadas en una tarjeta de 30 segundos. Se ejecutó en producción en una empresa real antes de ser open-source. El runtime es nuestro; **el harness — y la especificación de doctrina — es tuyo: MIT (skill/código), CC-BY-4.0 (paquetes de doctrina).**

庙算是 **[AI Nate](https://ai-nate.com)** 真实「一人公司」背后那套每日战略复盘循环的提炼与脱敏版——先在一家真公司的生产环境里天天跑,跑通了才开源。运行时是我们的;**这套 harness 和 doctrine 规范是你的:MIT(skill/代码)、CC-BY-4.0(doctrine 包)。**

## Aprende a construir esto — únete a AI Superpower

El harness te entrega el bucle; **integrarlo en cómo realmente gestionas las cosas — qué lentes confiar, qué escalar, cuándo dejar que una decisión espere — es un oficio que aprendes más rápido junto a personas que ya lo hacen.** **AI Superpower** es nuestra comunidad para aprender y construir con IA. Obtén la guía completa de cómo se cablea un ciclo real de revisión estratégica de extremo a extremo, intercambia paquetes de doctrina con otros constructores y construye junto a un cohorte en vivo.

**→ Únete a AI Superpower: [course-ai.app](https://course-ai.app/)**

El harness te da el bucle, **pero integrarlo en tu forma real de operar — en qué lentes confiar, qué escalar a tarjeta de decisión, qué decisiones pueden esperar — es un oficio que se aprende más rápido con quienes ya lo practican.** **AI Superpower** es nuestra comunidad para aprender y construir con IA: observa cómo se cablea un ciclo de revisión estratégica real de principio a fin, intercambia paquetes de doctrina con otros constructores y construye junto a un cohorte en vivo.

**→ Únete a la comunidad AI Superpower: [course-ai.app](https://course-ai.app/)**

## Agradecimientos

Los textos clásicos en `books/` se estudiaron a partir del **Chinese Text Project (中国哲学书电子化计划, [ctext.org](https://ctext.org))** — una biblioteca digital de acceso abierto de textos chinos premodernos creada por el Dr. Donald Sturgeon. Cada archivo de capítulo enlaza de vuelta a su página de origen allí. Si este proyecto te es útil, ctext.org merece una visita (y [apoyo](https://ctext.org/support)).

`books/` 中七书经文的研读底本来自**中国哲学书电子化计划([ctext.org](https://ctext.org))**——每个篇章文件头部都注明了对应的原文页链接。特此致谢。

## Licencia

Archivos de código y habilidades: [MIT](LICENSE). Documentos de doctrina (`doctrines/`): CC-BY-4.0. Los textos fuente clásicos son de dominio público; consulta los Agradecimientos para la edición digital utilizada.

---

*Construido ejecutándolo diariamente en una empresa real primero. Los ejemplos aquí son ficticios; la estructura es exactamente lo que se ejecuta en producción.*

*¿Aprendiendo a construir con IA? Ven a construir con nosotros → **[AI Superpower · course-ai.app](https://course-ai.app/)***
