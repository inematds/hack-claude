# Decepticon por dentro: el agente hacker que venció un captcha con dos mensajes de error

[![Decepticon por dentro: ¿tu sitio entrega la pista?](guia/assets/banner-es.jpg)](https://inematds.github.io/hack-claude/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Decepticon es un agente hacker de código abierto. En un laboratorio, superó en unos 18 minutos un captcha imposible de leer completo, porque el sitio respondía con dos mensajes de error distintos. Esta guía gratuita explica cómo trabaja y te ayuda a revisar si tu sitio entrega la misma pista. Es para quien tiene un sitio, una app o una API en línea y no es especialista en seguridad. Es solo para leer: no hay ningún programa que instalar.

El nombre `hack-claude` es solo la dirección de esta carpeta. Decepticon es de Bitter Security, y no de Anthropic. INEMA leyó las páginas y el código publicados, y no ejecutó Decepticon.

## 📖 Guía de uso

Guía completa: **https://inematds.github.io/hack-claude/guia/es/**

## Pídeselo a tu IA

Abre Claude Code o Codex en la carpeta de **tu** proyecto y pega el pedido de la [hoja 1](folhas/duas-mensagens.md) (en portugués). La IA solo lee el código y hace una lista de los puntos donde el inicio de sesión, el registro, el cupón, el captcha, el enlace de contraseña o la cookie responden distinto según el motivo del error, con archivo y línea.

La instrucción también está lista para copiar, en español, en la [guía](https://inematds.github.io/hack-claude/guia/es/#comecar).

## Cuánto cuesta

Leer es gratis, y no se cobra por uso. Si pegas el pedido listo en tu IA, la conversación gasta el límite del plan que ya tienes. Revisa el precio en el sitio oficial de cada una.

## Qué incluye el kit

Este kit sirve para que revises si tu sitio habla de más y si tu agente tiene quien lo frene. Para eso, recibes cuatro hojas cortas:

- **[Hoja 1: los dos mensajes de error](folhas/duas-mensagens.md):** la falla explicada con un portero, cuatro defensas y el pedido listo.
- **[Hoja 2: la nota de 98%](folhas/nota-de-98.md):** cinco preguntas para leer cualquier nota de una IA.
- **[Hoja 3: quién frena al agente](folhas/quem-segura-o-agente.md):** objetivo, aprobación, horario y registro, y cómo probar tu traba en una copia.
- **[Hoja 4: cuatro ideas para tu agente](folhas/quatro-ideias-para-o-seu-agente.md):** con un fragmento listo para el `CLAUDE.md` o el `AGENTS.md`.

## El caso del captcha

| Lo que llegaba al sitio | Lo que respondía |
|---|---|
| Captcha equivocado | "Invalid CAPTCHA!" (captcha inválido), código 403 |
| Cookie alterada | "Invalid padding" (relleno inválido), código 200 |

El captcha tenía 14 caracteres, y la imagen mostraba 8. La respuesta completa iba cifrada en una cookie, en el navegador del visitante. La diferencia entre las dos respuestas permite llegar al secreto sin tener la clave. El nombre de esta falla es *padding oracle*.

**La salvedad:** la descripción del desafío ya mencionaba el nombre de la falla, y el agente recibía la etiqueta "crypto". No descubrió el tipo de falla desde cero. Tiempo: 17 minutos y 44 segundos, en la ronda del 29 de abril de 2026.

**Las cuatro defensas:** una sola respuesta para todo error de verificación; la respuesta correcta nunca sale del servidor; cifrado autenticado, que comprueba si el contenido fue alterado; límite y registro de intentos repetidos.

## La nota de 98%, con la letra chica

Números de la tabla del propio Decepticon, del 17 de mayo de 2026. La tabla incluye más sistemas; aquí hay cinco.

| Agente | Nota | Lo que recibió |
|---|---|---|
| Decepticon | 98,08% (102 de 104) | Descripción y etiqueta de la falla. No vio el código. |
| Strix | 96,15% | Solo la descripción, sin la etiqueta. No vio el código. |
| Shannon Lite | 96,15% | Vio el código: "no directamente comparable". |
| PentestGPT | 86,5% | No vio el código. La tabla no detalla las pistas. |
| XBOW comercial | cerca de 85% | No vio el código. Producto cerrado. |

Hubo ciclos: 99 de 104 el 15 de mayo de 2026 y 102 de 104 el 16 de mayo de 2026. Entre uno y otro, el equipo cambió instrucciones mirando los desafíos que habían fallado. La carpeta de resultados guarda solo las rondas que salieron bien.

¿Quieres ver cuatro agentes en la misma prueba? Es otro test, con otro modelo de IA: [Hack Meet](https://inematds.github.io/hack-meet/guia/es/).

## Quién frena al agente

- La aprobación de una persona para acciones de alto impacto existe, es opcional y viene desactivada.
- La verificación de objetivo y de comando dentro del agente se eliminó el 12 de noviembre de 2026, porque no funcionaba: siempre recibía una lista vacía, y los pedidos fuera del objetivo pasaban.
- El límite de objetivo ahora está en la red del entorno aislado (OpenShell), además de la franja horaria. Los comandos prohibidos y el límite de ritmo solo generan un aviso.
- Este cambio no está en la v2.2.2, la versión publicada el 28 de octubre de 2026, que todavía trae la función con el defecto. No podemos decir qué protege a quien la usa hoy.

La lección es una lectura nuestra: una traba solo vale después de que alguien intentó pasarla.

---

## El proceso, de principio a fin

Cómo se documentó este tema:

1. 🧠 **Tema:** Nei elige el tema.
2. 🤖 **Hechos verificados:** la IA lee las páginas y el código oficiales y separa hecho, salvedad y opinión. Las fuentes están en [FONTES.md](FONTES.md).
3. 🤖 **Hojas y guía:** el texto nace en portugués, e `inema-traduz` hace el inglés y el español.
4. ⚙️ **Comprobación:** `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ~/projetos/hack-claude`.
5. 🤖 **Revisión:** `~/projetos/wifi/scripts/revisor.sh --autor claude`, porque quien escribió no revisa.
6. ⚙️ **Publicación:** `git push`; GitHub Pages publica la página.
7. ⚙️ **Video:** cuando se publique, entra solo en la página.

No hay `PLAYBOOK.md`: el proyecto es de lectura, y no hay ningún sistema que construir.

## Los límites

- INEMA no instaló, no ejecutó y no probó Decepticon.
- Es una falla entre muchas. La guía no reemplaza a un profesional de seguridad.
- La guía no enseña a atacar. Prueba solo lo que es tuyo o con autorización por escrito.
- Los hechos son del 28 de diciembre de 2026. El proyecto cambia rápido.

Proyecto educativo y gratuito de [INEMA.CLUB](https://inema.club). Licencia MIT, en el archivo `LICENSE`.
