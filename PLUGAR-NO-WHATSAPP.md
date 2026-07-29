# Plugar no WhatsApp do cliente sem trocar o número dele

Esse é o ponto onde a maioria dos projetos de automação de WhatsApp morre antes de começar.

Não é dificuldade técnica. É que a resposta mais óbvia — "usa a API oficial da Meta" — tem um efeito colateral que ninguém avisa, e que o cliente descobre depois de já ter dito sim.

---

## O efeito colateral que trava tudo

Quando você registra um número na **API oficial** (WhatsApp Business Platform / Cloud API), aquele número **sai do aplicativo**. Ele passa a existir só via API.

Traduzindo pro cliente: o número que está no celular do vendedor, com dois anos de conversa, com o histórico dos clientes antigos, com os áudios, com as fotos dos produtos que ele manda todo dia — **para de abrir no aplicativo**.

Nenhum dono de negócio aceita isso pra testar uma automação. E ele está certo.

É por isso que tanta proposta de automação de WhatsApp termina em "então a gente cria um número novo" — e aí você acabou de inventar um segundo canal que ninguém olha.

> ⚠️ A Meta muda regra de plataforma com frequência. Antes de fechar com cliente, confirme o comportamento atual na documentação oficial da Cloud API. O que está aqui vale pra decisão de arquitetura; o detalhe, confira na fonte.

---

## Os dois caminhos, sem enfeite

### Caminho A — API oficial (Cloud API ou via BSP)

**Quando vale:** volume alto, marca grande, operação que não pode correr risco nenhum de bloqueio, ou cliente que já tem número dedicado ao atendimento.

- ✅ Não corre risco de bloqueio por violação de termos
- ✅ Selo de conta verificada, escala, suporte
- ❌ O número sai do aplicativo
- ❌ Fora da janela de 24h você só fala por *template* pré-aprovado pela Meta
- ❌ Custo por conversa
- ❌ Aprovação demora

**A janela de 24h importa muito pro follow-up:** depois de 24 horas sem o lead responder, você não manda mais texto livre — só um template aprovado. O follow-up de 3 dias deste fluxo teria que virar template. Dá pra fazer, mas é outro projeto.

### Caminho B — dispositivo vinculado (uazapi, Evolution API, Baileys e afins)

É o que este fluxo usa por padrão. O número **continua no celular do cliente, normal**. A automação entra como *dispositivo vinculado* — a mesma coisa que o WhatsApp Web, só que controlado por código.

Dentro desse caminho existem duas formas, e a escolha importa mais do que parece:

- **Serviço gerenciado** (ex.: uazapi). Alguém cuida da infra, do uptime e das quedas de sessão. Custa mensalidade.
- **Self-hosted** (ex.: Evolution API numa VPS sua). Custo quase zero, controle total — e **a manutenção é sua**, inclusive às 23h de domingo.

**Pra entregar a cliente, eu padronizei em serviço gerenciado.** Não por ser tecnicamente superior: é que quando a sessão cai num cliente que está pagando, o problema não é técnico, é comercial. Self-hosted eu uso no que é meu, onde o custo de uma queda sou eu que pago.

Se você vai revender isso, considere seriamente pagar a mensalidade. Ela é mais barata que a primeira madrugada consertando sessão de cliente.

- ✅ **O número não muda e continua abrindo no aplicativo**
- ✅ O vendedor continua usando o WhatsApp dele como sempre usou
- ✅ Texto livre a qualquer momento, sem template e sem janela de 24h
- ✅ Custo praticamente zero
- ❌ **Não é oficial.** Existe risco de bloqueio, e o risco é real
- ❌ Sessão cai de vez em quando e precisa reparear
- ❌ Limite de dispositivos vinculados por conta

**Fale desse risco com o cliente antes de instalar, por escrito.** Não porque é grave na maioria dos casos, mas porque a hora errada de descobrir é depois do bloqueio. Eu digo mais ou menos assim:

> "O número continua sendo seu e continua no seu celular. A automação entra como um WhatsApp Web. Não é uma integração oficial da Meta — se o número for usado pra disparo em massa pra quem não pediu, ele pode ser bloqueado. Por isso o sistema tem limite de envio e para sozinho quando a pessoa pede."

Cliente adulto entende. E essa conversa é exatamente o que separa você do fornecedor que promete tudo e some.

---

## Na prática — Evolution API (self-hosted)

Os arquivos vêm configurados pra Evolution porque é o caminho que dá pra você testar hoje sem contratar nada. Se for usar serviço gerenciado, o passo a passo é o mesmo — muda a URL, a chave e o formato do corpo, tudo no node `📤 Montar o envio`.

1. **Suba a Evolution** (Docker, numa VPS barata). Ela vira o intermediário entre o n8n e o WhatsApp.
2. **Crie uma instância** por cliente. Uma instância = um número.
3. **Pareie por QR Code**, exatamente como o WhatsApp Web: o cliente abre *Aparelhos conectados* no celular dele e escaneia. O número dele não vai pra lugar nenhum.
4. **Configure o webhook** de mensagem recebida (`messages.upsert`) apontando pro workflow **03** deste pacote.
5. **Pegue a API key e a URL** e cole no node `⚙️ Configuração` dos três workflows.

Pronto. Você nunca pediu o número dele, nunca pediu pra ele parar de usar o WhatsApp, e não criou canal novo.

---

## O que mantém o número vivo

O que derruba número não é volume. É **denúncia**. Cada "bloquear e denunciar" que um destinatário aperta é um voto contra o seu número — e bastam alguns.

Por isso este fluxo tem, de fábrica:

| Trava | Por quê |
|---|---|
| Espera aleatória de 25–75s entre envios | Vinte mensagens no mesmo segundo é assinatura de robô |
| Teto de envios por rodada | Impede rajada quando a fila acumula |
| Máximo de 3 follow-ups | Depois disso, insistir só gera denúncia |
| Parada imediata quando o lead responde | Quem já está em conversa não recebe automação |
| `opt_out` permanente | Quem pediu pra parar não volta nem em campanha futura |
| Só horário comercial nos follow-ups | Mensagem de vendedor às 3h da manhã vira denúncia |

**Nenhuma dessas travas é decoração.** Cada uma existe porque a ausência dela causa problema — e a mais barata de todas é a última linha: parar quando pedem pra parar.

E o mais importante, que nenhuma configuração resolve: **esse fluxo é pra quem levantou a mão.** Lead que preencheu formulário seu está esperando resposta. Lista comprada não está — e aí nenhum ajuste de ritmo salva o número.

---

## Cuidados de operação

- **Limite de dispositivos vinculados.** O WhatsApp permite uma quantidade limitada de aparelhos conectados por conta. Se o cliente já usa WhatsApp Web no computador e no notebook, a automação disputa vaga. Confirme antes de parear.
- **Sessão cai.** Monitore. Sessão caída = leads entrando na planilha e nenhuma mensagem saindo, em silêncio. Deixe um alerta pra você mesmo.
- **Uma instância por cliente.** Nunca compartilhe instância entre clientes: um bloqueio derruba todo mundo junto.
- **O celular do cliente ainda importa.** Se ele trocar de aparelho, restaurar backup ou desvincular aparelhos, a sessão vai cair.
