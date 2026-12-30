# Medidas

Esta documentação apresenta as medidas DAX criadas na Fase 03. Cada medida é apresentada da mesma forma que nas fases anteriores:

- o que ela busca obter;
- código em DAX;
- seu comportamento.

As medidas das fases anteriores não são repetidas aqui. Ao alterar uma medida no Power BI, atualize também este documento.

## Organização

| Tabela | Medidas da Fase 03 | Onde aparecem |
| --- | --- | --- |
| Medidas tempo | `Dias Uteis Filial` | Validação do calendário por filial e, depois, projeção e ritmo |

---

## Medidas tempo

### Dias Uteis Filial

Quantidade de dias úteis da filial em contexto no período selecionado em `dCalendario`.

```dax
Dias Uteis Filial =
VAR CodigoCidade =
    SELECTEDVALUE ( dFiliais[codigo_cidade] )
VAR SabadoUtil =
    SELECTEDVALUE ( dFiliais[sabado_dia_util] )
VAR Abertura =
    SELECTEDVALUE ( dFiliais[data_inauguracao] )
VAR Encerramento =
    SELECTEDVALUE ( dFiliais[data_encerramento] )
VAR UF =
    LOOKUPVALUE (
        dCidades[uf],
        dCidades[codigo_cidade],
        CodigoCidade
    )
VAR FeriadosAplicaveis =
    CALCULATETABLE (
        VALUES ( dFeriados[data] ),
        FILTER (
            ALL ( dFeriados ),
            dFeriados[abrangencia] = "Nacional"
                || (
                    dFeriados[abrangencia] = "Estadual"
                        && dFeriados[uf] = UF
                )
                || (
                    dFeriados[abrangencia] = "Municipal"
                        && dFeriados[codigo_cidade] = CodigoCidade
                )
        )
    )
VAR DatasDoPeriodo =
    VALUES ( dCalendario[data] )
RETURN
    IF (
        HASONEVALUE ( dFiliais[codigo_filial] ),
        COALESCE (
            COUNTROWS (
                FILTER (
                    DatasDoPeriodo,
                    VAR DiaSemana =
                        WEEKDAY ( dCalendario[data], 2 )
                    RETURN
                        DiaSemana <> 7
                            && (
                                SabadoUtil = "Sim"
                                    || DiaSemana <> 6
                            )
                            && NOT (
                                dCalendario[data] IN FeriadosAplicaveis
                            )
                            && dCalendario[data] >= Abertura
                            && (
                                ISBLANK ( Encerramento )
                                    || dCalendario[data] <= Encerramento
                            )
                )
            ),
            0
        )
    )
```

**Comportamento:** a medida funciona para uma filial por vez, por exemplo em uma matriz com filiais nas linhas ou em um segmentador com uma única filial. Ela exclui domingos, exclui sábados quando `sabado_dia_util` é diferente de `Sim`, exclui feriados nacionais, estaduais da UF da filial e municipais da cidade da filial, e considera apenas datas entre a inauguração e o encerramento da filial.

**Validação:** em setembro/2026, Brasília e Salvador devem apresentar valores diferentes por causa do feriado municipal de Salvador. Resultado obtido: BSB Asa Sul = 25 dias úteis e SSA Barra = 24 em setembro/2026; filiais encerradas retornam 0.

> A medida não usa `dCalendario[dia_util]`, porque essa coluna representa apenas a visão da rede e não conhece feriados estaduais, feriados municipais nem o funcionamento de cada filial aos sábados.
