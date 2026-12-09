# Laboratório 2 — Oracle Autonomous Database 26ai

<div style="background:#e8f2ed;color:#213d34;border-left:4px solid #254e40;border-radius:8px;padding:12px 14px;margin:1em 0">
  <strong>Antes de começar</strong><br>
  Abra o banco 26ai do <a href="https://isanjos.github.io/aidp-training/?lab=aidataplatform">Laboratório 1</a>. Confirme que o schema ADMIN tem as tabelas CUSTOMERS_ORDERS e CUSTOMER_CLASS_AGG_REVIEW.
</div>

**Escolha um caminho por etapa.** Abra **Caminho manual** para ver os cliques, os prints e o SQL. Em **Faça no Claude**, abra os prompts da etapa, clique em **Copy**, preencha os campos `<SUBSTITUA AQUI>` e cole no Claude Code com acesso ao [Markdown do Lab 2](https://github.com/Isanjos/aidp-training/blob/main/autonomousdb/autonomousdb.md).

Para execução por SQLcl, use uma [conexão Oracle salva](https://docs.oracle.com/en/database/oracle/sql-developer-command-line/24.3/sqcug/managing-stored-connections.html) para **ADMIN** ou **AI**, conforme a etapa. Os prompts também orientam o caminho pelo Console quando a conexão SQL não estiver disponível. Informe ao Claude apenas o nome da conexão. Digite senhas, chaves e tokens nos formulários ou no cliente autorizado.

<div style="display:flex;flex-wrap:wrap;gap:8px;margin:1em 0 1.5em;color:#213d34">
  <div style="flex:1 1 145px;background:#e8f2ed;border-radius:8px;padding:10px 14px"><strong><a href="#1PrepareoschemaAI">Schema AI</a></strong><br>Usuário e permissões</div>
  <div style="flex:1 1 145px;background:#eef2f8;border-radius:8px;padding:10px 14px"><strong><a href="#2Repliqueosdados">Replicação</a></strong><br>Procedure e Scheduler</div>
  <div style="flex:1 1 145px;background:#e8f2ed;border-radius:8px;padding:10px 14px"><strong><a href="#3ConfigureoSelectAI">Select AI</a></strong><br>Perfil e app APEX</div>
  <div style="flex:1 1 145px;background:#eef2f8;border-radius:8px;padding:10px 14px"><strong><a href="#4ProtejaetesteoORDS">ORDS</a></strong><br>Redaction e endpoint</div>
</div>

## 1. Prepare o schema AI

<details class="workshop-step" markdown="1">
<summary><strong>Ver passos da etapa</strong></summary>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Ver prompts da etapa</strong></summary>

**1. Crie ou reutilize o usuário AI**

```text
<copy>
Guie a criação do usuário AI no Autonomous Database do workshop.
Banco do workshop: <SUBSTITUA AQUI>
Mostre o caminho Console OCI → Autonomous AI Database → Database Users → Criar usuário.
Vou digitar a senha no Console. Se AI já existir, confirme que é o usuário do laboratório
e indique como verificar que ele consegue fazer login.
</copy>
```

**2. Confira as tabelas e aplique os grants**

```text
<copy>
Use a conexão SQLcl salva de ADMIN: <SUBSTITUA AQUI>.
Valide o usuário da sessão e o banco do workshop. Confira as contagens em
ADMIN.CUSTOMERS_ORDERS e ADMIN.CUSTOMER_CLASS_AGG_REVIEW sem mostrar linhas.
Depois aplique apenas os grants listados em “Confira as tabelas e aplique os grants”
no Lab 2 para o schema AI e retorne quais foram aplicados. Use o provedor OCI.
Se a conexão salva não estiver disponível, abra o caminho Database Actions → SQL
e indique o bloco para eu rodar como ADMIN.
</copy>
```

</details>

### Crie ou reutilize o usuário AI

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

1. Em **Console OCI → Autonomous AI Database**, abra o banco do workshop.
2. Abra **Database Users → + Criar usuário**. Informe **AI** e uma senha própria, habilite **REST e acesso à Web** para a etapa de ORDS e clique em **Create**. Os papéis e grants vêm na próxima etapa. Se o usuário já existir no ambiente do workshop, use-o.

![Menu do Console OCI para abrir o Autonomous Database](images/link_adb.png)

![Instância do workshop com a opção Database Users](images/adb_instance.png)

![Formulário de criação do usuário AI e configuração dos papéis](images/adb_user.png)

</details>

**Pronto quando:** o usuário `AI` aparecer em **Database Users**.

### Confira as tabelas e aplique os grants

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

1. Abra **Database Actions → SQL** como **ADMIN**. Selecione o serviço **Medium**. Em **Tables**, localize e abra `CUSTOMERS_ORDERS` e `CUSTOMER_CLASS_AGG_REVIEW`. Use **Ctrl + Enter** para consultas avulsas.
2. Cole os grants no worksheet e execute com **F5**. O provedor OCI Generative AI dispensa ACL de rede para Select AI neste fluxo. [Configurar o Select AI](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/select-ai-manage-profiles.html)

```sql
GRANT dwrole TO ai;
GRANT unlimited tablespace TO ai;
GRANT READ, WRITE ON DIRECTORY data_pump_dir TO ai;
GRANT EXECUTE ON DBMS_CLOUD TO ai;
GRANT CREATE PROPERTY GRAPH TO ai;
GRANT EXECUTE ON DBMS_LOCK TO ai;
GRANT EXECUTE ON DBMS_CLOUD_AI TO ai;
GRANT EXECUTE ON SYS.DBMS_REDACT TO AI;
GRANT ADMINISTER REDACTION POLICY TO AI;
```

![Menu Database Actions com a opção SQL](images/sql_dev_link.png)

![As duas tabelas replicadas no schema ADMIN](images/sql_dev_01.png)

![Geração de uma consulta a partir da tabela](images/sql_dev_02.png)

![Seletor de serviço com Medium](images/sql_dev_03.png)

![Editor SQL com a consulta de demonstração](images/sql_dev_04.png)

![Menu para abrir os detalhes de uma tabela](images/sql_dev_05.png)

![Detalhes da tabela e metadados no Database Actions](images/sql_dev_06.png)

</details>

**Pronto quando:** as duas tabelas estiverem no schema ADMIN e os grants de `AI` forem aplicados.

</details>

## 2. Replique os dados

<details class="workshop-step" markdown="1">
<summary><strong>Ver passos da etapa</strong></summary>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Ver prompts da etapa</strong></summary>

**1. Crie e teste a procedure de atualização**

```text
<copy>
Use a conexão SQLcl salva de ADMIN: <SUBSTITUA AQUI>.
No banco do workshop, confira origem e destino. Crie ADMIN.REFRESH_AI_TABLES com a versão
deste Lab 2 que preserva a estrutura e as políticas dos destinos. Execute uma vez e
compare as contagens das duas tabelas em ADMIN e AI. Se a procedure já existir com outra
definição, mostre a diferença antes de substituir. Se não houver conexão, mostre os dois
blocos para eu rodar em Database Actions → SQL como ADMIN.
</copy>
```

**2. Agende e acompanhe o job AI_REFRESH**

```text
<copy>
Use a conexão SQLcl salva de ADMIN: <SUBSTITUA AQUI>.
Confira se a procedure ADMIN.REFRESH_AI_TABLES do Lab 2 está válida. Crie ou reutilize o job
AI_REFRESH no DBMS_SCHEDULER, com classe MEDIUM, ação ADMIN.REFRESH_AI_TABLES e frequência
FREQ=HOURLY;INTERVAL=1. Se o job já existir, valide a configuração antes de alterá-lo.
Faça uma execução de teste, mostre o estado em USER_SCHEDULER_JOB_RUN_DETAILS e confirme
a próxima execução. Sem a conexão salva, guie os cliques em Database Actions → Programação.
</copy>
```

</details>

### Crie e teste a procedure de atualização

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

Em **Database Actions → SQL**, como **ADMIN**, rode os dois blocos do laboratório com **F5**. O primeiro cria a procedure. O segundo atualiza as cópias no schema `AI`. A procedure mantém a estrutura e as políticas das tabelas existentes.

```sql
CREATE OR REPLACE PROCEDURE ADMIN.REFRESH_AI_TABLES AS
    l_exists NUMBER;

    PROCEDURE prepare_table(p_table VARCHAR2) AS
    BEGIN
        SELECT COUNT(*)
        INTO l_exists
        FROM ALL_TABLES
        WHERE OWNER = 'AI' AND TABLE_NAME = p_table;

        IF l_exists = 0 THEN
            EXECUTE IMMEDIATE
                'CREATE TABLE AI.' || p_table ||
                ' AS SELECT * FROM ADMIN.' || p_table || ' WHERE 1 = 0';
        END IF;
    END;
BEGIN
    -- Inicializa tabelas ausentes antes de começar a atualização.
    prepare_table('CUSTOMERS_ORDERS');
    prepare_table('CUSTOMER_CLASS_AGG_REVIEW');

    -- Recarrega os dados sem recriar as tabelas ou perder o Data Redaction.
    EXECUTE IMMEDIATE 'DELETE FROM AI.CUSTOMERS_ORDERS';
    EXECUTE IMMEDIATE 'INSERT INTO AI.CUSTOMERS_ORDERS SELECT * FROM ADMIN.CUSTOMERS_ORDERS';
    EXECUTE IMMEDIATE 'DELETE FROM AI.CUSTOMER_CLASS_AGG_REVIEW';
    EXECUTE IMMEDIATE 'INSERT INTO AI.CUSTOMER_CLASS_AGG_REVIEW SELECT * FROM ADMIN.CUSTOMER_CLASS_AGG_REVIEW';
    COMMIT;
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        RAISE;
END REFRESH_AI_TABLES;
/
```

```sql
BEGIN
    ADMIN.REFRESH_AI_TABLES;
END;
/
```

![Worksheet com a execução da procedure de replicação](images/sql_dev_07.png)

</details>

**Pronto quando:** cada tabela de `AI` tiver a mesma contagem que a de `ADMIN`.

### Agende e acompanhe o job AI_REFRESH

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

1. Como **ADMIN**, abra **Database Actions → Programação (Scheduler) → + Criar job**.
2. Informe **AI_REFRESH**, selecione **SYS.MEDIUM** e cole o bloco abaixo como ação do job.
3. Em **Modo de execução**, configure a frequência **de hora em hora**. Crie o job, execute uma vez e confira o resultado em **Histórico e relatório**. [Classes do Oracle Scheduler](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/scheduler-predefined-job-classes.html)

```sql
BEGIN
    ADMIN.REFRESH_AI_TABLES;
END;
```

![Menu Database Actions com o item Programação](images/scheduler_link.png)

![Criação de AI_REFRESH e seleção da classe Medium](images/scheduler_01.png)

![Configuração da frequência do Oracle Scheduler](images/scheduler_02.png)

![Ação para executar o job](images/scheduler_03.png)

![Histórico de execuções do job](images/scheduler_04.png)

</details>

**Pronto quando:** o histórico mostrar uma execução bem-sucedida e o job tiver a próxima execução configurada.

</details>

## 3. Configure o Select AI

<details class="workshop-step" markdown="1">
<summary><strong>Ver passos da etapa</strong></summary>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Ver prompts da etapa</strong></summary>

**1. Crie o workspace APEX para o schema AI**

```text
<copy>
Guie a criação do workspace APEX no banco do workshop: <SUBSTITUA AQUI>.
Use Administration Services → Create Workspace → Existing Schema → AI. Diga onde
criar a conta administradora do workspace e como entrar no SQL Workshop com o schema AI.
Vou digitar as senhas nas telas do APEX. Se o workspace já existir, oriente como reutilizá-lo.
</copy>
```

**2. Configure a credencial e o perfil OCI_GENAI**

```text
<copy>
Conexão SQLcl salva de AI: <SUBSTITUA AQUI>
Modelo, região e compartimento do OCI Generative AI autorizados: <SUBSTITUA AQUI>
Use o código do Lab 2 para orientar o preenchimento de OBJ_STORE_CRED no APEX.
Vou preencher a chave privada diretamente no SQL Commands. Depois que eu confirmar a
credencial, crie ou confira OCI_GENAI no schema AI, limitado a CUSTOMERS_ORDERS e
CUSTOMER_CLASS_AGG_REVIEW. Se não houver conexão, indique o bloco de perfil e onde rodá-lo.
Mostre o estado do perfil sem consultar valores de credenciais.
</copy>
```

**3. Adicione comentários às tabelas do Select AI**

```text
<copy>
Use a conexão SQLcl salva de AI: <SUBSTITUA AQUI>.
Aplique os COMMENT ON do Lab 2 em AI.CUSTOMERS_ORDERS. Confira a sessão antes de rodar
e valide o comentário da tabela e o da coluna DELIVERY_TYPE com o dicionário de dados.
Sem uma conexão salva, guie os cliques SQL Workshop → SQL Scripts → Create → Run.
</copy>
```

**4. Importe e teste o aplicativo Select AI**

```text
<copy>
Guie a importação do aplicativo Select AI no workspace APEX com schema AI.
ZIP do workshop: https://isanjos.github.io/aidp-training/autonomousdb/app_apex/selectai.zip
Abra App Builder → Import → Install Supporting Objects → Run Application.
Se o aplicativo já existir, indique como abrir a instalação do laboratório.
Depois me oriente a escolher OCI_GENAI e perguntar a quantidade de pedidos por delivery_type.
Mostre como conferir a agregação com SQL sem retornar dados pessoais.
</copy>
```

</details>

### Crie o workspace APEX para o schema AI

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

1. Em **Database Actions → APEX**, abra o **Administration Services** e entre como **ADMIN**.
2. Clique em **Create Workspace → Existing Schema**, selecione **AI** e crie o workspace. Defina a conta administradora do workspace conforme o formulário.
3. Saia da administração e entre no workspace com a conta criada. Em **SQL Workshop → SQL Commands**, confirme que o schema selecionado é **AI**.

![Menu de acesso ao APEX pelo Database Actions](images/apex_link.png)

![Opção Create Workspace no APEX](images/apex01.png)

![Formulário para usar um schema existente no workspace](images/apex02.png)

![Opção para sair da administração do APEX](images/apex03.png)

![SQL Workshop com a opção SQL Commands](images/apex04.png)

</details>

**Pronto quando:** o APEX mostrar o schema `AI` no SQL Workshop.

### Configure a credencial e o perfil OCI_GENAI

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

1. No OCI, abra **User settings → Tokens and keys → API keys → View configuration file** para obter o OCID de usuário, o OCID da tenancy e o fingerprint. Use a chave de API autorizada do laboratório. A chave privada fica no seu computador até você preencher a credencial no banco.
2. Em **APEX → SQL Workshop → SQL Commands**, como **AI**, preencha os quatro campos do primeiro bloco, na ordem. Para a chave, use o conteúdo sem as linhas **BEGIN** e **END**. Execute o bloco PL/SQL. No SQL Commands, cole o bloco de `BEGIN` a `END;`.
3. No segundo bloco, informe **modelo**, **região do Generative AI** e **OCID do compartimento do Generative AI**, nessa ordem. Use os valores indicados pelo instrutor. Execute o segundo bloco também como **AI**. Se a credencial ou o perfil já existir, confira a configuração antes de recriar. [Configurar perfis do Select AI](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/select-ai-manage-profiles.html)

```sql
BEGIN
   DBMS_CLOUD.CREATE_CREDENTIAL (
       credential_name => 'OBJ_STORE_CRED',
       user_ocid       => '<SUBSTITUA AQUI>',
       tenancy_ocid    => '<SUBSTITUA AQUI>',
       private_key     => '<SUBSTITUA AQUI>',
       fingerprint     => '<SUBSTITUA AQUI>');
END;
/
```

```sql
BEGIN
  DBMS_CLOUD_AI.CREATE_PROFILE(
    profile_name => 'OCI_GENAI',
    attributes => '{
      "provider": "oci",
      "model": "<SUBSTITUA AQUI>",
      "credential_name": "OBJ_STORE_CRED",
      "object_list": [
        {"owner": "AI", "name": "CUSTOMERS_ORDERS"},
        {"owner": "AI", "name": "CUSTOMER_CLASS_AGG_REVIEW"}
      ],
      "region": "<SUBSTITUA AQUI>",
      "oci_compartment_id": "<SUBSTITUA AQUI>",
      "comments": "true"
    }'
  );
END;
/
```

![Menu do usuário OCI para abrir User settings](images/oci01.png)

![Área de chaves de API e opção View configuration file](images/oci02.png)

![Editor SQL Commands com os valores da credencial ocultos](images/apex05.png)

</details>

**Pronto quando:** a credencial `OBJ_STORE_CRED` e o perfil `OCI_GENAI` existirem no schema `AI`.

### Adicione comentários às tabelas do Select AI

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

Em **APEX → SQL Workshop → SQL Scripts → Create**, crie **comentarios_tabela**, cole o script e clique em **Run**.

```sql
COMMENT ON TABLE AI.CUSTOMERS_ORDERS IS
'Tabela de pedidos e perfil de clientes usada para análises, segmentação e geração de consultas em linguagem natural no Select AI.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.CUSTOMER_ID IS
'Identificador único do cliente.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.ORDER_ID IS
'Identificador único do pedido.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.ORDER_DATE IS
'Data do pedido armazenada como texto.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.ORDER_MODE IS
'Canal ou modo de realização do pedido, como online, loja ou outro canal.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.ORDER_STATUS IS
'Status numérico do pedido.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.ORDER_TOTAL IS
'Valor total do pedido.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.SALES_REP_ID IS
'Identificador do representante de vendas responsável pelo pedido.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.PROMOTION_ID IS
'Identificador da promoção aplicada ao pedido.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.WAREHOUSE_ID IS
'Identificador do armazém ou centro de distribuição responsável pelo pedido.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.DELIVERY_TYPE IS
'Tipo de entrega selecionado para o pedido.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.COST_OF_DELIVERY IS
'Custo de entrega do pedido.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.WAIT_TILL_ALL_AVAILABLE IS
'Indica se o pedido aguarda todos os itens ficarem disponíveis antes do envio.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.DELIVERY_ADDRESS_ID IS
'Identificador do endereço de entrega.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.ORDER_CUSTOMER_CLASS IS
'Classe ou segmento do cliente no contexto do pedido.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.CARD_ID IS
'Identificador do cartão utilizado no pedido.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.INVOICE_ADDRESS_ID IS
'Identificador do endereço de cobrança ou faturamento.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.CUST_FIRST_NAME IS
'Primeiro nome do cliente.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.CUST_LAST_NAME IS
'Sobrenome do cliente.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.NLS_LANGUAGE IS
'Idioma preferencial do cliente.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.NLS_TERRITORY IS
'Território ou região preferencial do cliente.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.CREDIT_LIMIT IS
'Limite de crédito do cliente.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.CUST_EMAIL IS
'Endereço de e-mail do cliente.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.ACCOUNT_MGR_ID IS
'Identificador do gerente de conta responsável pelo cliente.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.CUSTOMER_SINCE IS
'Data desde quando o cliente está cadastrado, armazenada como texto.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.CUSTOMER_CLASS IS
'Classe ou segmento principal do cliente.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.SUGGESTIONS IS
'Sugestões ou recomendações associadas ao cliente.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.DOB IS
'Data de nascimento do cliente armazenada como texto.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.MAILSHOT IS
'Indica se o cliente aceita receber campanhas de marketing por e-mail.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.PARTNER_MAILSHOT IS
'Indica se o cliente aceita receber campanhas de parceiros.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.PREFERRED_ADDRESS IS
'Identificador do endereço preferido do cliente.';

COMMENT ON COLUMN AI.CUSTOMERS_ORDERS.PREFERRED_CARD IS
'Identificador do cartão preferido do cliente.';
```

![SQL Workshop com o acesso a SQL Scripts](images/apex07.png)

</details>

**Pronto quando:** os comentários aparecerem no dicionário de dados do schema `AI`.

### Importe e teste o aplicativo Select AI

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

1. Baixe o [arquivo selectai.zip do workshop](https://isanjos.github.io/aidp-training/autonomousdb/app_apex/selectai.zip). No APEX, abra **App Builder → Import**, envie o ZIP e avance por **Next → Import Application → Install Supporting Objects → Run Application**.
2. Entre com a conta configurada no workspace. Selecione **OCI_GENAI** e feche o seletor. Pergunte **“Qual a quantidade de pedidos por delivery_type?”**. Você também pode agrupar por **customer_class** ou **warehouse_id**.

![App Builder com o botão Import](images/apex06.png)

![Envio do arquivo ZIP pelo assistente de importação](images/apex08.png)

![Tela de entrada do aplicativo do workshop](images/apex09.png)

![Seletor de perfil OCI_GENAI dentro do aplicativo](images/apex10.png)

![Exemplo de resposta agregada no aplicativo Select AI](images/apex11.png)

</details>

**Pronto quando:** o aplicativo responder com a quantidade de pedidos por tipo de entrega.

</details>

## 4. Proteja e teste o ORDS

<details class="workshop-step" markdown="1">
<summary><strong>Ver passos da etapa</strong></summary>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Ver prompts da etapa</strong></summary>

**1. Aplique Data Redaction à coluna de e-mail**

```text
<copy>
Use a conexão SQLcl salva de AI: <SUBSTITUA AQUI>.
Crie ou confira REDACT_CUST_EMAIL_ORDS em AI.CUSTOMERS_ORDERS.CUST_EMAIL usando
o PL/SQL deste Lab 2 para /v1/consulta. Valide os metadados da política e retorne apenas
as contagens de registros e de e-mails preenchidos na sessão SQL. Se a conexão salva não
estiver disponível, indique onde colar o PL/SQL no APEX com o schema AI.
</copy>
```

**2. Crie a rota REST autenticada**

```text
<copy>
Conexão SQLcl salva de AI: <SUBSTITUA AQUI>
Papel ORDS autorizado para o laboratório: <SUBSTITUA AQUI>
Configure no schema AI o módulo api de base /v1/, o template consulta e o handler GET
de leitura com a consulta do Lab 2. Proteja o módulo com um privilégio associado ao
papel informado antes de publicar. Reutilize os objetos compatíveis. Se a API de
configuração não estiver disponível, guie a criação pelo APEX → RESTful Services.
Retorne a URL da rota e o privilégio aplicado.
</copy>
```

**3. Teste o acesso e confira o mascaramento**

```text
<copy>
URL ORDS do laboratório: <SUBSTITUA AQUI>
Use o cliente REST já autenticado e autorizado no meu ambiente. Faça GET em /v1/consulta
e reporte só o status, a quantidade de registros da página e se CUST_EMAIL veio mascarado
ou vazio. Confira que o GET anônimo retorna 401 ou 403. Se faltar um cliente autenticado,
guie o teste sem pedir token no chat. Se o e-mail original aparecer, não mostre o valor.
</copy>
```

</details>

### Aplique Data Redaction à coluna de e-mail

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

Em **APEX → SQL Workshop → SQL Commands**, com o schema **AI**, execute o bloco PL/SQL abaixo. Cole de `BEGIN` a `END;` se estiver no SQL Commands. A condição usa o módulo da rota **/v1/consulta**.

```sql
BEGIN
  DBMS_REDACT.ADD_POLICY(
    object_schema  => 'AI',
    object_name    => 'CUSTOMERS_ORDERS',
    policy_name    => 'REDACT_CUST_EMAIL_ORDS',
    column_name    => 'CUST_EMAIL',
    function_type  => DBMS_REDACT.FULL,
    expression     => 'SYS_CONTEXT(''USERENV'',''MODULE'') = ''/v1/consulta'''
  );
END;
/
```

Na sessão SQL do APEX, confira a contagem de registros e de e-mails preenchidos. Assim você valida a origem sem listar e-mails.

```sql
SELECT COUNT(*) AS pedidos, COUNT(cust_email) AS emails_preenchidos
FROM AI.CUSTOMERS_ORDERS;
```

![Menu SQL Commands para configurar Data Redaction](images/apex12.png)

![Painel de resultados do SQL Commands com os valores ocultos](images/apex13.png)

</details>

**Pronto quando:** a política estiver configurada e a consulta SQL de contagem funcionar.

### Crie a rota REST autenticada

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

1. Em **APEX → SQL Workshop → RESTful Services**, registre o schema **AI** se necessário. Em **Modules → Create Module**, informe **api**, o base path **/v1/** e mantenha o módulo sem publicar enquanto configura o acesso.
2. Abra **Create Template**, informe **consulta** e crie um handler **GET**, usando a consulta abaixo como fonte **Collection Query**.
3. Em **Privileges**, crie um privilégio, associe o módulo **api** e selecione o papel autorizado da turma. Depois, publique o módulo e copie a URL da rota. [Proteger módulos REST no APEX](https://docs.oracle.com/en/database/oracle/apex/26.1/aeutl/managing-restful-service-modules.html)

```sql
select cust_first_name, cust_last_name, cust_email from customers_orders
```

![SQL Workshop com RESTful Services](images/apex14.png)

![Formulário com o nome e o base path do módulo ORDS](images/apex15.png)

![Criação do template de URI consulta](images/apex16.png)

![Configuração do handler e da fonte SQL](images/apex17.png)

</details>

**Pronto quando:** a rota GET estiver disponível aos participantes autorizados.

### Teste o acesso e confira o mascaramento

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Ver passos</strong></summary>

1. Com um cliente REST autenticado e autorizado, faça **GET** na URL copiada em **RESTful Services**. Confira que a resposta de sucesso traz registros sem o valor original de `CUST_EMAIL`.
2. Faça o mesmo GET sem credenciais. Confira que a rota retorna **401 ou 403**. Se o e-mail original aparecer ou a chamada anônima for aceita, mantenha o módulo sem publicar e revise a configuração com o responsável pelo workshop.

![Exemplo do JSON retornado sem o valor original do e-mail](images/apex18.png)

</details>

**Pronto quando:** o GET autenticado retornar e-mail mascarado e a chamada anônima for recusada.

</details>

## Laboratório finalizado

<details class="workshop-step" markdown="1">
<summary><strong>Ver conclusão</strong></summary>

Confira o job de atualização, uma resposta do Select AI e a rota ORDS autenticada com e-mail mascarado.

</details>

## 👥 Agradecimentos

<details class="workshop-step" markdown="1">
<summary><strong>Ver autores</strong></summary>

- **Autores** - Caio Oliveira
- **Autores Contribuintes** - Isabelle Anjos
- **Última Atualização Por/Data** - Agosto 2026

</details>

## 🛡️ Declaração de Porto Seguro (Safe Harbor)

<details class="workshop-step" markdown="1">
<summary><strong>Ver declaração</strong></summary>

O tutorial apresentado tem como objetivo traçar a orientação dos nossos produtos em geral. É destinado somente a fins informativos e não pode ser incorporado a um contrato. Ele não representa um compromisso de entrega de qualquer tipo de material, código ou funcionalidade e não deve ser considerado em decisões de compra. O desenvolvimento, a liberação, a data de disponibilidade e a precificação de quaisquer funcionalidades ou recursos descritos para produtos da Oracle estão sujeitos a mudanças e são de critério exclusivo da Oracle Corporation.

Esta é a tradução de uma apresentação em inglês preparada para a sede da Oracle nos Estados Unidos. A tradução é realizada como cortesia e não está isenta de erros. Os recursos e funcionalidades podem não estar disponíveis em todos os países e idiomas. Caso tenha dúvidas, entre em contato com o representante de vendas da Oracle.

</details>
