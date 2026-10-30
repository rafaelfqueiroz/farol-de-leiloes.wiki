# Farol dos Leilões — Documento de Requisitos do Produto (PRD)

> **Do lance à chave na mão.** Uma plataforma que encontra o imóvel de leilão certo para cada objetivo e conduz a compra, passo a passo, até a venda ou a entrega das chaves.

Este wiki é a **fonte da verdade** sobre o produto Farol dos Leilões: o que ele é, para quem é, quais problemas resolve e como resolve. Ele reúne os requisitos funcionais e não funcionais e registra as decisões de produto já tomadas.

O PRD descreve o produto, não a implementação. Documentos técnicos (arquitetura, API, guia de desenvolvimento) ficam no repositório, em `docs/`, e são escritos em inglês.

O PRD é dividido em **especificações** (unidades de implementação, em inglês), listadas no [índice de specs](Specs). Cada spec tem uma issue no projeto [Auctions Manager V2](https://github.com/users/rafaelfqueiroz/projects/4), que acompanha a implementação. Em caso de divergência, o PRD prevalece.

## Status do documento

| Item | Valor |
|---|---|
| Versão | 0.2 (questões Q-01 a Q-08, Q-11 a Q-14, Q-19 e Q-20 respondidas) |
| Última atualização | 29/10/2026 |
| Responsável | Rafael Queiroz |
| Base | Decisões do responsável + apresentação "Plataforma Arremate Efetive" (Leilões Efetive) |
| Itens pendentes | Ver [Questões em aberto e decisões](Questões-em-Aberto-e-Decisões) |

## Como ler este documento

1. **[Visão geral](Visão-Geral)** — o que é o produto, em uma página.
2. **[Problema](Problema)** — por que ele existe.
3. **[Público-alvo](Público-Alvo)** — personas e o que cada uma pode fazer.
4. **[Solução](Solução)** — a jornada guiada e como cada problema é tratado.
5. **[Escopo e fases](Escopo-e-Fases)** — o que entra, o que fica de fora e em que ordem.
6. **[Requisitos funcionais](Requisitos-Funcionais)** — o detalhe de cada módulo.
7. **[Calculadora de viabilidade](Calculadora-de-Viabilidade)** — fórmulas e exemplo.
8. **[Requisitos não funcionais](Requisitos-Não-Funcionais)** — qualidade, segurança, privacidade e aspectos legais.
9. **[Modelo de negócio](Modelo-de-Negócio)** e **[Métricas de sucesso](Métricas-de-Sucesso)**.
10. **[Premissas, restrições e riscos](Premissas-Restrições-e-Riscos)**.
11. **[Questões em aberto e decisões](Questões-em-Aberto-e-Decisões)**.
12. **[Glossário](Glossário)** — termos do mundo dos leilões.

## Convenções

- **Identificadores**: requisitos funcionais usam `RF-<MÓDULO>-<NN>` e não funcionais usam `RNF-<NN>`. Os identificadores não mudam depois de publicados; um requisito removido fica marcado como *Removido*.
- **Fase**: `F1`, `F2` ou `F3`, conforme [Escopo e fases](Escopo-e-Fases).
- **TBD**: item ainda não decidido. Todo TBD aparece também em [Questões em aberto e decisões](Questões-em-Aberto-e-Decisões).
- **Termos em inglês** aparecem apenas quando não há equivalente usual em português.
