# 02 — Chatbot de qualificação: roteiro, etiquetas e score

Este é o pedaço que integra o atendimento com o CRM. O bot não existe para "responder rápido" — ele
existe para **escrever etiqueta**. Cada resposta do lead vira uma etiqueta, o conjunto de etiquetas
vira um score, e o score decide a etapa do funil e a trilha de e-mail.

Monte o roteiro no editor visual de chatbot do SocialHub. Onde houver opção de botão, use botão:
resposta em texto livre atrapalha a etiquetagem determinística (a IA do workflow 02 cobre o resto).

---

## Fluxo do roteiro

```
Entrada (qualquer canal)
   │
   ├─ Fora do horário? → mensagem de expediente, mas segue o roteiro
   │
   ▼
[P0] Saudação + consentimento
   ▼
[P1] Você é integrador/instalador ou é para uso próprio?     → perfil:
   │
   ├─ "uso próprio / minha casa" ──► TRILHA T0 → lista de integradores → encerra
   │
   ▼
[P2] Tipo de telhado / aplicação                             → app:
   ▼
[P3] Quantos módulos (ou quantos kWp)?                       → porte:
   ▼
[P4] Já tem projeto ou lista de material?                    → status:aguardando-projeto
   ▼
[P5] Para quando é a obra?                                   → prazo:
   ▼
[P6] Cidade/UF de entrega                                    → uf:
   ▼
[P7] CNPJ (opcional, "para emitir a proposta")               → validação de perfil
   ▼
[P8] E-mail para receber o orçamento e a ficha técnica       → habilita a régua
   ▼
Fecha o roteiro → POST no webhook do n8n (workflow 02)
   ▼
score + etiquetas + etapa + vendedor
```

---

## Perguntas, opções e etiquetas

### P0 — Saudação

> Oi! Aqui é a **Inox Power** — a gente fabrica a estrutura de fixação dos painéis. 
> Faço 5 perguntas rápidas para já te mandar o orçamento certo, pode ser?

Etiqueta: `status:aguardando-qualificacao`

### P1 — Perfil (botões)

> Primeiro: você é **integrador/instalador**, **revenda**, ou é para **uso próprio**?

| Botão | Etiqueta | Rota |
| --- | --- | --- |
| Sou integrador / instalador | `perfil:integrador` | segue |
| Revendo material | `perfil:distribuidor` | segue |
| Obra grande / usina | `perfil:epc-usina` | segue + vendedor sênior |
| Construtora / engenharia | `perfil:construtora` | segue |
| É para minha casa/empresa | `perfil:consumidor-final` | **sai do roteiro → T0** |

**Por que a saída antecipada:** consumidor final não compra estrutura avulsa e ocupa vendedor. Mas ele
tem uma obra real — devolver para um integrador parceiro transforma um lead inútil numa moeda de
relacionamento com o cliente que importa.

### P2 — Aplicação (botões)

> Qual o tipo de telhado?

| Botão | Etiqueta |
| --- | --- |
| Cerâmico / colonial | `app:ceramico` |
| Metálico (trapezoidal ou zipado) | `app:metalico` |
| Fibrocimento | `app:fibrocimento` |
| Laje | `app:laje` |
| Solo / usina | `app:solo` |
| Carport / estacionamento | `app:carport` |

### P3 — Porte (texto numérico)

> Quantos **módulos** o sistema tem? (se souber só o kWp, pode mandar assim mesmo)

Conversão aplicada pelo workflow 02: 1 módulo ≈ 0,58 kWp.

| Faixa | Etiqueta |
| --- | --- |
| ≤ 10 kWp | `porte:ate-10kwp` |
| 10–75 kWp | `porte:10-75kwp` |
| 75–500 kWp | `porte:75-500kwp` |
| > 500 kWp | `porte:acima-500kwp` |

Pergunte também, no mesmo bloco: *"você faz quantas obras por mês?"* — resposta ≥ 3 aplica
`porte:recorrente-mensal`, a etiqueta mais valiosa da base.

### P4 — Projeto (botões)

> Você já tem o projeto/lista de material fechado?

| Botão | Etiqueta |
| --- | --- |
| Já tenho, posso mandar | — (+15 no score) |
| Ainda estou dimensionando | `status:aguardando-projeto` |

### P5 — Prazo (botões)

> Para quando é a obra?

| Botão | Etiqueta |
| --- | --- |
| Nos próximos 15 dias | `prazo:imediato` |
| Em 1 a 2 meses | `prazo:30-60d` |
| Ainda estou pesquisando preço | `prazo:sem-data` |

### P6 — Entrega (texto)

> Qual a **cidade/UF de entrega**? (o frete de estrutura pesa no preço final, então já calculo junto)

Etiqueta: `uf:XX`

### P7 — CNPJ (texto, opcional)

> Me passa o CNPJ para eu já emitir a proposta no nome certo? (se não tiver agora, tudo bem)

Etiqueta temporária `perfil:pj-a-validar`. O workflow 02 consulta a Receita e confirma o CNAE
(4321-5/00 instalação elétrica, 3511-5/01 geração) antes de fixar `perfil:integrador`.

### P8 — E-mail (texto)

> Por último: qual **e-mail** para eu mandar o orçamento em PDF e a ficha técnica?

Sem e-mail, nenhuma régua roda. Vale insistir uma vez.

### Encerramento

> Perfeito, {nome}! Já mandei tudo para o time. 
> {mensagem_por_score}

| Score | Mensagem |
| --- | --- |
| A | "Um vendedor te chama aqui **em minutos** com o orçamento." |
| B | "Você recebe o orçamento **ainda hoje** no WhatsApp e no e-mail." |
| C | "Te mando agora o catálogo e a tabela de compatibilidade por e-mail. Quando o projeto fechar, é só chamar." |

---

## Score

Calculado pelo workflow 02 — **por regra, não pela IA**. A IA interpreta o texto livre; a conta é
determinística, para o critério comercial ser auditável e ajustável sem mexer em prompt.

| Fator | Pontos |
| --- | --- |
| `perfil:integrador` / `perfil:distribuidor` | +30 |
| `perfil:epc-usina` | +25 |
| `perfil:construtora` | +15 |
| `perfil:consumidor-final` | +5 |
| `perfil:fora-de-perfil` | −50 |
| `porte:acima-500kwp` | +25 |
| `porte:75-500kwp` | +20 |
| `porte:10-75kwp` | +12 |
| `porte:ate-10kwp` | +5 |
| `prazo:imediato` | +25 |
| `prazo:30-60d` | +12 |
| Já tem projeto/lista | +15 |
| `porte:recorrente-mensal` | +20 |
| `origem:indicacao` | +10 |
| `origem:feira` | +8 |
| `origem:meta-ads` / `origem:form-site` / `origem:whatsapp-site` | +3 |

| Faixa | Score | Etapa | Trilha | SLA |
| --- | --- | --- | --- | --- |
| **A** | ≥ 70 | 3. Dados do projeto | T1 | 5 min |
| **B** | 40–69 | 3. Dados do projeto | T1 | 2 h |
| **C** | < 40 | 9. Nutrição | T6 | sem vendedor |

**Calibragem:** rode duas semanas e compare a taxa de fechamento por faixa. Se `score:B` fechar tanto
quanto `score:A`, o corte está alto — desça para 60. Se a faixa A estiver entupida, subiu demais o
peso de `prazo:imediato` (todo mundo diz que a obra é para amanhã).

---

## Transferência para humano

O bot deve entregar a conversa ao vendedor imediatamente quando:

- o lead digitar "falar com atendente", "humano", "vendedor";
- o lead mandar **áudio, PDF ou planilha** (é projeto — vendedor tem que ver);
- a resposta não casar com nenhum botão duas vezes seguidas;
- o score der A.

Quando transferir, o bot já entrega o resumo no card: `[Qualificação automática] Score 82 (A)` +
as duas linhas de resumo geradas pela IA + a próxima ação sugerida. O vendedor abre a conversa
sabendo o que perguntar — não relendo o histórico.

---

## Etiquetagem automática por IA nas conversas

Além do roteiro, ligue a **etiqueta automática com IA** do SocialHub nas conversas em andamento,
treinada com o vocabulário da Inox Power:

| Se a conversa mencionar | Aplicar |
| --- | --- |
| "trapezoidal", "zipado", "sanduíche" | `app:metalico` |
| "colonial", "americana", "portuguesa", "romana" | `app:ceramico` |
| "brasilit", "eternit", "ondulada" | `app:fibrocimento` |
| "carport", "estacionamento", "cobertura de garagem" | `app:carport` |
| "usina", "fazenda solar", "solo", "MW" | `app:solo` + `perfil:epc-usina` |
| "prazo", "quando chega", "urgente", "obra parada" | `prazo:imediato` |
| "caro", "consegue melhorar", "achei mais barato" | `perda:preco` (risco) |
| "frete", "quanto fica a entrega" | `frete:a-calcular` |

Isso pega o que o roteiro não pega — porque a maior parte da informação boa aparece **depois** que o
vendedor entra na conversa.
