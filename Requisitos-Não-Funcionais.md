# Requisitos não funcionais

## Dados e atualização

| ID | Requisito |
|---|---|
| RNF-01 | Os imóveis da Caixa são atualizados **todo dia**, depois da publicação da lista pela Caixa. O Radar roda logo após a atualização. Em **fins de semana e feriados nacionais**, a ausência da lista significa "sem atualização" e não é falha; em **dias úteis**, é falha. |
| RNF-02 | A plataforma mostra a data e a hora da última atualização dos dados. |
| RNF-03 | Uma falha na atualização não apaga nem invalida os dados do dia anterior. |
| RNF-04 | A coleta de dados da Caixa respeita os termos de uso do site e evita sobrecarregá-lo, com taxa de requisições limitada. Não usa disfarce nem contorna proteção contra robôs: se a Caixa bloquear ou exigir verificação, a coleta para e tenta de novo mais tarde. |

## Disponibilidade e desempenho

| ID | Requisito |
|---|---|
| RNF-05 | Disponibilidade mínima de **99,5% ao mês**, sem contar manutenções programadas e avisadas com antecedência. |
| RNF-06 | Tempo de resposta, para 95% das requisições, em celular com rede 4G: **busca e páginas de imóvel em até 2 segundos**; **painéis e jornadas em até 3 segundos**. |

## Usabilidade e acessibilidade

| ID | Requisito |
|---|---|
| RNF-07 | Aplicação **web responsiva**, pensada primeiro para o celular. Todas as funcionalidades podem ser usadas em telas de celular e de computador. |
| RNF-08 | Conformidade com **WCAG 2.1 nível AA**. |
| RNF-09 | Interface em português do Brasil, valores em reais (R$) e datas no formato brasileiro. |
| RNF-10 | Datas de leilão, prazos e lembretes usam o horário de Brasília. |

## Segurança

| ID | Requisito |
|---|---|
| RNF-11 | Senhas armazenadas com algoritmo de hash próprio para senhas. Links de recuperação de senha e de confirmação de e-mail expiram e só podem ser usados uma vez. |
| RNF-12 | As permissões de cada persona e os limites de cada plano são verificados no servidor, não apenas na interface. |
| RNF-13 | Um usuário só pode alterar os campos do próprio perfil que lhe cabem. Não pode alterar o próprio papel, plano ou situação da assinatura. |
| RNF-14 | Documentos e fotos só podem ser acessados por quem conduz a jornada e pelo investidor da jornada. |
| RNF-15 | Alterações em jornadas, custos e aportes ficam registradas com data e autor. |

## Isolamento entre assessores

| ID | Requisito |
|---|---|
| RNF-16 | Cada assessor vê **apenas os próprios clientes**, perfis, jornadas, documentos e números. Nenhum assessor vê dados de clientes de outro assessor, mesmo quando o cliente é o mesmo. |
| RNF-17 | O isolamento vale também para empresas ligadas à operação da plataforma que atuem como assessoras: elas têm o mesmo acesso de qualquer outro assessor. |
| RNF-18 | O investidor vê todas as **suas** jornadas, de todos os assessores, e nada além disso. |
| RNF-19 | Todo acesso da administração da plataforma a dados de clientes fica registrado e só acontece para atender a um pedido de suporte (ver RF-ADM-06). |
| RNF-28 | O [portfólio público do assessor](RF-Portfólio-do-Assessor) mostra apenas **números agregados**. Nenhum dado permite identificar um cliente, um imóvel ou uma jornada específica. |
| RNF-29 | Um membro removido de um escritório perde imediatamente o acesso aos dados do escritório. |

## Privacidade (LGPD)

| ID | Requisito |
|---|---|
| RNF-20 | A plataforma **não cria ficha nem perfil** de ocupantes ou proprietários a partir do CPF. A consulta a processos se limita aos que estão ligados ao imóvel e à sua matrícula. |
| RNF-21 | Política de privacidade e termos de uso aceitos no cadastro, com indicação das finalidades de uso dos dados. O consentimento para receber WhatsApp é coletado **junto com os termos** (ver RF-NOT-02) e pedido uma única vez às contas anteriores ao canal. |
| RNF-22 | O titular pode pedir acesso, correção, portabilidade e exclusão dos seus dados. Os registros que citam o titular excluído seguem o RNF-30. |
| RNF-30 | Quando um investidor exclui a conta, ou um membro sai ou é removido de um escritório, o **nome** dele é trocado por "usuário removido" no histórico das jornadas e nos registros do escritório. Dentro de cada jornada, um **pseudônimo estável** por pessoa mantém distinguíveis as ações de uma mesma pessoa (RNF-15). As jornadas ficam pelo prazo de retenção (RNF-24). Perfis de um investidor excluído que não tenham jornada são apagados. **A confirmar com o advogado**, junto com o RNF-23. |
| RNF-23 | O tratamento de dados de terceiros (análise jurídica) deve ser validado por um advogado antes do lançamento da F1. **Ainda não foi feito.** |
| RNF-24 | Retenção: documentos de jornadas encerradas são mantidos por **5 anos** depois do encerramento, prazo em que a Receita Federal pode fiscalizar o imposto sobre ganho de capital. Os dados pessoais de contas encerradas são excluídos em até **30 dias**, salvo o que a lei obrigue a manter. **A confirmar com o advogado**, junto com o RNF-23. |

## Aspectos legais e responsabilidade

| ID | Requisito |
|---|---|
| RNF-25 | **A IA aponta riscos, não dá parecer jurídico.** Toda análise gerada pela IA mostra esse aviso. Os termos de uso descrevem o papel da IA, do assessor e da plataforma. |
| RNF-26 | Projeções e cenários da calculadora e do painel financeiro mostram que são **estimativas**, não promessa de resultado nem recomendação de investimento. |
| RNF-27 | A plataforma não executa lances nem pagamentos à Caixa e deixa isso claro ao usuário. |
