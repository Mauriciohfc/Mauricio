# Andrômeda — Requisitos do Módulo Financeiro de Licenças

| Item | Valor |
|---|---|
| Sistema | Andrômeda |
| Módulo | Financeiro: licenças, contas a receber e integração com Mercado Pago |
| Status | Rascunho para validação |
| Data | 22/12/2026 |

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
- Renovações (licenças com vigência e cobrança recorrente).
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
| **Plano / Produto** | O tipo de licença vendida: preço, vigência (mensal, anual, vitalícia), nº de usuários. |
| **Licença** | A licença emitida para um cliente: chave, plano, vigência, situação (ativa, suspensa, expirada, cancelada). |
| **Título a receber** | O lançamento no contas a receber gerado pela licença: valor, vencimento, situação. |
| **Cobrança** | O pedido de pagamento criado no Mercado Pago (link, Pix ou boleto) ligado ao título. |
| **Pagamento** | O pagamento de fato, como informado pelo Mercado Pago: valor bruto, taxas, valor líquido, meio, data. |
| **Canal de venda** | Origem da venda: venda direta (site/WhatsApp/link), Mercado Livre, revenda etc. |

Relação: **Cliente 1—N Licenças**; **Licença 1—N Títulos** (um por período, na renovação); **Título 1—N Cobranças** (uma nova se a anterior expirar); **Cobrança 1—N Pagamentos** (tentativas, estornos).

## 4. Fluxo principal

```
 Emissão da licença
        │
        ▼
 Cria Título a Receber (status: PENDENTE)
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
 Atualiza Pagamento + Título (PAGO) + Licença (ATIVA)
        │
        ▼
 Notifica o cliente e a equipe; aparece no painel financeiro
```

**Decisão a validar:** a licença é liberada **só após o pagamento** (recomendado) ou é liberada na emissão e suspensa se não for paga até o vencimento?

## 5. Requisitos funcionais

### RF01 — Geração do título na emissão
Ao emitir uma licença, o sistema cria automaticamente o título a receber com cliente, plano, valor, vencimento e canal de venda. Nenhuma licença paga pode existir sem título.

### RF02 — Criação da cobrança no Mercado Pago
O sistema cria a cobrança no Mercado Pago e guarda o identificador retornado. O campo `external_reference` da cobrança deve conter o identificador do título no Andrômeda, para que todo pagamento volte ligado ao título certo.
Meios previstos: Pix, cartão de crédito (à vista e parcelado), boleto.

### RF03 — Envio da cobrança ao cliente
O link de pagamento ou o código Pix é enviado ao cliente por e-mail e/ou WhatsApp, e fica visível na tela da licença para reenvio.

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
| `refunded` | **Estornado** | Suspende ou cancela (regra a definir) |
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

### RF09 — Renovação e recorrência
Para licenças com vigência, o sistema gera o título do próximo período com antecedência configurável (ex.: 10 dias antes) e cria a nova cobrança. Avaliar uso de assinatura recorrente do Mercado Pago para cartão.

### RF10 — Inadimplência
- Lembretes automáticos antes e depois do vencimento (ex.: D-3, D0, D+3, D+7).
- Após prazo de tolerância configurável, a licença é suspensa automaticamente.
- Ao pagar, a licença é reativada automaticamente.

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
- Parâmetros do Andrômeda: prazo de vencimento, tolerância de inadimplência, calendário de lembretes, antecedência de renovação, meios de pagamento aceitos.

## 9. Pontos em aberto (para decisão)

1. A licença é liberada só após o pagamento, ou na emissão com suspensão se não pagar?
2. Quais planos e vigências existirão (mensal, anual, vitalícia)? Haverá parcelamento com ou sem juros para o cliente?
3. Em caso de estorno, a licença é suspensa ou cancelada?
4. Prazo de tolerância antes de suspender por inadimplência.
5. Canais de envio da cobrança: e-mail, WhatsApp ou ambos?
6. Haverá revendedores/comissões a controlar?
7. Emissão de nota fiscal: entra nesta fase ou na fase do CNPJ?

## 10. Fases sugeridas

| Fase | Entrega |
|---|---|
| 1 | Cadastro de clientes/planos, emissão de licença com título a receber, cobrança no Mercado Pago, webhook e baixa automática. |
| 2 | Conciliação diária, painel financeiro, relatórios, inadimplência e suspensão automática. |
| 3 | Renovação/recorrência, estornos e disputas, auditoria completa. |
| 4 (pós-CNPJ) | Integração com Mercado Livre e emissão de nota fiscal. |

## 11. Critérios de aceite (fase 1)

- Emitir uma licença gera título PENDENTE e cobrança no Mercado Pago (ambiente de teste).
- Pagar a cobrança de teste muda o título para PAGO e a licença para ATIVA, sem ação manual, em até 1 minuto.
- Reenviar a mesma notificação não duplica a baixa.
- Uma notificação com assinatura inválida é rejeitada e registrada.
- O valor bruto, a taxa e o valor líquido aparecem corretamente no título.
