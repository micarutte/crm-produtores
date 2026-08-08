# CRM de Produtores

Modelo de CRM B2B para gestão do relacionamento com **produtores de eventos** em uma ticketeira.

> Projeto real, desenhado a partir da operação comercial de uma empresa de venda de ingressos. Este repositório documenta **o modelo** — estrutura de dados, funil e automações. Nenhum dado de cliente real é publicado aqui.

## O problema

Uma ticketeira tem dois públicos, e eles não se parecem em nada.

De um lado está o **cliente final**, que compra o ingresso: milhões de transações pequenas, decisão rápida, relacionamento curto.

Do outro está o **produtor de eventos**, que publica e vende o evento na plataforma: poucas contas, ciclo longo, contrato negociado caso a caso, e receita recorrente quando dá certo.

A maioria das ferramentas de CRM foi feita para o primeiro caso. Aplicá-las ao segundo deixa de fora justamente o que decide o negócio:

- a **taxa negociada** com cada produtor não cabe em campo padrão
- o **modelo de repasse** muda de contrato para contrato
- não existe visão de **quanto cada produtor já movimentou** ao longo do tempo
- o funil real não é o de vendas comum — é `Lead → Contrato → Ativo → Recompra`

Sem isso, o time comercial trabalha por memória e planilha solta: ninguém sabe de cabeça quem é conta estratégica, qual follow-up venceu ou qual repasse está pendente.

## A solução

Um CRM específico para o lado B2B, com três entidades ligadas entre si.

### Modelo de dados

| Tabela | O que guarda |
|---|---|
| **Produtores** | a conta: funil, origem, segmento, porte, responsável, taxa, modelo de repasse, próxima ação |
| **Eventos** | cada evento do produtor: capacidade, ingressos vendidos, GMV, receita da plataforma, status do repasse |
| **Interações** | histórico de ligações, reuniões, WhatsApp, e-mails e propostas |

`Eventos` e `Interações` se ligam a `Produtores` por relacionamento — é isso que permite ver a conta inteira a partir de um registro só.

### Campos que só existem porque é ticketeira

- **Taxa (%)** e **modelo de repasse** — antecipado, pós-evento D+X ou por lote
- **GMV** e **receita da plataforma** por evento
- **Repasse ao produtor**, campo calculado: `GMV − receita da plataforma`
- **LTV do produtor**, agregação que soma o GMV de todos os eventos da conta

O LTV é o campo que mais muda decisão. Ele transforma uma lista de contas em uma ordem de prioridade.

### O funil

`Lead → Contato feito → Negociação → Proposta enviada → Contrato assinado → Produtor ativo`

Com duas saídas: `Inativo` e `Perdido`.

O funil termina em **Produtor ativo**, não em contrato assinado. Em ticketeira o contrato é o começo do relacionamento, não o fim — a receita vem dos eventos que vierem depois.

### Visões

| Visão | Para quem |
|---|---|
| Kanban por status no funil | time comercial — o pipeline visual |
| Calendário por data da próxima ação | quem não pode deixar follow-up cair |
| Grid filtrado por produtor ativo | a carteira atual |
| Agrupado por responsável | gestão — carga de cada pessoa |
| Eventos com repasse pendente | financeiro |
| Calendário de eventos | operação |

A mesma base atende quatro áreas porque cada uma tem sua visão. Ninguém precisa de relatório exportado.

### Automações

- **Follow-up** — proposta enviada há 3 dias sem resposta gera lembrete
- **Novo produtor ativo** — contrato assinado notifica o time e move o status
- **Alerta de repasse** — evento encerrado com repasse pendente avisa o financeiro

Todas atacam o mesmo problema: coisa que depende de alguém lembrar, uma hora é esquecida.

## Tecnologias

- **Airtable** — base relacional, campos calculados, agregações e automações
- **CSV** — dados de exemplo para importação
- **Slack** e **Google Drive** — destino das automações

A escolha do Airtable foi deliberada: o time comercial precisa conseguir ajustar campo e visão sem depender de desenvolvedor. Ferramenta que só uma pessoa mexe vira gargalo.

## Status

- [x] Modelo de dados especificado
- [x] Tipos de campo, visões e automações definidos
- [x] Dados de exemplo em CSV
- [ ] Base criada e em uso

## O que eu aprendi com isso

**Modelar dado é modelar o negócio.** Decidir que o funil termina em *Produtor ativo*, e não em *Contrato assinado*, mudou o que o time passa a acompanhar depois da assinatura.

**Campo calculado vale mais que campo preenchido.** O LTV do produtor ninguém digita — ele emerge dos eventos. Dado que depende de alguém lembrar de atualizar não é confiável.

**A ferramenta certa é a que o time usa.** Uma solução mais sofisticada que exigisse desenvolvedor para cada ajuste seria abandonada em três meses.

---

Documentado por [Michela Rutte](https://github.com/micarutte) — Diretora Comercial, estudando IA aplicada a negócios.
