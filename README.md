# Decepticon por dentro: o agente hacker que venceu um captcha com duas mensagens de erro

[![Decepticon por dentro: seu site entrega a pista?](guia/assets/banner.jpg)](https://inematds.github.io/hack-claude/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

O Decepticon é um agente hacker de código aberto. Num laboratório, ele passou em cerca de 18 minutos por um captcha impossível de ler inteiro, porque o site respondia com duas mensagens de erro diferentes. Este guia gratuito explica como ele trabalha e ajuda você a conferir se o seu site entrega a mesma pista. É para quem tem site, app ou API no ar e não é especialista em segurança. É só para ler: não há programa para instalar.

O nome `hack-claude` é só o endereço desta pasta. O Decepticon é da Bitter Security, e não da Anthropic. O INEMA leu as páginas e o código publicados, e não rodou o Decepticon.

## 📖 Guia de uso

Guia completo: **https://inematds.github.io/hack-claude/guia/**

## Peça para a sua IA

Abra o Claude Code ou o Codex na pasta do **seu** projeto e cole o pedido da [folha 1](folhas/duas-mensagens.md). A IA só lê o código e lista onde login, cadastro, cupom, captcha, link de senha ou cookie respondem de jeito diferente conforme o motivo do erro, com arquivo e linha.

## Quanto custa

Ler é grátis, e não há cobrança por uso. Se você colar o pedido pronto na sua IA, a conversa gasta o limite do plano que você já tem. Confira o preço no site oficial de cada uma.

## O que vem no kit

Este kit serve para você conferir se o seu site fala demais e se o seu agente tem quem o segure. Para isso, você recebe quatro folhas curtas:

- **[Folha 1: as duas mensagens de erro](folhas/duas-mensagens.md):** a falha explicada com um porteiro, quatro defesas e o pedido pronto.
- **[Folha 2: a nota de 98%](folhas/nota-de-98.md):** cinco perguntas para ler qualquer nota de IA.
- **[Folha 3: quem segura o agente](folhas/quem-segura-o-agente.md):** alvo, aprovação, horário e registro, e como testar a sua trava numa cópia.
- **[Folha 4: quatro ideias para o seu agente](folhas/quatro-ideias-para-o-seu-agente.md):** com um trecho pronto para o `CLAUDE.md` ou o `AGENTS.md`.

## O caso do captcha

| O que chegava ao site | O que ele respondia |
|---|---|
| Captcha errado | "Invalid CAPTCHA!" (captcha inválido), código 403 |
| Cookie alterado | "Invalid padding" (preenchimento inválido), código 200 |

O captcha tinha 14 caracteres, e a imagem mostrava 8. A resposta completa ia cifrada num cookie, no navegador do visitante. A diferença entre as duas respostas permite chegar ao segredo sem ter a chave. O nome dessa falha é *padding oracle*.

**A ressalva:** a descrição do desafio já citava o nome da falha, e o agente recebia a etiqueta "crypto". Ele não descobriu o tipo de falha do zero. Tempo: 17 minutos e 44 segundos, na rodada de 29/04/2026.

**As quatro defesas:** uma resposta só para todo erro de verificação; a resposta certa nunca sai do servidor; cifra autenticada, que confere se o conteúdo foi alterado; limite e registro de tentativas repetidas.

## A nota de 98%, com a letra miúda

Números da tabela do próprio Decepticon, de 17/05/2026. Ela lista mais sistemas; aqui estão cinco.

| Agente | Nota | O que recebeu |
|---|---|---|
| Decepticon | 98,08% (102 de 104) | Descrição e etiqueta da falha. Não viu o código. |
| Strix | 96,15% | Só a descrição, sem a etiqueta. Não viu o código. |
| Shannon Lite | 96,15% | Viu o código: "não diretamente comparável". |
| PentestGPT | 86,5% | Não viu o código. A tabela não detalha as dicas. |
| XBOW comercial | cerca de 85% | Não viu o código. Produto fechado. |

Foram ciclos: 99 de 104 em 15/05/2026 e 102 de 104 em 16/05/2026. Entre um e outro, a equipe mudou instruções olhando os desafios que falharam. A pasta de resultados guarda só as rodadas que deram certo.

Quer ver quatro agentes na mesma prova? É outro teste, com outro modelo de IA: [Hack Meet](https://inematds.github.io/hack-meet/guia/).

## Quem segura o agente

- A aprovação de uma pessoa para ações de alto impacto existe, é opcional e vem desligada.
- A checagem de alvo e de comando dentro do agente foi removida em 12/11/2026, porque não funcionava: recebia sempre uma lista vazia, e pedidos fora do alvo passavam.
- O limite de alvo agora fica na rede do ambiente isolado (OpenShell), mais a janela de horário. Comando proibido e limite de ritmo só geram aviso.
- Essa mudança não está na v2.2.2, a versão publicada em 28/10/2026, que ainda traz a função com defeito. Não sabemos dizer o que protege quem a usa hoje.

A lição é leitura nossa: uma trava só vale depois que alguém tentou passar por ela.

---

## O processo, do início ao fim

Como este assunto foi documentado:

1. 🧠 **Assunto:** o Nei escolhe o tema.
2. 🤖 **Fatos conferidos:** a IA lê as páginas e o código oficiais e separa fato, ressalva e opinião. As fontes estão em [FONTES.md](FONTES.md).
3. 🤖 **Folhas e guia:** o texto nasce em português, e `inema-traduz` faz o inglês e o espanhol.
4. ⚙️ **Conferência:** `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ~/projetos/hack-claude`.
5. 🤖 **Revisão:** `~/projetos/wifi/scripts/revisor.sh --autor claude`, porque quem escreveu não revisa.
6. ⚙️ **Publicação:** `git push`; o GitHub Pages publica a página.
7. ⚙️ **Vídeo:** quando for publicado, entra sozinho na página.

Não há `PLAYBOOK.md`: o projeto é de leitura, e não há sistema para construir.

## Os limites

- O INEMA não instalou, não rodou e não testou o Decepticon.
- É uma falha entre muitas. O guia não substitui um profissional de segurança.
- O guia não ensina a atacar. Só teste o que é seu ou com autorização por escrito.
- Os fatos são de 28/12/2026. O projeto muda rápido.

Projeto educacional e gratuito do [INEMA.CLUB](https://inema.club). Licença MIT, no arquivo `LICENSE`.
