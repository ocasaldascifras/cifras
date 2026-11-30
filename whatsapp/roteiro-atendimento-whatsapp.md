# WhatsApp Business · Roteiro de atendimento e funil

Casal das Cifra$$ · rascunho para aprovação de Thalita e Bruna (30/11/2026)

Nada aqui é enviado antes da aprovação de vocês. Os itens entre colchetes `[ ]` precisam ser preenchidos por vocês.

---

## 0. Regras fixas do canal

1. **Nunca** sugerir produto, investimento ou alocação no automático. O bot acolhe, explica e agenda.
2. **Dados mínimos**: o bot pergunta só o primeiro nome e o tipo de atendimento. Nada de valores, dívidas ou renda por escrito no primeiro contato.
3. **Consentimento LGPD** antes de qualquer lembrete. Quem não aceitar recebe só as respostas que pediu.
4. **Teto de 2 mensagens por semana por cliente** que tenham sido iniciadas por nós (vale para lembretes).
5. **Saída para uma pessoa** sempre disponível: a palavra "atendente" ou o botão "Falar com a Thalita ou a Bruna" para o bot e avisa vocês.
6. Fora do horário `[seg a sex, 9h às 18h]`, o bot avisa quando vocês voltam.

---

## 1. Boas-vindas e triagem

Dispara quando alguém manda a primeira mensagem (ou depois de 30 dias sem conversa).

**Mensagem 1**

> Oi! Que bom ter você por aqui. 💛
> Aqui é o Casal das Cifra$$, da Thalita e da Bruna. A gente ajuda pessoas e casais a organizarem a vida financeira olhando também para a relação com o dinheiro.
>
> Para eu te direcionar melhor, me conta: o atendimento seria para quem?

Botões:
- `Para nós dois (casal)`
- `Só para mim`
- `Para o meu negócio`

**Mensagem 2** (depois do botão)

> Obrigada! E o que mais pesa hoje? Pode escolher o que mais se parece com o seu momento.

Lista:
- Dinheiro some e não sei para onde
- Dívidas ou atraso de contas
- Brigas ou silêncio sobre dinheiro
- Quero planejar um objetivo (casa, filhos, viagem)
- Ansiedade quando o assunto é dinheiro
- Organizar as finanças do meu trabalho autônomo
- Outro assunto

**Mensagem 3**

> Faz muito sentido você buscar ajuda com isso, e você não está sozinha(o) nessa.
> Como prefere seguir?

Botões:
- `Entender como funciona`
- `Agendar conversa inicial`
- `Falar com a Thalita ou a Bruna`

O que fica registrado (com o consentimento): primeiro nome, tipo (casal, individual ou negócio), dor principal e data do contato. Esses dados alimentam o pré-cadastro na Gestão.

---

## 2. Respostas automáticas (perguntas frequentes)

| Pergunta | Resposta |
|---|---|
| **Como funciona?** | O acompanhamento é em `[nº]` encontros online de `[duração]`. No primeiro a gente entende sua história com o dinheiro e o momento atual; depois montamos juntas(os) o plano e acompanhamos até ele virar hábito. Você também ganha acesso à nossa plataforma, onde registra gastos, metas e lembretes. |
| **Quanto custa?** | `[valores: sessão avulsa / pacote / programa]`. Formas de pagamento: `[Pix, cartão em até Nx]`. Se quiser, te explico qual formato combina mais com o seu momento. |
| **Como é a primeira sessão?** | É uma conversa de `[duração]`, online, sem julgamento. Você não precisa levar planilha nem extrato: só vontade de olhar para o assunto. Ao final, você sai sabendo os próximos passos. |
| **Vocês indicam investimento?** | Nosso foco é organização, planejamento e comportamento financeiro. Recomendações de investimento não são feitas por mensagem automática; esse tema é tratado com cuidado, dentro do acompanhamento. |
| **Atendem casal e individual?** | Sim, os dois, e também autônomos que querem separar o dinheiro da casa do dinheiro do trabalho. |
| **É online?** | Sim, por videochamada. `[Atendimento presencial? onde?]` |

Se a pessoa escrever algo que o bot não reconhece, ele **não improvisa**: responde "Vou passar sua mensagem para a Thalita ou a Bruna, e elas te respondem em breve" e avisa vocês.

---

## 3. Agendamento

> Ótimo! Para agendar sua conversa inicial, escolha um horário aqui: `[link de agendamento ou "me diga 2 opções de dia e horário"]`.
> Antes, uma pergunta rápida: posso te mandar lembretes das sessões por aqui? Você pode cancelar quando quiser, é só escrever SAIR.

Botões: `Pode sim` · `Prefiro não`

A resposta fica salva como o consentimento LGPD do cliente.

---

## 4. Lembrete 24h antes da sessão

**Fonte:** o Google Agenda da conta. É nele que a aba "Agenda & Drive" do `gestao.html` cria os atendimentos.
**Como roda:** uma tarefa agendada, todo dia às `[18h]`, olha as sessões do dia seguinte e envia o lembrete só para quem deu consentimento.

Como o lembrete sai fora da janela de 24h de conversa, ele precisa ser um **modelo aprovado pela Meta** (categoria Utilidade):

**Modelo `lembrete_sessao_24h` (pt_BR)**

> Oi, {{1}}! Passando para lembrar do nosso encontro amanhã, {{2}}, às {{3}}.
> Link da sala: {{4}}
> Se precisar remarcar, é só responder esta mensagem.
> Casal das Cifra$$

Botões de resposta rápida: `Confirmo presença` · `Preciso remarcar`

- "Preciso remarcar" avisa vocês e não remarca sozinho.
- Para não duplicar com os rascunhos de e-mail que já existem, o lembrete por WhatsApp vale **só para clientes cujo canal na Ficha de automação seja WhatsApp**.

---

## 5. Decisões pendentes

1. Preencher os `[ ]`: valores, formato, duração, horário de atendimento e link de agendamento.
2. Escolher quem responde quando o bot passa a conversa adiante: Thalita, Bruna ou as duas.
3. Aprovar o tom (acolhedor, como está) ou pedir algo mais direto.
