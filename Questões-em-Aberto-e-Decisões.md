# Questões em aberto e decisões

## Questões em aberto

| ID | Questão | Onde aparece |
|---|---|---|
| Q-01 | As fases de entrega F1, F2 e F3 propostas estão corretas? | [Escopo e fases](Escopo-e-Fases) |
| Q-02 | Um escritório de assessoria terá vários logins (um por membro) ou um login compartilhado? | [Contas](RF-Contas-e-Planos) |
| Q-03 | O que o investidor continua vendo depois que o vínculo com o assessor termina? | [Contas](RF-Contas-e-Planos) |
| Q-04 | A busca pode ser usada sem conta, ou toda busca exige login? | [Análise pré-arremate](RF-Análise-Pré-Arremate) |
| Q-05 | Pesos e critérios da regra de encaixe do Radar. | [Análise pré-arremate](RF-Análise-Pré-Arremate#regra-de-encaixe-proposta) |
| Q-06 | **Desocupar** pode correr em paralelo com **Regularizar**? | [Jornada](RF-Jornada-de-Aquisição) |
| Q-07 | Qual prazo médio usar enquanto não houver jornadas suficientes na plataforma? | [Jornada](RF-Jornada-de-Aquisição) |
| Q-08 | Itens de checklist definitivos de cada fase (processo mapeado da Efetive). | [Jornada](RF-Jornada-de-Aquisição) |
| Q-09 | Validar as fórmulas da calculadora com a calculadora original da Efetive. | [Calculadora](Calculadora-de-Viabilidade) |
| Q-10 | Validar com um contador a regra do imposto sobre ganho de capital. | [Calculadora](Calculadora-de-Viabilidade) |
| Q-11 | Rentabilidade mensal: média simples ou taxa composta equivalente? | [Calculadora](Calculadora-de-Viabilidade) |
| Q-12 | Sistema de amortização do financiamento: SAC, Price ou ambos? | [Calculadora](Calculadora-de-Viabilidade) |
| Q-13 | Qual renda fixa serve de referência e com que frequência a taxa é atualizada? | [Acompanhamento do investidor](RF-Acompanhamento-do-Investidor) |
| Q-14 | Frequência dos alertas: um e-mail por evento ou resumo diário? | [Notificações](RF-Notificações) |
| Q-15 | Planos, preços e limites. | [Modelo de negócio](Modelo-de-Negócio) |
| Q-16 | Métricas de sucesso. | [Métricas de sucesso](Métricas-de-Sucesso) |
| Q-17 | Dossiê do imóvel com revisão humana: existe, como funciona e quem revisa. | [Análise pré-arremate](RF-Análise-Pré-Arremate) |
| Q-18 | Normativo da Caixa: se e como pode ser usado. | [Escopo e fases](Escopo-e-Fases) |
| Q-19 | Prazo de retenção de dados e documentos. | [Requisitos não funcionais](Requisitos-Não-Funcionais) |
| Q-20 | Metas de tempo de resposta. | [Requisitos não funcionais](Requisitos-Não-Funcionais) |
| Q-21 | Validação jurídica (LGPD) do tratamento de dados de terceiros. | [Requisitos não funcionais](Requisitos-Não-Funcionais) |

## Decisões

| ID | Data | Decisão |
|---|---|---|
| D-01 | 29/10/2026 | Farol dos Leilões e a proposta "Plataforma Arremate Efetive" são **um único produto**. |
| D-02 | 29/10/2026 | O PRD é escrito em português. Artefatos técnicos são escritos em inglês. |
| D-03 | 29/10/2026 | Três personas: **buscador**, **assessor** e **investidor**. |
| D-04 | 29/10/2026 | O buscador usa busca, viabilidade e análise. O assessor usa tudo isso e também conduz a jornada de aquisição. O investidor acompanha jornadas e relatórios. |
| D-05 | 29/10/2026 | O investidor compra com objetivo **residencial** ou de **investimento** (revenda). A compra para aluguel foi descartada. |
| D-06 | 29/10/2026 | O investidor tem login próprio e pode ter **mais de um assessor**. |
| D-07 | 29/10/2026 | O investidor pode conduzir a própria compra, atuando como seu próprio assessor, com no máximo **3 jornadas em andamento**. |
| D-08 | 29/10/2026 | O plano do assessor é limitado pela quantidade de jornadas em andamento. |
| D-09 | 29/10/2026 | O sistema não diferencia papéis dentro da equipe do assessor. |
| D-10 | 29/10/2026 | O perfil do investidor é criado pelo assessor. O buscador não tem perfil de investidor. Um buscador vira investidor, com a mesma conta, quando um assessor o cadastra como cliente. |
| D-11 | 29/10/2026 | Jornada padrão: **análise pré-arremate** (antes da jornada), seguida de **arremate, regularizar, desocupar, reformar e vender**. |
| D-12 | 29/10/2026 | O assessor pode pular **desocupar**, **reformar** e **vender**. |
| D-13 | 29/10/2026 | Se o lance não for vencedor, a jornada termina. |
| D-14 | 29/10/2026 | Só quem conduz a jornada altera etapas e envia documentos e fotos. |
| D-15 | 29/10/2026 | O perfil do investidor usa os campos da apresentação original mais **"precisa de financiamento"**. |
| D-16 | 29/10/2026 | O encaixe do Radar é calculado **por regras**. |
| D-17 | 29/10/2026 | Fonte de imóveis: **somente a Caixa**. |
| D-18 | 29/10/2026 | Aplicação **web responsiva**, sem aplicativo nativo. |
| D-19 | 29/10/2026 | Os prazos médios das fases são **calculados a partir das jornadas da plataforma**. |
| D-20 | 29/10/2026 | A análise jurídica é uma funcionalidade da plataforma, feita pela IA a partir dos documentos ou registrada manualmente pelo assessor. |
| D-21 | 29/10/2026 | Canais de notificação: e-mail e WhatsApp, com o WhatsApp desativado inicialmente. |
| D-22 | 29/10/2026 | O PRD descreve as fórmulas da calculadora. Enquanto a calculadora da Efetive não chega, usa-se uma proposta própria. |
| D-23 | 29/10/2026 | Metas: dados atualizados todo dia, disponibilidade de 99,5% ao mês e WCAG 2.1 AA. |
| D-24 | 29/10/2026 | Sem perfil de ocupantes pelo CPF. A IA aponta riscos e não dá parecer jurídico. |
| D-25 | 29/10/2026 | O PRD trata só do produto. Dados de mercado, projeções de receita e termos de parceria ficam de fora. |
