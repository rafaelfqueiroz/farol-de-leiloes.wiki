# Solução

## A jornada guiada

A plataforma organiza a compra em uma **análise pré-arremate**, que acontece antes da jornada, e em uma **jornada de aquisição** com cinco fases.

```
 ANÁLISE PRÉ-ARREMATE                         JORNADA DE AQUISIÇÃO
┌──────────────────────────────┐   ┌──────────┐  ┌─────────────┐  ┌───────────┐  ┌──────────┐  ┌────────┐
│ Perfil do investidor         │   │          │  │             │  │           │  │          │  │        │
│ Radar e filtragem por perfil │──▶│ Arremate │─▶│ Regularizar │─▶│ Desocupar │─▶│ Reformar │─▶│ Vender │─▶ Encerrada
│ Viabilidade e análise        │   │          │  │             │  │ (opcional)│  │(opcional)│  │(opcion.)│
└──────────────────────────────┘   └──────────┘  └─────────────┘  └───────────┘  └──────────┘  └────────┘
                                         │
                                         └── lance não vencedor ──▶ Jornada encerrada
```

### Análise pré-arremate
Acontece antes de a jornada começar. Envolve três atividades:
1. **Perfil do investidor**: o assessor registra o que o cliente procura: localização, tipo de imóvel, preço máximo, desconto mínimo, se aceita imóvel ocupado, objetivo (residencial ou investimento) e se precisa de financiamento.
2. **Radar**: todo dia, a plataforma cruza os imóveis da Caixa com cada perfil, calcula o encaixe e avisa sobre imóveis novos e mudanças relevantes.
3. **Viabilidade e análise**: a calculadora mostra se o lance compensa. A análise documental e jurídica aponta riscos do edital, da matrícula, dos débitos e de processos ligados ao imóvel.

O buscador faz a busca, a calculadora e a análise por IA por conta própria, sem perfil de investidor.

### Jornada de aquisição
Começa quando o assessor decide dar o lance em um imóvel para um cliente. É **um processo padrão, igual para todos**. O assessor pode pular **Desocupar**, **Reformar** e **Vender** quando não se aplicam, por exemplo:
- desocupar, se o imóvel está vazio;
- reformar, se o imóvel está em bom estado;
- vender, se a compra é para morar.

A ordem é fixa, com uma exceção: **Desocupar** pode correr em paralelo com **Regularizar**, porque a negociação com o ocupante costuma acontecer enquanto o registro está em andamento.

| Fase | O que acontece |
|---|---|
| **Arremate** | Lance e pagamento, com checklist. Se o lance não for vencedor, a jornada termina. |
| **Regularizar** | ITBI, escritura e registro, com prazos e alertas, até a matrícula estar no nome do comprador. |
| **Desocupar** | Negociação com o ocupante, saída amigável ou imissão na posse, e entrega das chaves. |
| **Reformar** | Checklist por etapa da obra, custo real e fotos. |
| **Vender** | Preço, anúncio, visitas, aprovação do financiamento do comprador na Caixa e extrato final com o lucro. |

Quem conduz também pode **cancelar** uma jornada em andamento, informando o motivo. A jornada cancelada é encerrada, fica somente leitura e não entra nas médias nem no portfólio.

Em cada fase, o investidor vê o tempo decorrido, recebe uma mensagem a cada avanço e encontra os documentos e fotos em um só lugar. Quando o assessor já tem 5 ou mais jornadas encerradas, o investidor também vê o prazo médio desse assessor para cada fase e se a fase está no prazo.

## Como cada problema é tratado

| Problema | Como a plataforma trata | Módulos |
|---|---|---|
| **P1. Encontrar é trabalhoso** | Busca com filtros úteis, atualizada todo dia, com favoritos, filtros salvos, lembretes e busca em linguagem natural (esta para membros de escritórios com o plano do assessor). | [Análise pré-arremate](RF-Análise-Pré-Arremate) |
| **P2. Pós-arremate incerto** | Jornada padrão com fases, prazos, checklists e mensagens que explicam cada etapa. A análise jurídica antes do lance reduz os riscos de morador, dívida e golpe. | [Jornada de aquisição](RF-Jornada-de-Aquisição), [Análise pré-arremate](RF-Análise-Pré-Arremate) |
| **P3. Assessoria sem ferramenta** | O assessor conduz todos os clientes em um só lugar. O investidor acompanha sozinho, o que reduz cobranças de posição. | [Jornada de aquisição](RF-Jornada-de-Aquisição), [Acompanhamento do investidor](RF-Acompanhamento-do-Investidor) |
| **P4. Ferramentas param na busca** | A plataforma cobre também regularização, desocupação, reforma e venda, com custos reais e resultado final. | [Jornada de aquisição](RF-Jornada-de-Aquisição), [Calculadora](Calculadora-de-Viabilidade) |
| **P5. Encontrar o ideal é caro** | O perfil parte da intenção de compra. O Radar filtra todo dia, calcula o encaixe e avisa só o que interessa, inclusive mudanças como "passou a aceitar financiamento". | [Análise pré-arremate](RF-Análise-Pré-Arremate), [Notificações](RF-Notificações) |
