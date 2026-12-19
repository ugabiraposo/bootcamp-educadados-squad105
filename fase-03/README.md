<div align="center">
  <img src="../assets/fase03-banner.png" alt="Squad 105 — Fase 03" width="100%">
</div>

# Fase 03 · Tempo

**Vamos bater a meta do mês e o que sustenta as vendas da rede?**

**Período:** 23 de novembro de 2026 a 05 de janeiro de 2027

[← Voltar ao Squad 105](../README.md)

## Sobre o desafio

A terceira fase do Bootcamp Educadados acrescenta a dimensão do **tempo** ao painel: ritmo, projeção e comparativos.

No dia 20 do mês, a diretoria da rede quer saber se vai fechar na meta. A planilha de projeção, porém, trata todas as unidades da mesma forma, sem considerar que algumas trabalham aos sábados e que cada cidade tem seus próprios feriados.

O desafio consiste em prever o fechamento do mês com o **calendário real de cada filial**, comparar os resultados com períodos anteriores e mostrar em quais serviços, dias e vendedores as vendas se concentram.

Seguimos com o estudo de caso da **Rede Aurora Odontologia**, empresa fictícia criada para o contexto do bootcamp.

<p align="center">
  <img src="../assets/aurora_branco_horizontal.png#gh-dark-mode-only" alt="Rede Aurora Odontologia" width="190">
  <img src="../assets/aurora_preto_horizontal.png#gh-light-mode-only" alt="Rede Aurora Odontologia" width="190">
</p>



## Nosso objetivo

Evoluir o **dashboard no Power BI** com duas novas páginas, em 1920 × 1080, que respondam no meio do mês se a meta será alcançada e ampliem a leitura de tempo e de concentração das vendas.

| Página | Pergunta que responde |
|:--|:--|
| **Meta e Projeção** | Vamos bater a meta de setembro? E a rede está crescendo? |
| **Serviços, Dias e Vendedores** | O que sustenta as vendas, quando a rede vende mais e quem está subindo? |

A análise contempla cinco frentes:

| Frente | Análise |
|:--|:--|
| **Ritmo e projeção** | Acumulado, meta, projeção de fechamento e ritmo necessário, pelos dias úteis de cada filial |
| **Comparativos** | Mesmo mês do ano anterior (YoY), mês anterior (MoM), acumulado do ano (YTD) e média móvel de 3 meses |
| **Concentração** | Curva ABC dos serviços e os que sustentam 80% das vendas |
| **Dias da semana** | Distribuição das vendas por dia da semana |
| **Vendedores** | Ranking com meta, % de atingimento e variação de posição em relação ao mês anterior |

## Regras de negócio

| Regra | Definição |
|:--|:--|
| **Data de corte** | O "hoje" do painel é 20/09/2026, escolhido em um filtro próprio. A base vai até 30/09/2026 |
| **Dia útil da filial** | Não é domingo nem feriado nacional, estadual ou municipal da filial. O sábado só conta quando `sabado_dia_util` = `Sim` |
| **Projeção de fechamento** | Realizado até a data de corte ÷ dias úteis decorridos × dias úteis do mês |
| **Ritmo necessário** | Quanto a filial precisa vender por dia útil restante para fechar o mês na meta |
| **Valores** | Vendas em valor líquido. A curva ABC usa o valor bruto dos itens (`valor_total`) |
| **Metas** | Meta da filial no nível `Produto` e meta do vendedor no nível `Vendedor` |
| **Filial nova** | Unidade sem base no ano anterior aparece como "Filial nova", sem crescimento infinito nem em branco |

## Visuais previstos

### Página 1 · Meta e Projeção

| Visual | Descrição |
|:--|:--|
| **Filtro "Hoje (data de corte)"** | Seleção única em lista suspensa, no topo da página, com 20/09/2026 escolhido |
| **Cartões do mês** | Vendas até o corte, meta, % da meta, projeção e ritmo necessário, com a projeção em verde ou vermelho |
| **Cartões de comparação** | YoY, MoM e YTD, com cor pelo sinal e indicação do período comparado |
| **Gráfico de ritmo do mês** | Realizado acumulado até a data de corte, linha da meta e projeção tracejada até o último dia |
| **Vendas por mês** | Colunas de 2026 e do ano anterior, de janeiro a setembro, com linha da média móvel de 3 meses |
| **Tabela por filial** | Dias úteis, acumulado, projeção, meta, se fecha na meta e YoY, ordenada pela projeção |

### Página 2 · Serviços, Dias e Vendedores

| Visual | Descrição |
|:--|:--|
| **Filtros e cartões** | Período, filial e grupo de serviço, com cartões de classe A, melhor dia da semana, vendedores que bateram a meta em todos os meses e maior subida no ranking |
| **Gráfico de Pareto** | Valor por serviço em ordem decrescente, colunas coloridas por classe, % acumulado e linha de 80% |
| **Tabela ABC** | Serviço, valor, % do total, % acumulado e classe, na mesma ordem do Pareto |
| **Mapa de calor** | Vendas por dia da semana e mês, ou semana do mês, em escala de cor |
| **Ranking de vendedores** | Vendas, meta, % da meta, posição e variação de posição, com setas de subida e queda |

## Base de dados

O projeto passa a utilizar **13 planilhas Excel**, com a inclusão da base de feriados:

- **Vendas:** `vendas` e `itens_venda`
- **Orçamentos:** `orcamentos` *(mantida da Fase 02)*
- **Dimensões:** `filiais`, `cidades`, `vendedores`, `profissionais`, `servicos`, `grupos_servico`, `calendario` e `feriados` *(novo nesta fase)*
- **Metas:** `metas_valor` e `metas_quantidade`

A preparação e a modelagem seguem o dicionário de dados disponibilizado no bootcamp, considerando as colunas e os relacionamentos válidos a partir da Fase 3.

> A coluna `dia_util` do calendário considera apenas fins de semana e feriados nacionais. Por isso, ela não serve para calcular os dias úteis de cada filial.

## Desenvolvimento

O desenvolvimento está organizado em quatro etapas:

1. **Preparação:** importação da base de feriados e revisão dos tipos no Power Query.
2. **Modelagem:** inclusão dos feriados no modelo, criação da tabela desconectada de data de corte e conferência dos relacionamentos e da ordenação do calendário.
3. **Indicadores:** novas medidas em DAX para dias úteis por filial, projeção, ritmo necessário, comparativos de tempo, curva ABC e ranking de vendedores.
4. **Visualização:** construção das duas novas páginas do dashboard.

### Desafios de DAX

| Desafio | Abordagem |
|:--|:--|
| Dias úteis por filial | Medida que cruza calendário, feriados e sábado útil da filial, sem coluna fixa de dia útil |
| Data de corte | Tabela de datas desconectada, lida pelas medidas sem alterar o filtro de período da página |
| Ritmo necessário | Valor que falta para a meta dividido pelos dias úteis restantes da filial |
| YoY em duas versões | Total da rede e "mesmas filiais", com a diferença entre as duas explicada na tela |
| YTD, MoM e média móvel | Funções de inteligência de tempo, com tratamento de meses sem venda e do mês incompleto |
| Curva ABC | Ranking e % acumulado em medida, para as classes mudarem conforme os filtros de filial e de período |
| Meta em todos os meses | Comparação entre os meses batidos e os meses com meta de cada vendedor |
| Variação no ranking | Posição do mês comparada com a posição do mês anterior |

### Desafios de visual

| Desafio | Abordagem |
|:--|:--|
| Ritmo do mês | Linha da meta distribuída pelos dias úteis |
| Mapa de calor | Cruzamento de dia da semana com semana do mês |
| Pequenos múltiplos | Comparação por regional entre o ano atual e o anterior |
| Tooltip por filial | Dias úteis do mês, dias decorridos, projeção e ritmo necessário |

## Entregáveis

| Entregável | Acesso |
|:--|:--|
| Dashboard interativo | ![Em breve](https://img.shields.io/badge/Em_breve-34454C?style=flat-square&logo=powerbi&logoColor=white) |
| Arquivo Power BI (`.pbix`) e respostas | ![Em breve](https://img.shields.io/badge/Em_breve-34454C?style=flat-square&logo=googledrive&logoColor=white) |

**Prazo de entrega:** 05 de janeiro de 2027, às 23:59.

## Materiais oficiais

| Recurso | Acesso |
|:--|:--|
| **Desafio da Fase 03** | [Plataforma Educadados](https://aulas.educadados.com.br/bootcamp/fases/3) |
| **Bases de dados e identidade visual** | [Google Drive](https://drive.google.com/drive/folders/1nLfQG5SabYKFH4ARgOyolPzSqRb2VVXc) |
| **Projeto original da logomarca** | [Figma](https://www.figma.com/design/RlCb3g2x0Ul6qalctSH0HV/Rede-Aurora-Odontologia-%E2%80%94-Logo?node-id=0-1&p=f) |

---

<p align="center">
  <sub>Squad 105 · Bootcamp Educadados · 2026–2027</sub>
  <br>
  <sub>Projeto estudantil</sub>
</p>
