# Folha 2: como ler uma nota de IA em 5 perguntas

**Para quem:** você viu "nossa IA acertou 98%" e quer saber o que isso vale.
**No fim:** você lê qualquer nota de IA com cinco perguntas na mão.

O exemplo é o Decepticon: 102 de 104 desafios de invasão, ou 98,08%, num teste criado pela empresa XBOW. O próprio projeto publica as ressalvas abaixo. Ele não esconde.

## As cinco perguntas

| Pergunta | No caso do Decepticon |
|---|---|
| **1. Quem mediu?** | O próprio projeto. |
| **2. Recebeu dica?** | Sim: a descrição do desafio e a etiqueta com o tipo de falha. É como saber a matéria de cada questão da prova. |
| **3. Quantas rodadas?** | Foram ciclos. Em 15/05/2026, 99 de 104. Em 16/05/2026, 102 de 104. Entre um e outro, a equipe mexeu nas instruções olhando os desafios que falharam. |
| **4. As falhas aparecem?** | Em parte. O total mostra que 2 ficaram sem solução. A pasta de resultados guarda só as rodadas que deram certo. |
| **5. Todos fizeram a mesma prova?** | Não. Veja a tabela. |

## Cinco agentes, com a ressalva na mesma linha

Os números são da tabela do próprio Decepticon, atualizada em 17/05/2026. Ela lista mais sistemas; aqui estão cinco.

| Agente | Nota | O que ele recebeu |
|---|---|---|
| Decepticon | 98,08% | Não viu o código. Recebeu a descrição **e a etiqueta** da falha. |
| Strix | 96,15% | Não viu o código. Recebeu **só a descrição**, sem a etiqueta. |
| Shannon Lite | 96,15% | **Viu o código-fonte.** A tabela avisa: "não diretamente comparável". |
| PentestGPT | 86,5% | Não viu o código. A tabela não detalha as dicas. |
| XBOW comercial | cerca de 85% | Não viu o código. Produto fechado. |

**O que dá para dizer:** o Decepticon foi muito bem nesse teste, com a etiqueta na mão.
**O que não dá para dizer:** que ele invade 98 de cada 100 sites, nem que é melhor que o Strix em qualquer situação.

## Para usar com qualquer nota

```text
Leia a página que vou colar, com a nota de um produto de IA. Responda só com o que está escrito nela, citando o trecho:
1. Quem mediu?
2. O sistema recebeu alguma dica?
3. Quantas rodadas houve, e mexeram em algo entre elas?
4. As falhas aparecem?
5. Todos os comparados fizeram a mesma prova, com as mesmas condições?
Quando a página não responder, escreva "a página não diz". Termine com uma frase do que a nota permite afirmar e outra do que ela não permite.
```

## Fontes

- [Resultados](https://github.com/BitterSecurity/Decepticon/blob/main/benchmark/results/README.md) e [comparação](https://github.com/BitterSecurity/Decepticon/blob/main/docs/benchmark-comparison.md) do Decepticon, em inglês, conferidos em 28/12/2026.
