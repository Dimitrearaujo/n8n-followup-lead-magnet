# O fluxo de follow-up que trabalha o lead que a sua agência entregou

[![CI](https://github.com/Dimitrearaujo/n8n-followup-lead-magnet/actions/workflows/ci.yml/badge.svg)](https://github.com/Dimitrearaujo/n8n-followup-lead-magnet/actions/workflows/ci.yml)
![n8n](https://img.shields.io/badge/n8n-workflow-orange)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

Você entrega o lead. O cliente não converte. Três meses depois, ele cancela dizendo que os leads eram ruins.

Isso aqui é o que eu construí pra tapar esse buraco. Não é um print, não é um PDF explicando o conceito: são três arquivos `.json` que você importa no seu n8n e roda hoje.

**Licença: use como quiser.** Em cliente seu, com a sua marca, cobrando por isso. Não precisa me creditar, não precisa avisar.

---

## O que ele faz

| | |
|---|---|
| **Responde em segundos** | Inclusive 21h de sexta. A primeira resposta ignora horário comercial de propósito — é o ponto inteiro. |
| **Classifica antes do vendedor abrir** | Quente, morno ou frio, com o motivo escrito ao lado. Sem IA: regra que você lê e ajusta. |
| **Faz o 2º e o 3º follow-up sozinho** | Que é onde a venda estava. |
| **Para na hora que o lead responde** | E nunca mais chama quem pediu pra parar. |
| **Registra tudo numa planilha** | Que é o que você abre na reunião quando dizem que seus leads são ruins. |

---

## Os três arquivos

| Arquivo | O que é | Gatilho |
|---|---|---|
| [`01-lead-entra-e-recebe-resposta.json`](workflows/01-lead-entra-e-recebe-resposta.json) | Lead entra, é classificado, recebe resposta na hora, vai pra planilha. Se for quente, cutuca o vendedor. | Webhook do seu formulário |
| [`02-followups-automaticos.json`](workflows/02-followups-automaticos.json) | A cada 15 min, vê quem está na hora e manda o follow-up. | Agendamento |
| [`03-parar-quando-o-lead-responde.json`](workflows/03-parar-quando-o-lead-responde.json) | Lead respondeu → para tudo. Pediu pra parar → nunca mais. | Webhook de mensagem recebida |

> **Se você só for instalar um, instale o 03.** Continuar mandando follow-up pra quem já respondeu é pior do que não ter follow-up nenhum — e acontece na frente do cliente do seu cliente.

---

## Instalação

Leva uns 20 minutos na primeira vez. Não precisa de servidor novo, nem de banco de dados, nem de chave de IA.

### 1. A planilha

Crie uma planilha no Google Sheets com uma aba chamada **`Leads`** e estas colunas na primeira linha, nesta ordem:

```
telefone | nome | email | origem | mensagem | classificacao | pontuacao | motivos | status | toques | criado_em | ultimo_toque_em | proximo_followup_em | respondeu_em | observacoes
```

Tem um modelo pronto em [`planilha-modelo.csv`](planilha-modelo.csv) — é só importar no Google Sheets.

Copie o **ID da planilha**: é o pedaço da URL entre `/d/` e `/edit`.

```
https://docs.google.com/spreadsheets/d/ESSE_PEDACO_AQUI/edit
```

### 2. Importar os workflows

No seu n8n: **Workflows → ⋯ → Import from File**, um arquivo de cada vez.

Eles vão importar com dois avisos, e os dois são esperados:
- **credencial do Google Sheets faltando** — você conecta no passo 3
- **ID da planilha inválido** — você cola no passo 3

### 3. Ligar em cada workflow

Em **cada um dos três**:

1. Abra o node **⚙️ Configuração** e preencha. É o único node que você edita. Preencha uma vez e cole o mesmo bloco nos outros dois.
2. Nos nodes do Google Sheets, conecte sua conta Google e cole o ID da planilha.
3. Salve e **ative** o workflow.

### 4. Apontar o formulário

No workflow **01**, copie a URL de produção do node `📥 Lead entrou` e aponte pra lá o webhook do seu formulário — Meta Lead Ads, Elementor, Typeform, RD Station, WPForms, o que você usa.

Não precisa adaptar o seu formulário. O fluxo aceita `nome`/`name`/`full_name`, `telefone`/`phone`/`whatsapp`/`celular`, e vasculha payload aninhado. Se o seu form manda diferente, ele acha.

### 5. Apontar as respostas

No workflow **03**, copie a URL do node `📨 Chegou mensagem` e configure ela como webhook de mensagem recebida no seu provedor de WhatsApp (na Evolution API: evento `messages.upsert`).

**Sem esse passo o fluxo não sabe que o lead respondeu — e continua mandando follow-up.** É o passo que as pessoas pulam.

### 6. Testar antes de ligar em cliente

Mande um lead de teste com o **seu** número. Confira que:
- a resposta chega em segundos
- a linha aparece na planilha com a classificação certa
- você responde pelo WhatsApp e a coluna `status` vira `respondeu`
- nenhum follow-up chega depois disso

---

## Como ele decide quente, morno e frio

Sem IA, de propósito. Três motivos: você não paga por lead classificado, você consegue **ler** a regra e discordar dela, e quando ele erra você sabe exatamente por quê.

A regra vive no node `🎯 Classificar e escrever a resposta`, exposta no topo pra você editar:

- **Palavras que esquentam** — "quanto custa", "urgente", "quero contratar", "essa semana"…
- **Palavras que esfriam** — "só olhando", "pesquisando", "trabalho da faculdade"…
- **Filtro de currículo** — "vaga", "estágio", "trabalhar com vocês". Formulário de agência recebe muito candidato a emprego, e cada um que chega no vendedor como "lead" queima a confiança dele no processo inteiro.
- **Origem** — indicação continua sendo o canal mais quente que existe.
- **Bônus** — quem escreve com detalhe, quer.

Cada lead chega na planilha com a nota **e o motivo escrito**:

```
+3 disse "quanto custa" · +4 disse "urgente" · +4 origem indicacao · +2 escreveu com detalhe
```

Ajuste os pesos pro seu mercado. Eles estão expostos pra isso.

---

## A cadência

| | 1º follow-up | 2º | 3º |
|---|---|---|---|
| Quente | +1h | +5h | +24h |
| Morno | +3h | +24h | +72h |
| Frio | +24h | +72h | +7 dias |

A primeira resposta sai **na hora**, sempre — inclusive de madrugada e no fim de semana. Os follow-ups seguintes só saem em horário comercial: ninguém quer receber cobrança de vendedor às 3 da manhã.

Depois do 3º follow-up o lead é **encerrado com educação**, não perseguido.

---

## O que faz ele parar

- O lead respondeu qualquer coisa
- O lead pediu pra parar → vira `opt_out` e **nunca mais** recebe nada, nem em campanha futura
- O vendedor escreveu `ganho`, `perdido` ou `pausado` na coluna `status` da planilha
- Acabaram os 3 follow-ups

Essa última é importante: **a planilha é a mão do vendedor no volante.** Ele muda o status na planilha e o fluxo obedece na próxima rodada. Não precisa mexer no n8n.

---

## Trocar de provedor de WhatsApp

Vem configurado pra **Evolution API**, que é o que a maioria usa aqui e o que permite plugar no número que o cliente já tem, sem trocar de número — [tem uma página só sobre isso](PLUGAR-NO-WHATSAPP.md).

Se você usa outro, tem **um único node** pra mudar: `📤 Montar o envio`. Ele existe só pra isolar essa troca. Edite nos três workflows e o resto do fluxo continua igual.

---

## Os limites — o que ele NÃO é

Estou escrevendo isso porque prefiro que você saiba antes de instalar.

- **Não é CRM.** Google Sheets é o suficiente até uns 2.000 leads. Depois disso a API do Sheets começa a reclamar e você vai querer um banco de verdade.
- **Não conversa.** Ele responde, classifica e insiste. Quem vende é o vendedor. Isso é decisão de projeto, não limitação: bot que tenta vender sozinho é como o lead descobre que era bot.
- **Não adivinha intenção.** A classificação é regra de palavra. Vai errar em sarcasmo e em quem escreve pouco. Por isso a nota vem com o motivo do lado — pra você conferir e ajustar.
- **Não substitui aquecimento.** Se o lead não sabe quem é a empresa, follow-up rápido não resolve — ele só acelera a chegada no "não".

Mais em [O que eu tentei e não funcionou](O-QUE-NAO-FUNCIONOU.md).

---

## Os outros arquivos

- **[MAPA-7-PONTOS.md](MAPA-7-PONTOS.md)** — os 7 pontos onde o lead esfria entre a sua entrega e a venda. O fluxo cobre 4 deles. Os outros 3 são conversa com o cliente, não automação.
- **[PLUGAR-NO-WHATSAPP.md](PLUGAR-NO-WHATSAPP.md)** — como plugar no número que o cliente já usa, sem trocar o número dele.
- **[O-QUE-NAO-FUNCIONOU.md](O-QUE-NAO-FUNCIONOU.md)** — o que eu tentei antes e furou, pra você não perder o tempo que eu perdi.

---

## Se travar

Me chama no LinkedIn que eu respondo. Se você achar um bug, eu quero saber — conserto e reposto o arquivo corrigido.

Quer trocar ideia sobre o fluxo, ou sobre como isso encaixa na sua operação? [Marca uma conversa de 20 min](https://cal.com/dimitrearaujo/conversa) — sem compromisso.

**Dimitre Araújo** · CD Tech · Fortaleza/CE

---

<details>
<summary>ðŸ‡ºðŸ‡¸ English</summary>

# The follow-up flow that works the lead your agency delivered

You deliver the lead. The client doesn't convert. Three months later they cancel, saying the leads were bad.

This is what I built to plug that hole. Not a screenshot, not a PDF explaining the concept: three `.json` files you import into your n8n and run today.

**License: use it however you want.** On your own client, under your own brand, charging for it. No credit required, no need to ask.

## What it does

- **Responds in seconds** â€” including 9pm on a Friday. The first reply ignores business hours on purpose.
- **Classifies before the salesperson opens it** â€” hot, warm or cold, with the reason written next to it. No AI: a rule you can read and adjust.
- **Does the 2nd and 3rd follow-up on its own** â€” that's where the sale was.
- **Stops the moment the lead replies** â€” and never contacts anyone who asked to stop, ever again.
- **Logs everything in a spreadsheet** â€” the one you open in the results meeting when someone says your leads were bad.

## The three files

| File | What it is | Trigger |
|---|---|---|
| `01-lead-entra-e-recebe-resposta.json` | Lead comes in, gets classified, gets an instant reply, goes to the spreadsheet. Pings the salesperson if hot. | Webhook from your form |
| `02-followups-automaticos.json` | Every 15 min, checks who's due and sends the follow-up. | Schedule |
| `03-parar-quando-o-lead-responde.json` | Lead replies â†’ everything stops. Lead asks to stop â†’ never again. | Webhook from incoming message |

> **If you only install one, install the third.** Continuing to send follow-ups to someone who already replied is worse than having no follow-up at all â€” and it happens in front of your client's client.

## Install

Takes about 20 minutes the first time. No new server, no database, no AI key.

Full instructions, the classification rule, the cadence table, and the honest list of what this is **not** are in the Portuguese sections above â€” the code comments and workflow content are already bilingual-adjacent (plain JS, no hardcoded language beyond the WhatsApp copy, which you're expected to localize anyway).

See also:
- **MAPA-7-PONTOS.md** â€” the 7 points where a lead goes cold between your delivery and the sale.
- **PLUGAR-NO-WHATSAPP.md** â€” how to plug into the number your client already uses, without changing it.
- **O-QUE-NAO-FUNCIONOU.md** â€” three real n8n runtime traps I hit building this, plus the design calls I made against the obvious path.

## Sources, not vibes

Every stat that grounds this material was traced to its primary source â€” including debunking the "80% of sales happen between the 5th and 12th contact" claim (it's a 1942 survey of fewer than 40 people). Full sourcing is in `MAPA-7-PONTOS.md`.

## Found a bug?

Ping me on LinkedIn. I'll fix it and repost the corrected file.

**Dimitre AraÃºjo** Â· CD Tech Â· Fortaleza/CE, Brazil

</details>

