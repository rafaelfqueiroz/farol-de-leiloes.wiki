# Suporte e administração (`RF-SUP`, `RF-ADM`)

## Suporte

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-SUP-01 | Página de perguntas frequentes sobre a plataforma e sobre leilões da Caixa. | Todas | F1 |
| RF-SUP-02 | Formulário de contato com o suporte, com assunto e mensagem. O usuário recebe confirmação por e-mail. | Todas | F1 |

## Administração da plataforma

O administrador é a equipe que opera a plataforma. Ele não é uma persona de cliente.

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-ADM-01 | Acompanhar a atualização diária dos imóveis da Caixa: data, quantidade de imóveis novos, alterados e indisponíveis, e falhas. | Adm | F1 |
| RF-ADM-02 | Ser avisado quando a atualização diária falhar em **dia útil**. A ausência da lista em fim de semana ou feriado nacional não é falha e não gera aviso (ver RNF-01). | Adm | F1 |
| RF-ADM-03 | Consultar e desativar contas de usuário. | Adm | F1 |
| RF-ADM-04 | Criar, editar e desativar cupons de desconto, com percentual ou valor, validade e limite de usos. | Adm | F3 |
| RF-ADM-05 | Definir os valores padrão dos parâmetros da calculadora (ver RF-CAL-12). | Adm | F1 |
| RF-ADM-06 | O administrador não vê jornadas, documentos nem dados financeiros de clientes, salvo para atender a um pedido de suporte do próprio usuário. Esse acesso fica registrado (ver [Requisitos não funcionais](Requisitos-Não-Funcionais)). | Adm | F2 |
