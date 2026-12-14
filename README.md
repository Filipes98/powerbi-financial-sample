# Dashboard de Vendas — Financial Sample (Power BI)

Projeto prático do **1º desafio (Módulo 1)** da Formação Power BI Analyst (DIO), versionado como **Power BI Project (`.pbip`)** para manter diffs legíveis no Git.

## Status do projeto
- [x] Importação e limpeza no Power Query (`Financial Sample.xlsx` na pasta do repo, remoção do espaço em `Sales`, tipagem)
- [x] Modelagem simples (tabela única `financials`, hierarquia nativa de datas e moeda em USD)
- [x] Página 1 — Produtos e Segmentos
- [x] Página 2 — Países e Lucro
- [x] Página 3 — Distribuição por País e Segmento (mapas + segmentos)
- [x] Prints das 3 páginas adicionados ao repositório

## Estrutura das páginas
1. **Produtos e Segmentos:** segmentação de período (Ano/Mês), vendas por produto, preço médio de venda e evolução mensal por segmento.
2. **Países e Lucro:** KPIs de vendas e unidades vendidas, lucro por país, evolução mensal do lucro e ranking de vendas por país.
3. **Distribuição por País e Segmento:** lucro por segmento (pizza), vendas por segmento (colunas), mapa de lucro por país e mapa de vendas/unidades por país (com dicas de ferramenta).

## Principais insights (base 2013–2014, com recorte de 2014 citado na análise)
- **Concentração por produto:** no recorte de 2014, **Paseo** lidera em vendas (~US$ 27 Mi), seguido por **VTT** (~US$ 15 Mi) e **Amarilla** (~US$ 14 Mi). Em 2013–2014 completo, o top 3 em receita é Paseo (US$ 33,01 Mi), VTT (US$ 20,51 Mi) e Velo (US$ 18,25 Mi).
- **Preço médio vs. volume:** o maior faturamento do Paseo reflete volume, não maior ticket médio; em 2014, Amarilla apresenta a maior média de `Sale Price` (US$ 134,69).
- **Receita não garante lucro:** **Government** (US$ 52,50 Mi) e **Small Business** (US$ 42,43 Mi) lideram vendas e lucro, mas **Enterprise** (3.º em vendas, US$ 19,61 Mi) registra prejuízo (-US$ 0,61 Mi), que não aparece como fatia no gráfico de pizza.
- **Países em vendas:** Estados Unidos (US$ 25,03 Mi), Canadá (US$ 24,89 Mi), França (US$ 24,35 Mi), Alemanha (US$ 23,51 Mi) e México (US$ 20,95 Mi).

## Observações técnicas
- O arquivo de origem (`Financial Sample.xlsx`) fica no repositório para reprodução simples do desafio.
- Projeto salvo e versionado no formato Power BI Project (`.pbip`), conforme alternativa prevista nas instruções da DIO para quem não utiliza PowerPoint.
- Os números acima seguem a conferência feita na base/telas; se quiser ajustar algum arredondamento após a última checagem visual, basta atualizar esta seção.