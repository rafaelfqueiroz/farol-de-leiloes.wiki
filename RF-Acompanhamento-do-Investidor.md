# Acompanhamento do investidor (`RF-INV`)

O investidor acompanha suas compras **sem precisar perguntar à equipe**. Ele vê as informações que o assessor registra, mas não as altera.

## Histórias de usuário

- Como **investidor**, quero saber em que fase está meu imóvel, se está no prazo e o que vem a seguir.
- Como **investidor**, quero receber uma mensagem a cada avanço explicando o que está acontecendo.
- Como **investidor**, quero ver comprovantes, matrícula e fotos da obra em um só lugar.
- Como **investidor**, quero ver meus números como em uma plataforma de investimentos: quanto aportei, quanto falta e quanto devo ganhar.
- Como **investidor**, quero ver todos os meus imóveis em uma só carteira, mesmo com assessores diferentes.

## Requisitos

### Jornada

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-INV-01 | Ver a lista das suas jornadas, de todos os assessores, com imóvel, assessor, fase atual (por exemplo, "fase 4 de 5") e situação do prazo. | I, AU | F2 |
| RF-INV-02 | Ver a linha do tempo da jornada: cada fase com estado, tempo real e, quando disponível (RF-JOR-11), prazo médio e previsão de conclusão. Fases puladas aparecem como tal. | I, AU | F2 |
| RF-INV-03 | Ver a fase atual em destaque, com os dias decorridos e, quando houver prazo médio, o dia corrente em relação ao previsto (por exemplo, "dia 18 de 45 previstos") e a data prevista de conclusão. | I, AU | F2 |
| RF-INV-04 | Ver as mensagens da jornada em ordem cronológica: uma a cada avanço de fase, explicando o que acontece na nova fase e o prazo previsto, e as observações do assessor. | I, AU | F2 |
| RF-INV-05 | Ver e baixar os documentos e fotos da jornada, organizados por fase. | I, AU | F2 |
| RF-INV-06 | Ver a análise jurídica que fundamentou a compra. | I, AU | F2 |

### Painel financeiro (objetivo investimento)

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-INV-07 | Ver o **lucro previsto** no cenário planejado, com a rentabilidade total e mensal. | I, AU | F2 |
| RF-INV-08 | Ver a **composição do capital**: arrematação, ITBI e registro, desocupação, reforma, honorários e débitos, e o total. | I, AU | F2 |
| RF-INV-09 | Ver quanto **já foi aportado** e quanto **falta aportar**, com o motivo (por exemplo, "falta R$ 18.000 da reforma"). | I, AU | F2 |
| RF-INV-10 | Ver os **três cenários de venda** (acelerado, planejado e estendido) com preço de venda, prazo, lucro e rentabilidade mensal. | I, AU | F2 |
| RF-INV-11 | Ver a rentabilidade mensal comparada com a do **CDI** no mesmo período (ver [Calculadora](Calculadora-de-Viabilidade)). | I, AU | F2 |
| RF-INV-12 | Os números se atualizam automaticamente conforme o assessor registra custos e aportes reais. | I, AU | F2 |

### Painel financeiro (objetivo residencial)

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-INV-13 | Ver o custo total de aquisição previsto e o real, a composição do capital, o já aportado e o que falta, sem cenários de venda. | I, AU | F2 |

### Carteira

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-INV-14 | Ver a **carteira** com todos os imóveis do investidor, de todos os assessores e das jornadas autoassessoradas. | I, AU | F2 |
| RF-INV-15 | Ver os totais da carteira: patrimônio em operação (aportado nas jornadas em andamento), lucro previsto, lucro já realizado e rentabilidade média mensal. O lucro e a rentabilidade realizados consideram só jornadas concluídas **com venda**; jornadas canceladas, de lance não vencedor e encerradas sem venda ficam de fora. | I, AU | F2 |
| RF-INV-16 | Ver uma tabela com cada imóvel: fase, andamento, situação do prazo, valor aportado, lucro previsto ou realizado e rentabilidade mensal. Jornadas **canceladas** aparecem com o resultado "cancelada" e o valor aportado, fora de todos os totais; jornadas de lance não vencedor não aparecem. | I, AU | F2 |

### Visão do assessor

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-INV-17 | O assessor vê os mesmos painéis que o cliente, para as jornadas que conduz. | A | F2 |
| RF-INV-18 | Depois que o vínculo com um assessor termina, por iniciativa de qualquer das partes, o investidor continua vendo, somente para leitura, as jornadas encerradas desse assessor (ver RF-CON-10). | I | F2 |
| RF-INV-19 | Uma jornada **cancelada** aparece na lista como encerrada com o resultado "cancelada", com o motivo informado por quem a conduziu, somente para leitura. Uma jornada **encerrada sem venda** mostra o extrato de custos, sem lucro realizado. | I, AU | F2 |
| RF-INV-20 | Se o plano do escritório estiver vencido além da carência (RF-CON-21), o investidor continua tendo acesso de leitura às suas jornadas. | I | F2 |
