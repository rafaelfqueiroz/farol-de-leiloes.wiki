# Questões em aberto e decisões

## Questões em aberto

| ID | Questão | Onde aparece |
|---|---|---|
| Q-09 | Validar as fórmulas da calculadora com a calculadora original da Efetive. | [Calculadora](Calculadora-de-Viabilidade) |
| Q-10 | Validar com um contador a regra do imposto sobre ganho de capital. | [Calculadora](Calculadora-de-Viabilidade) |
| Q-15 | Planos, preços e limites. | [Modelo de negócio](Modelo-de-Negócio) |
| Q-16 | Métricas de sucesso. | [Métricas de sucesso](Métricas-de-Sucesso) |
| Q-17 | Dossiê do imóvel com revisão humana: existe, como funciona e quem revisa. | [Análise pré-arremate](RF-Análise-Pré-Arremate) |
| Q-18 | Normativo da Caixa: se e como pode ser usado. | [Escopo e fases](Escopo-e-Fases) |
| Q-21 | Validação jurídica (LGPD) do tratamento de dados de terceiros e do prazo de retenção. | [Requisitos não funcionais](Requisitos-Não-Funcionais) |
| Q-22 | Como o buscador contrata um assessor a partir do portfólio. | [Portfólio do assessor](RF-Portfólio-do-Assessor) |
| Q-23 | Aparecer no portfólio é opcional para o assessor? | [Portfólio do assessor](RF-Portfólio-do-Assessor) |
| Q-24 | Regras das avaliações de assessores: escala, moderação e direito de resposta. | [Portfólio do assessor](RF-Portfólio-do-Assessor) |
| Q-25 | Quantidade mínima de jornadas de investimento encerradas para exibir a rentabilidade média do assessor sem identificar clientes. | [Portfólio do assessor](RF-Portfólio-do-Assessor) |

## Questões respondidas

| ID | Questão | Decisão |
|---|---|---|
| Q-01 | As fases de entrega estão corretas? | D-26 |
| Q-02 | Um escritório terá vários logins ou um compartilhado? | D-27 |
| Q-03 | O que o investidor vê depois que o vínculo termina? | D-28 |
| Q-04 | A busca exige login? | D-29 |
| Q-05 | Pesos e critérios do encaixe. | D-30 |
| Q-06 | Desocupar pode correr em paralelo com Regularizar? | D-31 |
| Q-07 | Prazo médio sem histórico suficiente. | D-32 |
| Q-08 | Itens de checklist de cada fase. | D-33 |
| Q-11 | Rentabilidade mensal: simples ou composta? | D-34 |
| Q-12 | Sistema de amortização. | D-35 |
| Q-13 | Renda fixa de referência. | D-36 |
| Q-14 | Frequência dos alertas. | D-37 |
| Q-19 | Retenção de dados e documentos. | D-38 |
| Q-20 | Metas de tempo de resposta. | D-39 |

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
| D-19 | 29/10/2026 | ~~Os prazos médios das fases são calculados a partir das jornadas da plataforma.~~ Substituída pela D-32. |
| D-20 | 29/10/2026 | A análise jurídica é uma funcionalidade da plataforma, feita pela IA a partir dos documentos ou registrada manualmente pelo assessor. |
| D-21 | 29/10/2026 | Canais de notificação: e-mail e WhatsApp, com o WhatsApp desativado inicialmente. |
| D-22 | 29/10/2026 | O PRD descreve as fórmulas da calculadora. Enquanto a calculadora da Efetive não chega, usa-se uma proposta própria. |
| D-23 | 29/10/2026 | Metas: dados atualizados todo dia, disponibilidade de 99,5% ao mês e WCAG 2.1 AA. |
| D-24 | 29/10/2026 | Sem perfil de ocupantes pelo CPF. A IA aponta riscos e não dá parecer jurídico. |
| D-25 | 29/10/2026 | O PRD trata só do produto. Dados de mercado, projeções de receita e termos de parceria ficam de fora. |
| D-26 | 29/10/2026 | Fases de entrega aprovadas: F1 encontrar e analisar; F2 conduzir e acompanhar; F3 automatizar e ampliar. Os **planos pagos** entram na **F1**. |
| D-27 | 29/10/2026 | O assessor atua por meio de um **escritório** com vários membros, cada um com **login próprio** e o mesmo papel. |
| D-28 | 29/10/2026 | Depois que o vínculo termina, o investidor mantém acesso **somente leitura** às jornadas **encerradas**. As jornadas em andamento ficam com o assessor. |
| D-29 | 29/10/2026 | Busca e páginas de imóveis são **públicas**. Favoritos, filtros salvos, alertas, lembretes e calculadora exigem conta. |
| D-30 | 29/10/2026 | Encaixe: critérios eliminatórios mais pesos de **40% desconto, 30% tipo, 20% bairro e 10% folga no preço**. |
| D-31 | 29/10/2026 | **Desocupar** pode correr em paralelo com **Regularizar**. Reformar espera as duas. |
| D-32 | 29/10/2026 | O prazo médio é calculado **por assessor** (escritório) e só é exibido depois de **5 jornadas encerradas**. Antes disso, nenhum prazo médio é mostrado. O prazo médio também alimenta o **portfólio do assessor**. |
| D-33 | 29/10/2026 | Os itens de referência viram o **checklist padrão** de cada fase, até a chegada do processo mapeado da Efetive. |
| D-34 | 29/10/2026 | Rentabilidade mensal: **taxa composta** como valor principal e média simples ao lado. |
| D-35 | 29/10/2026 | Financiamento: **somente SAC**. |
| D-36 | 29/10/2026 | Referência de renda fixa: **CDI**, na taxa mensal equivalente, atualizada todo mês. |
| D-37 | 29/10/2026 | Alertas de imóveis em **resumo diário**. Lembretes e eventos da jornada são enviados **individualmente**. |
| D-38 | 29/10/2026 | Retenção: documentos por **5 anos** depois do encerramento da jornada; dados pessoais de contas encerradas excluídos em até **30 dias**, salvo obrigação legal. A confirmar com o advogado. |
| D-39 | 29/10/2026 | Tempo de resposta (95% das requisições, 4G): busca e páginas de imóvel até **2 s**; painéis e jornadas até **3 s**. |
| D-40 | 29/10/2026 | **Portfólio público do assessor** na F3, com prazo médio por fase, jornadas encerradas, rentabilidade média realizada e avaliações dos investidores. A forma de contratação ainda está em aberto. |
