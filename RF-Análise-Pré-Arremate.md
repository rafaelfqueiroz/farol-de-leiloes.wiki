# Análise pré-arremate

A análise pré-arremate acontece **antes** da jornada de aquisição. Ela reúne a busca de imóveis, o perfil do investidor, o Radar, a análise documental e jurídica e a [calculadora de viabilidade](Calculadora-de-Viabilidade).

---

## Busca de imóveis (`RF-BUS`)

### Histórias de usuário
- Como **buscador**, quero filtrar os imóveis da Caixa pelo que procuro para não precisar varrer o site do banco.
- Como **membro de um escritório com o plano do assessor em vigor**, quero descrever o que procuro em linguagem natural e ver os filtros preenchidos.
- Como **buscador**, quero salvar uma busca e ser avisado quando surgirem imóveis novos que a atendam.
- Como **buscador**, quero ser lembrado das datas de um leilão que me interessa.

### Requisitos

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-BUS-01 | Buscar imóveis **disponíveis** da Caixa, com dados atualizados todo dia. | Todas | F1 |
| RF-BUS-02 | Filtrar por estado, cidade, bairro, tipo de imóvel, modalidade de venda, faixa de preço, desconto mínimo sobre a avaliação, formas de pagamento aceitas (recursos próprios, FGTS, financiamento) e situação de ocupação. O imóvel com ocupação **desconhecida** passa no filtro de ocupação e aparece com o rótulo "ocupação não informada". | Todas | F1 |
| RF-BUS-03 | Não mostrar como ativos os imóveis cuja data de venda já passou ou que deixaram de estar disponíveis. | Todas | F1 |
| RF-BUS-04 | Ordenar resultados por preço, desconto e data do leilão. | Todas | F1 |
| RF-BUS-05 | Descrever a busca em linguagem natural, por exemplo "casa em Natal até 200 mil que aceite financiamento", e ver os filtros preenchidos para revisar antes de buscar. Exige ser **membro de um escritório com o plano do assessor em vigor** (ou ainda na carência após um atraso), garantido no servidor; com o escritório somente leitura o recurso fica bloqueado. Visitantes, buscadores (contas Free), investidores autoassessorados e investidores vinculados que não são membros o veem bloqueado, com convite (visitante: criar conta ou entrar); a capacidade de administrador não concede acesso (D-64). | Membro de escritório com plano do assessor | F1 |
| RF-BUS-06 | Ver a página do imóvel com fotos, descrição, endereço, valor de avaliação, preço mínimo, desconto, modalidade, fases e datas, formas de pagamento, regras de despesas (quem paga IPTU e condomínio, conforme o edital) e acesso à matrícula e ao edital. | Todas | F1 |
| RF-BUS-07 | Favoritar imóveis e ver a lista de favoritos. | Todas | F1 |
| RF-BUS-08 | Salvar uma combinação de filtros com um nome e reaplicá-la depois. | Todas | F1 |
| RF-BUS-09 | Ativar alertas em um filtro salvo para ser avisado de imóveis novos e mudanças (ver [Notificações](RF-Notificações)). | Todas | F1 |
| RF-BUS-10 | Criar lembretes para datas de um imóvel, como abertura de proposta ou data do leilão, escolhendo a antecedência. | Todas | F1 |
| RF-BUS-11 | Enviar um imóvel da busca direto para a calculadora de viabilidade, com os dados do imóvel já preenchidos. | Todas | F1 |
| RF-BUS-12 | A busca (RF-BUS-01 a RF-BUS-04 e RF-BUS-06) e as páginas dos imóveis são **públicas**, sem login. A **busca em linguagem natural (RF-BUS-05) não é pública**: exige ser membro de um escritório com o plano do assessor em vigor ou na carência (D-64, RF-CON-22). Abrir a **matrícula** exige conta com login, de qualquer plano (D-65). Favoritos, filtros salvos, alertas, lembretes, calculadora e a leitura da análise por IA exigem conta; ao tentar usá-los, o visitante é convidado a entrar ou criar conta. | Visitante, todas | F1 |

---

## Perfil do investidor (`RF-PER`)

O perfil descreve a **intenção de compra** de um cliente. É criado pelo assessor (ou pelo próprio investidor autoassessorado) e usado pelo Radar.

### Histórias de usuário
- Como **assessor**, quero registrar o que cada cliente procura para receber só imóveis que façam sentido para ele.
- Como **assessor**, quero ter mais de um perfil para o mesmo cliente quando ele procura coisas diferentes.

### Requisitos

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-PER-01 | Criar um perfil de investimento para um cliente com: localizações (cidades e, opcionalmente, bairros), tipos de imóvel, preço máximo, desconto mínimo sobre a avaliação, se aceita imóvel ocupado, **objetivo** (residencial ou investimento) e **se precisa de financiamento**. | A, AU | F1 |
| RF-PER-02 | Um cliente pode ter mais de um perfil. | A, AU | F1 |
| RF-PER-03 | Ativar ou pausar um perfil sem apagá-lo. | A, AU | F1 |
| RF-PER-04 | O investidor vê os perfis que o assessor criou para ele, mas não os altera. | I | F2 |

---

## Radar e encaixe (`RF-RAD`)

O Radar cruza **todo dia** os imóveis da Caixa com cada perfil ativo e calcula o **encaixe**: o quanto o imóvel atende ao perfil.

### Histórias de usuário
- Como **assessor**, quero receber todo dia os imóveis novos que se encaixam em cada cliente, para não perder oportunidades.
- Como **assessor**, quero ser avisado quando um imóvel muda de um jeito que o torna interessante, por exemplo quando passa a aceitar financiamento.

### Requisitos

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-RAD-01 | Todo dia, depois da atualização dos dados da Caixa, comparar os imóveis disponíveis com cada perfil ativo. | A, AU | F1 |
| RF-RAD-02 | Calcular o **encaixe** de cada imóvel com o perfil, de 0% a 100%, por **regras** (sem modelo de aprendizado de máquina). | A, AU | F1 |
| RF-RAD-03 | Mostrar, por perfil, a lista de oportunidades ordenada por encaixe, separando **novos hoje** e **mudaram**. | A, AU | F1 |
| RF-RAD-04 | Detectar mudanças relevantes em imóveis já vistos: passou a aceitar financiamento ou FGTS, preço caiu, mudou de modalidade ou de fase (por exemplo, do 1º para o 2º leilão, ou para venda direta), nova data, ficou indisponível. | A, AU | F1 |
| RF-RAD-05 | Avisar o assessor sobre oportunidades novas e mudanças (ver [Notificações](RF-Notificações)). | A, AU | F1 |
| RF-RAD-06 | Descartar um imóvel de um perfil para que ele não volte a aparecer, a menos que mude de forma relevante. | A, AU | F1 |
| RF-RAD-07 | De uma oportunidade, abrir com um toque a calculadora de viabilidade e a análise do imóvel. | A, AU | F1 |
| RF-RAD-08 | Iniciar uma jornada de aquisição a partir de uma oportunidade, para um cliente. | A, AU | F2 |

### Regra de encaixe

1. **Critérios eliminatórios**: o imóvel fica de fora se não atender a qualquer um destes:
   - localização fora das cidades do perfil;
   - preço acima do preço máximo;
   - perfil não aceita imóvel ocupado e o imóvel está ocupado (se a ocupação for **desconhecida**, o imóvel passa e aparece com o rótulo "ocupação não informada");
   - perfil precisa de financiamento e o imóvel não aceita financiamento.
2. **Critérios de pontuação**: o encaixe é a média ponderada dos critérios atendidos:

| Critério | Pontuação do critério (0 a 1) | Peso |
|---|---|---|
| Desconto | 1 se o desconto for maior ou igual ao mínimo do perfil; senão, desconto ÷ desconto mínimo | 40% |
| Tipo de imóvel | 1 se o tipo estiver no perfil; senão, 0 | 30% |
| Bairro | 1 se o bairro estiver no perfil ou se o perfil não definir bairros; senão, 0 | 20% |
| Folga no preço | 1 − (preço ÷ preço máximo), limitado entre 0 e 1 | 10% |

`Encaixe = Σ(peso × pontuação) ÷ Σ(pesos)`

---

## Análise documental e jurídica (`RF-ANA`)

A análise aponta riscos do imóvel antes do lance: no edital, na matrícula, nos débitos e em processos judiciais que possam comprometer a compra, por exemplo um processo envolvendo o proprietário ou o ocupante que afete o imóvel. Ela pode ser feita **pela IA**, a partir dos documentos do imóvel, ou **registrada manualmente pelo assessor**.

### Histórias de usuário
- Como **buscador**, quero saber se um imóvel tem riscos antes de dar um lance.
- Como **assessor**, quero registrar o parecer jurídico do imóvel e ter esse parecer junto da oportunidade e da jornada.
- Como **investidor**, quero ver o parecer que fundamentou a compra.

### Requisitos

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-ANA-01 | O assessor registra a análise de um imóvel com: conclusão (favorável, favorável com ressalvas, desfavorável), lista de riscos encontrados, observações e anexos. | A, AU | F1 |
| RF-ANA-02 | A análise registrada fica associada ao imóvel e, se houver jornada, aparece para o investidor. | A, I | F2 |
| RF-ANA-03 | A IA lê os documentos do imóvel (edital e matrícula) e aponta riscos: ocupação, débitos e quem os paga, ônus e restrições na matrícula, processos judiciais que afetem o imóvel e divergências de área ou endereço. Cada risco indica o trecho do documento de origem. Ler a análise da IA exige **conta**; o visitante vê apenas que existe uma análise para o imóvel. | Todas | F3 |
| RF-ANA-04 | O assessor pode revisar, corrigir e completar a análise da IA antes de registrá-la como sua. | A, AU | F3 |
| RF-ANA-05 | Toda análise feita pela IA mostra, de forma visível, que aponta riscos e **não é parecer jurídico**. | Todas | F3 |
| RF-ANA-06 | A análise se limita a informações ligadas ao imóvel e à matrícula. Não cria ficha nem perfil do ocupante ou do proprietário a partir do CPF (ver [Requisitos não funcionais](Requisitos-Não-Funcionais)). | Todas | F1 |
| RF-ANA-07 | Dossiê do imóvel com revisão humana: TBD. | — | TBD |
| RF-ANA-08 | Verificação do imóvel contra o normativo da Caixa (aprovação para financiamento): TBD. | — | TBD |
