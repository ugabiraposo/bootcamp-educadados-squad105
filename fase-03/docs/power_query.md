# Power Query

Esta documentação apresenta apenas o que mudou na preparação dos dados da Fase 03. As colunas, os tipos e as chaves já descritos no dicionário de dados (`00_dicionario_de_dados.xlsx`) e na documentação das fases anteriores não são repetidos aqui.

<!-- inserir print: ![Tratamento](./capturas/power_query.png) -->

> **observação:** a tipagem e os nomes das colunas seguem o dicionário de dados repassado pela Educadados, filtrando a coluna "A partir da" por **Fase 3**.

---

## O que mudou em relação à Fase 02

| Item | Fase 02 | Fase 03 | Motivo |
| --- | --- | --- | --- |
| Quantidade de bases | 12 planilhas | 13 planilhas | Inclusão de `feriados.xlsx` |
| Nova consulta | `fOrcamentos` e `dFuncionarios` | `dFeriados` | Calendário real de dias úteis por filial |
| Tabela de controle | — | `data_corte` | Selecionar o “hoje” do painel sem filtrar o período |

---

## Nova tabela

### dFeriados

A base `feriados.xlsx` foi importada dos materiais oficiais e teve os tipos revisados no Power Query. Não foi construída juntando outras planilhas.

Pontos conferidos:

- `data` como data;
- `codigo_cidade` como número inteiro, aceitando valores vazios nos feriados nacionais e estaduais;
- `abrangencia` como texto, com os valores usados pela medida de dias úteis;
- `uf` como texto;
- nenhuma coluna com tipo genérico restante.

> **informações:**
>
> - a tabela fica desconectada no modelo;
> - feriados nacionais valem para todas as filiais;
> - feriados estaduais valem para as filiais da UF indicada;
> - feriados municipais valem apenas para as filiais do `codigo_cidade` indicado;
> - a aplicação dessas regras acontece na medida `Dias Uteis Filial`, documentada em [`medidas.md`](medidas.md).

---

## Tabelas reaproveitadas

As demais consultas seguem a preparação e a tipagem já documentadas nas fases anteriores e no dicionário de dados. Nesta fase, foram conferidos os tipos das colunas de data e dos códigos usados nos relacionamentos e na medida de dias úteis.

> **lembrete:** `dCalendario[dia_util]` continua representando apenas fins de semana e feriados nacionais. A regra completa de dia útil por filial não é gravada no Power Query; ela é calculada em DAX conforme a filial em contexto.
