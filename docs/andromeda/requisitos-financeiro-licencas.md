# Andrômeda — Requisitos do Módulo Financeiro de Licenças

| Item | Valor |
|---|---|
| Sistema | Andrômeda |
| Módulo | Financeiro: licenças, contas a receber e integração com Mercado Pago |
| Status | Regras de negócio definidas — pronto para desenvolvimento |
| Data | 22/12/2026 |

## 0. Regras de negócio definidas

| Tema | Decisão |
|---|---|
| Liberação da licença | A licença paga **só é liberada após o pagamento confirmado**. |
| Período gratuito | Todo cliente novo tem **30 dias gratuitos**, mas **precisa cadastrar um cartão** para começar. |
| Plano | Plano único: **R$ 49,90 por mês**, **sem limite de usuários**. Após os 30 dias gratuitos, o cliente paga a mensalidade para continuar usando. |
| Cobrança | **Automática no cartão cadastrado** (assinatura do Mercado Pago), no dia do vencimento. Se o cartão for recusado, entra a carência e o cliente pode pagar por link, Pix ou boleto. |
| Pagamento na carência | O novo mês conta a partir do **vencimento anterior**, e não da data do pagamento. |
| Pagamento após suspensão | O novo mês conta a partir da **data do pagamento**. |
| Estorno | A licença é **suspensa**. |
| Revendedores | **Não há** revendedores nem comissões. |
| Avisos antes do vencimento | Aviso **dentro do Andrômeda** de que a licença irá expirar em **5, 4, 3, 2 e 1 dia(s)**. |
| Prazo de carência | No dia da expiração começa o aviso de que **o sistema será suspenso na data X** (data da expiração + 5 dias). |
| Suspensão | Passados os **5 dias** sem pagamento, a licença é **suspensa automaticamente**. |
| Canais de cobrança | Aviso no sistema **+ e-mail + WhatsApp**. |
| Nota fiscal | **Somente na fase do CNPJ.** |

---

## 1. Objetivo

Hoje o acompanhamento financeiro dependeria dos painéis externos (Mercado Pago e, quando houver o registro do CNPJ, Mercado Livre). Este módulo coloca o controle **dentro do Andrômeda**:

- toda licença emitida gera uma cobrança e um lançamento no **contas a receber**;
- o sistema sabe **por onde** o pagamento vai chegar (Pix, cartão, boleto, Mercado Livre etc.);
- o **status** do pagamento é atualizado **automaticamente** pelo Mercado Pago, sem lançamento manual;
- a gestão acompanha tudo num **painel financeiro** dentro do sistema.

O Andrômeda passa a ser a fonte única de verdade sobre "quem pagou, quanto, quando e por qual licença". Os painéis externos viram fonte de conferência.

## 2. Escopo

**Dentro do escopo**
- Ciclo licença → cobrança → pagamento → baixa no contas a receber.
- Integração com o Mercado Pago (criação de cobranças e recebimento de notificações).
- Conciliação automática diária.
- Painel e relatórios financeiros.
- Período gratuito de 30 dias, renovação mensal, avisos, carência e suspensão automática.
- Estornos, cancelamentos e chargebacks.

**Fase posterior (após o CNPJ)**
- Importação das vendas do Mercado Livre para o mesmo contas a receber.
- Emissão de nota fiscal (NFS-e) vinculada ao pagamento.

**Fora do escopo**
- Contas a pagar e fluxo de caixa completo (podem virar módulos próprios).

## 3. Conceitos

| Conceito | Descrição |
|---|---|
| **Cliente** | Quem compra a licença (PF ou PJ), com CPF/CNPJ, e-mail e telefone. |
| **Plano / Produto** | O tipo de licença vendida: valor da mensalidade e, se houver, nº de usuários. Vigência mensal. |
| **Licença** | A licença emitida para um cliente: chave, plano, vigência, situação (ativa, suspensa, expirada, cancelada). |
| **Título a receber** | O lançamento no contas a receber gerado pela licença: valor, vencimento, situação. |
| **Cobrança** | O pedido de pagamento criado no Mercado Pago (link, Pix ou boleto) ligado ao título. |
| **Pagamento** | O pagamento de fato, como informado pelo Mercado Pago: valor bruto, taxas, valor líquido, meio, data. |
| **Canal de venda** | Origem da venda: venda direta (site/WhatsApp/link) ou Mercado Livre (após o CNPJ). Não há revenda. |

Relação: **Cliente 1—N Licenças**; **Licença 1—N Títulos** (um por período, na renovação); **Título 1—N Cobranças** (uma nova se a anterior expirar); **Cobrança 1—N Pagamentos** (tentativas, estornos).

## 4. Fluxo principal

### 4.1 Ciclo de vida da licença

```
 Cadastro do cliente
        │
        ▼
 PERÍODO GRATUITO (30 dias) ──────────────────────────────┐
        │  D-5 … D-1: avisos "sua licença expira em N dias" │ pagou
        ▼                                                  │
 Expira sem pagamento ──► EM CARÊNCIA (5 dias)             │
        │  aviso diário: "o sistema será suspenso em dd/mm" │ pagou
        ▼                                                  ▼
 SUSPENSA  ──────────── pagou ──────────────────────►  ATIVA (mensal, 30 dias)
                                                          │
                                   D-5 … D-1 antes do fim │
                                                          ▼
                                          Expira sem pagamento ──► EM CARÊNCIA …
```

| Situação | O cliente usa o sistema? | O que aparece |
|---|---|---|
| Período gratuito | Sim | Nos últimos 5 dias: "Seu período gratuito expira em N dias". |
| Ativa | Sim | Nos últimos 5 dias do mês pago: "Sua licença expira em N dias". |
| Em carência | Sim, com aviso fixo | "Sua licença expirou em dd/mm. O sistema será suspenso em dd/mm." |
| Suspensa | Não (só a tela de pagamento) | "Licença suspensa por falta de pagamento", com botão para pagar. |

### 4.2 Fluxo de cobrança e pagamento

```
 5 dias antes do vencimento (do período gratuito ou da mensalidade)
        │
        ▼
 Cria Título a Receber da mensalidade (status: PENDENTE)
        │
        ▼
 Cria Cobrança no Mercado Pago  ──►  envia link/Pix/boleto ao cliente
 (external_reference = id do título)
        │
        ▼
 Cliente paga no Mercado Pago
        │
        ▼
 Mercado Pago envia notificação (webhook) ao Andrômeda
        │
        ▼
 Andrômeda consulta o pagamento na API do Mercado Pago (confirma os dados)
        │
        ▼
 Atualiza Pagamento + Título (PAGO) + Licença (ATIVA por mais 30 dias)
        │
        ▼
 Remove os avisos; confirma ao cliente; aparece no painel financeiro
```

**Decidido:** a licença paga só é liberada após o pagamento confirmado. Se o cliente estiver suspenso, a reativação é automática assim que o pagamento é aprovado.

**Contagem do novo período (decidido):** quem paga durante a carência tem o novo mês contado a partir do **vencimento anterior**, e não da data do pagamento, para não ganhar dias extras. Exemplo: venceu em 10/03 e pagou em 13/03 → a licença vale até 10/04. Para quem já estava suspenso, o novo mês conta a partir da **data do pagamento** (decidido), pois o cliente suspenso não usou o sistema. Exemplo: suspenso em 15/03 e pagou em 20/03 → a licença vale até 20/04.

## 5. Requisitos funcionais

### RF00 — Período gratuito
Todo cliente novo recebe 30 dias de uso gratuito, registrados na licença com data de início e de fim. O período gratuito não gera título a receber; o primeiro título é o da primeira mensalidade (R$ 49,90).

**Cadastro de cartão obrigatório:** para começar o período gratuito, o cliente cadastra um cartão de crédito. O cartão é capturado pelo próprio Mercado Pago (formulário/checkout do Mercado Pago); o Andrômeda guarda apenas a referência que o Mercado Pago devolve (cliente e cartão salvos), nunca o número do cartão. Ao cadastrar, pode-se fazer uma verificação do cartão sem cobrança definitiva, para evitar cartões inválidos.

### RF01 — Geração do título
Cinco dias antes do fim do período gratuito ou do mês pago, o sistema cria automaticamente o título da mensalidade seguinte, com cliente, plano, valor, vencimento (= data de expiração da licença) e canal de venda. Nenhuma licença paga pode existir sem título.

### RF02 — Criação da cobrança no Mercado Pago
O sistema cria a cobrança no Mercado Pago e guarda o identificador retornado. O campo `external_reference` da cobrança deve conter o identificador do título no Andrômeda, para que todo pagamento volte ligado ao título certo.
Meios previstos: Pix, cartão de crédito e boleto. Como a cobrança é mensal, não há parcelamento.

### RF03 — Envio da cobrança ao cliente
A cobrança é feita por **três canais ao mesmo tempo**:
1. **Aviso dentro do Andrômeda** (RF03a), com botão "Pagar agora" que abre o link/Pix do Mercado Pago;
2. **E-mail**;
3. **WhatsApp**.

E-mail e WhatsApp seguem o mesmo calendário dos avisos no sistema (RF10) e levam o link de pagamento ou o código Pix. A cobrança também fica visível na tela da licença para reenvio manual.

### RF03a — Avisos dentro do sistema
- **Antes do vencimento:** dos 5 aos 1 dia antes, aviso em destaque ao entrar no sistema: "Sua licença expira em **N** dia(s) — dd/mm/aaaa". No período gratuito o texto fala em "período gratuito".
- **Na expiração e na carência:** a partir do dia da expiração, aviso fixo: "Sua licença expirou em dd/mm/aaaa. **O sistema será suspenso em dd/mm/aaaa**" (expiração + 5 dias), com a contagem de dias restantes.
- **Suspensa:** o cliente só vê a tela de licença suspensa, com o valor devido e o botão de pagamento.
- O aviso some automaticamente quando o pagamento é aprovado.
- Os avisos aparecem para todos os usuários do cliente; o administrador do cliente vê também o botão de pagamento.

### RF04 — Recebimento de notificações (webhook)
O Andrômeda expõe um endereço para receber as notificações de pagamento do Mercado Pago. Para cada notificação:
1. valida a assinatura da notificação (cabeçalho `x-signature`, com a chave secreta configurada no painel do Mercado Pago), descartando o que não for autêntico;
2. consulta o pagamento na API do Mercado Pago pelo id recebido (não confia apenas no conteúdo da notificação);
3. atualiza o pagamento e o título correspondente;
4. responde rapidamente com sucesso (HTTP 200/201), para o Mercado Pago não reenviar;
5. trata notificações repetidas sem duplicar lançamentos (idempotência pelo id do pagamento).

### RF05 — Mapeamento de status
| Status no Mercado Pago | Situação do título no Andrômeda | Efeito na licença |
|---|---|---|
| `pending`, `in_process`, `authorized` | Aguardando pagamento / em análise | Mantém situação atual |
| `approved` | **Pago** | Ativa / renova |
| `rejected`, `cancelled` | Pendente (cobrança falhou) | Mantém; alerta para nova cobrança |
| `refunded` | **Estornado** | **Suspende** (decidido) |
| `charged_back`, `in_mediation` | **Em disputa** | Suspende; alerta à gestão |

### RF06 — Registro de valores
Para cada pagamento aprovado, registrar: valor bruto, taxa do Mercado Pago, valor líquido, meio de pagamento, nº de parcelas, data de aprovação e data prevista de liberação do dinheiro.

### RF07 — Conciliação diária automática
Uma rotina diária busca no Mercado Pago os pagamentos do período e compara com o contas a receber, para:
- dar baixa em pagamentos cuja notificação não chegou;
- apontar pagamentos no Mercado Pago sem título correspondente;
- apontar divergências de valor ou status.
O resultado fica num relatório de conciliação com pendências para análise.

### RF08 — Baixa manual excepcional
Pagamento recebido fora do Mercado Pago (ex.: transferência direta) pode ter baixa manual, com comprovante anexado, usuário responsável e motivo registrados. Restrito a perfis autorizados.

### RF09 — Renovação mensal
A licença é mensal, R$ 49,90, sem limite de usuários. A cada mês, 5 dias antes do vencimento, o sistema gera o título e a cobrança do mês seguinte (RF01).

**Cobrança automática no cartão (decidido):** como o cliente já cadastra o cartão no início, a mensalidade pode ser cobrada automaticamente nesse cartão no dia do vencimento, usando a **assinatura do Mercado Pago** (que já suporta período gratuito de 30 dias). Nesse caso:
- de D-5 a D-1 o aviso passa a ser "Sua mensalidade de R$ 49,90 será cobrada no cartão final XXXX em N dia(s)";
- se a cobrança no cartão for aprovada, a licença renova sem nenhuma ação do cliente e não entra em carência;
- se for recusada, a licença entra em carência normalmente e o cliente recebe os avisos com link/Pix/boleto para pagar por outro meio ou trocar o cartão.

### RF10 — Calendário de cobrança e suspensão
| Dia (D = data de expiração) | No sistema | E-mail / WhatsApp | Situação da licença |
|---|---|---|---|
| D-5 | "Expira em 5 dias" | Envia cobrança | Ativa / gratuita |
| D-4, D-3, D-2, D-1 | "Expira em N dia(s)" | Lembrete diário | Ativa / gratuita |
| D | "Expirou hoje. Será suspensa em dd/mm (D+5)" | Aviso de expiração | **Em carência** |
| D+1 a D+4 | "Será suspensa em dd/mm — faltam N dias" | Lembrete diário | Em carência |
| D+5 | Tela de licença suspensa | Aviso de suspensão | **Suspensa** |

- A suspensão em D+5 é automática.
- Ao pagar, em qualquer momento, a licença volta a ATIVA automaticamente e os avisos param.
- Os prazos (5 dias de aviso, 5 dias de carência) ficam parametrizados, mas o padrão é o definido acima.

### RF11 — Painel financeiro
Indicadores mínimos, filtráveis por período, plano, canal de venda e cliente:
- licenças emitidas no período;
- valor a receber, recebido (bruto e líquido), em atraso;
- taxas pagas ao Mercado Pago;
- receita recorrente mensal (MRR) e renovações previstas;
- inadimplência (% e valor);
- estornos e disputas.

### RF12 — Relatórios e exportação
Contas a receber por vencimento, recebimentos por período, conciliação e extrato por cliente, com exportação em Excel/CSV e PDF.

### RF13 — Histórico e auditoria
Toda mudança de status de título, licença ou pagamento fica registrada com data, hora, origem (webhook, conciliação, usuário) e responsável.

### RF14 — Vendas pelo Mercado Livre (após o CNPJ)
Quando a licença for vendida pelo Mercado Livre, o sistema importa o pedido (por notificação de pedidos do Mercado Livre ou consulta periódica), cria cliente, licença e título já com o canal "Mercado Livre", e registra o pagamento conforme informado pelo marketplace. Assim todas as vendas ficam no mesmo contas a receber, independentemente do canal.

## 6. Requisitos não funcionais

- **Segurança:** credenciais do Mercado Pago (Access Token, chave secreta do webhook) guardadas em cofre/variáveis de ambiente, nunca no código; endereço do webhook apenas em HTTPS; dados de cartão nunca passam nem ficam no Andrômeda (o checkout é do Mercado Pago).
- **Confiabilidade:** notificações enfileiradas e processadas com novas tentativas em caso de falha; a conciliação diária cobre qualquer perda.
- **Idempotência:** o mesmo pagamento nunca gera duas baixas.
- **Ambientes:** uso das credenciais de teste do Mercado Pago em homologação antes de produção.
- **LGPD:** dados pessoais de clientes tratados apenas para a finalidade de cobrança e gestão da licença, com controle de acesso por perfil.
- **Desempenho:** atualização do status visível no sistema em até 1 minuto após a aprovação do pagamento.

## 7. Perfis de acesso

| Perfil | Pode |
|---|---|
| Administrador | Tudo, incluindo configurar credenciais e regras. |
| Financeiro | Ver painel, relatórios, conciliação; baixa manual; reenvio de cobrança. |
| Comercial | Emitir licença, ver situação de pagamento dos seus clientes, reenviar cobrança. |
| Consulta | Somente visualização. |

## 8. Configurações necessárias

- Conta Mercado Pago (vinculada ao CNPJ assim que disponível) e aplicação criada no painel de desenvolvedores, com credenciais de teste e de produção.
- Endereço do webhook cadastrado no painel do Mercado Pago, com evento **Pagamentos** marcado.
- Parâmetros do Andrômeda: dias do período gratuito (30), dias de aviso antes do vencimento (5), dias de carência (5), valor da mensalidade, meios de pagamento aceitos.
- Envio de e-mail: serviço de e-mail transacional (remetente com domínio próprio).
- Envio de WhatsApp: **WhatsApp Business API** (oficial, via Meta ou parceiro), com modelos de mensagem aprovados para cobrança. Envio por WhatsApp pessoal não é recomendado (risco de bloqueio do número).

## 9. Decisões de negócio

Não há pontos em aberto.

**Já decididos (22/12/2026):** liberação só após pagamento; 30 dias gratuitos com cartão cadastrado; cobrança automática mensal no cartão, com carência e link/Pix/boleto se o cartão for recusado; pagamento após suspensão conta da data do pagamento; plano único de R$ 49,90/mês sem limite de usuários; avisos de 5 a 1 dia antes; carência de 5 dias com aviso da data de suspensão; suspensão automática; pagamento na carência conta do vencimento anterior; estorno suspende a licença; sem revendedores ou comissões; cobrança no sistema, por e-mail e WhatsApp; nota fiscal só na fase do CNPJ.

## 10. Fases sugeridas

| Fase | Entrega |
|---|---|
| 1 | Cadastro de clientes com cartão (via Mercado Pago), período gratuito de 30 dias, título e cobrança mensal no Mercado Pago, webhook e liberação automática após pagamento. |
| 2 | Avisos no sistema (D-5 a D+5), cobrança por e-mail e WhatsApp, suspensão e reativação automáticas. |
| 3 | Conciliação diária, painel financeiro, relatórios, estornos e disputas, auditoria completa. |
| 4 (pós-CNPJ) | Integração com Mercado Livre e emissão de nota fiscal. |

## 11. Critérios de aceite (fases 1 e 2)

- Cliente novo só inicia o período gratuito após cadastrar um cartão; recebe 30 dias gratuitos, sem título a receber.
- O título da mensalidade é de R$ 49,90, e o número de usuários do cliente não é limitado.
- Pagamento feito durante a carência estende a licença a partir do vencimento anterior.
- Um estorno (`refunded`) suspende a licença.
- No vencimento, a mensalidade é cobrada automaticamente no cartão de teste; aprovada, a licença renova sem entrar em carência.
- Com o cartão recusado, a licença entra em carência e os avisos trazem link/Pix/boleto.
- Pagamento feito com a licença suspensa reativa a licença por 30 dias a contar da data do pagamento.
- No D-5 do fim do período gratuito é gerado título PENDENTE e cobrança no Mercado Pago (ambiente de teste).
- De D-5 a D-1 o sistema mostra "expira em N dias" com o número correto, e e-mail e WhatsApp são enviados.
- No dia D a licença passa a EM CARÊNCIA e o aviso mostra a data de suspensão = D+5.
- Em D+5 sem pagamento a licença fica SUSPENSA e o cliente só vê a tela de pagamento.
- Pagar a cobrança de teste muda o título para PAGO e a licença para ATIVA, sem ação manual, em até 1 minuto, inclusive se estava suspensa; os avisos somem.
- Reenviar a mesma notificação não duplica a baixa.
- Uma notificação com assinatura inválida é rejeitada e registrada.
- O valor bruto, a taxa e o valor líquido aparecem corretamente no título.
