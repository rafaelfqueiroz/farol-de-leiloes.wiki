# Calculadora de viabilidade (`RF-CAL`)

A calculadora responde: **vale a pena dar esse lance?** Para quem investe, mostra o lucro e a rentabilidade em três cenários de venda. Para quem vai morar, mostra o custo total e quanto se economiza em relação ao mercado. Ela funciona com pagamento à vista ou financiado.

> **Validação pendente.** As fórmulas abaixo foram escritas para este PRD, porque a calculadora original da Efetive ainda não foi recebida. Elas reproduzem os números da apresentação original (ver [Exemplo](#exemplo)). Ainda devem ser conferidas com a calculadora da Efetive e, na parte tributária, com um contador. Todas as taxas são **parâmetros** com valor padrão e podem ser alteradas em cada simulação.

## Histórias de usuário

- Como **buscador**, quero saber, antes do lance, se o imóvel compensa para o meu objetivo.
- Como **assessor**, quero comparar cenários de venda e mostrar ao cliente o retorno esperado.
- Como **investidor**, quero que a projeção use os custos reais à medida que a compra avança.

## Requisitos

| ID | Requisito | Persona | Fase |
|---|---|---|---|
| RF-CAL-01 | Simular um imóvel a partir da busca ou do Radar, com valor de avaliação, preço e modalidade já preenchidos. | Todas | F1 |
| RF-CAL-02 | Simular também um imóvel informado manualmente. | Todas | F1 |
| RF-CAL-03 | Escolher o objetivo: **investimento** (revenda) ou **residencial**. | Todas | F1 |
| RF-CAL-04 | Escolher a forma de pagamento: **à vista** ou **financiado**. | Todas | F1 |
| RF-CAL-05 | Calcular os resultados conforme as [fórmulas](#fórmulas) e mostrá-los à medida que as entradas mudam. | Todas | F1 |
| RF-CAL-06 | No objetivo investimento, calcular **três cenários de venda**: acelerado, planejado e estendido, cada um com preço e prazo próprios. | Todas | F1 |
| RF-CAL-07 | Mostrar os resultados antes e depois do imposto sobre ganho de capital. | Todas | F1 |
| RF-CAL-08 | Comparar a rentabilidade mensal com a do CDI. | Todas | F1 |
| RF-CAL-09 | Salvar, nomear, reabrir e excluir simulações. | Todas | F1 |
| RF-CAL-10 | Anexar uma simulação a uma jornada como **plano** (ver [Jornada](RF-Jornada-de-Aquisição)). | A, AU | F2 |
| RF-CAL-11 | Durante a jornada, recalcular os resultados por categoria de custo: enquanto a categoria está **aberta**, usar o **maior** entre o real registrado e o previsto; depois de **quitada** por quem conduz a jornada, usar somente o real. | A, AU, I | F2 |
| RF-CAL-12 | O administrador define os valores padrão dos parâmetros (corretagem e alíquota do ganho de capital). A taxa do CDI é atualizada todo mês. | Adm | F1 |
| RF-CAL-13 | Limite de simulações por plano: TBD. | — | TBD |

## Entradas

### Imóvel e aquisição

| Símbolo | Entrada | Observação |
|---|---|---|
| `A` | Valor de avaliação | Informado pela Caixa |
| `L` | Valor do lance (preço de aquisição) | |
| `VM` | Valor de mercado estimado | Usado no objetivo residencial |
| `cL` | Comissão do leiloeiro (% de `L`) | 0 quando a modalidade não tiver leiloeiro |
| `tITBI` | Alíquota do ITBI (% da base) | Varia por município |
| `BITBI` | Base de cálculo do ITBI | Padrão: `L`. Pode ser alterada quando o município usar outra base |
| `R` | Escritura e registro | Valor informado |
| `D` | Débitos a cargo do comprador (IPTU, condomínio etc.) | Conforme o edital |
| `Dsc` | Custo de desocupação | 0 se o imóvel estiver vazio |
| `Rf` | Custo de reforma | |
| `H` | Honorários de assessoria | |
| `Mm` | Custo mensal de manutenção até a venda (condomínio, IPTU, contas) | |

### Financiamento (somente se financiado)

| Símbolo | Entrada | Observação |
|---|---|---|
| `e` | Entrada (% de `L`) | |
| `i` | Taxa de juros mensal | |
| `N` | Prazo do financiamento, em meses | |
| — | Sistema de amortização | Somente SAC |

### Venda (somente no objetivo investimento)

| Símbolo | Entrada | Valor padrão |
|---|---|---|
| `Ps`, `ns` | Preço de venda e prazo até a venda (meses) em cada cenário `s` ∈ {acelerado, planejado, estendido} | — |
| `cV` | Corretagem na venda (% de `Ps`) | 5% |
| `tGC` | Alíquota do imposto sobre ganho de capital | 15% |
| `CDIa` | Taxa do CDI anualizada | Atualizada todo mês |

## Fórmulas

### Comuns

1. **Desconto sobre a avaliação**: `Desconto = 1 − L ÷ A`
2. **Custo de aquisição**: `CA = L + cL·L + tITBI·BITBI + R + D + Dsc + Rf + H`
3. **Manutenção até a venda**: `Ms = Mm · ns`

### Investimento à vista

4. **Capital investido**: `Ks = CA + Ms`
5. **Valor líquido da venda**: `Vs = Ps · (1 − cV)`
6. **Lucro antes do imposto**: `LAIs = Vs − Ks`
7. **Ganho de capital tributável** (simplificado): `Gs = max(0, Vs − (L + cL·L + tITBI·BITBI + R + Rf))`
8. **Imposto**: `IRs = tGC · Gs`
9. **Lucro líquido**: `LLs = LAIs − IRs`
10. **Rentabilidade total**: `RTs = LAIs ÷ Ks` (e `LLs ÷ Ks` depois do imposto)
11. **Rentabilidade mensal** (valor principal, taxa composta equivalente): `RMs = (1 + RTs)^(1 ÷ ns) − 1`. A **média simples** `RTs ÷ ns` aparece ao lado, como informação complementar.
12. **Comparação com o CDI**: `RMs` contra `CDIm = (1 + CDIa)^(1 ÷ 12) − 1`

### Investimento financiado (SAC)

13. **Entrada e valor financiado**: `E = e · L` e `F = L − E`
14. **Amortização mensal**: `Am = F ÷ N`
15. **Saldo devedor após k parcelas**: `Sk = F − k · Am`
16. **Parcela k**: `Pk = Am + i · S(k−1)`
17. **Total pago em parcelas até a venda**: `ΣPs = ns · Am + i · (ns · F − Am · ns · (ns − 1) ÷ 2)`
18. **Capital investido**: `Ks = (CA − F) + ΣPs + Ms`
19. **Quitação do saldo na venda**: `Qs = S(ns)`
20. **Lucro antes do imposto**: `LAIs = Vs − Qs − Ks`
21. Imposto, lucro líquido e rentabilidades seguem as fórmulas 7 a 12.

### Residencial

22. **Custo total de aquisição**: `CTA = CA`
23. **Economia em relação ao mercado**: `VM − CTA`, e em percentual `1 − CTA ÷ VM`
24. Se financiado: **desembolso inicial** `= CA − F` e **primeira parcela** `= Am + i · F`

### Durante a jornada

25. Cada categoria de custo tem um valor vigente: se estiver **aberta**, `max(real, previsto)`, em que o real é o total já registrado na categoria; se estiver **quitada**, só o **real**. Exemplo: reforma prevista em R$ 18.000 e R$ 6.000 já registrados. Aberta, vale R$ 18.000; quitada, vale R$ 6.000. Se o real passar do previsto, vale o real, mesmo aberta.
26. **Já aportado** = soma dos aportes registrados.
27. **Falta aportar** = `Ks` (com os valores vigentes da regra 25) − já aportado.
28. Ao encerrar uma jornada de investimento, o **lucro realizado** usa o preço real de venda, os custos reais e o prazo real. Numa jornada **encerrada sem venda** não há lucro realizado, só o total de custos.

## Exemplo

Exemplo da apresentação original, à vista, sem manutenção mensal e sem comissão do leiloeiro. É a **simulação inicial** (o plano da jornada), em que todos os custos são previstos e nenhuma categoria foi quitada; por isso as fórmulas 1 a 24 se aplicam sem a regra 25:

| Item | Valor |
|---|---|
| Arrematação (`L`) | R$ 48.500 |
| ITBI e registro | R$ 3.900 |
| Desocupação | R$ 2.000 |
| Reforma | R$ 18.000 |
| Honorários e débitos | R$ 11.600 |
| **Capital investido (`K`)** | **R$ 84.000** |

| Cenário | Venda (`P`) | Prazo (`n`) | Venda líquida (`V`, corretagem de 5%) | Lucro antes do imposto | Rentabilidade total | Ao mês (composta) | Ao mês (simples) |
|---|---|---|---|---|---|---|---|
| Acelerado | R$ 130.000 | 8 meses | R$ 123.500 | R$ 39.500 | 47,0% | 4,9% | 5,9% |
| Planejado | R$ 125.000 | 10 meses | R$ 118.750 | R$ 34.750 | 41,4% | 3,5% | 4,1% |
| Estendido | R$ 115.000 | 12 meses | R$ 109.250 | R$ 25.250 | 30,1% | 2,2% | 2,5% |

A apresentação original mostrava a média simples. A plataforma mostra a taxa composta como valor principal, porque é a forma comparável ao CDI.

## Pendências

- Validar as fórmulas com a calculadora original da Efetive ("v9").
- Validar com um contador a regra do ganho de capital (custos dedutíveis e isenções).
