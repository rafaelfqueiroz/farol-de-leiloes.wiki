# Contas, papéis e planos (`RF-CON`)

## Histórias de usuário

- Como **buscador**, quero criar uma conta com e-mail ou Google para salvar buscas e favoritos.
- Como **visitante**, quero buscar imóveis antes de criar uma conta.
- Como **assessor**, quero que cada pessoa da minha equipe tenha o próprio login, para saber quem fez cada alteração.
- Como **assessor**, quero cadastrar meus clientes para conduzir as compras deles e dar a eles acesso ao acompanhamento.
- Como **investidor**, quero entrar com meu próprio login e ver todos os meus imóveis, mesmo os conduzidos por assessores diferentes.
- Como **investidor**, quero conduzir minha própria compra sem assessor.
- Como **investidor**, quero poder encerrar o vínculo com um assessor, mantendo o acesso às jornadas encerradas.

## Requisitos

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-CON-01 | Criar conta com e-mail e senha, com confirmação do e-mail. | Todas | F1 |
| RF-CON-02 | Entrar com conta Google. | Todas | F1 |
| RF-CON-03 | Recuperar a senha por e-mail. | Todas | F1 |
| RF-CON-04 | Editar dados do perfil: nome e telefone. O e-mail é somente leitura: é a identidade única de acesso e não pode ser alterado (D-63). | Todas | F1 |
| RF-CON-05 | Toda conta nova começa como **buscador**. | B | F1 |
| RF-CON-06 | Uma conta passa a ter acesso de **assessor** ao contratar um plano de assessor. | A | F1 |
| RF-CON-07 | O assessor cadastra um cliente pelo e-mail e a plataforma envia um **convite**. O vínculo só passa a valer quando o cliente **aceita**: quem já tem conta aceita ao entrar e passa a ter acesso de **investidor**; quem não tem conta cria a conta ao aceitar. Até o aceite, não há vínculo. | A, I | F1 |
| RF-CON-08 | Um investidor pode estar vinculado a **mais de um assessor**. Cada assessor vê apenas as jornadas que conduz para aquele investidor. | A, I | F1 |
| RF-CON-09 | O assessor vê a lista dos seus clientes, com os perfis de investimento e as jornadas de cada um. | A | F1 |
| RF-CON-10 | **Qualquer das partes**, o assessor (escritório) ou o investidor, pode encerrar o vínculo, com os mesmos efeitos. As jornadas **em andamento** ficam com o escritório e o investidor deixa de vê-las. O investidor mantém acesso **somente leitura** às jornadas **encerradas**, com documentos e extrato final. | A, I | F2 |
| RF-CON-11 | Um investidor ou buscador pode se tornar **investidor autoassessorado** e conduzir as próprias jornadas, com no máximo **3 jornadas em andamento**. Ele só pode **deixar** esse modo se não tiver nenhuma jornada em andamento como condutor; as jornadas encerradas continuam visíveis, somente leitura. Depois, a conta pode ser cliente de um escritório ou voltar a ser autoassessorada. | AU | F2 |
| RF-CON-12 | O sistema não diferencia papéis dentro da equipe do assessor. Todos os membros atuam como assessor. | A | F1 |
| RF-CON-13 | O limite de jornadas em andamento do assessor é definido pelo plano. Ao atingir o limite, ele não pode iniciar novas jornadas até que alguma termine ou o plano mude. | A | F1 |
| RF-CON-14 | Contratar, mudar e cancelar planos pela plataforma, com pagamento recorrente. Se a **primeira** assinatura for cancelada em até **7 dias** da contratação, o valor é reembolsado por inteiro (direito de arrependimento, CDC art. 49). Depois disso, o cancelamento vale ao fim do período pago, sem reembolso parcial. Política a confirmar com o advogado (Q-21). | Todas | F1 |
| RF-CON-15 | Aplicar cupom de desconto na contratação. O cupom desconta **apenas a primeira cobrança**, e cada assinante pode usar um mesmo cupom **uma vez**. | Todas | F3 |
| RF-CON-16 | O acesso a funcionalidades pagas é garantido no servidor, não apenas escondido na interface. | Todas | F1 |
| RF-CON-17 | O assessor atua por meio de um **escritório**, que é dono dos clientes, perfis e jornadas. Um profissional autônomo é um escritório com um membro. | A | F1 |
| RF-CON-18 | O escritório pode ter **vários membros**, cada um com **login próprio** e o mesmo papel de assessor. O plano e os limites são do escritório. | A | F1 |
| RF-CON-19 | Um membro do escritório pode convidar e remover outros membros. Um membro removido perde acesso aos dados do escritório. | A | F1 |
| RF-CON-20 | Visitantes **sem conta** podem buscar imóveis com filtros e ver as páginas dos imóveis. A matrícula, os favoritos, os filtros salvos, alertas, lembretes e a calculadora exigem conta (ver RF-BUS-12, D-65). A busca em linguagem natural exige ser membro de um escritório com o plano do assessor em vigor ou na carência: visitantes e contas sem escritório a veem bloqueada, com convite (D-64, RF-CON-22). | Visitante | F1 |
| RF-CON-21 | Quando o plano do escritório vence (falha de pagamento ou cancelamento que chega ao fim do período pago), tudo continua funcionando por **10 dias de carência**. Depois, o escritório fica **somente leitura**: não inicia jornadas nem altera jornadas, perfis, clientes ou documentos, até pagar de novo. Os investidores continuam lendo suas jornadas. Nada é apagado. | A, I | F1 |
| RF-CON-22 | A **busca em linguagem natural** (RF-BUS-05) é recurso do **plano do assessor, contratado pelo escritório**: seus membros a usam enquanto o plano está em vigor ou na carência após um atraso; com o escritório somente leitura ela fica bloqueada. Visitantes, buscadores (contas Free), investidores autoassessorados e investidores vinculados que não são membros a veem bloqueada, com convite; a capacidade de administrador não concede acesso (D-64). O acesso é garantido no servidor (RF-CON-16). Limites por conta e por janela de tempo e tamanho máximo da descrição: ver BR-006-11 (SPEC-006). Preços e demais limites dos planos seguem em aberto (Q-15). | Todas | F1 |

## Pendências

- Planos, preços e limites: TBD (ver [Modelo de negócio](Modelo-de-Negócio)).
