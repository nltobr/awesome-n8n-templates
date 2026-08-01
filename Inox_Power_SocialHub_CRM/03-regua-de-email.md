# 03 — Régua de e-mail da Inox Power

## Premissa

Para a Inox Power, **o WhatsApp é o canal principal e o e-mail é o canal de peso**. Não adianta
transportar para o e-mail o mesmo "oi, tudo bem?" que já está no WhatsApp — ninguém abre.

O e-mail existe aqui para carregar o que o WhatsApp carrega mal:

- PDF de orçamento e memorial de cálculo;
- ficha técnica, catálogo, tabela de compatibilidade de módulos;
- guia de instalação e torque;
- nota fiscal, rastreio e condições comerciais;
- argumento técnico longo — o que **justifica o preço** quando o integrador está comparando três
  propostas lado a lado.

E é rastreável: abriu, clicou, não abriu. Isso alimenta o CRM.

## Regras da régua

| Regra | Por quê |
| --- | --- |
| **Uma trilha ativa por contato** (`regua:*` é exclusiva) | duas trilhas = dois e-mails de tom diferente no mesmo dia = spam |
| **Se o lead responde, a régua pausa** | quem fala com um humano não pode continuar recebendo automação |
| **Não envia sábado nem domingo** | integrador lê e-mail em horário de obra |
| **Máximo 2 e-mails por semana por contato** | respeitado pelo espaçamento das trilhas |
| **Idempotência** (`regua_emails_enviados`) | reexecução do workflow não reenvia |
| **`optout:email` bloqueia tudo** | inclusive nutrição |
| **Assunto sem "Prezado cliente"** | integrador ignora e-mail que parece disparo de lista |

Disparo às **8h**, de terça a quinta preferencialmente (o motor pula fim de semana; se quiser
restringir a ter/qua/qui, adicione o filtro no nó *Motor da Régua*).

---

## Mapa: etapa do funil → trilha

| Etapa do funil | Trilha | E-mails |
| --- | --- | --- |
| Consumidor final (fora do funil) | **T0** | 1 |
| 3. Dados do projeto | **T1** — qualificado sem orçamento | 4 |
| 4. Orçamento enviado | **T2** — follow-up de proposta | 5 |
| 6/7. Fechado / Ganho | **T3** — onboarding do pedido | 3 |
| Funil 2 · Entregue / Cliente ativo | **T4** — pós-obra e recompra | 3 |
| Funil 2 · Inativo | **T5** — reativação | 3 |
| 8. Perdido / 9. Nutrição | **T6** — nutrição trimestral | 3, em ciclo |

---

## T0 — Consumidor final (1 e-mail, D+0)

**Assunto:** Sobre o seu projeto solar, {{primeiro_nome}}

> Oi, {{primeiro_nome}}.
>
> A Inox Power fabrica a **estrutura de fixação** dos painéis — vendemos para integradores, não
> fazemos a instalação.
>
> Para não te deixar na mão: seguem 3 integradores parceiros que atendem a sua região e usam a nossa
> estrutura. Pode falar com eles direto.
>
> {{lista_integradores}}
>
> Se preferir, respondo qualquer dúvida técnica sobre telhado e fixação.

*Por que existe:* o lead que você devolve vira crédito com o integrador que recebeu. É a forma mais
barata de fidelizar o cliente que interessa.

---

## T1 — Qualificado, ainda sem orçamento (4 e-mails)

### D+0 · **O que eu preciso para fechar seu orçamento hoje**

> {{primeiro_nome}}, obrigado pelo contato.
>
> Para eu te mandar o orçamento da estrutura ainda hoje, preciso de 4 informações:
>
> 1. Potência do sistema (kWp) ou quantidade de módulos;
> 2. Modelo/dimensão do módulo (ex.: 2278 × 1134 mm);
> 3. Tipo de telhado: cerâmico, metálico, fibrocimento, laje, solo ou carport;
> 4. CEP de entrega.
>
> Se tiver **foto do telhado**, melhor ainda — resolve a dúvida de fixação antes da obra.
>
> Pode responder por aqui ou no WhatsApp {{whatsapp_comercial}}.

*Um e-mail-checklist. O que trava orçamento de estrutura não é preço, é falta de dado.*

### D+1 · **Catálogo Inox Power + tabela de compatibilidade de módulos**

> Deixo o material técnico para você já ir dimensionando:
> - Catálogo completo de perfis, ganchos e grampos
> - Tabela de compatibilidade por modelo de módulo
> - Memorial de cálculo padrão (NBR 6123 — carga de vento)
>
> Qualquer projeto que você mandar, devolvo a lista de material fechada.

### D+3 · **3 erros de fixação que viram infiltração (e retrabalho)**

> 1. **Gancho fixado na telha e não no caibro** — a telha trinca no primeiro vento forte.
> 2. **Perfil subdimensionado no vão** — deforma e desalinha a fileira inteira.
> 3. **Furação no fibrocimento sem vedação dupla** — infiltra na primeira chuva de vento.
>
> Guia de instalação com torque recomendado — 4 páginas, direto ao ponto.

*Autoridade técnica. O integrador que leva bronca do cliente por infiltração lembra de quem avisou.*

### D+6 · **Seu projeto ainda está de pé?**

> Só para eu organizar a fila de produção desta semana: o projeto ainda está de pé?
>
> Responda com uma palavra: **SIM** (te mando o orçamento hoje) / **DEPOIS** (te procuro no mês que
> vem) / **NÃO** (encerro por aqui, sem insistência).

*Resposta binária converte muito mais que "estou à disposição". Quem responde NÃO vai para T6 e para
de custar tempo de vendedor.*

---

## T2 — Orçamento enviado (5 e-mails) — a trilha que paga a conta

### D+0 · **Orçamento Inox Power {{numero_orcamento}} — estrutura para {{kwp}} kWp**

> Segue o orçamento em anexo. Resumo:
> - **Aplicação:** telhado {{aplicacao}}
> - **Sistema:** {{kwp}} kWp / {{modulos}} módulos
> - **Prazo de produção:** {{prazo_producao}}
> - **Frete:** {{modalidade_frete}} para {{cidade_uf}}
> - **Validade:** {{validade}}
>
> Aprovar orçamento — ou responda aqui que eu ajusto o que precisar.

*O resumo em 5 linhas existe porque o integrador encaminha o PDF para o cliente dele. Facilite.*

### D+1 · **Como eu li o seu projeto (memorial resumido)**

> Para você não comparar só o número final:
> - Perfil {{perfil_especificado}} dimensionado para carga de vento da sua região (NBR 6123);
> - Fixação específica para telhado {{aplicacao}} — sem improviso e sem furo extra;
> - Alumínio anodizado e inox 304 nos elementos de fixação: {{garantia}} de garantia estrutural.
>
> Se aparecer proposta mais barata, me manda que eu comparo *item a item* e te digo onde está a
> diferença.

*Este é o e-mail mais importante da régua inteira.* Estrutura solar é comprada por comparação de
planilha. Se você não explicar por que a sua é mais cara, o cliente conclui que é só mais cara.
Oferecer o comparativo item a item também te dá acesso à proposta do concorrente.

### D+3 · **Onde a nossa estrutura fica mais barata: na obra**

> - Kit pré-montado — menos peças soltas, menos erro de campo;
> - Equipe monta mais rápido: menos diária por obra;
> - Menos retorno de garantia por infiltração.
>
> "{{depoimento}}" — {{cliente_depoimento}}
>
> Quer que eu refaça o orçamento com outra configuração para comparar?

*Muda o eixo de "preço do material" para "custo da obra". É o único terreno em que um fabricante
ganha de importado barato.*

### D+7 · **Sua cotação vence em 3 dias — quer que eu revise algo?**

> O orçamento {{numero_orcamento}} vence em 3 dias e o aço reajusta na virada da tabela.
>
> Antes de vencer, consigo mexer em:
> - **Frete** — FOB com a sua transportadora costuma sair melhor;
> - **Pagamento** — parcelamento ou boleto para faturamento;
> - **Escopo** — trocar item por equivalente mais econômico.
>
> Me diz qual dos três e eu refaço hoje.

*Escassez real (validade + reajuste), não inventada. E três saídas concretas em vez de "posso ajudar
em algo?".*

### D+14 · **Fecho ou arquivo o orçamento {{numero_orcamento}}?**

> Não quero virar aquele fornecedor que insiste.
>
> Me responde só uma palavra: **FECHA** ou **ARQUIVA**.
>
> Se for arquiva, sem problema — guardo o projeto e te procuro só quando tiver novidade de tabela.

*E-mail de ruptura. É o de maior taxa de resposta de qualquer régua B2B, e é o que limpa o funil.*

---

## T3 — Pedido ganho: onboarding (3 e-mails)

### D+0 · **Pedido {{numero_pedido}} confirmado — o que acontece agora**

> Cronograma: produção ({{prazo_producao}}) → expedição (NF e rastreio por e-mail) → entrega prevista
> {{previsao_entrega}}. Responsável: {{vendedor}} — {{whatsapp_comercial}}.

### D+2 · **Checklist de recebimento (leia antes de assinar o canhoto)**

> 1. Confira a quantidade de volumes contra a NF;
> 2. Fotografe qualquer avaria **antes** de assinar;
> 3. Avaria só é coberta se registrada em até 24 h.

*Resolve 90% das dores de cabeça de transporte de material volumoso — e evita que o problema da
transportadora vire problema seu.*

### D+5 · **Guia de instalação e torque recomendado**

> Guia em PDF, vídeo de montagem para telhado {{aplicacao}}, torque recomendado {{torque}}.
> Dúvida em obra? Chama no WhatsApp que a gente atende ao vivo.

*Cada chamado técnico evitado é margem. E instalação bem feita é o que gera a recompra.*

---

## T4 — Pós-obra e recompra (3 e-mails)

### D+10 · **Como foi a montagem, {{primeiro_nome}}?**

> Uma pergunta só, nota de 0 a 10: **o quanto você indicaria a Inox Power para outro integrador?**
>
> E se puder mandar uma foto da obra pronta, a gente publica marcando a sua empresa.

*Duas coisas num e-mail: NPS e conteúdo para o Instagram — que é exatamente o canal de onde vem a
maior parte dos leads de vocês. O ciclo se fecha.*

### D+25 · **Já tem a próxima obra? Travo o preço e a fila**

> Se já tem o próximo projeto fechado, me manda a lista que eu mantenho o preço da última compra e
> reservo posição na fila de produção desta semana.

### D+45 · **Condição para integrador parceiro (volume mensal)**

> Para quem compra todo mês temos tabela escalonada: desconto progressivo a partir de {{faixa_1}},
> prazo de produção reduzido e suporte técnico direto com engenharia.
>
> Quer que eu simule com o seu volume médio?

*Aqui é onde um cliente vira `porte:recorrente-mensal`. Vale mais que qualquer lead novo.*

---

## T5 — Reativação de inativo (3 e-mails)

| Dia | Assunto | Papel |
| --- | --- | --- |
| D+0 | Faz {{meses_inativo}} meses — o que mudou por aqui | novidades de produto e prazo |
| D+7 | Tabela nova + condição de retorno | oferta concreta com validade |
| D+21 | Posso te tirar da lista? | higiene de base — e o e-mail que mais faz gente responder |

---

## T6 — Nutrição contínua (ciclo trimestral)

Para `score:C`, perdidos e inativos. Um e-mail por mês, girando em três temas:

| Mês | Tema |
| --- | --- |
| 1 | Técnico — dimensionamento, carga de vento, sobrecarga no telhado |
| 2 | Caso de obra com números — tempo de montagem, equipe, material |
| 3 | Comercial — tabela do trimestre, prazos, lançamento |

Ao fim do ciclo, recomeça. Quem clicar em dois e-mails seguidos volta para `score:B` e para a fila
do vendedor — clique é sinal de projeto novo na mesa.

---

## Variáveis usadas nos templates

Vêm dos campos personalizados do contato. As que precisam ser cadastradas na conta antes de ligar a
régua:

`{{primeiro_nome}}` `{{vendedor}}` `{{whatsapp_comercial}}` `{{numero_orcamento}}` `{{kwp}}`
`{{modulos}}` `{{aplicacao}}` `{{cidade_uf}}` `{{prazo_producao}}` `{{modalidade_frete}}`
`{{validade}}` `{{link_aprovacao}}` `{{link_catalogo}}` `{{link_compatibilidade}}`
`{{link_memorial}}` `{{link_guia_instalacao}}` `{{link_video}}` `{{link_tabela}}` `{{link_caso}}`
`{{perfil_especificado}}` `{{garantia}}` `{{torque}}` `{{depoimento}}` `{{cliente_depoimento}}`
`{{numero_pedido}}` `{{previsao_entrega}}` `{{faixa_1}}` `{{meses_inativo}}` `{{condicao_retorno}}`
`{{lista_integradores}}` `{{link_optout}}`

Variável sem valor aparece literalmente como `{{nome_da_variavel}}` no e-mail — proposital, para
falhar de forma visível em teste em vez de mandar frase quebrada para cliente.

---

## O que medir

| Trilha | Métrica que importa | Referência para começar |
| --- | --- | --- |
| T1 | % que envia os dados do projeto | ≥ 35% |
| T2 | % de orçamentos respondidos até D+14 | ≥ 50% |
| T2-E5 (ruptura) | taxa de resposta isolada | costuma ser a maior da régua |
| T3 | queda de chamados de instalação | comparar antes/depois |
| T4 | % que faz segundo pedido em 60 dias | é o número do negócio |
| T5 | % de reativados | ≥ 8% já paga a trilha |
| T6 | cliques → volta para vendedor | acompanhar mensal |
