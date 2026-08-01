# 04 — O que dá para automatizar no SocialHub

Divisão simples: **o que a plataforma já faz sozinha** (configuração, sem código) e **o que exige n8n
por cima da API/webhooks dela**. A regra é não escrever automação para algo que é um toggle na tela.

---

## A. Nativo do SocialHub — configuração, sem código

| # | Automação | O que resolve na Inox Power | Prioridade |
| --- | --- | --- | --- |
| 1 | **Chatbot de qualificação 24/7** (editor visual de fluxo, com botões e roteamento) | lead de Instagram às 22h chega qualificado às 8h | 🔴 alta |
| 2 | **Etiqueta automática por IA nas conversas** — treinável com o vocabulário de vocês ("trapezoidal", "colonial", "brasilit", "carport") | classifica o que o roteiro não pega, depois que o vendedor entra | 🔴 alta |
| 3 | **Funil Kanban com captura automática do WhatsApp** | todo contato vira card, ninguém fica só na conversa | 🔴 alta |
| 4 | **Distribuição automática entre vendedores** (rodízio, por UF ou por perfil) | acaba a briga de "quem pegou esse lead" | 🔴 alta |
| 5 | **Movimentação automática de card por etiqueta/evento** | o funil reflete a realidade sem ninguém arrastar card | 🔴 alta |
| 6 | **Mensagem fora do horário e fila de espera** | lead de fim de semana não fica sem resposta | 🔴 alta |
| 7 | **Respostas rápidas / mensagens padrão por etapa** | vendedor para de redigitar prazo, frete e condição | 🟠 média |
| 8 | **Lembretes e tarefas de follow-up** | orçamento não morre de esquecimento | 🟠 média |
| 9 | **E-mail marketing integrado, segmentado por etiqueta** | as 7 trilhas do doc 03 | 🟠 média |
| 10 | **Disparo de WhatsApp segmentado por etiqueta** | avisar reajuste de tabela só para `perfil:integrador` de uma UF | 🟠 média |
| 11 | **Multiatendimento no mesmo número** (vários vendedores) | atende volume de feira e campanha sem trocar de número | 🟠 média |
| 12 | **Integração nativa com ERP** (Bling, Tiny) e meios de pagamento (ASAAS, PagBank, Mercado Pago) | pedido faturado dispara a trilha T3 automaticamente | 🟠 média |
| 13 | **Relatórios por vendedor, etapa e origem** | responde "qual canal traz integrador de verdade" | 🟢 contínua |
| 14 | **API aberta e webhooks** | é o que habilita tudo do bloco B | — |

**Se vocês só fizerem os itens 1 a 6, já resolvem triagem, etiquetagem, distribuição e higiene do
funil sem uma linha de código.** É o maior salto por menor esforço.

---

## B. Precisa de n8n (o que a plataforma não faz sozinha)

| # | Automação | Por que não é nativo | Workflow |
| --- | --- | --- | --- |
| 1 | **Captura multicanal unificada** (form do site + Meta Lead Ads + indicação + feira) com normalização de telefone e dedupe | o SocialHub captura o que entra por conversa; formulário e Lead Ads precisam de ponte | [01](workflows/) |
| 2 | **Score determinístico + IA de classificação** | a etiqueta automática classifica, mas não calcula score ponderado nem decide etapa e SLA | [02](workflows/) |
| 3 | **Enriquecimento por CNPJ** (Receita) para confirmar CNAE de integrador | derruba quem se declara integrador só para pegar tabela de revenda | [02](workflows/) |
| 4 | **Régua com pausa por resposta, idempotência e trilha exclusiva** | disparo por etiqueta é simples; a lógica de "se respondeu, cala a boca" e "não reenviar" é orquestração | [03](workflows/) |
| 5 | **SLA de primeira resposta com escalonamento** (5 min → alerta; 30 min → gestor) | é a diferença entre atender e perder lead A | [04](workflows/) |
| 6 | **Higiene automática do funil** (D+3/D+7/D+14 de toque, D+21 vira perdido com motivo) | funil que ninguém limpa gera relatório mentiroso | [04](workflows/) |
| 7 | **Ciclo de recompra por inatividade** com janela diferente para cliente recorrente (30/60 d) e eventual (45/90 d) | é a automação de maior retorno financeiro do pacote | [05](workflows/) |
| 8 | **Sincronização ERP → CRM** (pedido faturado, NF, rastreio) além do que a integração nativa cobre | dispara T3 no momento certo | [05](workflows/) |

### Candidatas para a fase 2

Não estão nos workflows entregues, mas são o próximo passo natural:

- **Orçamento automático a partir do projeto.** Recebe a lista de material ou o PDF do projeto,
  extrai kWp / modelo de módulo / tipo de telhado, calcula a lista de peças (trilho, gancho, grampo
  final e intermediário, emenda) e gera o PDF. É o maior ganho de tempo possível para um fabricante
  de estrutura — hoje isso é uma hora de vendedor por orçamento.
- **Cotação de frete automática** por CEP e peso, embutida no orçamento. Frete é o que decide venda de
  material volumoso.
- **Relatório diário do funil** no WhatsApp do gestor às 18h: entradas por origem, orçamentos
  enviados, parados, ganhos, perdas por motivo.
- **Alerta de rompimento de padrão de compra**: integrador `porte:recorrente-mensal` que passou 40%
  além do ciclo médio dele — antes mesmo de virar `funil2:em-risco`.
- **Publicação da foto de obra** recebida na T4 direto na fila de conteúdo do Instagram.

---

## C. O que **não** automatizar

Vale escrever, porque automação demais custa venda:

| Não automatize | Por quê |
| --- | --- |
| Negociação de preço | desconto por robô vira piso de tabela na semana seguinte |
| Resposta a reclamação de avaria ou atraso | cliente irritado com resposta automática vira cliente perdido |
| Primeira conversa com `perfil:epc-usina` | ciclo longo, decisão técnica, ticket alto — é ligação |
| Cobrança de pagamento em atraso | relação com integrador recorrente não se arrisca por lembrete automático |
| Follow-up depois que o cliente respondeu | é literalmente a regra de pausa da régua |

---

## Sequência de implantação

```
Semana 1  ██████████░░░░░░░░░░  Nativo 1-6      → triagem, etiqueta, distribuição
Semana 2  ░░░░░░░░░░██████░░░░  Nativo 9-10     → régua T1, T2, T3 no e-mail marketing
Semana 3  ░░░░░░░░░░░░░░██████  n8n 01, 02      → captura unificada + score
Semana 4  ░░░░░░░░░░░░░░░░████  n8n 04          → SLA e higiene do funil
Semana 5+ ░░░░░░░░░░░░░░░░░░██  n8n 03, 05      → régua fina + recompra
```

Ordem escolhida por retorno sobre esforço: primeiro o que impede lead de se perder, depois o que
recupera lead esquecido, por último o que aumenta o valor de quem já é cliente.
