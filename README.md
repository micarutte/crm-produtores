# CRM de Produtores

Modelo de CRM B2B para gestão do relacionamento com **produtores de eventos** em uma ticketeira.

> Projeto real, em desenho junto com o time comercial de uma empresa de venda de ingressos. Este repositório documenta **o modelo** — estrutura de dados, funil e automações. Nenhum dado de cliente real é publicado aqui.

## O problema

Uma ticketeira tem três públicos, e eles não se parecem em nada.

O **cliente final** compra o ingresso: milhões de transações pequenas, decisão rápida, relacionamento curto.

O **produtor de eventos** publica e vende o evento na plataforma: poucas contas, ciclo longo, contrato negociado caso a caso, receita recorrente quando dá certo.

O **local** — teatro, casa de shows, arena — sedia o evento, tem capacidade própria e, muitas vezes, contrato de exclusividade com alguma ticketeira.

A maioria das ferramentas de CRM foi feita para o primeiro caso. Aplicá-las aos outros dois deixa de fora justamente o que decide o negócio:

- a **taxa negociada** com cada produtor não cabe em campo padrão
- o **modelo de repasse** muda de contrato para contrato
- não existe visão de **quanto cada conta já movimentou** ao longo do tempo
- o funil real não é o de vendas comum — é `Lead → Contrato → Ativo → Recompra`
- e nada representa o **local**, que pode bloquear a venda de um produtor já contratado

Sem isso, o time comercial trabalha por memória e planilha solta: ninguém sabe de cabeça quem é conta estratégica, qual follow-up venceu ou qual repasse está pendente.

## A solução

Um CRM específico para o lado B2B, com quatro entidades ligadas entre si.

### Modelo de dados

| Tabela | O que guarda |
|---|---|
| **Produtores** | a conta: funil, origem, segmento, porte, responsável, taxa, modelo de repasse, próxima ação |
| **Eventos** | cada evento: local, capacidade, ingressos vendidos, GMV, receita da plataforma, status do repasse, **origem da venda** |
| **Locais** | teatro, casa ou arena: capacidade, setorização, contrato e **exclusividade com concorrente** |
| **Interações** | histórico de ligações, reuniões, WhatsApp, e-mails e propostas |

`Eventos` se liga a **dois** lados — `Produtores` e `Locais`. É esse cruzamento que permite as perguntas mais úteis.

### Campos que só existem porque é ticketeira

- **Taxa (%)** e **modelo de repasse** — antecipado, pós-evento D+X ou por lote
- **GMV** e **receita da plataforma** por evento
- **Repasse ao produtor**, campo calculado: `GMV − receita da plataforma`
- **LTV do produtor**, agregação que soma o GMV de todos os eventos da conta
- **LTV do local**, a mesma soma pelo outro eixo
- **Origem da venda** por evento: exclusividade do local, escolha do produtor, indicação, prospecção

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
| GMV por origem da venda | gestão comercial — quanto é conquista e quanto é cativo |

A mesma base atende quatro áreas porque cada uma tem sua visão. Ninguém precisa de relatório exportado.

### Automações

- **Follow-up** — proposta enviada há 3 dias sem resposta gera lembrete
- **Novo produtor ativo** — contrato assinado notifica o time e move o status
- **Alerta de repasse** — evento encerrado com repasse pendente avisa o financeiro

Todas atacam o mesmo problema: coisa que depende de alguém lembrar, uma hora é esquecida.

## A descoberta que mudou o modelo

A primeira versão tinha três tabelas: produtores, eventos e interações. Ela partia de uma premissa errada — a de que a ticketeira tem dois públicos.

Tem três. E o terceiro, o local, não é cenário: **ele decide.** Quando um teatro tem exclusividade com uma ticketeira concorrente, o produtor fica impedido de vender por você naquele evento, mesmo tendo contrato de exclusividade assinado.

Sem uma entidade `Locais`, o CRM não consegue responder a uma pergunta comercial básica: *quais eventos da minha carteira eu posso de fato vender?*

### E aí apareceu a parte mais interessante

O caminho inverso também acontece, e é onde está o valor.

Quando **você** é a exclusiva de um teatro, todo produtor que quiser fazer evento ali passa por você — sem escolha. É tentador tratar essa conta como capturada. Ela não é: é uma **porta de entrada**. O produtor chega obrigado, é bem atendido, e depois escolhe você para os eventos dele em outras cidades, onde não existe exclusividade nenhuma.

Isso exigiu um campo novo: **origem da venda** por evento. Sem ele, os dois casos somam no mesmo GMV e a leitura do negócio fica errada nos dois sentidos.

- **Superestima o comercial** — um time que só fatura evento cativo não está vendendo, está operando. O número parece bom e não é.
- **Subestima o comercial** — converter um produtor cativo para fora da exclusividade é a coisa mais difícil de fazer, e hoje some no meio do total.

A métrica que nasce disso é o **percentual do GMV do produtor fora dos locais exclusivos**. Produtor com 100% do faturamento em local exclusivo é conta em risco: no dia em que aquela exclusividade acabar, ele vai embora e ninguém viu chegando. Produtor com metade fora escolheu ficar.

E o local deixa de ser cadastro para virar **canal de aquisição com desempenho mensurável**: quantos produtores entraram por ali e quantos foram levados para fora. Um local exclusivo com muitos eventos e nenhuma conversão está sendo subaproveitado — decisão de gestão que o modelo anterior não permitia enxergar.

## Tecnologias

- **Airtable** — base relacional, campos calculados, agregações e automações
- **CSV** — dados de exemplo para importação
- **Slack** e **Google Drive** — destino das automações

A escolha do Airtable foi deliberada: o time comercial precisa conseguir ajustar campo e visão sem depender de desenvolvedor. Ferramenta que só uma pessoa mexe vira gargalo.

## Status

- [x] Modelo de dados especificado — 3 tabelas
- [x] Tipos de campo, visões e automações definidos
- [x] Dados de exemplo em CSV
- [ ] Quarta tabela (Locais) e campo de origem da venda — em desenho com o time
- [ ] Base criada e em uso

## O que eu aprendi com isso

**Modelar dado é modelar o negócio.** Decidir que o funil termina em *Produtor ativo*, e não em *Contrato assinado*, mudou o que o time passa a acompanhar depois da assinatura.

**Campo calculado vale mais que campo preenchido.** O LTV do produtor ninguém digita — ele emerge dos eventos. Dado que depende de alguém lembrar de atualizar não é confiável.

**A ferramenta certa é a que o time usa.** Uma solução mais sofisticada que exigisse desenvolvedor para cada ajuste seria abandonada em três meses.

**O modelo errado esconde o trabalho.** Enquanto evento cativo e evento conquistado somavam no mesmo número, o esforço comercial de virar um produtor era invisível. Nem sempre o dado que falta é o que ninguém coletou — às vezes é o que ninguém separou.

---

Documentado por [Michela Rutte](https://github.com/micarutte) — Diretora Comercial, estudando IA aplicada a negócios.
