# Portfólio do assessor (`RF-POR`)

> **Ideia em detalhamento (F3).** O portfólio mostra publicamente o histórico de cada assessor na plataforma, para que um buscador possa escolher e contratar um assessor. O conteúdo do portfólio está decidido, e a publicação é opcional para o escritório. A forma de contratação ainda não foi definida.

## Histórias de usuário

- Como **buscador**, quero comparar assessores pelo histórico real deles na plataforma, para escolher quem vai conduzir minha compra.
- Como **assessor**, quero que meu histórico na plataforma mostre a qualidade do meu trabalho e me traga clientes.
- Como **investidor**, quero avaliar o assessor depois que minha jornada terminar.

## Requisitos

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-POR-01 | Cada escritório de assessoria pode ter uma página pública de portfólio, publicada somente se o escritório optar (RF-POR-07). | A, B | F3 |
| RF-POR-02 | O portfólio mostra o **prazo médio por fase** do escritório, calculado como no RF-JOR-11 e exibido somente depois de **5 ou mais jornadas encerradas**, no sentido do RF-JOR-11. | B | F3 |
| RF-POR-03 | O portfólio mostra a **quantidade de jornadas encerradas** na plataforma, no sentido do RF-JOR-11: jornadas de lance não vencedor e canceladas não entram. | B | F3 |
| RF-POR-04 | O portfólio mostra a **rentabilidade média realizada** das jornadas de investimento encerradas **com venda**, ao mês (taxa composta), agregada de forma que nenhum cliente possa ser identificado (RNF-28). | B | F3 |
| RF-POR-05 | Depois que uma jornada é **concluída** (não vale para jornadas canceladas nem de lance não vencedor), o investidor pode **avaliar o assessor** com uma nota e um comentário. O portfólio mostra a nota média e os comentários. | I, B | F3 |
| RF-POR-06 | O buscador pode **contratar** um assessor a partir do portfólio: TBD. | B, A | TBD |
| RF-POR-07 | O portfólio é **opcional** para o escritório (opt-in): a página só fica pública depois que o escritório decide publicá-la, e ele pode despublicá-la quando quiser. | A | F3 |

## Pendências

- Como o buscador contrata o assessor a partir do portfólio.
- Regras das avaliações: escala da nota, moderação de comentários e direito de resposta do assessor.
- Quantidade mínima de jornadas de investimento encerradas para exibir a rentabilidade média sem identificar clientes.
