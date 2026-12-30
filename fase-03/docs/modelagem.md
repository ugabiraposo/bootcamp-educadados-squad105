# Modelagem

Esta documentação apresenta as decisões de modelagem da Fase 03: a inclusão de `dFeriados`, a criação da tabela desconectada `data_corte`, a configuração do calendário e a validação dos dias úteis por filial.

Os relacionamentos e as colunas já descritos no dicionário de dados (`00_dicionario_de_dados.xlsx`) e nas fases anteriores não são repetidos aqui. Este documento registra apenas o que foi criado, conferido ou decidido nesta fase.

![Modelagem](./capturas/modelagem.png)

---

### Relacionamentos conferidos

| Tabela (Estrangeira) | Coluna (Estrangeira) | Cardinalidade | Tabela (Primária) | Coluna (Primária) | Status |
| --- | --- | --- | --- | --- | --- |
| dFiliais | codigo_cidade | N --- 1 | dCidades | codigo_cidade | Ativo |
| fItens_venda | codigo_servico | N --- 1 | dServicos | codigo_servico | Ativo |
| fItens_venda | codigo_venda | N --- 1 | fVendas | codigo_venda | Ativo |
| fMetas_valor | codigo_filial | N --- 1 | dFiliais | codigo_filial | Ativo |
| fMetas_valor | codigo_vendedor | N --- 1 | dVendedores | codigo_vendedor | Ativo |
| fMetas_valor | mes | N --- 1 | dCalendario | data | Ativo |
| fVendas | codigo_filial | N --- 1 | dFiliais | codigo_filial | Ativo |
| fVendas | codigo_vendedor | N --- 1 | dVendedores | codigo_vendedor | Ativo |
| fVendas | data | N --- 1 | dCalendario | data | Ativo |
| dServicos | codigo_grupo_servico | N --- 1 | dGrupos_servico | codigo_grupo_servico | Ativo |

> As cardinalidades acima foram conferidas no modo Modelo. A descrição completa das chaves e dos relacionamentos do projeto continua no dicionário de dados e na documentação das fases anteriores.

---

### Calendário e ordenações

`dCalendario` está marcada como tabela de datas pela coluna `dCalendario[data]`.

| Coluna exibida | Classificada por | Motivo |
| --- | --- | --- |
| `dCalendario[dia_semana_nome]` | `dCalendario[dia_semana_numero]` | Exibir os dias da semana em ordem cronológica |
| `dCalendario[mes_nome]` | `dCalendario[mes_numero]` | Exibir os meses de janeiro a dezembro |
| `dCalendario[mes_abreviado]` | `dCalendario[mes_numero]` | Exibir os meses abreviados em ordem cronológica |
| `dCalendario[mes_ano]` | `dCalendario[ano_mes]` | Exibir mês/ano em ordem cronológica |

> **dia útil da rede × dia útil da filial:** `dCalendario[dia_util]` considera apenas fins de semana e feriados nacionais. Por isso, essa coluna não é usada no cálculo de dias úteis por filial, que também depende de feriados estaduais, feriados municipais e do funcionamento aos sábados.

---

### Tabelas auxiliares (sem relacionamento)

| Tabela | Conteúdo | Uso |
| --- | --- | --- |
| `dFeriados` | Feriados nacionais, estaduais e municipais | Alimenta a medida de dias úteis por filial |
| `data_corte` | Uma coluna de datas | Permite selecionar o “hoje” do painel sem filtrar o período da página |
| `Medidas tempo` | Medidas da Fase 03 | Organiza as medidas de tempo, dias úteis, projeção e ritmo |

> **`dFeriados` desconectada:** a tabela não se relaciona com `dCalendario`, `dFiliais` ou `dCidades`. A medida de dias úteis lê os feriados aplicáveis à filial em contexto: nacionais, estaduais da UF da filial e municipais da cidade da filial.

> **`data_corte` desconectada:** a tabela não se relaciona com `dCalendario`. As medidas leem a data selecionada com `SELECTEDVALUE(data_corte[data])`, sem alterar os filtros de período dos visuais.

---

### Dias úteis por filial

Não foi criada uma tabela física de calendário por filial. Os dias úteis são calculados por medida DAX, porque a regra depende do contexto da filial:

- cidade da filial;
- UF obtida em `dCidades`;
- funcionamento aos sábados em `dFiliais[sabado_dia_util]`;
- feriados nacionais, estaduais e municipais aplicáveis;
- período selecionado em `dCalendario`.

A medida exclui domingos, exclui sábados quando a filial não abre aos sábados, exclui as datas presentes na lista de feriados aplicáveis e considera apenas datas entre `data_inauguracao` e `data_encerramento` da filial. O código e o comportamento estão documentados em [`medidas.md`](medidas.md).

---

### Testes e validações

![Validações](./capturas/testes_modelagem.png)

| Teste | Como verificar | Resultado esperado | Resultado obtido |
| --- | --- | --- | --- |
| Dias úteis diferem entre Brasília e Salvador | Matriz com filiais nas linhas, setembro/2026 no filtro e a medida de dias úteis nos valores | Valores diferentes por causa do feriado municipal de Salvador | BSB Asa Sul = 25; SSA Barra = 24 |
| `dFeriados` está desconectada | Conferir no modo Modelo | Nenhum relacionamento ligado a `dFeriados` | Confirmado no modo Modelo |
| `data_corte` está desconectada | Conferir no modo Modelo | Nenhum relacionamento ligado a `data_corte` | Confirmado no modo Modelo |
| Calendário marcado como tabela de datas | Conferir as propriedades de `dCalendario` | Tabela de datas marcada pela coluna `data` | Confirmado |
| Ordenação de meses e dias da semana | Visual com `mes_nome` e outro com `dia_semana_nome` | Ordem cronológica, não alfabética | Confirmado, incluindo `mes_abreviado` classificado por `mes_numero` |

| Filiais encerradas não acumulam dias úteis | Matriz de setembro/2026 com BSB Asa Norte e BSB Lago Norte | 0 dias úteis | 0 após a correção da medida |
