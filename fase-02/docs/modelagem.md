# Modelagem

Esta documentação apresenta os relacionamentos entre as tabelas na Fase 02, com suas particularidades, e os ajustes feitos em relação ao modelo da Fase 01.

<!-- inserir print: ![Modelagem](./capturas/modelagem.png) -->

A Fase 02 **mantém os 22 relacionamentos da Fase 01** (esquema estrela) e acrescenta os relacionamentos da nova tabela `fOrcamentos`. O detalhamento original continua em [`fase-01/docs/modelagem.md`](../../fase-01/docs/modelagem.md).

As relações são apresentadas da seguinte forma:

| Tabela (Estrangeira) | Coluna (Estrangeira) | Cardinalidade | Tabela (Primária) | Coluna (Primária) | Status |
| --- | --- | --- | --- | --- | --- |
| Tabela A | Coluna 1 | N --- 1 | Tabela B | Coluna 2 | Ativo |

---

### Relacionamentos novos (fOrcamentos)

| Tabela (Estrangeira) | Coluna (Estrangeira) | Cardinalidade | Tabela (Primária) | Coluna (Primária) | Status | Situação no projeto |
| --- | --- | --- | --- | --- | --- | --- |
| fOrcamentos | data | N --- 1 | dCalendario | data | Ativo | ✅ criado |
| fOrcamentos | codigo_filial | N --- 1 | dFiliais | codigo_filial | Ativo | ✅ criado (detecção automática) |
| fOrcamentos | codigo_profissional | N --- 1 | dProfissionais | codigo_profissional | Ativo | ✅ criado (detecção automática) |
| fOrcamentos | codigo_venda | N --- 1 | fVendas | codigo_venda | Inativo | ✅ criado (detecção automática) |

> **`fOrcamentos[data]` ligada à `dCalendario`:** a relação está ativa (muitos para um, filtro em direção única). As segmentações de ano e mês filtram o funil de orçamentos.

> **pendente: Data/hora automática.** A opção continua ligada e mantém 3 tabelas ocultas (`LocalDateTable` de `dFiliais[data_inauguracao]` e `dFiliais[data_encerramento]`, mais o `DateTableTemplate`). Para remover: *Arquivo → Opções e configurações → Opções → Arquivo atual → Carregamento de dados* → desmarcar **Data/hora automática**.

> **por que `fOrcamentos → fVendas` fica inativo:** a ligação entre as duas fatos não é necessária para nenhum visual da fase, porque o funil usa apenas `fOrcamentos`. Se ela ficasse ativa, abriria um segundo caminho de filtro entre `dFiliais`/`dCalendario` e `fVendas` (direto e via `fOrcamentos`), gerando ambiguidade. Quando for preciso cruzar orçamento e venda, use `USERELATIONSHIP()`.

### Relacionamento novo (dFuncionarios)

| Tabela (Estrangeira) | Coluna (Estrangeira) | Cardinalidade | Tabela (Primária) | Coluna (Primária) | Status |
| --- | --- | --- | --- | --- | --- |
| dFuncionarios | codigo_filial | N --- 1 | dFiliais | codigo_filial | Ativo |

> **`dFuncionarios`** une vendedores e profissionais em uma só tabela para a página de alerta. Ela é filtrada por `dFiliais`, mas não filtra as tabelas fato: uma medida avaliada numa linha de `dFuncionarios` devolve o valor da filial, não o da pessoa.

> **sem ambiguidade com profissionais:** `fOrcamentos` liga direto em `dFiliais` e em `dProfissionais`. Como a relação `dProfissionais → dFiliais` continua inativa (decisão da Fase 01), não existe caminho duplo.

---

### Relacionamentos mantidos da Fase 01

| Tabela (Estrangeira) | Coluna (Estrangeira) | Cardinalidade | Tabela (Primária) | Coluna (Primária) | Status |
| --- | --- | --- | --- | --- | --- |
| dFiliais | codigo_cidade | N --- 1 | dCidades | codigo_cidade | Ativo |
| dProfissionais | codigo_filial | N --- 1 | dFiliais | codigo_filial | Inativo |
| dServicos | codigo_grupo_servico | N --- 1 | dGrupos_servico | codigo_grupo_servico | Ativo |
| dVendedores | codigo_filial | N --- 1 | dFiliais | codigo_filial | Inativo |
| fItens_venda | codigo_servico | N --- 1 | dServicos | codigo_servico | Ativo |
| fItens_venda | codigo_venda | N --- 1 | fVendas | codigo_venda | Ativo |
| fMetas_quantidade | codigo_filial | N --- 1 | dFiliais | codigo_filial | Ativo |
| fMetas_quantidade | codigo_grupo_servico | N --- 1 | dGrupos_servico | codigo_grupo_servico | Inativo |
| fMetas_quantidade | codigo_profissional | N --- 1 | dProfissionais | codigo_profissional | Ativo |
| fMetas_quantidade | codigo_servico | N --- 1 | dServicos | codigo_servico | Inativo |
| fMetas_quantidade | codigo_vendedor | N --- 1 | dVendedores | codigo_vendedor | Ativo |
| fMetas_quantidade | mes | N --- 1 | dCalendario | data | Ativo |
| fMetas_valor | codigo_filial | N --- 1 | dFiliais | codigo_filial | Ativo |
| fMetas_valor | codigo_grupo_servico | N --- 1 | dGrupos_servico | codigo_grupo_servico | Inativo |
| fMetas_valor | codigo_profissional | N --- 1 | dProfissionais | codigo_profissional | Ativo |
| fMetas_valor | codigo_servico | N --- 1 | dServicos | codigo_servico | Inativo |
| fMetas_valor | codigo_vendedor | N --- 1 | dVendedores | codigo_vendedor | Ativo |
| fMetas_valor | mes | N --- 1 | dCalendario | data | Ativo |
| fVendas | codigo_filial | N --- 1 | dFiliais | codigo_filial | Ativo |
| fVendas | codigo_profissional | N --- 1 | dProfissionais | codigo_profissional | Ativo |
| fVendas | codigo_vendedor | N --- 1 | dVendedores | codigo_vendedor | Ativo |
| fVendas | data | N --- 1 | dCalendario | data | Ativo |

> **correção em relação à documentação da Fase 01:** o documento da Fase 01 escreve `codigo_grupos_servico` (com "s"). O nome real da coluna é `codigo_grupo_servico`, e assim está corrigido acima.

---

### Tabelas auxiliares (sem relacionamento)

Para atender aos desafios de DAX, o modelo recebe tabelas desconectadas, que não se relacionam com nenhuma outra. Elas servem apenas para alimentar visuais e medidas.

| Tabela | Conteúdo | Uso |
| --- | --- | --- |
| `dTipoMeta` *(planejada, ainda não criada)* | `Valor`, `Quantidade` | Permite que **uma única medida de faixa** sirva para valor e para quantidade (ver [medidas](medidas.md#pendente-faixas-numéricas-e-filiais-por-faixa)) |
| `dFaixas` *(planejada, ainda não criada)* | `100% ou mais`, `90% a 99%`, `abaixo de 90%`, com uma coluna de ordem | Eixo e legenda dos visuais por faixa, sempre na mesma ordem |
| `dEtapasFunil` | `Gerados`, `Aprovados`, `Perdidos`, com uma coluna de ordem | Categoria do gráfico de funil (ver [medidas](medidas.md#etapa-do-funil)) |
| `Medidas orçamentos` | — | Contagens de orçamentos (gerados, aprovados, perdidos) |
| `Medidas funil` | — | Funil, taxa de conversão, desconto médio e valor perdido |
| `Medidas Venda` | — | Página de alerta (`Vendas 2026`, `Meta 2026`) e matriz grupo › serviço (`% do total da rede`, `% no grupo`) |
| `Medidas status` | — | Cores da formatação condicional (hex) |

As duas tabelas de apoio planejadas podem ser criadas em *Página Inicial → Inserir dados*:

```
dTipoMeta                    dFaixas
| tipo       |               | faixa          | ordem |
|------------|               |----------------|-------|
| Valor      |               | 100% ou mais   | 1     |
| Quantidade |               | 90% a 99%      | 2     |
                             | abaixo de 90%  | 3     |
```

> classificar `dFaixas[faixa]` e `dEtapasFunil[etapa]` pelas respectivas colunas `ordem`.

---

#### Relações inativas

A lógica da Fase 01 continua valendo: relações inativas priorizam caminhos diretos e evitam caminhos alternativos concorrentes. Na Fase 02 entra mais uma relação inativa (`fOrcamentos → fVendas`), pelo mesmo motivo.

```DAX
CALCULATE(
    [Medida],
    USERELATIONSHIP(Tabela1[Coluna], Tabela2[Coluna])
)
```

---

### Testes e validações

<!-- inserir print: ![Validações](./capturas/testes_modelagem.png) -->

| Teste | Como verificar | Resultado esperado |
| --- | --- | --- |
| Chave primária de `fOrcamentos` é única | Contar linhas e `codigo_orcamento` distintos | 110.000 = 110.000 |
| Todo `codigo_filial` de orçamentos existe em `dFiliais` | Tabela com `dFiliais[filial]` e contagem de orçamentos; não pode haver linha em branco | 76 filiais, sem linha em branco |
| Segmentação de ano/mês filtra o funil | Escolher set/2026 na segmentação e conferir a contagem de orçamentos | 3.976 gerados |
| Tabelas de data automática removidas | Conferir no modo Modelo | Nenhuma `LocalDateTable` (**pendente**) |
