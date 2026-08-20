# Plataforma de BI para Draft de NBA Fantasy

## Descrição do Projeto
Uma solução de Business Intelligence de ponta-a-ponta projetada para otimizar a tomada de decisão em drafts de ligas de NBA Fantasy. O projeto automatiza a coleta, processamento, análise e visualização de dados, identificando jogadores subvalorizados (`sleepers`) e supervalorizados (`busts`) através de técnicas de mineração de dados.

## Contexto e Propósito
Desenvolvido originalmente para a disciplina de Mineração de Dados, o propósito principal desta plataforma é simplificar o complexo processo de draft, que exige a análise de estatísticas passadas, projeções futuras e percepção de mercado. O sistema consolida dezenas de métricas para entregar um dashboard interativo focado no valor estratégico dos atletas.

## Principais Funcionalidades
- **Pipeline de Dados Automatizado:** ETL robusto transformando dados brutos em tabelas otimizadas para análise.
- **Mineração de KPIs Estratégicos:** Cálculo de métricas avançadas, como `Value_vs_ADP`, para avaliação de mercado.
- **Dashboard Interativo:** Interface em Power BI permitindo busca de jogadores, comparação de perfis e visualização de alvos para o draft.
- **Governança de Dados:** Implementação da arquitetura Medallion (Bronze, Silver, Gold).

## Tecnologias Utilizadas
- **Plataforma de Dados:** Databricks
- **Processamento:** Apache Spark (PySpark), SQL
- **Armazenamento:** Delta Lake, Databricks Volumes
- **Visualização (BI):** Microsoft Power BI
- **Linguagem:** Python (Jupyter Notebooks)

## Estrutura do Projeto
- `src/notebooks/01_bronze_ingestion.ipynb`: Ingestão de dados brutos (CSV) sem tratamento para a camada Bronze.
- `src/notebooks/02_silver_transfomation.ipynb`: Limpeza, padronização, junção de fontes e geração de tabelas dimensões e fatos na camada Silver.
- `src/notebooks/03_gold.ipynb`: Aplicação de regras de negócio, cálculo de KPIs e geração das tabelas agregadas finais na camada Gold.
- `docs/Trabalho de conclusão - Rhian Mendes Souza.pdf`: Documentação acadêmica original do projeto.
- `data/raw/`: Diretório destinado ao armazenamento dos arquivos CSV brutos extraídos.
- `dashboards/`: Diretório destinado ao armazenamento do arquivo Power BI (`.pbix`).

## Arquitetura
A solução utiliza a **Arquitetura Medallion** construída no Databricks:
- **🥉 Camada Bronze:** Armazena os dados originais no formato bruto.
- **🥈 Camada Silver:** Consolida a chave de junção universal (`Player_Key`), normaliza nomes, limpa e converte tipos de dados.
- **🥇 Camada Gold:** Contém os dados prontos para consumo com KPIs projetados, formatados em modelo estrela para o Power BI.

## Fontes de Dados
O pipeline ingere arquivos estáticos no formato CSV:
- **Kaggle:** `players.csv` (informações biográficas e IDs).
- **Métricas Externas:** `2024 - NBA Player Stats.csv` (estatísticas passadas), `nba_projections_2025_26.csv` (projeções) e `FantasyPros_2025_Overall_NBA_ADP_Rankings.csv` (Average Draft Position).
- **Auxiliar:** `country_codes.csv` (mapeamento de códigos de países para geração de URLs de bandeiras).

## Pré-requisitos
- Conta e workspace configurados no Databricks.
- Microsoft Power BI Desktop instalado.
- Arquivos de dados CSV descritos em Fontes de Dados.

## Configuração
1. Configure um Volume no Databricks com o caminho: `/Volumes/workspace/nba_lakehouse_bronze/raw/`.
2. Faça o upload manual de todos os arquivos CSV originais para este diretório. (Você pode usar o diretório `data/raw/` como staging local).

## Uso
1. **Camada Bronze:** Execute o notebook `src/notebooks/01_bronze_ingestion.ipynb` para carregar os arquivos CSV brutos para as tabelas Delta iniciais.
2. **Camada Silver:** Execute o notebook `src/notebooks/02_silver_transfomation.ipynb` para processar e estruturar as tabelas em dimensões e fatos limpos.
3. **Camada Gold:** Execute o notebook `src/notebooks/03_gold.ipynb` para aplicar a lógica de negócio e gerar as métricas de ranqueamento.
4. **Visualização:** Com o Power BI, conecte-se ao seu workspace do Databricks e importe as tabelas geradas na camada Gold. (Nota: O arquivo do painel original, referenciado na documentação anterior como `NBA_Fantasy_Draft.pbix`, deve ser fornecido por você ou recriado a partir destas tabelas e colocado no diretório `dashboards/`).

## Regras de Negócio e KPIs
- **`Fantasy_Score_Projected`**: Pontuação de projeção baseada em fórmula com pesos customizados: `(PTS*1) + (TRB*1.2) + (AST*1.5) + (STL*3) + (BLK*3) - (TOV*1)`. Usada para ranquear o valor interno de cada jogador no sistema.
- **`Value_vs_ADP`**: O verdadeiro "valor" de um jogador, calculado por `(ADP_Rank - Fantasy_Rank)`. Valores positivos altos indicam um jogador subvalorizado pelo mercado (`sleeper`), enquanto valores negativos altos indicam um jogador supervalorizado (`bust`).

## Limitações Conhecidas
- O pipeline atualmente exige atualização via inserção manual de arquivos estáticos no Databricks Volume.
- O arquivo visual do Power BI (`.pbix`) e os arquivos de dados CSV originais não se encontram presentes no repositório.
