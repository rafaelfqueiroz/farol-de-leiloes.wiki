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
| Q-21 | Validação jurídica (LGPD) do tratamento de dados de terceiros, do prazo de retenção, da anonimização de registros (D-53) e da política de reembolso (D-48). | [Requisitos não funcionais](Requisitos-Não-Funcionais) |
| Q-22 | Como o buscador contrata um assessor a partir do portfólio. | [Portfólio do assessor](RF-Portfólio-do-Assessor) |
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
| Q-23 | Aparecer no portfólio é opcional para o assessor? | D-57 |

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
| D-21 | 29/10/2026 | Canais de notificação: e-mail e WhatsApp, com o WhatsApp desativado inicialmente. (parcialmente substituída pela D-55) |
| D-22 | 29/10/2026 | O PRD descreve as fórmulas da calculadora. Enquanto a calculadora da Efetive não chega, usa-se uma proposta própria. |
| D-23 | 29/10/2026 | Metas: dados atualizados todo dia, disponibilidade de 99,5% ao mês e WCAG 2.1 AA. |
| D-24 | 29/10/2026 | Sem perfil de ocupantes pelo CPF. A IA aponta riscos e não dá parecer jurídico. |
| D-25 | 29/10/2026 | O PRD trata só do produto. Dados de mercado, projeções de receita e termos de parceria ficam de fora. |
| D-26 | 29/10/2026 | Fases de entrega aprovadas: F1 encontrar e analisar; F2 conduzir e acompanhar; F3 automatizar e ampliar. Os **planos pagos** entram na **F1**. |
| D-27 | 29/10/2026 | O assessor atua por meio de um **escritório** com vários membros, cada um com **login próprio** e o mesmo papel. |
| D-28 | 29/10/2026 | Depois que o vínculo termina, o investidor mantém acesso **somente leitura** às jornadas **encerradas**. As jornadas em andamento ficam com o assessor. |
| D-29 | 29/10/2026 | Busca e páginas de imóveis são **públicas**. Favoritos, filtros salvos, alertas, lembretes e calculadora exigem conta. Restringida pela D-64 (busca em linguagem natural) e pela D-65 (matrícula). |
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
| D-41 | 30/10/2026 | Quem conduz pode **cancelar** uma jornada em andamento, com **motivo obrigatório**. Ela fecha com o resultado "cancelada", libera a vaga do limite (do plano ou das 3 do autoassessorado) e fica somente leitura. Não entra nas médias, no mínimo de 5 jornadas, nos números realizados da carteira nem no portfólio. O investidor é avisado. |
| D-42 | 30/10/2026 | Cada categoria de custo fica **aberta** até quem conduz marcá-la como **quitada**. Aberta, a projeção usa o maior valor entre o real e o previsto; quitada, usa só o real. Isso substitui a leitura literal da fórmula 25 ("o primeiro valor real substitui o previsto") e bate com o exemplo do RF-INV-09. |
| D-43 | 30/10/2026 | Pular **Vender** numa jornada de investimento é permitido. A jornada fecha como "**encerrada sem venda**", com extrato de custos e sem lucro realizado, e fica fora dos números de retorno realizado (carteira e portfólio). |
| D-44 | 30/10/2026 | Se **Desocupar** foi pulada, quem conduz informa a data de entrega das chaves ao encerrar a jornada residencial. |
| D-45 | 30/10/2026 | Cadastrar um cliente pelo e-mail envia um **convite**; o vínculo só vale quando o investidor **aceita**. **Qualquer das partes** (assessor/escritório ou investidor) pode encerrar o vínculo, com os mesmos efeitos: jornadas em andamento ficam com o escritório e o investidor deixa de vê-las; jornadas encerradas continuam visíveis, somente leitura (D-28). |
| D-46 | 30/10/2026 | Sair do modo autoassessorado só é permitido **sem jornada em andamento** como condutor. As jornadas encerradas continuam visíveis, somente leitura. Depois, a conta pode ser cliente de um escritório ou voltar a ser autoassessorada. |
| D-47 | 30/10/2026 | Plano vencido (falha de pagamento ou cancelamento que chega ao fim do período pago): tudo continua por **10 dias de carência**. Depois, o escritório fica **somente leitura** (sem novas jornadas nem alterações em jornadas, perfis, clientes ou documentos) até pagar de novo. Os investidores continuam lendo suas jornadas. Nada é apagado. |
| D-48 | 30/10/2026 | Reembolso integral se a **primeira** assinatura for cancelada em até **7 dias** da contratação (direito de arrependimento, CDC art. 49). Depois, o cancelamento vale ao fim do período pago, sem reembolso parcial. A confirmar com o advogado (Q-21). |
| D-49 | 30/10/2026 | Em **fins de semana e feriados nacionais**, lista da Caixa ausente significa "sem atualização": não é falha, não alerta o administrador e não gera resumo. Em **dias úteis**, é falha e alerta o administrador. |
| D-50 | 30/10/2026 | A coleta da Caixa não usa disfarce nem contorna proteção contra robôs, limita a taxa de requisições e, se a Caixa bloquear ou exigir verificação, para e tenta de novo mais tarde. O contorno que existe hoje no código deve ser removido (RNF-04). |
| D-51 | 30/10/2026 | Ocupação desconhecida **passa** no filtro de ocupação da busca e no critério do Radar, com o rótulo "ocupação não informada". Outros atributos desconhecidos seguem a regra de cada spec. |
| D-52 | 30/10/2026 | Jornadas de lance não vencedor e jornadas canceladas (D-41) **não contam** como encerradas para os prazos médios, o mínimo de 5 jornadas e o portfólio. |
| D-53 | 30/10/2026 | Quando o investidor exclui a conta, ou um membro sai ou é removido do escritório, o **nome** é trocado por "usuário removido" no histórico das jornadas e nos registros do escritório, com um pseudônimo estável por pessoa dentro da jornada (RNF-15). As jornadas ficam pelo prazo de retenção (D-38). Perfis de um investidor excluído que não tenham jornada são apagados. A confirmar com o advogado (Q-21). |
| D-54 | 30/10/2026 | Ler a análise por IA exige **conta**; o visitante vê apenas que existe uma análise. |
| D-55 | 30/10/2026 | WhatsApp: **sem chave de ativação**; o canal fica ligado assim que for lançado. O consentimento é coletado **junto com os termos** no cadastro e pedido **uma vez** às contas anteriores ao canal. Continua a escolha de canal por evento (RF-NOT-03) e é preciso telefone verificado. Substitui a parte "desativado inicialmente" da D-21. |
| D-56 | 30/10/2026 | Cupom desconta **só a primeira cobrança**, e cada assinante usa um mesmo cupom **uma vez**. |
| D-57 | 30/10/2026 | Portfólio do assessor é **opcional (opt-in)**: a página só fica pública depois que o escritório decide publicá-la, e ele pode despublicá-la quando quiser. Responde a Q-23. |
| D-58 | 30/10/2026 | Os 19 valores introduzidos pelas specs (ver [índice de specs](Specs)) estão **aprovados** como escritos. Os que as specs marcam como configuração continuam configuráveis. |
| D-59 | 30/10/2026 | Uma jornada pode ser **cancelada a qualquer momento**, inclusive depois de um lance vencedor. O cancelamento **não pode ser desfeito**. |
| D-60 | 30/10/2026 | Jornada cancelada **não gera extrato final**. O investidor continua vendo os custos registrados até o cancelamento. |
| D-61 | 30/10/2026 | Na carteira, jornadas canceladas aparecem como linha "cancelada" com o valor aportado, **fora de todos os totais**. Jornadas de lance não vencedor não aparecem. |
| D-62 | 30/10/2026 | Só jornadas **concluídas** podem ser avaliadas no portfólio. Jornadas canceladas e de lance não vencedor não recebem avaliação. |
| D-63 | 15/11/2026 | O **e-mail da conta não pode ser alterado** por ninguém (conta com senha ou Google): é a identidade única de acesso. O perfil edita só **nome e telefone**; o e-mail aparece somente leitura. Altera RF-CON-04 e a SPEC-001 (BR-001-25/26, DL-001-04). Dados já guardados de CPF, data de nascimento, sexo e endereço **ficam sem uso até a SPEC-010**; o perfil deixa de mostrá-los e coletá-los. O consentimento de WhatsApp fica para a SPEC-010. |
| D-64 | 01/12/2026 | A **busca em linguagem natural não é pública**: só **membros de um escritório com o plano do assessor em vigor** (ou ainda no período de carência após um atraso) a usam. Quando o escritório vira somente leitura (fim da carência), o recurso fica bloqueado. Visitantes, buscadores (contas Free), investidores autoassessorados e investidores vinculados a um escritório que não são membros o veem bloqueado, com convite (visitantes: criar conta ou entrar). A capacidade de administrador não concede acesso. Limites: por conta e por janela de tempo, e tamanho máximo configurável da descrição (padrão 500 caracteres) (BR-006-11). Motivo: cada interpretação é uma chamada de IA paga, e não se quer custo com quem não paga. A busca comum com filtros e as páginas dos imóveis continuam públicas. O acesso é garantido no servidor (issue #220, PR #221). Restringe a D-29 (que continua valendo para o resto) e altera RF-BUS-05, RF-BUS-12, RF-CON-20 e RF-CON-22. (redação corrigida em 01/12/2026: não há planos Standard/Premium individuais desde o SPEC-012) |
| D-65 | 01/12/2026 | A **matrícula** do imóvel pode ser aberta por **qualquer conta com login, de qualquer plano**; o visitante recebe o convite para criar conta. Antes, só administradores abriam. O edital continua aberto na página do imóvel. Altera RF-BUS-12 e a SPEC-005. |
