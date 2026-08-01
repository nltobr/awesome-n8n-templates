# CRM SocialHub — configuração para a Inox Power

Configuração completa do **SocialHub** (socialhub.pro — CRM WhatsApp + chatbot com IA + e-mail
marketing) para a **Inox Power**, fabricante de estruturas de fixação para energia solar.

O pacote cobre o que foi pedido: o desenho do CRM, o que dá para automatizar dentro da própria
plataforma, a régua de e-mail e a integração entre o chatbot de atendimento e o CRM via
**etiquetas + qualificação por etapa do lead**.

---

## Aviso sobre acesso

Não tenho acesso à conta SocialHub da Inox Power — nada aqui foi criado dentro do painel de vocês.
O que está neste diretório é a **configuração pronta para ser aplicada**: funil, etiquetas, roteiro
do bot, textos da régua e os workflows n8n que amarram tudo. Os endpoints da API do SocialHub usados
nos workflows seguem o padrão REST da plataforma e estão marcados com nota — **confirme os caminhos
exatos na documentação da API da sua conta antes de ativar** (o site deles bloqueia acesso
automatizado, então não consegui ler a referência técnica oficial).

---

## Índice

| Arquivo | O que tem dentro |
| --- | --- |
| [`01-configuracao-crm.md`](01-configuracao-crm.md) | Funis, etapas, taxonomia de etiquetas, campos personalizados, distribuição e SLA |
| [`02-chatbot-qualificacao.md`](02-chatbot-qualificacao.md) | Roteiro do bot pergunta a pergunta, mapa resposta → etiqueta → etapa, score |
| [`03-regua-de-email.md`](03-regua-de-email.md) | As 7 trilhas de e-mail com assunto e corpo prontos |
| [`04-o-que-automatizar.md`](04-o-que-automatizar.md) | O que é nativo do SocialHub × o que precisa de n8n, com prioridade de implantação |
| [`workflows/`](workflows/) | 5 workflows n8n prontos para importar |

## Workflows

| # | Workflow | Gatilho |
| --- | --- | --- |
| 01 | [Captura Multicanal de Leads para SocialHub](workflows/Inox%20Power%20-%2001%20Captura%20Multicanal%20de%20Leads%20para%20SocialHub.json) | Webhook (site, Meta Lead Ads, indicação, feira) |
| 02 | [Qualificação IA e Etiquetagem no SocialHub](workflows/Inox%20Power%20-%2002%20Qualificacao%20IA%20e%20Etiquetagem%20no%20SocialHub.json) | Webhook (fim do roteiro do chatbot) |
| 03 | [Régua de E-mail por Etapa do Funil](workflows/Inox%20Power%20-%2003%20Regua%20de%20E-mail%20por%20Etapa%20do%20Funil.json) | Diário 8h + webhook de evento |
| 04 | [Follow-up de Orçamento, SLA e Higiene do Funil](workflows/Inox%20Power%20-%2004%20Follow-up%20de%20Orcamento%20SLA%20e%20Higiene%20do%20Funil.json) | A cada 15 min + diário 9h |
| 05 | [Pós-venda, Recompra e Reativação](workflows/Inox%20Power%20-%2005%20Pos-venda%20Recompra%20e%20Reativacao.json) | Webhook do ERP + diário 9h30 |

---

## Como o conjunto funciona

```
Instagram Ads ─┐
Instagram DM  ─┤
WhatsApp site ─┼─► SocialHub (atendimento) ─► CHATBOT qualifica
Form do site  ─┤                                    │
Indicação/feira┘                                    ▼
                                    n8n 02: score + etiquetas + CNPJ
                                                    │
                        ┌───────────────────────────┼───────────────────────────┐
                        ▼                           ▼                           ▼
                  score:A (≥70)               score:B (40-69)              score:C (<40)
                  vendedor em 5 min           vendedor em 2 h              sem vendedor
                  etapa 3                     etapa 3 + régua T1           etapa 9 + régua T6
                        │                           │
                        └──────────► Orçamento enviado (etapa 4) ◄─────────┘
                                            │
                              régua T2 (e-mail) + toques de WhatsApp (n8n 04)
                                            │
                        ┌───────────────────┴───────────────────┐
                        ▼                                       ▼
                     Ganho                                   Perdido
             régua T3 → funil Pós-venda                 perda:<motivo> → régua T6
             régua T4 recompra / T5 reativação
```

A etiqueta é o que costura tudo: o bot escreve a etiqueta, a etiqueta decide a etapa do funil,
a etapa decide a trilha de e-mail, e a trilha decide o texto do dia.

---

## Ordem de implantação sugerida

**Semana 1 — dentro do SocialHub, sem n8n**
1. Criar os dois funis e as etapas (`01-configuracao-crm.md`).
2. Criar as etiquetas com os prefixos e as cores da tabela.
3. Criar os campos personalizados.
4. Montar o roteiro do chatbot no editor visual (`02-chatbot-qualificacao.md`).
5. Ligar a distribuição automática de atendimento e a mensagem de fora do horário.

Só isso já resolve triagem, etiquetagem e distribuição — sem escrever uma linha de código.

**Semana 2 — régua de e-mail**
6. Cadastrar os e-mails das trilhas T1, T2 e T3 no e-mail marketing do SocialHub (são as três que
   pagam a conta) e ligar o disparo por etiqueta.

**Semana 3 — n8n**
7. Importar os workflows 01 e 02 (captura + score).
8. Importar 04 (follow-up e SLA).
9. Importar 03 e 05 quando a régua já estiver rodando e vocês quiserem o controle fino
   (pausa por resposta, idempotência, trilhas paralelas).

## Pré-requisitos no n8n

Crie em **Settings → Variables**:

| Variável | Exemplo |
| --- | --- |
| `SOCIALHUB_API_URL` | `https://api.socialhub.pro/v1` |
| `INOX_WHATSAPP` | `(11) 90000-0000` |

E as credenciais:

| Credencial | Tipo | Uso |
| --- | --- | --- |
| `SocialHub API` | Header Auth | todos os workflows |
| `OpenAI` | OpenAI API | workflow 02 |
| `Gmail - comercial@inoxpower` | Gmail OAuth2 | workflow 03 |

---

## Fontes

- [SocialHub — CRM, Chatbot com IA, Email Marketing e WhatsApp](https://www.socialhub.pro/)
- [SocialHub — Chatbot para WhatsApp com IA](https://www.socialhub.pro/funcionalidades/chatbot-whatsapp/)
- [SocialHub — CRM para WhatsApp: funil de vendas integrado](https://www.socialhub.pro/funcionalidades/crm-para-whatsapp/)
- [SocialHub — CRM WhatsApp com Kanban](https://www.socialhub.pro/blog/crm-whatsapp-kanban-gestao-vendas/)
- [SocialHub — CRM WhatsApp com Etiqueta Automática](https://www.socialhub.pro/blog/crm-whatsapp-etiqueta-automatica-ia/)
- [SocialHub — Webhook e API aberta](https://www.socialhub.pro/blog/webhook-e-api-aberta-socialhub-integrar-whatsapp/)
- [SocialHub — Como configurar e-mail marketing](https://www.socialhub.pro/blog/como-configurar-email-marketing-socialhub-passo-a-passo/)
- [SocialHub — Integrar WhatsApp com n8n](https://www.socialhub.pro/blog/integrar-whatsapp-n8n-automacao-open-source/)
