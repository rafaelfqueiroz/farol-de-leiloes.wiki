# Notificações (`RF-NOT`)

## Canais

| Canal | Situação |
|---|---|
| **E-mail** | Ativo desde a F1. |
| **WhatsApp** | Entregue na F3, **sem chave de ativação**: o canal fica ligado assim que for lançado. Exige consentimento do usuário e telefone verificado. |
| Notificações na própria plataforma | Toda notificação também fica disponível dentro da plataforma. |

## Histórias de usuário

- Como **assessor**, quero ser avisado de oportunidades novas e de mudanças nos perfis dos meus clientes.
- Como **investidor**, quero ser avisado a cada avanço da minha jornada.
- Como qualquer usuário, quero escolher o que recebo e por qual canal.

## Requisitos

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-NOT-01 | Enviar notificações por e-mail. | Todas | F1 |
| RF-NOT-02 | Enviar notificações por WhatsApp a quem consentiu e tem telefone verificado. Não há chave de ativação: o canal fica ligado assim que for lançado. O consentimento é coletado **junto com os termos** no cadastro e pedido **uma única vez** às contas que já existiam antes do canal. O usuário continua escolhendo o canal por evento (RF-NOT-03). | Todas | F3 |
| RF-NOT-03 | Escolher, por tipo de evento, se quer receber e por qual canal. | Todas | F1 |
| RF-NOT-04 | Mostrar as notificações também dentro da plataforma, com indicação de não lidas. | Todas | F2 |
| RF-NOT-05 | Notificações de conta: confirmação de e-mail, recuperação de senha e convite de assessor. Essas não podem ser desligadas. | Todas | F1 |
| RF-NOT-06 | Alertas de imóveis (filtros salvos, Radar e mudanças em imóveis acompanhados) são enviados em **um resumo diário**, logo depois da atualização dos dados e do Radar. | Todas | F1 |
| RF-NOT-07 | Lembretes de datas e eventos da jornada são enviados **individualmente**, no momento em que acontecem. | Todas | F1 |

## Eventos

| Evento | Quem recebe | Envio | Fase |
|---|---|---|---|
| Imóveis novos que atendem a um filtro salvo com alerta | Dono do filtro | Resumo diário | F1 |
| Oportunidades novas no Radar para um perfil | Assessor (ou autoassessorado) | Resumo diário | F1 |
| Mudança relevante em imóvel acompanhado: passou a aceitar financiamento ou FGTS, preço caiu, mudou de modalidade ou fase, nova data, ficou indisponível | Assessor; dono de favorito ou de filtro com alerta | Resumo diário | F1 |
| Lembrete de data de um imóvel | Dono do lembrete | Individual | F1 |
| Avanço de fase da jornada, com explicação da nova fase e, quando houver, prazo previsto | Investidor | Individual | F2 |
| Fase atrasada (somente quando há prazo médio; ver RF-JOR-11) | Assessor e investidor | Individual | F2 |
| Novo documento ou foto na jornada | Investidor | Individual | F2 |
| Jornada encerrada (concluída, lance não vencedor ou cancelada), com extrato final quando houver | Investidor | Individual | F2 |
