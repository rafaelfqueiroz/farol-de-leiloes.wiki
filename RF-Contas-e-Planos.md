# Contas, papéis e planos (`RF-CON`)

## Histórias de usuário

- Como **buscador**, quero criar uma conta com e-mail ou Google para salvar buscas e favoritos.
- Como **assessor**, quero cadastrar meus clientes para conduzir as compras deles e dar a eles acesso ao acompanhamento.
- Como **investidor**, quero entrar com meu próprio login e ver todos os meus imóveis, mesmo os conduzidos por assessores diferentes.
- Como **investidor**, quero conduzir minha própria compra sem assessor.

## Requisitos

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-CON-01 | Criar conta com e-mail e senha, com confirmação do e-mail. | Todas | F1 |
| RF-CON-02 | Entrar com conta Google. | Todas | F1 |
| RF-CON-03 | Recuperar a senha por e-mail. | Todas | F1 |
| RF-CON-04 | Editar dados do perfil: nome, e-mail e telefone. | Todas | F1 |
| RF-CON-05 | Toda conta nova começa como **buscador**. | B | F1 |
| RF-CON-06 | Uma conta passa a ter acesso de **assessor** ao contratar um plano de assessor. | A | F1 |
| RF-CON-07 | O assessor cadastra um cliente pelo e-mail. Se já houver conta com esse e-mail, ela é vinculada ao assessor e passa a ter acesso de **investidor**. Se não houver, a pessoa recebe um convite para criar a conta. | A, I | F1 |
| RF-CON-08 | Um investidor pode estar vinculado a **mais de um assessor**. Cada assessor vê apenas as jornadas que conduz para aquele investidor. | A, I | F1 |
| RF-CON-09 | O assessor vê a lista dos seus clientes, com os perfis de investimento e as jornadas de cada um. | A | F1 |
| RF-CON-10 | O assessor pode encerrar o vínculo com um cliente. O cliente perde acesso às jornadas **em andamento** desse assessor. O acesso a jornadas encerradas é TBD. | A | F2 |
| RF-CON-11 | Um investidor ou buscador pode se tornar **investidor autoassessorado** e conduzir as próprias jornadas, com no máximo **3 jornadas em andamento**. | AU | F2 |
| RF-CON-12 | O sistema não diferencia papéis dentro da equipe do assessor. Todos os membros atuam como assessor. | A | F1 |
| RF-CON-13 | O limite de jornadas em andamento do assessor é definido pelo plano. Ao atingir o limite, ele não pode iniciar novas jornadas até que alguma termine ou o plano mude. | A | F3 |
| RF-CON-14 | Contratar, mudar e cancelar planos pela plataforma, com pagamento recorrente. | Todas | F3 |
| RF-CON-15 | Aplicar cupom de desconto na contratação. | Todas | F3 |
| RF-CON-16 | O acesso a funcionalidades pagas é garantido no servidor, não apenas escondido na interface. | Todas | F1 |

## Pendências

- Se um escritório terá **vários logins** (um por membro da equipe) ou um único login compartilhado.
- O que o investidor continua vendo depois que o vínculo com o assessor termina.
- Planos, preços e limites: TBD (ver [Modelo de negócio](Modelo-de-Negócio)).
