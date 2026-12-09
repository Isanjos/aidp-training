# Laboratório 1 — OCI AI Data Platform

<div style="background:#e8f2ed;color:#213d34;border-left:4px solid #254e40;border-radius:8px;padding:12px 14px;margin:1em 0">
  <strong>Antes de começar</strong><br>
  Use a instância AIDP ativa do <a href="https://isanjos.github.io/aidp-training/?lab=configuracao-claude">Laboratório 0</a>. Para usar o Claude, tenha o perfil OCI e o Ask AIDP configurados.
</div>

**Em cada etapa, abra uma opção.** Em **Caminho manual**, siga os cliques e os prints. Em **Faça no Claude**, clique em **Copy**, preencha os campos `<SUBSTITUA AQUI>` e cole no Claude Code. Para prompts que usam células do laboratório, dê ao Claude acesso ao [Markdown do Lab 1](https://github.com/Isanjos/aidp-training/blob/main/aidataplatform/aidataplatform.md).

<div style="display:flex;flex-wrap:wrap;gap:8px;margin:1em 0 1.5em;color:#213d34">
  <div style="flex:1 1 160px;background:#e8f2ed;border-radius:8px;padding:10px 14px"><strong><a href="#1Prepareoworkspaceeocluster">Ambiente</a></strong><br>Workspace e cluster</div>
  <div style="flex:1 1 160px;background:#eef2f8;border-radius:8px;padding:10px 14px"><strong><a href="#2Prepareobancooscatlogoseovolume">Infraestrutura</a></strong><br>Banco, catálogos e volume</div>
  <div style="flex:1 1 160px;background:#e8f2ed;border-radius:8px;padding:10px 14px"><strong><a href="#3CarregueacamadaBronze">Dados</a></strong><br>Bronze → Silver → Gold</div>
  <div style="flex:1 1 160px;background:#eef2f8;border-radius:8px;padding:10px 14px"><strong><a href="#7Orquestreosnotebooks">Automação</a> · <a href="#8Crieetesteoagente">Agente</a></strong><br>Workflow e Playground</div>
</div>

## 1. Prepare o workspace e o cluster

Se o responsável já preparou o ambiente, reutilize `workspace01` e `spark01`.

### Abra ou crie o workspace workspace01

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

No **Workbench → Workspaces**, abra **workspace01**. Se ainda não existir, clique em **+** e crie com esse nome.

![Workbench com a lista de workspaces e o botão de criação](images/workspace01.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Crie ou reutilize o workspace workspace01 na instância do laboratório com acesso ao catálogo demo.
Se a conexão ainda não estiver configurada, peça o perfil OCI, a região e o OCID da instância.
Confirme o resultado e informe o ID do workspace para as próximas etapas.
</copy>
```

</details>

**Pronto quando:** o workspace aparece no Workbench e você tem o ID.

### Abra ou crie o cluster Spark spark01

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

**workspace01 → Compute → Clusters**. Se **spark01** já existir, use esse cluster. Para criar, clique em **+**, dê o nome **spark01** e aplique a configuração indicada pelo instrutor. Inicie o cluster se estiver parado e você tiver permissão.

![Área Compute do workspace mostrando a criação do cluster Spark](images/compute_spark01.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
No workspace workspace01, provisione o cluster Spark spark01 pelo AIDP.
Configuração de compute aprovada pelo instrutor: <SUBSTITUA AQUI>
Reutilize o cluster se já existir. Se estiver parado, inicie-o com a configuração aprovada e
aguarde ficar ACTIVE. Informe o ID e o estado para as próximas etapas.
</copy>
```

</details>

**Pronto quando:** `spark01` estiver `ACTIVE` e você tiver o ID.

### Confira o acesso ao ambiente

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

Abra **Workspaces → workspace01 → Compute → Clusters** e confira o estado de **spark01**. Se precisar copiar os IDs ou liberar o acesso no Workbench, veja o [Laboratório 0](https://isanjos.github.io/aidp-training/?lab=configuracao-claude).

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Use Ask AIDP para executar aidp_check_connection com includeCluster=true no workspace workspace01
e no cluster spark01. Localize os IDs pelos nomes autorizados nesta sessão ou peça os campos que faltam.
Confirme os nomes e estados. Se o cluster estiver parado, avise antes de tentar executar notebooks.
</copy>
```

</details>

**Pronto quando:** você abrir o workspace e conseguir ver o cluster ativo.

## 2. Prepare o banco, os catálogos e o volume

Use o compartimento do workshop. Reutilize os recursos compatíveis já preparados.

### Crie ou reutilize o Autonomous Database 26ai

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

1. No Console OCI, abra **Autonomous AI Database** e clique em **Create Autonomous Database**. Selecione **Serverless**, workload **Lakehouse** e versão **26ai**.
2. Use **Always Free** se disponível ou a capacidade paga aprovada pelo instrutor. Defina a senha **ADMIN** no Console e clique em **Create**. O print mostra um exemplo de preenchimento.

![Menu OCI com o serviço Autonomous Database](images/link_adb.png)

![Formulário do Autonomous Database com as opções iniciais](images/form01_adb.png)

![Opção de versão 26ai na criação do banco](images/form02_adb.png)

![Campos de senha ADMIN e opções finais da criação do banco](images/form03_adb.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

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

</details>

**Pronto quando:** o banco 26ai estiver em estado `AVAILABLE`. Para o prompt, use o OCID de um segredo Vault existente com a senha ADMIN.

### Crie o catálogo Standard demo

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

No **Workbench → Master Catalog → Create Catalog**, use o tipo **Standard**, informe **demo** e clique em **Create**.

![Menu do Workbench com o caminho para Master Catalog](images/caminho_aidp01.png)

![Criação do catálogo Standard no Master Catalog](images/catalog_create.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Use Ask AIDP com a conexão do Laboratório 0. Crie ou reutilize o catálogo Standard demo.
Confirme pelo AIDP o nome, o tipo e se o schema default está disponível.
</copy>
```

</details>

**Pronto quando:** `demo` aparecer com o schema `default`.

### Crie o volume vol01

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

**Master Catalog → demo → default → Volumes → +**. Crie um volume virtual **Standard** com o nome **vol01**.

![Área Volumes e botão para criar um volume virtual](images/volume01.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Crie ou reutilize o volume virtual Standard vol01 no schema default do catálogo demo.
Confirme o caminho /Volumes/demo/default/vol01 e se posso acessá-lo no workspace do laboratório.
</copy>
```

</details>

**Pronto quando:** o caminho `/Volumes/demo/default/vol01` estiver disponível.

### Conecte o banco pelo catálogo externo adb01

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

1. No Console OCI, abra o banco e clique em **Database Connection**. Baixe a wallet e guarde a senha da wallet localmente.
2. No Workbench, abra **Master Catalog → Create Catalog → External** e dê o nome **adb01**. Selecione o tipo **Autonomous AI Lakehouse**, faça upload da wallet, selecione o serviço **Medium** e informe as credenciais no formulário. Confira a conexão e salve.

![Tela Database Connection para baixar a wallet do banco](images/autonomous_connection.png)

![Formulário do catálogo externo com a wallet e o serviço Medium](images/aidp_adb_connect.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Configure o catálogo externo adb01 para o Autonomous Database 26ai do laboratório,
usando o serviço Medium. Use uma conexão ou credencial segura existente, se disponível.
Se precisar informar a wallet ou a senha, guie-me no formulário Master Catalog → Create Catalog
→ External. Depois, valide a conexão com uma consulta de leitura e mostre o resultado.
</copy>
```

</details>

**Pronto quando:** `adb01` aparecer no Master Catalog e a conexão retornar resultado.

## 3. Carregue a camada Bronze

### Ingestão no notebook_bronze

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

Em **workspace01 → +**, crie **notebook_bronze**. Cole a célula abaixo, salve, anexe **spark01** e use **Run All**. A célula substitui as tabelas Bronze de mesmo nome no catálogo do workshop.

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

![Workbench com o botão para criar um notebook](images/notebook01.png)

![Nome e editor de células do notebook](images/notebook02.png)

![Seleção do cluster Spark e botão Run All](images/notebook03.png)

![Resultado esperado da ingestão Bronze](images/notebook04.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
No workspace workspace01, crie e execute notebook_bronze no cluster spark01. Use a célula Bronze
deste Markdown e os arquivos do workshop orders.csv, customers.csv e politica_trocas.pdf.
Grave os arquivos no volume /Volumes/demo/default/vol01. Leia os CSVs com cabeçalho e separador ponto
e vírgula. Grave demo.bronze.orders e demo.bronze.customers como Delta. Se já houver tabelas ou arquivos
com esses nomes, confirme o destino antes de substituir. Mostre as duas contagens e confirme o PDF.
</copy>
```

</details>

**Pronto quando:** `demo.bronze.orders`, `demo.bronze.customers` e o PDF estiverem disponíveis.

### Verificações de qualidade da Bronze

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

Em **notebook_bronze → Add a new cell**, cole o código e execute só essa célula com **Ctrl + Enter**.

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

![Resultado da análise de qualidade da Bronze](images/notebook05.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Adicione uma célula de qualidade ao notebook_bronze e execute apenas essa célula.
Reporte estrutura, amostras com e-mails ocultos, contagens, nulos, mínimos, máximos e médias de
ORDER_TOTAL, COST_OF_DELIVERY e CREDIT_LIMIT. Confira duplicidades por CUSTOMER_ID e ORDER_ID em
orders e por CUSTOMER_ID em customers. Use as tabelas demo.bronze do laboratório.
</copy>
```

</details>

**Pronto quando:** você tiver o esquema, as contagens, os nulos, as estatísticas e a checagem de duplicidades.

## 4. Transforme os dados na Silver

### Junção no notebook_silver

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

Em **workspace01 → +**, crie **notebook_silver**. Anexe **spark01**, cole a célula e rode. Ela junta pedidos e clientes por `CUSTOMER_ID`.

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

![Resultado do notebook Silver](images/notebook06.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
No workspace workspace01, crie e execute notebook_silver no spark01. Use o código da etapa Silver
deste Markdown. Faça o inner join de demo.bronze.orders e demo.bronze.customers por CUSTOMER_ID.
Mantenha CUSTOMER_CLASS do cadastro e renomeie a classe de orders para ORDER_CUSTOMER_CLASS.
Grave demo.silver.customers_orders em Delta. Confirme antes de substituir uma tabela existente.
Mostre o esquema, a contagem resultante e quantos pedidos ficaram sem correspondência.
</copy>
```

</details>

**Pronto quando:** `demo.silver.customers_orders` aparecer com o esquema e a contagem.

### Verificações de qualidade da Silver

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

Em **notebook_silver → Add a new cell**, cole o código e execute só essa célula.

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

![Resultado da análise de qualidade da Silver](images/notebook07.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Adicione e execute apenas uma célula de análise em notebook_silver. Para demo.silver.customers_orders,
mostre contagem de linhas e colunas, nulos por coluna, ORDER_ID duplicado, clientes distintos e
estatísticas descritivas. Retorne o resumo sem mostrar valores de e-mail.
</copy>
```

</details>

**Pronto quando:** a saída mostrar contagem, nulos, duplicidades por `ORDER_ID` e clientes distintos.

## 5. Calcule os indicadores na Gold

### Agregação no notebook_gold

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

Em **workspace01 → +**, crie **notebook_gold**. Anexe **spark01** e execute a célula abaixo.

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

![Tabela de indicadores Gold por classe de cliente](images/notebook08.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
No workspace workspace01, crie e execute notebook_gold no spark01. A partir de
demo.silver.customers_orders, normalize CUSTOMER_CLASS em CUSTOMER_CLASS_NORM com maiúsculas e
espaços padronizados. Agrupe por classe e calcule total_orders, total_sales e avg_order_value,
arredondando vendas e ticket médio para duas casas. Grave demo.gold.customer_class_agg_review em Delta,
com confirmação se já existir. Mostre os indicadores e confira a contagem de pedidos contra a Silver.
</copy>
```

</details>

**Pronto quando:** `demo.gold.customer_class_agg_review` mostrar pedidos, vendas e ticket médio por classe.

## 6. Grave e valide os dados no Autonomous Database

### Replicação no notebook_adb

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

Em **workspace01 → +**, crie **notebook_adb** e anexe **spark01**. Confirme que **adb01** aponta para o banco do workshop. Se as tabelas de destino ainda não existirem, execute a célula de carga inicial. Se já existirem, alinhe com o instrutor como atualizar as tabelas antes de executar.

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

![Resultado da carga Silver e Gold no Autonomous Database](images/notebook09.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Crie notebook_adb no workspace workspace01. Antes de gravar, confirme o catálogo externo adb01
e verifique se as tabelas de destino já existem. Replique demo.silver.customers_orders para
adb01.ADMIN.CUSTOMERS_ORDERS e demo.gold.customer_class_agg_review para adb01.ADMIN.CUSTOMER_CLASS_AGG_REVIEW.
Se já houver tabela de destino, apresente uma estratégia de atualização e aguarde minha confirmação.
Execute no spark01 e compare as contagens da origem e do destino.
</copy>
```

</details>

**Pronto quando:** `CUSTOMERS_ORDERS` e `CUSTOMER_CLASS_AGG_REVIEW` estiverem no banco do workshop.

### Consultas de validação no banco

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

Em **notebook_adb → Add a new cell**, cole o código e execute só essa célula. Confira o retorno dos dois filtros.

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

![Saída das duas consultas de validação no Autonomous Database](images/notebook10.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Adicione e execute só a célula de validação do notebook_adb. Use o conector aidataplatform com
catalog.id adb01 e SQL enviado ao banco. Teste CUSTOMER_ID = 749998 na tabela CUSTOMERS_ORDERS
e CUSTOMER_CLASS_NORM = 'PRIME' em CUSTOMER_CLASS_AGG_REVIEW. Retorne se cada filtro encontrou
registros, com as contagens.
</copy>
```

</details>

**Pronto quando:** a consulta do cliente `749998` e a da classe `PRIME` apresentarem seus resultados.

## 7. Orquestre os notebooks

### Configure o workflow job01

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

**workspace01 → Workflow → Create Job**. Nomeie como **job01**. Na aba de tarefas, adicione quatro tarefas de notebook, associe **spark01** e configure cada dependência na ordem abaixo.

```text
notebook_bronze → notebook_silver → notebook_gold → notebook_adb
```

![Editor de Workflow com as quatro tarefas em sequência](images/workflow01.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Crie ou reutilize job01 no workspace workspace01 usando spark01. Configure as dependências
notebook_bronze → notebook_silver → notebook_gold → notebook_adb. Confirme os caminhos dos notebooks,
a ordem e o tratamento da etapa ADB quando as tabelas já existem. Retorne o ID do job.
</copy>
```

</details>

**Pronto quando:** `job01` tiver as quatro tarefas encadeadas.

### Execute e acompanhe o workflow

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

1. Antes de rodar, revise **notebook_adb**. A célula de carga inicial tenta criar as tabelas. Se a etapa 6 já as criou, combine com o instrutor como atualizar os destinos do workshop e aplique o ajuste antes de reexecutar.
2. Em **Workflow → job01**, clique em **Run Now**. Abra **Runs** e confira as quatro tarefas. Se houver erro, abra o log da primeira tarefa que falhou.

![Execução do job no Workbench](images/workflow02.png)

![Acompanhamento das tarefas do workflow](images/workflow03.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Verifique que job01 pode rodar com segurança sobre os destinos existentes. Se notebook_adb ainda criar
tabelas que já existem, pare e indique o ajuste necessário. Quando a estratégia estiver definida,
execute job01, acompanhe até o estado final e mostre o ID da execução e o estado das quatro tarefas.
Se falhar, indique a primeira tarefa com erro.
</copy>
```

</details>

**Pronto quando:** as quatro tarefas terminarem com sucesso.

### Agende o workflow, se necessário

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

Depois de uma reexecução bem-sucedida, abra **job01 → Details → Schedule → Add**. Defina o fuso, a frequência e o horário. Confira a próxima execução antes de ativar.

![Configuração do agendamento do workflow](images/workflow04.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Prepare um agendamento para job01 depois de validar uma reexecução bem-sucedida.
Frequência e horário: <SUBSTITUA AQUI>
Fuso horário: <SUBSTITUA AQUI>
Mostre a próxima execução prevista e aguarde minha confirmação antes de ativar o agendamento.
</copy>
```

</details>

**Pronto quando:** a próxima execução prevista coincidir com o horário esperado.

## 8. Crie e teste o agente

O agente vai consultar os pedidos e a política de trocas.

### Habilite AI Features

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

No **Workbench → Home → Enable AI Features**, selecione o Autonomous AI Lakehouse 26ai criado no workshop e conclua a configuração.

![Tela Enable AI Features e seleção do banco Autonomous](images/ajuste01.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Verifique se AI Features está ativo na instância do laboratório e se o banco habilitado é compatível.
Se precisar habilitar, guie-me em Home → Enable AI Features com o Autonomous AI Lakehouse compatível
com esta instância. Confirme o estado antes de partir para a Knowledge Base.
</copy>
```

</details>

**Pronto quando:** **AI Features** aparecer habilitado.

### Crie a Knowledge Base pdf01

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

**Master Catalog → demo → default → Knowledge Bases → +**. Crie **pdf01**. Dentro dela, clique em **+** e adicione **vol01** como fonte. Selecione **politica_trocas.pdf**. Se o formulário incluir todos os arquivos do volume, use uma fonte dedicada ao PDF.

![Menu Master Catalog com o catálogo demo](images/cat01.png)

![Criação da Knowledge Base no schema default](images/cat02.png)

![Configuração da fonte da Knowledge Base pdf01](images/cat03.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Crie ou reutilize a Knowledge Base pdf01 em demo.default. Use o volume vol01 como fonte e limite
a ingestão a politica_trocas.pdf, se o ambiente permitir selecionar arquivos. Se não permitir,
use uma fonte dedicada ao PDF, sem indexar os CSVs de clientes. Acompanhe a ingestão e valide uma
busca por formas de reembolso. Se a API não estiver disponível, guie os cliques no Workbench.
</copy>
```

</details>

**Pronto quando:** a ingestão do PDF terminar e uma busca por formas de reembolso retornar conteúdo.

### Crie o fluxo agent01

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

Em **workspace01 → Agents → +**, dê o nome **agent01** e clique em **Create**.

![Lista de agentes no workspace com botão de criação](images/agent01.png)

![Formulário para criar o fluxo agent01](images/agent02.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
No workspace workspace01, crie ou reutilize o Agent Flow agent01. Confira que a definição está no
workspace certo e mostre seu estado. Use os recursos disponíveis no meu Workbench ou guie os cliques
se a operação não estiver exposta pela ferramenta.
</copy>
```

</details>

**Pronto quando:** o fluxo `agent01` abrir no workspace.

### Prepare o AI Compute do agente

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

No editor, clique em **Create a new AI Compute**. Use a configuração indicada pelo instrutor e aguarde o compute ficar disponível. Reutilize o compute do workshop se já houver um compatível.

![Botão Create a new AI Compute no editor do agente](images/agent08.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Provisione ou reutilize um AI Compute compatível com agent01 no workspace do laboratório.
Configuração de AI Compute aprovada pelo instrutor: <SUBSTITUA AQUI>
Se precisar iniciar o compute aprovado, acompanhe até ficar ACTIVE. Informe o ID e o estado.
</copy>
```

</details>

**Pronto quando:** o AI Compute estiver disponível para anexar ao agente.

### Monte as ferramentas SQL e RAG

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

1. No editor de **agent01**, arraste **Chat Trigger**, **Executor Agent**, **SQL** e **RAG**. Ligue o gatilho ao executor e associe as duas ferramentas ao executor conforme o print.
2. Configure a ferramenta SQL com a consulta abaixo e o parâmetro **id**. Na ferramenta RAG, selecione a base **pdf01**. Salve o fluxo.

``` sql
select CUST_EMAIL, CUST_FIRST_NAME, CUSTOMER_ID, ORDER_MODE, ORDER_ID, DELIVERY_TYPE from demo.silver.customers_orders WHERE CUSTOMER_ID = {{id}}
```

![Diagrama do fluxo com Chat Trigger, Executor Agent, SQL e RAG](images/agent03.png)

![Configuração do Executor Agent](images/agent04.png)

![Configuração da ferramenta SQL e do parâmetro id](images/agent05.png)

![Configuração da ferramenta RAG com a base pdf01](images/agent06.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Configure agent01 com Chat Trigger, Executor Agent e duas ferramentas. A ferramenta SQL deve usar
a consulta parametrizada por CUSTOMER_ID desta seção, lendo demo.silver.customers_orders. A ferramenta
RAG deve pesquisar pdf01 e citar a política de trocas. Configure o agente para usar a ferramenta
adequada a cada pergunta e valide as conexões entre os componentes.
</copy>
```

</details>

**Pronto quando:** o fluxo mostrar os componentes conectados e as duas ferramentas configuradas.

### Teste no Playground

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

Anexe o **AI Compute** a **agent01** e abra **Playground**. Faça duas perguntas:

- Quais são as formas de reembolso para meu pedido?
- Qual é o e-mail do cliente de demonstração com ID 749998?

![Editor com a opção de abrir o Playground](images/agent07.png)

![Playground com o teste do agente](images/agent09.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Anexe o AI Compute selecionado a agent01 e teste no Playground. Pergunte quais são as formas de
reembolso e qual o e-mail do cliente de demonstração com ID 749998. Confirme que a primeira resposta
usa pdf01 e a segunda usa a ferramenta SQL parametrizada. No resumo, mascare o e-mail retornado.
</copy>
```

</details>

**Pronto quando:** a primeira resposta usar o PDF e a segunda usar a ferramenta SQL.

### Faça o deploy do agente

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

Após validar as duas ferramentas, clique em **Deploy**. Ao concluir, abra **Details** para localizar as URLs de integração do ambiente.

![Botão Deploy na página do agente](images/agent10.png)

![Aba Details com as opções de integração do agente](images/agent11.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Verifique se agent01 passou nos testes com SQL e RAG. Mostre o workspace, o AI Compute e o escopo
de acesso do deploy. Aguarde minha confirmação para publicar no ambiente do laboratório, mantendo
o acesso autenticado. Depois informe o estado e onde encontrar as URLs em Details.
</copy>
```

</details>

**Pronto quando:** o deploy concluir e as URLs aparecerem em **Details**.

### Confira sessões, tokens e métricas

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

Em **agent01 → Sessions**, confira as sessões de teste e o consumo de tokens. Em **Metrics**, selecione o período do teste e confira as métricas disponíveis.

![Aba Sessions do agente mostrando sessões e tokens](images/agent12.png)

![Painel de métricas do agente](images/agent13.png)

</details>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

```text
<copy>
Confira as sessões de teste de agent01 e as métricas do AI Compute. Mostre o estado, a contagem de
sessões, o consumo de tokens e as métricas disponíveis no período. Informe onde encontrar no
Workbench qualquer indicador que a API ou o plugin não exponha.
</copy>
```

</details>

**Pronto quando:** você localizar as sessões de teste e os indicadores do período.

## Laboratório finalizado

Confira as três camadas de dados, a execução do workflow e as respostas do agente no Playground.

## 👥 Agradecimentos

- **Autores** - Caio Oliveira
- **Autores Contribuintes** - Isabelle Anjos
- **Última atualização** - Agosto de 2026

## 🛡️ Declaração de Porto Seguro (Safe Harbor)

O tutorial apresentado tem como objetivo traçar a orientação dos nossos produtos em geral. É destinado somente a fins informativos e não pode ser incorporado a um contrato. Ele não representa um compromisso de entrega de qualquer tipo de material, código ou funcionalidade e não deve ser considerado em decisões de compra. O desenvolvimento, a liberação, a data de disponibilidade e a precificação de quaisquer funcionalidades ou recursos descritos para produtos da Oracle estão sujeitos a mudanças e são de critério exclusivo da Oracle Corporation.

Esta é a tradução de uma apresentação em inglês preparada para a sede da Oracle nos Estados Unidos. A tradução é realizada como cortesia e não está isenta de erros. Os recursos e funcionalidades podem não estar disponíveis em todos os países e idiomas. Caso tenha dúvidas, entre em contato com o representante de vendas da Oracle. 
