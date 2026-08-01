# 01 — Configuração do CRM SocialHub para a Inox Power

Contexto que orienta todas as decisões abaixo:

- **Produto:** estrutura de fixação para energia solar (perfis, trilhos, ganchos, grampos, kits) para
  telhado cerâmico, metálico, fibrocimento, laje, solo e carport.
- **Cliente principal:** integrador fotovoltaico — **compra recorrente**. Um integrador bom não é uma
  venda, é uma assinatura informal. Perder recompra dói mais que perder um orçamento.
- **Cliente secundário:** distribuidor, EPC de usina, construtora.
- **Não-cliente:** consumidor final (pessoa física querendo painel em casa). Não é descarte — é
  matéria-prima de indicação para integrador parceiro.
- **Canais de entrada:** Instagram/Facebook (DM e anúncios), WhatsApp do site, formulário de
  orçamento, indicação/feira/prospecção ativa.

---

## 1. Funis (Kanban)

### Funil 1 — Comercial

| # | Etapa | Quem coloca aqui | Critério de saída |
| --- | --- | --- | --- |
| 1 | **Entrada** | workflow 01 / chegada no atendimento | bot iniciou o roteiro |
| 2 | **Qualificação (bot)** | chatbot | roteiro concluído ou lead pediu humano |
| 3 | **Dados do projeto** | workflow 02 (score A/B) | recebeu kWp, módulo, telhado e CEP |
| 4 | **Orçamento enviado** | vendedor, ao anexar o PDF | cliente respondeu ao orçamento |
| 5 | **Negociação** | vendedor | preço/prazo/frete fechados |
| 6 | **Fechado — aguardando pagamento** | vendedor | pagamento/faturamento confirmado |
| 7 | **Ganho** | ERP (webhook do workflow 05) | — cria card no funil 2 |
| 8 | **Perdido** | vendedor ou workflow 04 (D+21) | exige etiqueta `perda:*` |
| 9 | **Nutrição** | workflow 02 (score C) | lead pediu orçamento de novo |

> **Regra de higiene:** ninguém arrasta card para *Perdido* sem escolher o motivo. O motivo é o único
> jeito de saber se vocês perdem por preço, por prazo de produção ou por frete — e cada um desses tem
> solução diferente. O workflow 04 aplica `perda:sem-contato` automaticamente em D+21.

### Funil 2 — Pós-venda e recompra

| Etapa | Entrada | Saída |
| --- | --- | --- |
| **Pedido em produção** | pedido faturado no ERP | expedição |
| **Expedido / em trânsito** | NF emitida | entrega confirmada |
| **Entregue** | confirmação de entrega | +10 dias → NPS |
| **Cliente ativo** | NPS respondido | próximo pedido |
| **Em risco** | 30 d (recorrente) / 45 d sem pedido | novo pedido ou inativo |
| **Inativo** | 60 d (recorrente) / 90 d sem pedido | reativado ou descartado |
| **Reativado** | voltou a comprar | vira Cliente ativo |
| **Perdido por inatividade** | 180 d | higiene de base |

Este segundo funil é o que muda o jogo para um fabricante de estrutura. Sem ele, o CRM só mede a
primeira venda — que é a menos lucrativa do relacionamento.

---

## 2. Etiquetas

**Regra:** toda etiqueta tem prefixo `grupo:valor`. É o prefixo que permite segmentar campanha,
disparar régua e filtrar relatório sem precisar de campo customizado. Sem prefixo, em três meses a
lista vira sopa de letrinha e ninguém mais consegue segmentar nada.

### Grupo `origem:` — de onde veio (cor azul)

| Etiqueta | Uso |
| --- | --- |
| `origem:meta-ads` | anúncio Instagram/Facebook (Lead Ads ou clique-para-WhatsApp) |
| `origem:instagram-dm` | DM orgânica |
| `origem:whatsapp-site` | botão de WhatsApp no site |
| `origem:form-site` | formulário de orçamento |
| `origem:indicacao` | indicação de cliente ou parceiro |
| `origem:feira` | evento/feira |
| `origem:prospeccao` | prospecção ativa do vendedor |

Nunca é sobrescrita. É ela que responde “qual canal traz integrador e qual traz curioso”.

### Grupo `perfil:` — quem é (cor roxa)

`perfil:integrador` · `perfil:distribuidor` · `perfil:epc-usina` · `perfil:construtora` ·
`perfil:consumidor-final` · `perfil:fora-de-perfil` · `perfil:pj-a-validar`

`perfil:pj-a-validar` é temporária: o workflow 02 consulta o CNPJ e troca pelo perfil real. Serve
para pegar quem se declara integrador só para conseguir tabela de revenda.

### Grupo `app:` — aplicação (cor verde)

`app:ceramico` · `app:metalico` · `app:fibrocimento` · `app:laje` · `app:solo` · `app:carport`

Define qual kit cotar e qual conteúdo técnico mandar. Também alimenta relatório de mix de produto.

### Grupo `porte:` — tamanho (cor laranja)

`porte:ate-10kwp` · `porte:10-75kwp` · `porte:75-500kwp` · `porte:acima-500kwp` ·
`porte:recorrente-mensal`

`porte:recorrente-mensal` é a etiqueta mais valiosa da base: marca quem compra todos os meses. É ela
que encurta o ciclo de cobrança de recompra no workflow 05 (30 dias em vez de 45).

### Grupo `prazo:` — temperatura (cor vermelha)

`prazo:imediato` (até 15 dias) · `prazo:30-60d` · `prazo:sem-data`

### Grupo `uf:` e `frete:` — logística

`uf:SP`, `uf:MG`, `uf:PR`… · `frete:cif` · `frete:fob` · `frete:retira`

Estrutura é carga volumosa: o frete decide venda. A UF também é o critério de rodízio de vendedor.

### Grupo `score:` — qualificação

`score:A` · `score:B` · `score:C` — escrita pelo workflow 02.

### Grupo `status:` — operacional (cor cinza)

`status:aguardando-qualificacao` · `status:aguardando-projeto` · `status:orcamento-enviado` ·
`status:sem-resposta-1` · `status:sem-resposta-2` · `status:sem-resposta-3` ·
`status:aguardando-pagamento` · `status:nps-enviado` · `status:ciclo-em-risco` ·
`status:ciclo-inativo`

### Grupo `perda:` — motivo (obrigatório ao perder)

`perda:preco` · `perda:prazo-entrega` · `perda:frete` · `perda:concorrente` ·
`perda:projeto-cancelado` · `perda:sem-contato` · `perda:fora-de-perfil`

### Grupo `regua:` — trilha de e-mail ativa (exclusiva)

`regua:t0-consumidor-final` · `regua:t1-qualificado` · `regua:t2-orcamento` · `regua:t3-onboarding` ·
`regua:t4-recompra` · `regua:t5-reativacao` · `regua:t6-nutricao`

**Só uma por contato.** Duas trilhas ativas ao mesmo tempo significa o mesmo lead recebendo dois
e-mails com tom diferente no mesmo dia — é assim que se vira spam.

### Grupo `funil2:` — estado de pós-venda

`funil2:cliente-ativo` · `funil2:em-risco` · `funil2:inativo` · `funil2:perdido-inatividade`

### Avulsas

`optout:email` — bloqueia toda a régua. Respeitada por todos os workflows.

---

## 3. Campos personalizados

| Campo | Tipo | Preenchido por |
| --- | --- | --- |
| `cnpj` | texto | formulário / bot |
| `uf`, `cidade` | texto | formulário / bot |
| `kwp` | número | bot ou vendedor |
| `modulos` | número | bot |
| `modelo_modulo` | texto | vendedor (dimensão do módulo define o grampo) |
| `aplicacao` | lista | bot |
| `numero_orcamento` | texto | vendedor |
| `validade_orcamento` | data | vendedor |
| `numero_pedido` | texto | ERP |
| `ultimo_pedido_em` | data | ERP (workflow 05) |
| `ticket_ultimo_pedido` | número | ERP |
| `regua_iniciada_em` | data | workflows 03 e 05 |
| `regua_emails_enviados` | texto | workflow 03 (idempotência) |
| `primeira_origem` / `ultima_origem` | texto | workflow 01 |
| `utm_campaign` | texto | workflow 01 |

`regua_emails_enviados` é o que impede o cliente de receber o mesmo e-mail duas vezes se o workflow
rodar de novo. Não pule esse campo.

---

## 4. Distribuição e SLA

**Distribuição de atendimento** (nativa do SocialHub):

- Rodízio dentro do time Comercial, com preferência por **UF** — vendedor que conhece a transportadora
  da região fecha mais rápido.
- `perfil:epc-usina` e `porte:acima-500kwp` saem do rodízio e vão direto para o vendedor sênior:
  ciclo longo, memorial técnico, visita.
- `perfil:consumidor-final` **não entra no rodízio** — vai para a trilha T0 e devolve uma lista de
  integradores parceiros.

**SLA de primeira resposta** (monitorado pelo workflow 04):

| Faixa | SLA | O que acontece se estourar |
| --- | --- | --- |
| `score:A` | 5 min | alerta interno ao vendedor; 30 min → escala para o gestor |
| `score:B` | 2 h | alerta interno |
| `score:C` | — | não consome vendedor |

**Fora do horário:** mensagem automática + o bot segue qualificando. O lead que chega às 22h de
domingo termina o roteiro sozinho e às 8h de segunda já está etiquetado, pontuado e distribuído.

---

## 5. Indicadores que esse desenho passa a permitir

| Pergunta | Como responder |
| --- | --- |
| Qual canal traz integrador de verdade? | cruzar `origem:*` com `perfil:integrador` e `score:A` |
| Onde o funil trava? | tempo médio por etapa no Kanban |
| Perdemos por preço ou por frete? | distribuição de `perda:*` |
| Qual telhado dá mais margem? | `app:*` cruzado com ticket médio |
| Quantos clientes estão prestes a sumir? | contagem de `funil2:em-risco` |
| A régua funciona? | taxa de resposta por trilha `regua:*` |
