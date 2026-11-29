# Medidas

Esta documentação apresenta as medidas DAX **em uso no painel da Fase 02**, no estado da branch `develop` depois do PR #43 (correções C1 e C3). Cada medida é apresentada da mesma forma que na Fase 01:

- o que ela busca obter
- código em DAX
- seu comportamento

O código abaixo foi copiado dos arquivos `.tmdl` do projeto. Ao alterar uma medida no Power BI, atualize também este documento.

## Organização

As medidas da Fase 01 continuam nas tabelas **Medidas base**, **Medidas metas**, **Medidas percentuais** e **Medidas especiais**, e a documentação delas continua em [`fase-01/docs/medidas.md`](../../fase-01/docs/medidas.md). Abaixo estão só as medidas criadas ou alteradas na Fase 02.

| Tabela | Medidas da Fase 02 | Onde aparecem |
| --- | --- | --- |
| Medidas orçamentos | `orçamentos gerados`, `orçamentos aprovados`, `orçamentos perdidos`, `gerados %`, `aprovados %`, `perdidos %` | Página Orçamentos |
| Medidas funil | `qtde orçamentos`, `taxa de conversão`, `taxa de conversão rede`, `desconto médio`, `valor perdido` | Página Orçamentos |
| Medidas percentuais | `val filial %`, `qtde filial %`, `faixa ating-valor`, `faixa ating-qtde` | Matriz de atingimento |
| Medidas status | `status val filial`, `status qtde filial`, `status taxa`, `status meta` | Formatação condicional |
| Medidas metas | `resultado-meta-filial`, `resultado-meta-vendedor`, `resultado-meta-profissional`, `Filiais Sem Meta`, `Vendedores Sem Meta`, `Profissionais Sem Meta` | Página Alerta |
| Medidas Venda | `Vendas 2026`, `Meta 2026`, `% do total da rede`, `% no grupo` | Página Alerta |

---

## Medidas orçamentos

### orçamentos gerados

Quantidade de orçamentos criados no período, pela data do orçamento.

```dax
orçamentos gerados =
COUNTROWS(fOrcamentos)
```

**Comportamento:** conta todos os status: Aprovado, Perdido e Pendente. É o denominador da taxa de conversão.

### orçamentos aprovados

Orçamentos com status Aprovado.

```dax
orçamentos aprovados =
CALCULATE(
    [orçamentos gerados],
    fOrcamentos[status] = "Aprovado"
)
```

### orçamentos perdidos

Orçamentos com status Perdido.

```dax
orçamentos perdidos =
CALCULATE(
    [orçamentos gerados],
    fOrcamentos[status] = "Perdido"
)
```

**Comportamento:** os Pendentes não aparecem no funil, mas entram em `orçamentos gerados`. Em set/2026 eles são 2.232 de 3.976 (56%).

---

## Medidas funil

### qtde orçamentos

Valor de cada etapa do gráfico de funil. Lê a etapa da tabela desconectada `dEtapasFunil`.

```dax
qtde orçamentos =
SWITCH(
    SELECTEDVALUE(dEtapasFunil[etapa]),
    "Gerados",   [orçamentos gerados],
    "Aprovados", [orçamentos aprovados],
    "Perdidos",  [orçamentos perdidos]
)
```

**Comportamento:** a tabela `dEtapasFunil` não tem relacionamento, por isso clicar numa etapa do funil não filtra os outros visuais.

### taxa de conversão

Orçamentos aprovados ÷ orçamentos gerados, como pede a pergunta de aprovação 2.

```dax
taxa de conversão =
DIVIDE(
    [orçamentos aprovados],
    [orçamentos gerados]
)
```

**Comportamento:** é uma razão de contagens, e não a média das taxas das filiais. Set/2026: 1.344 ÷ 3.976 = 33,80%.

### taxa de conversão rede

Média da rede, usada como linha de referência no gráfico de barras.

```dax
taxa de conversão rede =
CALCULATE(
    [taxa de conversão],
    REMOVEFILTERS(dFiliais),
    REMOVEFILTERS(dCidades)
)
```

**Comportamento:** remove os filtros de filial e de cidade e mantém ano e mês. Por isso a linha continua igual quando se escolhe uma filial.

### desconto médio

Desconto médio concedido nos orçamentos, ponderado pelo valor.

```dax
desconto médio =
DIVIDE(
    SUM(fOrcamentos[valor_desconto]),
    SUM(fOrcamentos[valor_bruto])
)
```

**Comportamento:** soma dos descontos ÷ soma do valor bruto, considerando todos os status. Set/2026: 8,46% (a média simples dos percentuais daria 8,36%).

### valor perdido

Valor líquido dos orçamentos com status Perdido (pergunta de aprovação 3).

```dax
valor perdido =
CALCULATE(
    SUM(fOrcamentos[valor_liquido]),
    fOrcamentos[status] = "Perdido"
)
```

**Comportamento:** Set/2026: R$ 2.164.467,81.

---

## Atingimento por filial (Medidas percentuais e Medidas status)

A meta de valor da filial é a soma do nível **Produto** (`val filial`), e a meta de quantidade é a soma do nível **Vendedor** (`qtde filial`), com quantidade = número de vendas, como manda o dicionário de dados.

### val filial %

Atingimento da meta de valor.

```dax
val filial % =
divide(
    [valor líquido],
    [val filial],
    "sem meta")
```

**Comportamento:** devolve o texto "sem meta" quando não há meta e fica vazio quando há meta sem venda.

### qtde filial %

Atingimento da meta de quantidade.

```dax
qtde filial % =
divide(
    [número de vendas],
    [qtde filial],
    "sem meta")
```

**Comportamento:** a meta de nível Vendedor só existe em 2026. Em 2024 e 2025 a medida devolve "sem meta".

### faixa ating-valor

Classifica o atingimento de valor em três faixas.

```dax
faixa ating-valor =
VAR vPct = [val filial %]
RETURN
    SWITCH(
        TRUE(),
        ISBLANK(vPct), "sem meta",
        vPct >= 1,     "100% ou mais",
        vPct >= 0.9,   "90% a 99%",
        "abaixo de 90%"
    )
```

### faixa ating-qtde

Mesma classificação para a quantidade.

```dax
faixa ating-qtde =
VAR vPct = [qtde filial %]
RETURN
    SWITCH(
        TRUE(),
        ISBLANK(vPct), "sem meta",
        vPct >= 1,     "100% ou mais",
        vPct >= 0.9,   "90% a 99%",
        "abaixo de 90%"
    )
```

**Comportamento:** as duas faixas leem medidas que podem devolver texto. Ver a seção pendente abaixo.

### status val filial

Cor da fonte da coluna "Ating val %" (formatação condicional).

```dax
status val filial =
SWITCH(
    [faixa ating-valor],
    "100% ou mais",   "#2E7D32",  // Verde
    "90% a 99%",      "#F9A825",  // Amarelo âmbar
    "abaixo de 90%",  "#C62828",  // Vermelho
    "#FFFFFF"                     // Branco ("sem meta")
)
```

### status qtde filial

Cor da fonte da coluna "Ating qtde %".

```dax
status qtde filial =
SWITCH(
    [faixa ating-qtde],
    "100% ou mais",   "#2E7D32",  // Verde (bom contraste com o texto #237264 transparente)
    "90% a 99%",      "#F9A825",  // Amarelo âmbar
    "abaixo de 90%",  "#C62828",  // Vermelho
    "#FFFFFF"                     // Branco ("sem meta")
)
```

### status taxa

Cor das barras de conversão: verde-água na média da rede ou acima, cinza abaixo.

```dax
status taxa =
SWITCH (
    TRUE (),
    [taxa de conversão] = [taxa de conversão rede], "#42D8BE",
    [taxa de conversão] > [taxa de conversão rede], "#42D8BE",
    [taxa de conversão] < [taxa de conversão rede], "#94A3B8"
)
```

---

## Página de alerta

### resultado-meta-filial

Indica se a filial tem as duas metas (valor e quantidade) no contexto.

```dax
resultado-meta-filial =
VAR vlr = COALESCE([val filial], 0)
VAR vQtd = COALESCE([qtde filial], 0)
RETURN
    IF(vlr > 0 && vQtd > 0, 1, 0)
```

**Comportamento:** alterada no PR #43: passou de OU para E. Agora uma filial que tem só uma das metas conta como "sem meta".

### Filiais Sem Meta

Cartão com a quantidade de filiais sem meta.

```dax
Filiais Sem Meta =
COUNTROWS(
    FILTER(
        VALUES(dFiliais[codigo_filial]),
        [resultado-meta-filial] = 0
    )
) + 0
```

**Comportamento:** não fixa 2026. Com Ano = Todos ou 2026 o cartão mostra 3 (BSB Asa Norte, SBD Centro, UDI Centro). Com Ano = 2024 ou 2025 mostra 76, porque não há meta de nível Vendedor nesses anos.

### resultado-meta-vendedor

Indica se o vendedor tem meta de valor e de quantidade de nível Vendedor.

```dax
resultado-meta-vendedor =
VAR vlr = COALESCE([val vendedor], 0)
VAR vQtd = COALESCE([qtde vendedor], 0)
RETURN
    IF(vlr > 0 && vQtd > 0, 1, 0)
```

### Vendedores Sem Meta

Cartão com a quantidade de vendedores sem meta.

```dax
Vendedores Sem Meta =
COUNTROWS(
    FILTER(
        VALUES(dVendedores[codigo_vendedor]),
        [resultado-meta-vendedor] = 0
    )
) + 0
```

**Comportamento:** percorre `dVendedores`, cuja relação com `dFiliais` está inativa. Com uma filial selecionada, os vendedores das outras filiais também contam como "sem meta". Esperado para 2026: 10.

### resultado-meta-profissional

Mesma regra para profissionais.

```dax
resultado-meta-profissional =
VAR vlr = COALESCE([val profissional], 0)
VAR vQtd = COALESCE([qtde profissional], 0)
RETURN
    IF(vlr > 0 && vQtd > 0, 1, 0)
```

### Profissionais Sem Meta

Cartão com a quantidade de profissionais sem meta.

```dax
Profissionais Sem Meta =
COUNTROWS(
    FILTER(
        VALUES(dProfissionais[codigo_profissional]),
        [resultado-meta-profissional] = 0
    )
) + 0
```

**Comportamento:** esperado para 2026: 58. Tem a mesma limitação do filtro de filial.

### Vendas 2026

Valor líquido vendido em 2026.

```dax
Vendas 2026 =
CALCULATE([valor líquido], dCalendario[ano] = 2026)
```

**Comportamento:** na tabela da página de alerta, a medida é avaliada pela filial da linha, e não pela pessoa.

### Meta 2026

Meta de valor de 2026, ou "sem meta".

```dax
Meta 2026 =
var valor = CALCULATE([meta de valor], 
dCalendario[ano] = 2026, 
OR(fMetas_valor[nivel] = "Vendedor", 
fMetas_valor[nivel] = "Profissional")
)

return if(not isblank(valor), valor, "sem meta")
```

**Comportamento:** corrigida no PR #43 (o filtro tinha `"vendendor"`). **Atenção:** agora soma os níveis Vendedor **e** Profissional da filial. Como os níveis são independentes, isso dobra a meta: AGC Centro mostra R$ 1.024.585, contra R$ 512.936 (Vendedor) ou R$ 511.649 (Profissional).

### status meta

Cor do valor de `Meta 2026`: vermelho quando é "sem meta".

```dax
status meta =
if([Meta 2026] = "sem meta",
"#C62828",
"#237264")
```

---

## Matriz grupo › serviço (Medidas Venda)

Correção C1 (PR #43). As duas medidas substituíram `val grupo rede %` e `val grupos %`, que dividiam pela meta, e não pelo valor vendido.

### % do total da rede

Participação no valor bruto da rede (`fItens_venda[valor_total]`).

```dax
% do total da rede =
DIVIDE(
    [valor bruto],
    CALCULATE([valor bruto], REMOVEFILTERS(dGrupos_servico), REMOVEFILTERS(dServicos))
)
```

**Comportamento:** remove só os filtros de grupo e serviço, então respeita ano, mês e filial. Set/2026: Alinhador = 17,17%. A linha Total fecha em 100%.

### % no grupo

Participação do serviço dentro do seu grupo.

```dax
% no grupo =
VAR EhLinhaServico = ISINSCOPE(dServicos[servico])
VAR ValorServico = 
    CALCULATE(
        [valor bruto],
        USERELATIONSHIP(dGrupos_servico[codigo_grupo_servico], dServicos[codigo_grupo_servico])
    )
VAR TotalGrupo = 
    CALCULATE(
        [valor bruto],
        USERELATIONSHIP(dGrupos_servico[codigo_grupo_servico], dServicos[codigo_grupo_servico]),
        REMOVEFILTERS(dServicos)
    )
RETURN
    IF(
        EhLinhaServico,
        IF(
            NOT ISBLANK(ValorServico),
            DIVIDE(ValorServico, TotalGrupo)
        ),
        IF(
            NOT ISBLANK(TotalGrupo),
            1
        )
    )
```

**Comportamento:** na linha do serviço, divide o valor do serviço pelo total do grupo. Na linha do grupo e no total, devolve 100%. Set/2026: Alinhador Invisível Moderado = 89,41%, Complexo = 5,64%, Leve = 4,95%. A relação `dServicos → dGrupos_servico` já é ativa, então o `USERELATIONSHIP` não muda o resultado e pode ser removido.

---

## Pendente: faixas numéricas e filiais por faixa

O enunciado pede cartões com a quantidade de filiais em cada faixa (visual 5 e desafio de DAX 2) e uma única medida de faixa reaproveitada para valor e quantidade (desafio 1). Essas medidas ainda não estão no modelo. A proposta é:

```dax
ating valor-filial =
VAR m = [val filial]
RETURN IF(m > 0, DIVIDE(COALESCE([valor líquido], 0), m))

ating qtde-filial =
VAR m = [qtde filial]
RETURN IF(m > 0, DIVIDE(COALESCE([número de vendas], 0), m))

ating % =
SWITCH(SELECTEDVALUE(dTipoMeta[tipo]),
    "Valor", [ating valor-filial],
    "Quantidade", [ating qtde-filial])

faixa atingimento =
VAR p = [ating %]
RETURN SWITCH(TRUE(),
    ISBLANK(p), "sem meta",
    p >= 1, "100% ou mais",
    p >= 0.9, "90% a 99%",
    "abaixo de 90%")

filiais na faixa =
VAR f = SELECTEDVALUE(dFaixas[faixa])
RETURN COUNTROWS(FILTER(VALUES(dFiliais[codigo_filial]), [faixa atingimento] = f)) + 0

filiais bateram valor ñ quantidade =
COUNTROWS(FILTER(VALUES(dFiliais[codigo_filial]),
    [ating valor-filial] >= 1 && NOT ISBLANK([ating qtde-filial]) && [ating qtde-filial] < 1)) + 0
```

Resultado esperado em set/2026: no valor, 40 filiais com 100% ou mais, 30 de 90% a 99% e 0 abaixo de 90%. Na quantidade, 46 / 18 / 6. Seis filiais bateram o valor e não a quantidade.
