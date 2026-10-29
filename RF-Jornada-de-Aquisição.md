# Jornada de aquisição (`RF-JOR`)

A jornada conduz a compra de um imóvel para um investidor, do lance até a venda ou a entrega das chaves. É conduzida pelo **assessor**, ou pelo próprio investidor quando ele é autoassessorado. **Só quem conduz** altera a jornada e envia documentos e fotos.

## Fases

| # | Fase | Opcional | Conclusão da fase |
|---|---|---|---|
| 1 | **Arremate** | Não | Lance vencedor e pagamento concluído. Se o lance não for vencedor, a jornada termina. |
| 2 | **Regularizar** | Não | Matrícula registrada no nome do comprador. |
| 3 | **Desocupar** | Sim | Imóvel desocupado e chaves entregues. |
| 4 | **Reformar** | Sim | Obra concluída. |
| 5 | **Vender** | Sim | Venda concluída e valor recebido. |

Depois da última fase aplicável, a jornada fica **encerrada**.

### Ordem das fases

As fases seguem a ordem da tabela, com **uma exceção**: **Desocupar** pode começar assim que o **Arremate** termina e correr **em paralelo** com **Regularizar**. **Reformar** só começa quando Regularizar e Desocupar (se não tiver sido pulada) terminarem.

### Checklist padrão

Os itens abaixo são o **checklist padrão** de cada fase. Serão revistos quando o processo mapeado pela Efetive for recebido.

| Fase | Itens do checklist |
|---|---|
| Arremate | Checklist do lance; pagamento ou assinatura do financiamento; comprovantes. |
| Regularizar | ITBI pago; escritura; registro em cartório; matrícula no nome do comprador. |
| Desocupar | Contato com o ocupante; negociação; acordo de saída amigável ou imissão na posse; entrega das chaves. |
| Reformar | Etapas da obra (por exemplo, fachada e cobertura, elétrica, hidráulica, pintura); equipe; custo real por etapa; fotos. |
| Vender | Preço de venda; anúncio; visitas; aprovação do financiamento do comprador na Caixa; recebimento; extrato final. |

## Histórias de usuário

- Como **assessor**, quero iniciar a jornada de um cliente a partir de uma oportunidade do Radar, com a simulação de viabilidade já anexada.
- Como **assessor**, quero pular as fases que não se aplicam àquele imóvel.
- Como **assessor**, quero ver todas as jornadas dos meus clientes e saber quais estão atrasadas.
- Como **assessor**, quero só atualizar a fase e deixar a plataforma avisar o cliente.
- Como **assessor**, quero registrar os custos reais para que a projeção do cliente se atualize sozinha.

## Requisitos

### Início e estrutura

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-JOR-01 | Iniciar uma jornada para um cliente, a partir de uma oportunidade do Radar ou de qualquer imóvel da busca. | A, AU | F2 |
| RF-JOR-02 | Ao iniciar, anexar uma simulação da calculadora de viabilidade, que passa a ser o **plano** da jornada (custos e cenários previstos). | A, AU | F2 |
| RF-JOR-03 | A jornada segue sempre as fases padrão, na ordem padrão, permitindo que Desocupar corra em paralelo com Regularizar (ver [Ordem das fases](#ordem-das-fases)). | A, AU | F2 |
| RF-JOR-04 | Marcar **Desocupar**, **Reformar** ou **Vender** como **pulada**, com uma justificativa opcional. A decisão é de quem conduz a jornada e pode ser desfeita enquanto a fase não começou. | A, AU | F2 |
| RF-JOR-05 | Respeitar o limite de jornadas em andamento: 3 para o investidor autoassessorado; para o assessor, o limite do plano. | A, AU | F2 |

### Andamento

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-JOR-06 | Cada fase tem um estado: pendente, em andamento, concluída ou pulada. | A, AU | F2 |
| RF-JOR-07 | Registrar a data de início e de conclusão de cada fase. | A, AU | F2 |
| RF-JOR-08 | Marcar e desmarcar os itens do checklist de cada fase. | A, AU | F2 |
| RF-JOR-09 | Concluir a fase atual e avançar para a próxima, com uma observação opcional para o investidor. | A, AU | F2 |
| RF-JOR-10 | No **Arremate**, registrar o resultado do lance. Se o lance não for vencedor, a jornada é encerrada com o resultado "lance não vencedor". | A, AU | F2 |
| RF-JOR-11 | O **prazo médio** de cada fase é calculado a partir das jornadas **encerradas de quem conduz** (o escritório do assessor ou o investidor autoassessorado). Ele só é exibido depois que quem conduz tiver **5 ou mais jornadas encerradas**. Antes disso, nenhum prazo médio é exibido. | A, AU, I | F2 |
| RF-JOR-12 | Quando houver prazo médio, indicar se a fase está **no prazo** ou **atrasada** (tempo decorrido maior que o prazo médio) e mostrar a previsão de conclusão. Sem prazo médio, mostrar apenas o tempo decorrido. | A, AU, I | F2 |
| RF-JOR-13 | Manter o histórico de todas as alterações da jornada, com data e autor. | A, AU | F2 |

### Documentos, fotos e custos

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-JOR-14 | Anexar documentos e fotos a uma fase, com categoria (comprovante, guia, contrato, matrícula, foto da obra, outros) e descrição. | A, AU | F2 |
| RF-JOR-15 | Registrar **custos reais** por categoria (arrematação, comissão do leiloeiro, ITBI, escritura e registro, débitos, desocupação, reforma, honorários, manutenção), com data, valor e comprovante opcional. | A, AU | F2 |
| RF-JOR-16 | Registrar os **aportes** do investidor (valor e data). | A, AU | F2 |
| RF-JOR-17 | Recalcular as projeções da jornada substituindo os valores previstos pelos reais à medida que são registrados (ver [Calculadora](Calculadora-de-Viabilidade)). | A, AU, I | F2 |

### Encerramento

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-JOR-18 | Na fase **Vender**, registrar o preço e a data da venda e os custos de venda. | A, AU | F2 |
| RF-JOR-19 | Ao encerrar uma jornada de investimento, gerar o **extrato final**: total aportado, custos por categoria, valor de venda, lucro realizado, rentabilidade total e mensal. | A, AU, I | F2 |
| RF-JOR-20 | Ao encerrar uma jornada residencial, gerar o resumo com o custo total de aquisição e a data de entrega das chaves. | A, AU, I | F2 |

### Painel do assessor

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-JOR-21 | Ver todas as jornadas em andamento com cliente, imóvel, fase atual, situação do prazo e próxima ação. | A, AU | F2 |
| RF-JOR-22 | Filtrar as jornadas por cliente, fase e situação do prazo (no prazo ou atrasada). | A | F2 |

Os prazos médios do assessor também alimentam o [Portfólio do assessor](RF-Portfólio-do-Assessor).
