<a href="https://felipeft.github.io/"><img src="assets/feitosa-pt.svg" width="100%" alt="Felipe Feitosa · Engenharia de dados"></a>

[English](README.md) · **Português**　 / 　[Portfólio](https://felipeft.github.io/) · [LinkedIn](https://www.linkedin.com/in/felipe-ft/) · [E-mail](mailto:felipeflw11@gmail.com)

Sou do Ceará e me formei em Engenharia de Computação na Universidade Federal do Ceará. Na Supremus Service, desenvolvo uma plataforma de gestão de assistência técnica. Aqui, o foco é engenharia de dados.

## Se o preço mudar amanhã, quanto custou o pedido de ontem?

Essa é uma das perguntas que guiaram a modelagem do [Hungry Foods](https://github.com/felipeft/hungry-foods-erp-database), um ERP fictício para uma distribuidora de alimentos.

No meu modelo, `products.unit_price` guarda o preço de catálogo. Já `order_details.unit_price` registra o preço na hora da venda. O desconto também fica no item. Assim, dá para refazer a conta de um pedido antigo mesmo depois de um reajuste.

Concluí a revisão das 12 tabelas até a terceira forma normal. Agora estou preparando o modelo físico para PostgreSQL.

[Ver o diagrama](https://github.com/felipeft/hungry-foods-erp-database/blob/main/docs/diagrams/logical-data-model.drawio.png) · [Ler a revisão de normalização](https://github.com/felipeft/hungry-foods-erp-database/blob/main/docs/normalization-review.md)

## Outros projetos

**[SQL Data Warehouse](https://github.com/felipeft/sql-data-warehouse-project)**　·　[Ver painel](https://app.powerbi.com/view?r=eyJrIjoiOGFkNjQ2ZDctOWE3Ni00MGI2LWJmYWMtYmJiOTZhNzRlYTU3IiwidCI6ImQzOGYwZDk4LWNhZjMtNDMwOS04YzY3LTllNGViNzY3ZTkwYyJ9)  
Parti de um projeto de estudo em SQL Server que integra dados de CRM e ERP. Acrescentei um modelo semântico e medidas DAX para analisar vendas, pedidos e ticket médio no Power BI.

**[Countries Data Pipeline](https://github.com/felipeft/countries-data-pipeline)**  
Escrevi um pipeline em Python que percorre as páginas de uma API, normaliza o JSON com Pandas e gera um CSV para comparar países.

**[Identificação de cargas elétricas](https://github.com/felipeft/tcc_nilm_identification)**　·　TCC na UFC  
Dá para identificar um aparelho pelo sinal elétrico? No meu TCC, usei medições de corrente e tensão, transformadas de Fourier e wavelets para treinar um classificador Random Forest.

Também trabalhei com [atrasos nas entregas da Olist](https://github.com/felipeft/Brazillian_e-commerce) e [estatísticas de jogadores da NBA](https://github.com/felipeft/nba_stat_predictor).
