# OCI AI Data Platform

## 🎯 **Objetivos**

Descobrir como utilizar de forma prática o serviço OCI AI Data Platform, criando um pipeline de ponta a ponta, importando e trabalhando com arquivos CSV, realizando transformações, criando a estrutura medalhão, criando agents e disponibilizando os resultados finais em um Autonomous Database. 

O que você aprenderá:

- Preparar a infraestrutura do OCI AI Data Platform.
- Criar catálogo, volume, workspace e cluster Spark.
- Carregar um dataset CSV para o AIDP.
- Realizar verificações de qualidade e análise exploratória dos dados.
- Criar as camadas da arquitetura medalhão com PySpark.
- Replicar datasets já processados para o Autonomous Database.
- Orquestrar notebooks sequencialmente por meio de Workflow.
- Criar e configurar agents

### _**Aproveite sua experiência na Oracle Cloud!**_

## 📌 Introdução

> **O laboratório implementa um pipeline de dados em camadas. O processamento é realizado no OCI AI Data Platform com notebooks e Spark. Neste workshop, trabalharemos um dataset CSV, processaremos os dados usando o AIDP e, por fim, disponibilizaremos os dados em um Autonomous Database na OCI e criaremos um agent simples.** 

# **Parte 1 - Hands On AI Data Platform**

Abra o Claude Code local na pasta do workshop ou envie ao Claude o link do Markdown. Use a mesma sessão para aproveitar os nomes já resolvidos. Se já concluiu o Laboratório 0, reutilize a conexão. Se estiver começando do zero, siga a instalação e a autenticação do Laboratório 0. Depois de criar a instância, informe ao Claude a região, o OCID e o workspace inicial. Complete o teste de conexão da etapa 8 quando o cluster da etapa 6 estiver disponível. [Markdown do Laboratório 1](https://github.com/Isanjos/aidp-training/blob/main/aidataplatform/aidataplatform.md)

Em cada etapa, escolha **Faça no Claude** para executar pelo Claude Code ou siga os passos e prints do Console. Você pode alternar entre os caminhos. Se já criou um recurso pela tela, informe seu nome ao Claude para reutilizá-lo.

Para provisionar pelo Claude, tenha o **OCI CLI** disponível. Na seção **Se você vai criar recursos pelo Claude** do Laboratório 0 estão as políticas IAM para criar o AIDP e o Autonomous Database, o caminho no Console para configurá-las e as permissões do Workbench. [Laboratório 0 — Configuração Claude](https://isanjos.github.io/aidp-training/?lab=configuracao-claude)

Substitua cada `<SUBSTITUA AQUI>` pelo valor da linha, quando aparecer. Os prompts usam o ambiente do workshop. Use o perfil OCI local e forneça senhas e wallets apenas nos controles seguros do Console ou em uma credencial já configurada.

## **1️⃣ Preparação da infraestrutura**

Antes de iniciar o Hands On, prepare os recursos necessários:

**Faça no Claude · Instância AIDP**

```text
<copy>
Provisione a instância Oracle AI Data Platform do Laboratório 1 pelo OCI CLI.
Perfil OCI do Laboratório 0: <SUBSTITUA AQUI>
Região OCI: <SUBSTITUA AQUI>
OCID do compartimento OCI: <SUBSTITUA AQUI>
Nome da instância: <SUBSTITUA AQUI>
Nome do workspace inicial: workspace01
Procure a instância pelo nome nesse compartimento e reutilize se já existir. Se não existir,
execute oci ai-data-platform ai-data-platform create com o perfil e a região acima,
o nome informado, workspace inicial workspace01 e AI Features desabilitado por enquanto.
Acompanhe a solicitação de trabalho até o fim e retorne o estado, o OCID e o workspace inicial.
Se faltar permissão, informe a operação recusada para eu pedir acesso ao administrador.
</copy>
```

1.  Crie **uma instância AI Data Platform**.
![Link AIDP](images/link_aidp.png)

Dê um nome à sua instância e use **workspace01** como workspace inicial. Confira as políticas do serviço conforme a configuração IAM do Laboratório 0. Você pode deixar **AI Features** para a etapa de agentes.

![Form01](images/form01.png)

![Form02](images/form02.png)

> **⚠️ ATENÇÃO:** A criação da sua instância AIDP deve demorar cerca de uns 10 minutos para conclusão.

**Faça no Claude · Autonomous Database 26ai**

```text
<copy>
Provisione o Autonomous AI Database Serverless 26ai do laboratório pelo OCI CLI.
Use o mesmo perfil, região e compartimento da instância AIDP.
Nome do banco: <SUBSTITUA AQUI>
Modalidade aprovada (Always Free ou paga com ECPU e armazenamento definidos): <SUBSTITUA AQUI>
OCID do segredo OCI Vault existente com a senha ADMIN: <SUBSTITUA AQUI>
Procure o banco pelo nome e reutilize se for compatível. Se precisar criar, execute
oci db autonomous-database create, com workload Lakehouse (LH), versão 26ai e --secret-id.
Respeite a modalidade indicada. Se a região não oferecer essa modalidade ou se ECPU e armazenamento
de uma modalidade paga estiverem em aberto, peça os valores antes de criar.
Acompanhe até AVAILABLE e retorne o nome, a versão, o estado e o OCID do banco.
</copy>
```

2.  Crie **um Autonomous Database**

![Link ADB](images/link_adb.png)

No Console, crie um **Autonomous AI Database Serverless** com workload **Lakehouse**. Escolha a modalidade **Always Free**, se disponível no compartimento e na região do workshop, ou use ECPU e armazenamento aprovados pelo instrutor para a modalidade paga.

![Form01_ADB](images/form01_adb.png)

> **⚠️ ATENÇÃO:** Garanta que a versão do Autonomous Database seja 26ai.

![Form02_ADB](images/form02_adb.png)

Defina uma senha **ADMIN** única no Console. Confira a modalidade, a capacidade e o armazenamento e clique em **Create**. A senha visível no print é um exemplo de preenchimento.

![Form03_ADB](images/form03_adb.png)

> **⚠️ ATENÇÃO:** A criação da sua instância do Autonomous Database deve demorar cerca de 5 minutos para ser concluída.

**Faça no Claude · Catálogo Standard**

```text
<copy>
Use Ask AIDP com a conexão do Laboratório 0. Crie ou reutilize o catálogo Standard demo.
Confirme pelo AIDP o nome, o tipo e se o schema default está disponível.
</copy>
```

3.  Retorne à instância do AIDP e crie **um catálogo Standard**.

![caminho_aidp01](images/caminho_aidp01.png)

Clique em **Master Catalog**, depois em **Create Catalog**, dê o nome **demo** ao seu catálogo e clique em **Create**.

![catalog_create](images/catalog_create.png)

**Faça no Claude · Volume vol01**

```text
<copy>
Crie ou reutilize o volume virtual Standard vol01 no schema default do catálogo demo.
Confirme o caminho /Volumes/demo/default/vol01 e se posso acessá-lo no workspace do laboratório.
</copy>
```

4.  Clique no catálogo demo, no schema default, escolha volumes e crie **um volume virtual Standard** clicando no botão de + (próximo ao campo de filtragem). Dê o nome de vol01

![volume01](images/volume01.png)

**Faça no Claude · Workspace workspace01**

```text
<copy>
Crie ou reutilize o workspace workspace01 na instância do laboratório com acesso ao catálogo demo.
Confirme o resultado e informe o ID do workspace para as próximas etapas.
</copy>
```

5.  Em **Workspaces**, abra **workspace01** se ele já foi criado junto com a instância. Caso contrário, clique em **+** e crie o workspace com esse nome.

![workspace01](images/workspace01.png)

**Faça no Claude · Cluster Spark spark01**

```text
<copy>
No workspace workspace01, provisione o cluster Spark spark01 pelo AIDP.
Configuração de compute aprovada pelo instrutor: <SUBSTITUA AQUI>
Reutilize o cluster se já existir. Se estiver parado, inicie-o com a configuração aprovada e
aguarde ficar ACTIVE. Informe o ID e o estado para as próximas etapas.
</copy>
```

6.  Após concluida a criação do workspace, clique no mesmo, e na aba do canto esquerdo selecione compute. Crie **um cluster Spark**, clicando no botão de + (próximo ao campo de filtragem). Dê o nome de spark01.

![compute_spark01](images/compute_spark01.png)

**Faça no Claude · Conexão adb01**

```text
<copy>
Configure o catálogo externo adb01 para o Autonomous Database 26ai do laboratório,
usando o serviço Medium. Use uma conexão ou credencial segura existente, se disponível.
Se precisar informar a wallet ou a senha, guie-me no formulário Master Catalog → Create Catalog
→ External. Depois, valide a conexão com uma consulta de leitura e mostre o resultado.
</copy>
```

7.  Faça a integração do Autonomous Database com o AIDP, através da aba Master Catalog

Clique em create catalog, escolha o tipo external.

Na tela de detalhes do seu Autonomous Database, clique em **Database Connection** e faça o download de sua wallet

![autonomous_connection](images/autonomous_connection.png)

Defina uma senha própria para proteger a wallet e guarde-a localmente.

Dê o nome de **adb01** ao catálogo, faça o upload da wallet no formulário do AIDP, escolha o serviço **Medium** e preencha as demais informações conforme o print abaixo.

![aidp_adb_connect](images/aidp_adb_connect.png)

**Faça no Claude · Teste de conexão antes de começar**

```text
<copy>
Use Ask AIDP para executar aidp_check_connection com includeCluster=true no workspace workspace01
e no cluster spark01. Localize os IDs pelos nomes autorizados nesta sessão ou peça os campos que faltam.
Confirme os nomes e estados. Se o cluster estiver parado, avise antes de tentar executar notebooks.
</copy>
```

8.  Inicie o Hands On.

## **2️⃣ Criação da camada Bronze**

**Faça no Claude · Ingestão Bronze**

```text
<copy>
No workspace workspace01, crie e execute notebook_bronze no cluster spark01. Use a célula Bronze
deste Markdown e os arquivos do workshop orders.csv, customers.csv e politica_trocas.pdf.
Grave os arquivos no volume /Volumes/demo/default/vol01. Leia os CSVs com cabeçalho e separador ponto
e vírgula. Grave demo.bronze.orders e demo.bronze.customers como Delta. Se já houver tabelas ou arquivos
com esses nomes, confirme o destino antes de substituir. Mostre as duas contagens e confirme o PDF.
</copy>
```

No canto esquerdo da tela, clique em workspace01, e crie um novo notebook clicando no botão de + (próximo ao campo de filtragem). O primeiro passo será fazer o download dos arquivos `orders.csv` e `customers.csv`, carregá-los com Spark e persistir os dados como tabelas Delta na camada Bronze.

![notebook01](images/notebook01.png)

Renomeie o seu notebook para **notebook_bronze** (clique no **lápis**, altere o nome e pressione **Enter**) e cole o código abaixo na célula. Após colar o código, pressione **Ctrl + S** para salvá-lo.

![notebook02](images/notebook02.png)

``` python
import os
import urllib.request

orders_url = "https://raw.githubusercontent.com/caiogusto2/workshop-dataplatform/main/aidataplatform/arquivos_csv/orders.csv"
customers_url = "https://raw.githubusercontent.com/caiogusto2/workshop-dataplatform/main/aidataplatform/arquivos_csv/customers.csv"
politica_trocas_url = "https://raw.githubusercontent.com/caiogusto2/workshop-dataplatform/main/aidataplatform/arquivos_rag/politica_trocas.pdf"

# Substitua pelo caminho do volume criado no catálogo
tmp_dir = "/Volumes/demo/default/vol01"
os.makedirs(tmp_dir, exist_ok=True)

orders_file = os.path.join(tmp_dir, "orders.csv")
customers_file = os.path.join(tmp_dir, "customers.csv")
politica_trocas_file = os.path.join(tmp_dir, "politica_trocas.pdf")

urllib.request.urlretrieve(orders_url, orders_file)
urllib.request.urlretrieve(customers_url, customers_file)
urllib.request.urlretrieve(politica_trocas_url, politica_trocas_file)

df_orders = (
    spark.read
    .option("header", "true")
    .option("inferSchema", "true")
    .option("sep", ";")
    .csv(orders_file)
)

df_customers = (
    spark.read
    .option("header", "true")
    .option("inferSchema", "true")
    .option("sep", ";")
    .csv(customers_file)
)

spark.sql("CREATE CATALOG IF NOT EXISTS demo")
spark.sql("CREATE SCHEMA IF NOT EXISTS demo.bronze")

(
    df_orders.write
    .mode("overwrite")
    .option("overwriteSchema", "true")
    .saveAsTable("demo.bronze.orders")
)

(
    df_customers.write
    .mode("overwrite")
    .option("overwriteSchema", "true")
    .saveAsTable("demo.bronze.customers")
)

print("Created Delta tables:")
print("demo.bronze.orders")
print("demo.bronze.customers")
```

Para rodar o seu notebook, anexe um cluster spark e clique em run all

![notebook03](images/notebook03.png)

Caso tenha sucesso, o seguinte log será apresentado na tela.

![notebook04](images/notebook04.png)

### **➡️ Análise exploratória da camada Bronze**

**Faça no Claude · Qualidade da Bronze**

```text
<copy>
Adicione uma célula de qualidade ao notebook_bronze e execute apenas essa célula.
Reporte estrutura, amostras com e-mails ocultos, contagens, nulos, mínimos, máximos e médias de
ORDER_TOTAL, COST_OF_DELIVERY e CREDIT_LIMIT. Confira duplicidades por CUSTOMER_ID e ORDER_ID em
orders e por CUSTOMER_ID em customers. Use as tabelas demo.bronze do laboratório.
</copy>
```

Após o carregamento, clique no botão **+ Add a new cell** (logo abaixo do parágrafo existente no notebook) para adicionar uma nova célula e executar verificações de estrutura, amostras, valores nulos, estatísticas e duplicidades.

Copie e cole o código abaixo em uma nova célula do notebook e pressione **Ctrl + Enter** para executar apenas essa célula.

``` python
print("=== DESCRIBE TABLE: demo.bronze.orders ===")
spark.sql("DESCRIBE TABLE demo.bronze.orders").show(200, truncate=False)

print("=== DESCRIBE TABLE: demo.bronze.customers ===")
spark.sql("DESCRIBE TABLE demo.bronze.customers").show(200, truncate=False)

spark.sql("SELECT * FROM demo.bronze.orders LIMIT 10").show(10, truncate=False)
spark.sql("SELECT * FROM demo.bronze.customers LIMIT 10").show(10, truncate=False)

spark.sql("""
SELECT
  COUNT(*) AS row_count,
  SUM(CASE WHEN CUSTOMER_ID IS NULL THEN 1 ELSE 0 END) AS customer_id_nulls,
  SUM(CASE WHEN ORDER_ID IS NULL THEN 1 ELSE 0 END) AS order_id_nulls,
  SUM(CASE WHEN ORDER_DATE IS NULL THEN 1 ELSE 0 END) AS order_date_nulls,
  SUM(CASE WHEN ORDER_TOTAL IS NULL THEN 1 ELSE 0 END) AS order_total_nulls,
  SUM(CASE WHEN COST_OF_DELIVERY IS NULL THEN 1 ELSE 0 END) AS cost_of_delivery_nulls,
  MIN(ORDER_TOTAL) AS min_order_total,
  MAX(ORDER_TOTAL) AS max_order_total,
  AVG(ORDER_TOTAL) AS avg_order_total,
  MIN(COST_OF_DELIVERY) AS min_cost_of_delivery,
  MAX(COST_OF_DELIVERY) AS max_cost_of_delivery,
  AVG(COST_OF_DELIVERY) AS avg_cost_of_delivery
FROM demo.bronze.orders
""").show(truncate=False)

spark.sql("""
SELECT
  COUNT(*) AS row_count,
  SUM(CASE WHEN CUSTOMER_ID IS NULL THEN 1 ELSE 0 END) AS customer_id_nulls,
  SUM(CASE WHEN CUST_FIRST_NAME IS NULL THEN 1 ELSE 0 END) AS cust_first_name_nulls,
  SUM(CASE WHEN CUST_LAST_NAME IS NULL THEN 1 ELSE 0 END) AS cust_last_name_nulls,
  SUM(CASE WHEN CUST_EMAIL IS NULL THEN 1 ELSE 0 END) AS cust_email_nulls,
  SUM(CASE WHEN CREDIT_LIMIT IS NULL THEN 1 ELSE 0 END) AS credit_limit_nulls,
  MIN(CREDIT_LIMIT) AS min_credit_limit,
  MAX(CREDIT_LIMIT) AS max_credit_limit,
  AVG(CREDIT_LIMIT) AS avg_credit_limit
FROM demo.bronze.customers
""").show(truncate=False)

spark.sql("""
SELECT CUSTOMER_ID, ORDER_ID, COUNT(*) AS cnt
FROM demo.bronze.orders
GROUP BY CUSTOMER_ID, ORDER_ID
HAVING COUNT(*) > 1
ORDER BY cnt DESC
""").show(truncate=False)

spark.sql("""
SELECT CUSTOMER_ID, COUNT(*) AS cnt
FROM demo.bronze.customers
GROUP BY CUSTOMER_ID
HAVING COUNT(*) > 1
ORDER BY cnt DESC
""").show(truncate=False)
```

Caso a execução tenha sucesso, os seguintes resultados aparecerão com a análise dos dados recém-importados.
![notebook05](images/notebook05.png)

## **3️⃣ Criação da camada Silver**

**Faça no Claude · Transformação Silver**

```text
<copy>
No workspace workspace01, crie e execute notebook_silver no spark01. Use o código da etapa Silver
deste Markdown. Faça o inner join de demo.bronze.orders e demo.bronze.customers por CUSTOMER_ID.
Mantenha CUSTOMER_CLASS do cadastro e renomeie a classe de orders para ORDER_CUSTOMER_CLASS.
Grave demo.silver.customers_orders em Delta. Confirme antes de substituir uma tabela existente.
Mostre o esquema, a contagem resultante e quantos pedidos ficaram sem correspondência.
</copy>
```

Seguindo os mesmos passos da etapa anterior, crie um novo notebook para a camada Silver. Dê o nome de **notebook_silver**. Nesta etapa, as tabelas `orders` e `customers` da Bronze são combinadas pelo campo `CUSTOMER_ID`.

``` python
from pyspark.sql.functions import col

df_orders = spark.table("demo.bronze.orders")
df_customers = spark.table("demo.bronze.customers")

spark.sql("CREATE SCHEMA IF NOT EXISTS demo.silver")

df_join = (
    df_orders.alias("o")
    .join(df_customers.alias("c"), on="CUSTOMER_ID", how="inner")
)

df_silver = df_join.select(
    col("CUSTOMER_ID"), col("ORDER_ID"), col("ORDER_DATE"),
    col("ORDER_MODE"), col("ORDER_STATUS"), col("ORDER_TOTAL"),
    col("SALES_REP_ID"), col("PROMOTION_ID"), col("WAREHOUSE_ID"),
    col("DELIVERY_TYPE"), col("COST_OF_DELIVERY"),
    col("WAIT_TILL_ALL_AVAILABLE"), col("DELIVERY_ADDRESS_ID"),
    col("o.CUSTOMER_CLASS").alias("ORDER_CUSTOMER_CLASS"),
    col("CARD_ID"), col("INVOICE_ADDRESS_ID"), col("CUST_FIRST_NAME"),
    col("CUST_LAST_NAME"), col("NLS_LANGUAGE"), col("NLS_TERRITORY"),
    col("CREDIT_LIMIT"), col("CUST_EMAIL"), col("ACCOUNT_MGR_ID"),
    col("CUSTOMER_SINCE"), col("c.CUSTOMER_CLASS").alias("CUSTOMER_CLASS"),
    col("SUGGESTIONS"), col("DOB"), col("MAILSHOT"),
    col("PARTNER_MAILSHOT"), col("PREFERRED_ADDRESS"), col("PREFERRED_CARD")
)

df_silver.printSchema()
df_silver.show(10, truncate=False)

(
    df_silver.write
    .mode("overwrite")
    .option("overwriteSchema", "true")
    .saveAsTable("demo.silver.customers_orders")
)
```
![notebook06](images/notebook06.png)

### **➡️ Análise exploratória da Silver**

**Faça no Claude · Qualidade da Silver**

```text
<copy>
Adicione e execute apenas uma célula de análise em notebook_silver. Para demo.silver.customers_orders,
mostre contagem de linhas e colunas, nulos por coluna, ORDER_ID duplicado, clientes distintos e
estatísticas descritivas. Retorne o resumo sem mostrar valores de e-mail.
</copy>
```

Conforme o notebook anterior, crie uma nova célula ainda dentro do **notebook_silver** e cole o conteúdo abaixo:
``` python
import pyspark.sql.functions as F

df_analyze = spark.table("demo.silver.customers_orders")

print(f"Rows: {df_analyze.count()}")
print(f"Columns: {len(df_analyze.columns)}")

df_analyze.select([
    F.count(F.when(F.col(c).isNull(), c)).alias(c)
    for c in df_analyze.columns
]).show(truncate=False)

(
    df_analyze.groupBy("ORDER_ID")
    .count()
    .filter(F.col("count") > 1)
    .show(truncate=False)
)

(
    df_analyze
    .agg(F.countDistinct("CUSTOMER_ID").alias("distinct_customers"))
    .show()
)

df_analyze.describe().show(truncate=False)
```
![notebook07](images/notebook07.png)

## **4️⃣ Criação da camada Gold**

**Faça no Claude · Indicadores Gold**

```text
<copy>
No workspace workspace01, crie e execute notebook_gold no spark01. A partir de
demo.silver.customers_orders, normalize CUSTOMER_CLASS em CUSTOMER_CLASS_NORM com maiúsculas e
espaços padronizados. Agrupe por classe e calcule total_orders, total_sales e avg_order_value,
arredondando vendas e ticket médio para duas casas. Grave demo.gold.customer_class_agg_review em Delta,
com confirmação se já existir. Mostre os indicadores e confira a contagem de pedidos contra a Silver.
</copy>
```

Seguindo os mesmos passos da etapa anterior, crie um novo notebook chamado **notebook_gold**. A camada Gold normaliza `CUSTOMER_CLASS` e agrega os pedidos para produzir indicadores de quantidade, vendas e ticket médio.

``` python
import pyspark.sql.functions as F

spark.sql("CREATE SCHEMA IF NOT EXISTS demo.gold")

df_silver = spark.table("demo.silver.customers_orders")

df_norm = (
    df_silver
    .withColumn(
        "CUSTOMER_CLASS_NORM",
        F.trim(
            F.regexp_replace(
                F.regexp_replace(F.upper(F.col("CUSTOMER_CLASS")), u"\u00A0", " "),
                r"\s+",
                " "
            )
        )
    )
)

df_gold = (
    df_norm
    .groupBy("CUSTOMER_CLASS_NORM")
    .agg(
        F.count("ORDER_ID").alias("total_orders"),
        F.round(F.sum("ORDER_TOTAL"), 2).alias("total_sales"),
        F.round(F.avg("ORDER_TOTAL"), 2).alias("avg_order_value")
    )
    .orderBy(F.col("total_orders").desc())
)

df_gold.show(truncate=False)

(
    df_gold.write
    .mode("overwrite")
    .option("overwriteSchema", "true")
    .saveAsTable("demo.gold.customer_class_agg_review")
)

spark.table("demo.gold.customer_class_agg_review").show(truncate=False)
```
![notebook08](images/notebook08.png)

## **5️⃣ Escrita no Autonomous Database**

**Faça no Claude · Replicação para o Autonomous Database**

```text
<copy>
Crie notebook_adb no workspace workspace01. Antes de gravar, confirme o catálogo externo adb01
e verifique se as tabelas de destino já existem. Replique demo.silver.customers_orders para
adb01.ADMIN.CUSTOMERS_ORDERS e demo.gold.customer_class_agg_review para adb01.ADMIN.CUSTOMER_CLASS_AGG_REVIEW.
Se já houver tabela de destino, apresente uma estratégia de atualização e aguarde minha confirmação.
Execute no spark01 e compare as contagens da origem e do destino.
</copy>
```

Por fim, vamos replicar e escrever as tabelas `demo.silver.customers_orders` e `demo.gold.customer_class_agg_review` no Autonomous Database mapeado anteriormente. Outros exemplos podem ser encontrados na página https://github.com/oracle-samples/oracle-aidp-samples/tree/main

Crie um novo notebook e dê o nome de **notebook_adb**; copie e cole o código abaixo.

Execute o notebook e os dados serão replicados para o Autonomous Database previamente configurado com o AIDP.

``` python
# ------------------------------------------------------------
# Silver
# ------------------------------------------------------------

silver_df = spark.table("demo.silver.customers_orders")

silver_df.show(10, truncate=False)

silver_df.write.saveAsTable("adb01.ADMIN.CUSTOMERS_ORDERS")

print("Silver carregada com sucesso!")


# ------------------------------------------------------------
# Gold
# ------------------------------------------------------------

gold_df = spark.table("demo.gold.customer_class_agg_review")

gold_df.show(truncate=False)

gold_df.write.saveAsTable("adb01.ADMIN.CUSTOMER_CLASS_AGG_REVIEW")

print("Gold carregada com sucesso!")
```
![notebook09](images/notebook09.png)

**Faça no Claude · Validação no Autonomous Database**

```text
<copy>
Adicione e execute só a célula de validação do notebook_adb. Use o conector aidataplatform com
catalog.id adb01 e SQL enviado ao banco. Teste CUSTOMER_ID = 749998 na tabela CUSTOMERS_ORDERS
e CUSTOMER_CLASS_NORM = 'PRIME' em CUSTOMER_CLASS_AGG_REVIEW. Retorne se cada filtro encontrou
registros, com as contagens.
</copy>
```

Apenas para teste, crie uma nova célula e faça uma consulta nas tabelas recém-carregadas no Autonomous Database. Copie e cole o código abaixo:

``` python
alh_df_silver = spark.read.format("aidataplatform") \
    .option("catalog.id", "adb01") \
    .option("pushdown.sql", "SELECT * FROM ADMIN.CUSTOMERS_ORDERS WHERE CUSTOMER_ID = 749998") \
    .load()

alh_df_silver.show()

alh_df_gold = spark.read.format("aidataplatform") \
    .option("catalog.id", "adb01") \
    .option("pushdown.sql", "SELECT * FROM ADMIN.CUSTOMER_CLASS_AGG_REVIEW WHERE CUSTOMER_CLASS_NORM = 'PRIME'") \
    .load()

alh_df_gold.show()
```
![notebook10](images/notebook10.png)

## **6️⃣ Orquestração com Workflow**

**Faça no Claude · Criação do workflow**

```text
<copy>
Crie ou reutilize job01 no workspace workspace01 usando spark01. Configure as dependências
notebook_bronze → notebook_silver → notebook_gold → notebook_adb. Confirme os caminhos dos notebooks,
a ordem e o tratamento da etapa ADB quando as tabelas já existem. Retorne o ID do job.
</copy>
```

Por fim, clique no canto esquerdo em **Workflow > Create Job**, dê o nome de **job01** e configure as quatro atividades em sequência, associando cada uma aos notebooks criados para as camadas:

``` text
notebook_bronze  ->  notebook_silver  ->  notebook_gold  ->  notebook_adb
```

![workflow01](images/workflow01.png)

**Faça no Claude · Execução e acompanhamento do workflow**

```text
<copy>
Verifique que job01 pode rodar com segurança sobre os destinos existentes. Se notebook_adb ainda criar
tabelas que já existem, pare e indique o ajuste necessário. Quando a estratégia estiver definida,
execute job01, acompanhe até o estado final e mostre o ID da execução e o estado das quatro tarefas.
Se falhar, indique a primeira tarefa com erro.
</copy>
```

Antes de executar, confira os destinos de `notebook_adb`. Se já executou esse notebook na etapa 5, as tabelas do ADB já existem e o código de criação inicial vai falhar ao tentar criá-las novamente. Use o prompt acima para definir e validar a atualização dos destinos antes da reexecução. Depois, acompanhe as quatro tarefas na aba **Runs**.

![workflow02](images/workflow02.png)

![workflow03](images/workflow03.png)

**Faça no Claude · Agendamento opcional**

```text
<copy>
Prepare um agendamento para job01 depois de validar uma reexecução bem-sucedida.
Frequência e horário: <SUBSTITUA AQUI>
Fuso horário: <SUBSTITUA AQUI>
Mostre a próxima execução prevista e aguarde minha confirmação antes de ativar o agendamento.
</copy>
```

Caso haja interesse em agendar a execução do workflow, isso pode ser feito na aba de configuração do job, clicando em **Details** e **Schedule**. O job também pode ser acionado por meio de APIs e SDKs.

![workflow04](images/workflow04.png)

## **7️⃣ Criação de Agents**

Uma vez que tenhamos os datasets populados dentro do AIDP conseguimos criar facilmente agents. Nosso agent terá o objetivo de responder perguntas sobre os clientes da base processada e nossa politica de devolução de produtos.

**Faça no Claude · Habilitação de AI Features**

```text
<copy>
Verifique se AI Features está ativo na instância do laboratório e se o banco habilitado é compatível.
Se precisar habilitar, guie-me em Home → Enable AI Features com o Autonomous AI Lakehouse compatível
com esta instância. Confirme o estado antes de partir para a Knowledge Base.
</copy>
```

Primeiramente vamos habilitar o uso dos agents dentro da nossa instância AIDP. Clique na home do AIDP no canto esquerdo e na tela enable AI Features, utilize o banco de dados criado anteriormente para habilitação da funcionalidade

![ajuste01](images/ajuste01.png)

**Faça no Claude · Knowledge Base e ingestão do PDF**

```text
<copy>
Crie ou reutilize a Knowledge Base pdf01 em demo.default. Use o volume vol01 como fonte e limite
a ingestão a politica_trocas.pdf, se o ambiente permitir selecionar arquivos. Se não permitir,
use uma fonte dedicada ao PDF, sem indexar os CSVs de clientes. Acompanhe a ingestão e valide uma
busca por formas de reembolso. Se a API não estiver disponível, guie os cliques no Workbench.
</copy>
```

vamos criar a nossa knowledge base. No canto esquerdo clique em Master Catalog e no catalogo demo

![cat01](images/cat01.png)

Na sequencia clique em default, knowledge bases, no botão de + proximo ao buscador e faça a criação da knowledge bases

![cat02](images/cat02.png)

Dentro da knowledge base pdf01, clique no botão de + (proximo ao filtro) e adicione o vol01 como a imagem abaixo

![cat03](images/cat03.png)

**Faça no Claude · Criação do agent01**

```text
<copy>
No workspace workspace01, crie ou reutilize o Agent Flow agent01. Confira que a definição está no
workspace certo e mostre seu estado. Use os recursos disponíveis no meu Workbench ou guie os cliques
se a operação não estiver exposta pela ferramenta.
</copy>
```

Feita a etapa do knowledge base, vamos seguir com a criação do agent. Clique no canto esquerdo (dentro do seu workspace) em agents e depois no botão de + próximo ao campo de filtro

![agent01](images/agent01.png)

Dê o nome de agent01 e clique em criar

![agent02](images/agent02.png)

**Faça no Claude · AI Compute do agente**

```text
<copy>
Provisione ou reutilize um AI Compute compatível com agent01 no workspace do laboratório.
Configuração de AI Compute aprovada pelo instrutor: <SUBSTITUA AQUI>
Se precisar iniciar o compute aprovado, acompanhe até ficar ACTIVE. Informe o ID e o estado.
</copy>
```

No canto superior direito, clique em Create a new AI Compute, deixe rodando a criação e dê sequência ao workshop

![agent08](images/agent08.png)

**Faça no Claude · Configuração das ferramentas SQL e RAG**

```text
<copy>
Configure agent01 com Chat Trigger, Executor Agent e duas ferramentas. A ferramenta SQL deve usar
a consulta parametrizada por CUSTOMER_ID desta seção, lendo demo.silver.customers_orders. A ferramenta
RAG deve pesquisar pdf01 e citar a política de trocas. Configure o agente para usar a ferramenta
adequada a cada pergunta e valide as conexões entre os componentes.
</copy>
```

Arraste o componente Chat trigger e executor agent para dentro da tela. Alem disso arraste também as tools de sql e rag para dentro da tela; Monte as conexões entre os componentes e deixe-os da segunite forma

![agent03](images/agent03.png)

Clique no agent (icone verde) e configure da seguinte forma

![agent04](images/agent04.png)

Clique em sql_1 (icone marrom) e configure da seguinte forma (query abaixo do print)

![agent05](images/agent05.png)

``` sql
select CUST_EMAIL, CUST_FIRST_NAME, CUSTOMER_ID, ORDER_MODE, ORDER_ID, DELIVERY_TYPE from demo.silver.customers_orders WHERE CUSTOMER_ID = {{id}}
```

Clique em rag_1 (icone roxo) e configure da seguinte forma

![agent06](images/agent06.png)

**Faça no Claude · Teste no Playground**

```text
<copy>
Anexe o AI Compute selecionado a agent01 e teste no Playground. Pergunte quais são as formas de
reembolso e qual o e-mail do cliente de demonstração com ID 749998. Confirme que a primeira resposta
usa pdf01 e a segunda usa a ferramenta SQL parametrizada. No resumo, mascare o e-mail retornado.
</copy>
```

Finalizado o setup, faça o attach do AI Compute e clique no icone playground na parte superior da tela

![agent07](images/agent07.png)

No canto inferior esquerdo digite as perguntas de teste do nosso agent:
- quais são as formas de reembolso para meu pedido?
- qual o email para o usuario com id 749998?

![agent09](images/agent09.png)

**Faça no Claude · Deploy e URLs**

```text
<copy>
Verifique se agent01 passou nos testes com SQL e RAG. Mostre o workspace, o AI Compute e o escopo
de acesso do deploy. Aguarde minha confirmação para publicar no ambiente do laboratório, mantendo
o acesso autenticado. Depois informe o estado e onde encontrar as URLs em Details.
</copy>
```

Agora clique no canto superior direito em deploy

![agent10](images/agent10.png)

Uma vez terminado o deploy clique em details e teremos as URLs de integação

![agent11](images/agent11.png)

**Faça no Claude · Sessões, tokens e métricas**

```text
<copy>
Confira as sessões de teste de agent01 e as métricas do AI Compute. Mostre o estado, a contagem de
sessões, o consumo de tokens e as métricas disponíveis no período. Informe onde encontrar no
Workbench qualquer indicador que a API ou o plugin não exponha.
</copy>
```

Em sessions conseguimos ver as sessões ativas e uso de tokens

![agent12](images/agent12.png)

E clicando em métricas conseguimos ter um overview do ambiente como um todo

![agent13](images/agent13.png)

------------------------------------------------------------------------

## **✅ Laboratório finalizado!**

Parabéns! Você concluiu o hands-on do **OCI AI Data Platform (AIDP)**, construindo as camadas **Bronze**, **Silver** e **Gold**, orquestrando as atividades por meio de um **Workflow** e criando um agent simples sobre os dados processados.


## 👥 Agradecimentos

- **Autores** - Caio Oliveira
- **Autores Contribuintes** - Isabelle Anjos
- **Última atualização** - Agosto de 2026

## 🛡️ Declaração de Porto Seguro (Safe Harbor)

O tutorial apresentado tem como objetivo traçar a orientação dos nossos produtos em geral. É destinado somente a fins informativos e não pode ser incorporado a um contrato. Ele não representa um compromisso de entrega de qualquer tipo de material, código ou funcionalidade e não deve ser considerado em decisões de compra. O desenvolvimento, a liberação, a data de disponibilidade e a precificação de quaisquer funcionalidades ou recursos descritos para produtos da Oracle estão sujeitos a mudanças e são de critério exclusivo da Oracle Corporation.

Esta é a tradução de uma apresentação em inglês preparada para a sede da Oracle nos Estados Unidos. A tradução é realizada como cortesia e não está isenta de erros. Os recursos e funcionalidades podem não estar disponíveis em todos os países e idiomas. Caso tenha dúvidas, entre em contato com o representante de vendas da Oracle. 
