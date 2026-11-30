# Regras de negócio da Copa Energia (para a skill)

- A Copa Energia tem duas marcas e os arquivos da ANP as listam separadas:
  - cadastro `revendas.csv`: coluna DISTRIBUIDORA = `COPA ENERGIA` ou `LIQUIGAS`
  - pesquisa de preços `glp-AAAA-NN.csv`: coluna Bandeira = `COPA ENERGIA` ou `LIQUIGÁS`
  - vendas `GLP_Vendas_Historico.csv` + `GLP_Vendas_Atual.csv`: agente `COPA ENERGIA DISTRIBUIDORA DE GAS S A` e `LIQUIGÁS DISTRIBUIDORA S.A.`
- A Liquigás reporta vendas até nov/2022. De dez/2022 em diante o volume dela aparece sob COPA ENERGIA.
- Município é o par (UF, município): há nomes repetidos em estados diferentes.
- O cadastro de revendas é uma foto de hoje, sem situação (ativa ou não): cada linha é um vínculo revenda-distribuidora.
- A pesquisa de preços é amostra de poucas revendas. Não serve para contar revendas.
- Preço da Copa: use só o mês mais recente do levantamento, e some as duas bandeiras pela média ponderada pelo número de coletas.
- O mês mais recente das vendas é provisório (a ANP republica). "Últimos 12 meses fechados" são os 12 meses completos antes dele.
- Toneladas por revenda: toneladas de P13 vendidas ao mercado `REVENDA DE GLP` na janela, divididas pelos vínculos do cadastro, com as duas marcas somadas nas duas pontas.
- Unidades: vendas em mil toneladas; preço em R$ por 13 kg (coluna Valor de Venda); P13 é o botijão de 13 kg (coluna Código de Embalagem GLP = `P 13`); estado da venda é a UF de destino.
- Formatos: vendas em `latin1`, separador `;`, decimal com vírgula (com colunas em ordem diferente entre `GLP_Vendas_Historico.csv` e `GLP_Vendas_Atual.csv`); cadastro (`revendas.csv`) em `utf-8`, separador `;`; preços em `utf-8` com BOM (`utf-8-sig`), separador `;`, decimal com vírgula.
