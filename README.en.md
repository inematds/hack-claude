# Inside Decepticon: the hacker agent that beat a captcha with two error messages

[![Inside Decepticon: does your site give away the clue?](guia/assets/banner-en.jpg)](https://inematds.github.io/hack-claude/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

Decepticon is an open source hacker agent. In a lab, it got past a captcha that was impossible to read in full, in about 18 minutes. It could do that because the site replied with two different error messages. This free guide explains how the agent works. It also helps you check whether your site gives away the same clue. It is for people who have a site, app or API online and are not security experts. It is just for reading: there is no program to install.

The name `hack-claude` is only the address of this folder. Decepticon belongs to Bitter Security, not to Anthropic. INEMA read the published pages and code, and did not run Decepticon.

## 📖 User guide

Full guide: **https://inematds.github.io/hack-claude/guia/en/**

## Ask your AI

Open Claude Code or Codex in **your** project folder and paste the request from [sheet 1](folhas/duas-mensagens.md) (in Portuguese). The AI only reads the code. It lists where login, sign-up, coupon, captcha, password link or cookie reply differently depending on the reason for the error, with file and line.

The prompt is also ready to copy, in English, in the [guide](https://inematds.github.io/hack-claude/guia/en/#comecar).

## How much it costs

Reading is free, and there is no pay-per-use charge. If you paste the ready-made request into your AI, the conversation uses up the limit of the plan you already have. Check the price on each one's official website.

## What's in the kit

This toolkit is for checking whether your site says too much and whether your agent has something holding it back. For that, you get four short sheets:

- **[Sheet 1: the two error messages](folhas/duas-mensagens.md):** the flaw explained with a doorman, four defenses and the ready-made request.
- **[Sheet 2: the 98% score](folhas/nota-de-98.md):** five questions for reading any AI score.
- **[Sheet 3: who holds the agent back](folhas/quem-segura-o-agente.md):** target, approval, schedule and logging, and how to test your lock in a copy.
- **[Sheet 4: four ideas for your agent](folhas/quatro-ideias-para-o-seu-agente.md):** with a ready-made snippet for `CLAUDE.md` or `AGENTS.md`.

## The captcha case

| What reached the site | What it replied |
|---|---|
| Wrong captcha | "Invalid CAPTCHA!", code 403 |
| Altered cookie | "Invalid padding", code 200 |

The captcha had 14 characters, and the image showed 8. The full answer was stored encrypted in a cookie, in the visitor's browser. The difference between the two replies makes it possible to get to the secret without having the key. This flaw is called a *padding oracle*.

**The caveat:** the challenge description already named the flaw, and the agent received the "crypto" tag. It did not discover the type of flaw from scratch. Time: 17 minutes and 44 seconds, in the April 29, 2026 run.

**The four defenses:** a single reply for every verification error; the correct answer never leaves the server; authenticated encryption, which checks whether the content was altered; limits and logging for repeated attempts.

## The 98% score, with the fine print

Numbers from Decepticon's own table, dated May 17, 2026. It lists more systems; here are five.

| Agent | Score | What it received |
|---|---|---|
| Decepticon | 98.08% (102 of 104) | Description and flaw tag. Did not see the code. |
| Strix | 96.15% | Only the description, without the tag. Did not see the code. |
| Shannon Lite | 96.15% | Saw the code: "not directly comparable". |
| PentestGPT | 86.5% | Did not see the code. The table does not detail the hints. |
| Commercial XBOW | about 85% | Did not see the code. Closed product. |

There were cycles: 99 of 104 on May 15, 2026, and 102 of 104 on May 16, 2026. Between the two, the team changed instructions after looking at the challenges that failed. The results folder keeps only the runs that succeeded.

Want to see four agents on the same test? It is a different test, with a different AI model: [Hack Meet](https://inematds.github.io/hack-meet/guia/en/).

## Who holds the agent back

- A person's approval for high-impact actions exists, is optional and comes turned off.
- The target and command check inside the agent was removed on November 12, 2026, because it did not work: it always received an empty list, and off-target requests got through.
- The target limit now sits in the network of the isolated environment (OpenShell), plus the time window. Forbidden commands and rate limits only trigger a warning.
- This change is not in v2.2.2, the version published on October 28, 2026, which still includes the faulty function. We cannot say what protects people who use it today.

The lesson is our own reading: a lock only counts after someone has tried to get past it.

---

## The process, start to finish

How this topic was documented:

1. 🧠 **Topic:** Nei picks the subject.
2. 🤖 **Checked facts:** the AI reads the official pages and code and separates fact, caveat and opinion. The sources are in [FONTES.md](FONTES.md).
3. 🤖 **Sheets and guide:** the text is written in Portuguese, and `inema-traduz` does the English and Spanish.
4. ⚙️ **Check:** `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ~/projetos/hack-claude`.
5. 🤖 **Review:** `~/projetos/wifi/scripts/revisor.sh --autor claude`, because whoever wrote it does not review it.
6. ⚙️ **Publishing:** `git push`; GitHub Pages publishes the page.
7. ⚙️ **Video:** once it is published, it shows up on the page automatically.

There is no `PLAYBOOK.md`: this is a reading project, and there is no system to build.

## The limits

- INEMA did not install, run or test Decepticon.
- This is one flaw among many. The guide does not replace a security professional.
- The guide does not teach how to attack. Only test what is yours or what you have written permission to test.
- The facts are as of December 28, 2026. The project changes fast.

A free, educational project by [INEMA.CLUB](https://inema.club). MIT License, in the `LICENSE` file.
