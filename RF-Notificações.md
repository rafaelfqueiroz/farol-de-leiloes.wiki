# Notificações (`RF-NOT`)

## Canais

| Canal | Situação |
|---|---|
| **E-mail** | Ativo desde a F1. |
| **WhatsApp** | Previsto, mas **desativado inicialmente**. Será ativado na F3. |
| Notificações na própria plataforma | Toda notificação também fica disponível dentro da plataforma. |

## Histórias de usuário

- Como **assessor**, quero ser avisado de oportunidades novas e de mudanças nos perfis dos meus clientes.
- Como **investidor**, quero ser avisado a cada avanço da minha jornada.
- Como qualquer usuário, quero escolher o que recebo e por qual canal.

## Requisitos

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-NOT-01 | Enviar notificações por e-mail. | Todas | F1 |
| RF-NOT-02 | Enviar notificações por WhatsApp, com o canal desligado por padrão até sua ativação. | Todas | F3 |
| RF-NOT-03 | Escolher, por tipo de evento, se quer receber e por qual canal. | Todas | F1 |
| RF-NOT-04 | Mostrar as notificações também dentro da plataforma, com indicação de não lidas. | Todas | F2 |
| RF-NOT-05 | Notificações de conta: confirmação de e-mail, recuperação de senha e convite de assessor. Essas não podem ser desligadas. | Todas | F1 |

## Eventos

| Evento | Quem recebe | Fase |
|---|---|---|
| Imóveis novos que atendem a um filtro salvo com alerta | Dono do filtro | F1 |
| Oportunidades novas no Radar para um perfil | Assessor (ou autoassessorado) | F1 |
| Mudança relevante em imóvel acompanhado: passou a aceitar financiamento ou FGTS, preço caiu, mudou de modalidade ou fase, nova data, ficou indisponível | Assessor; dono de favorito ou de filtro com alerta | F1 |
| Lembrete de data de um imóvel | Dono do lembrete | F1 |
| Avanço de fase da jornada, com explicação da nova fase e prazo previsto | Investidor | F2 |
| Fase atrasada | Assessor e investidor | F2 |
| Novo documento ou foto na jornada | Investidor | F2 |
| Jornada encerrada, com extrato final | Investidor | F2 |

## Pendências

- Frequência dos alertas do Radar e dos filtros salvos: um e-mail por evento ou um resumo diário.
