# Premissas, restrições e riscos

## Premissas

| ID | Premissa |
|---|---|
| PR-01 | A Caixa continua publicando a lista de imóveis à venda com frequência diária e em formato que pode ser lido automaticamente. |
| PR-02 | As páginas de detalhe dos imóveis na Caixa trazem as informações necessárias: fotos, descrição, datas, formas de pagamento, regras de despesas, matrícula e edital. |
| PR-03 | Lances e pagamentos continuam acontecendo nos canais oficiais da Caixa e dos leiloeiros. |
| PR-04 | A Efetive fornece os processos mapeados, a calculadora de viabilidade e os checklists que fundamentam a jornada padrão. |

## Restrições

| ID | Restrição |
|---|---|
| RE-01 | Fonte única de imóveis: Caixa Econômica Federal. |
| RE-02 | Aplicação web responsiva; sem aplicativo nativo. |
| RE-03 | Jornada padrão, sem personalização por assessor além de pular fases opcionais. |
| RE-04 | Tratamento de dados conforme a LGPD, sem perfil de terceiros pelo CPF. |
| RE-05 | O normativo da Caixa é informação interna do banco e não pode ser usado sem uma discussão prévia sobre como obtê-lo e usá-lo. |

## Riscos

| ID | Risco | Impacto | Mitigação |
|---|---|---|---|
| RI-01 | A Caixa muda o formato dos dados ou bloqueia a coleta. | Busca e Radar ficam desatualizados. | Acompanhar a atualização diária e avisar o administrador (RF-ADM-01, RF-ADM-02); taxa de requisições limitada e coleta que para quando a Caixa bloqueia (RNF-04); manter os dados do dia anterior (RNF-03). |
| RI-02 | Assessores novos na plataforma ainda não têm 5 jornadas encerradas. | O investidor não vê prazo médio nem o indicador "no prazo / atrasado". | Mostrar o tempo decorrido em cada fase e as mensagens de avanço (RF-JOR-11, RF-JOR-12). |
| RI-03 | Um usuário trata a análise da IA ou uma projeção como garantia. | Responsabilização da plataforma. | Avisos (RNF-25, RNF-26) e termos de uso. |
| RI-04 | O tratamento de dados de terceiros na análise jurídica não estar conforme a LGPD. | Sanções e perda de confiança. | Validação por advogado antes da F1 (RNF-23); sem perfil por CPF (RNF-20). |
| RI-05 | Assessores desconfiam de compartilhar dados de clientes, porque uma empresa ligada à plataforma também atua como assessora. | Baixa adesão de assessores. | Isolamento entre assessores (RNF-16 a RNF-19), declarado nos termos de uso; portfólio público só para o escritório que optar por publicá-lo (RF-POR-07). |
| RI-06 | Custos e regras do provedor de WhatsApp. | Atraso ou custo maior no canal. | Canal previsto para a F3, só para quem consentiu e tem telefone verificado (RF-NOT-02); acompanhar custos e regras do provedor antes do lançamento. |
