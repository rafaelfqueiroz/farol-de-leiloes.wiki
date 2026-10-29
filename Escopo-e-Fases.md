# Escopo e fases

## Dentro do escopo

- Imóveis da **Caixa Econômica Federal** em todas as modalidades: leilão SFI (1º e 2º), licitação aberta, venda online e venda direta online.
- As três personas: **buscador**, **assessor** e **investidor**, incluindo o investidor autoassessorado.
- Análise pré-arremate: perfil do investidor, Radar com encaixe, alertas, calculadora de viabilidade e análise documental e jurídica.
- Jornada de aquisição padrão: arremate, regularizar, desocupar, reformar e vender.
- Acompanhamento do investidor: etapas, prazos, mensagens, documentos, fotos, relatórios financeiros e carteira.
- Notificações por e-mail e, futuramente, WhatsApp.
- Aplicação **web responsiva**, para celular e computador.

## Fora do escopo

| Item | Observação |
|---|---|
| Outros bancos e leilões judiciais | Fonte única: Caixa. Pode ser reavaliado no futuro. |
| Compra para aluguel | Descartada como objetivo de compra. |
| Aplicativo nativo (iOS ou Android) | A experiência de app é feita pela web responsiva. |
| Dar lances ou pagar pela plataforma | Lances e pagamentos acontecem nos canais oficiais. |
| Papéis diferentes dentro da equipe do assessor | Todos os membros atuam com o papel de assessor. |
| Jornadas personalizadas por assessor | A jornada é padrão. Só é possível pular fases opcionais. |
| Perfil ou ficha do ocupante a partir do CPF | Vedado por privacidade (ver [Requisitos não funcionais](Requisitos-Não-Funcionais)). |
| Normativo da Caixa (critérios de aprovação no financiamento) | TBD: é informação interna da Caixa e precisa ser discutida antes. |

## Fases de entrega

> **Proposta para validação.** As fases abaixo agrupam os requisitos em entregas que fazem sentido sozinhas. Elas substituem as fases da apresentação original e ainda precisam ser confirmadas (ver [Questões em aberto](Questões-em-Aberto-e-Decisões)).

### F1. Encontrar e analisar
**Objetivo**: o assessor encontra imóveis no perfil dos clientes mais rápido, e o buscador encontra e avalia imóveis sozinho.
- Contas e as três personas, com vínculo entre assessor e cliente.
- Busca nos imóveis da Caixa, filtros salvos, favoritos, lembretes e busca em linguagem natural.
- Perfil do investidor, Radar diário com encaixe por perfil e alertas por e-mail (imóvel novo e mudança).
- Calculadora de viabilidade.
- Registro manual da análise jurídica pelo assessor.

### F2. Conduzir e acompanhar
**Objetivo**: o assessor conduz as compras na plataforma, e o investidor acompanha sem precisar perguntar.
- Jornada de aquisição completa, com fases opcionais, checklists, documentos, fotos e custos reais.
- Investidor autoassessorado (até 3 jornadas em andamento).
- Portal do investidor: etapa atual, prazos, mensagens a cada avanço, documentos e relatórios financeiros.
- Carteira consolidada, inclusive com mais de um assessor.
- Prazos médios por fase calculados a partir das jornadas da plataforma.

### F3. Automatizar e ampliar
**Objetivo**: reduzir o trabalho manual e ampliar os canais.
- Análise documental e jurídica por IA, a partir dos documentos do imóvel.
- Notificações por WhatsApp.
- Planos e limites comerciais (ver [Modelo de negócio](Modelo-de-Negócio)).
