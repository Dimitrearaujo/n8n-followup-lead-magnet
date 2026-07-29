# O que eu tentei e não funcionou

Pra você não perder o tempo que eu perdi.

Isto aqui não é lista de dica genérica. São coisas que quebraram de verdade construindo **este** fluxo, e decisões que eu tomei contra o caminho mais óbvio — com o motivo.

---

## Armadilhas do n8n que só aparecem em produção

Três destas quebram o fluxo **sem dar erro na hora de montar**. Ele importa bonito, você salva, ativa, e descobre no primeiro lead real.

### 1. `require('luxon')` no Code node é proibido

Quase todo fluxo de follow-up precisa de conta de data: "daqui a 3 horas, mas se cair fora do horário comercial, joga pra amanhã de manhã". O reflexo é escrever:

```js
const { DateTime } = require('luxon');   // ❌ quebra
```

O sandbox do Code node recusa:

```
Module 'luxon' is disallowed
```

O certo é que **`DateTime` já é global** ali dentro. Não precisa importar:

```js
const agora = DateTime.now().setZone('America/Fortaleza');   // ✅
```

Também estão disponíveis `Interval`, `Duration`, e os atalhos `$now` e `$today`.

*Testado no n8n 2.32.6, rodando um workflow-sonda dentro do container.*

### 2. Depois de um HTTP Request, o `$json` não é mais seu

Esta é a que mais dói, porque o fluxo funciona nos primeiros nodes e morre no meio.

Um node de HTTP Request **substitui** o `$json` pela resposta da API. Se o node seguinte lê `$json.qualquer_coisa_sua`, vem `undefined`.

```js
// node depois de um HTTP Request:
const cfg = $json.CONFIG;          // ❌ undefined — $json agora é a resposta da API
const cfg = $('⚙️ Configuração').first().json.CONFIG;   // ✅
```

**Regra prática: depois de qualquer HTTP Request, esqueça o `$json` e puxe do node pelo nome.** Vale igual pro Google Sheets — a saída dele também é a linha que ele devolveu, não os seus dados.

Foi exatamente assim que quebrou aqui, e só apareceu quando eu rodei o fluxo de verdade em vez de só ler o JSON.

### 3. Google Sheets sem resultado devolve zero itens — e zero item não executa nada

Você busca o lead na planilha pra ver se já existe. Se **não** existe, o node do Sheets devolve zero itens. E node com zero itens **não dispara os de baixo**.

Resultado: o ramo "lead novo" — que é o caso principal — nunca roda. Sem erro. Sem log. Nada acontece.

Duas coisas resolvem, e as duas estão ligadas nos arquivos deste pacote:

1. Ligar **"Always Output Data"** no node de busca
2. Decidir se achou ou não **dentro de um Code node**, comparando explicitamente

```js
const achou = $input.all()
  .map(i => i.json)
  .some(j => String(j.telefone ?? '').replace(/\D/g,'') === telefone);
```

Não confie no IF pra distinguir "não achou" de "achou vazio".

### 4. JSON exportado do n8n vem com BOM

Se você for versionar no Git, validar em CI ou processar em script, o arquivo exportado pelo n8n costuma vir com **BOM** (aqueles três bytes invisíveis no começo). `JSON.parse` engasga com mensagem que não ajuda em nada.

Em Python: leia como `utf-8-sig`. Em Node: tire o BOM antes do parse. Os arquivos deste pacote foram gravados **sem BOM** de propósito.

---

## Decisões que eu tomei contra o caminho mais óbvio

### Classificar com IA — descartado

Era o primeiro impulso: joga a mensagem do lead num modelo e pede pra classificar. Funciona. Mas:

- exige chave de API — mais uma coisa pra configurar antes de ver valor, e material que ninguém consegue rodar não é material
- custa por lead, pra sempre
- **e o pior: quando erra, você não sabe por quê.** Sem poder auditar, você não confia. Sem confiar, o vendedor abre todos os leads na mesma ordem de novo — e a classificação virou enfeite.

Regra de palavra com peso exposto é pior em precisão e muito melhor em confiança. O lead chega na planilha com a nota **e a conta ao lado**:

```
+3 disse "quanto custa" · +4 disse "urgente" · +4 origem indicacao
```

Se você discorda, edita o número e pronto. Comparação honesta: em texto irônico ou muito curto, IA ganha. Se o seu volume justifica, troque — o node está isolado justamente pra isso.

### Um workflow só, gigante — descartado

Caberia tudo num arquivo. Mas:

- você não consegue desligar os follow-ups sem desligar a entrada de leads
- um erro no meio derruba o resto junto
- e ninguém consegue **ler** um canvas com 40 nodes, o que mata o propósito de entregar o fluxo aberto em vez de um print dele

Três arquivos pequenos, cada um com um trabalho.

### Bot que tenta vender sozinho — descartado

Dá pra continuar a conversa automaticamente depois que o lead responde. Não faça.

O momento em que o lead percebe que está falando com robô é o momento em que ele para de te levar a sério — e ele percebe rápido, porque a segunda pergunta dele nunca é a que o roteiro esperava. O fluxo faz o trabalho chato (avisar que chegou, classificar, insistir no horário certo, registrar) e **entrega a conversa pro humano no instante em que ela começa**.

Tem dado apoiando isso, e ele joga contra o meu próprio produto: **59% dos usuários brasileiros dizem não gostar de receber respostas automáticas no WhatsApp** *(Opinion Box, Pesquisa WhatsApp no Brasil 2025, n=1.126)*.

A leitura preguiçosa é "então não automatize". A leitura útil é que **o que irrita não é a velocidade — é ser enrolado**: menu de robô, "digite 1", bot fingindo ser gente e travando na segunda pergunta. Responder em segundos, dizer com todas as letras o que vai acontecer e sair da frente quando o humano entra é outra coisa.

A automação vale por não deixar cair. Não por fingir que é gente.

### Salvar direto num banco em vez de planilha — descartado, com ressalva

Banco é tecnicamente melhor. Mas a planilha é o que a agência **abre na frente do cliente** na reunião de resultado. O valor dela não é guardar dado, é ser prova legível por qualquer pessoa.

A ressalva é honesta: **acima de uns 2.000 leads a API do Google Sheets começa a reclamar** e você vai querer Postgres, Supabase ou Airtable. Quando chegar lá, troque os nodes de Sheets e mantenha o resto. Só continue exportando uma visão legível pro cliente — a prova é metade do produto.

---

## Sobre disparo: o que derruba número não é volume

Isso não é opinião, é o que a experiência de operação ensina rápido: número não cai por mandar muita mensagem. Cai por **denúncia** — gente apertando "bloquear e denunciar".

O que reduz denúncia:

- mandar só pra quem levantou a mão (lista comprada não tem salvação, nenhum ajuste de ritmo resolve)
- parar no instante em que a pessoa responde
- respeitar "pare" na primeira vez, pra sempre
- não insistir mais que 3 vezes
- não mandar de madrugada

Todas essas travas estão ligadas de fábrica nos arquivos deste pacote. Se você for mexer em alguma, mexa sabendo o que ela estava segurando.

---

## E se você achar um bug

Me avisa no LinkedIn. Eu conserto e reposto o arquivo corrigido — e você entra no crédito.
