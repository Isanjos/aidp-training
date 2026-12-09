# Laboratório 0 — Configuração Claude

<div role="list" aria-label="Roteiro do laboratório" style="display:flex;flex-wrap:wrap;gap:8px;margin:1em 0 1.5em;color:#213d34">
  <div role="listitem" style="flex:1 1 120px;background:#e8f2ed;border-radius:8px;padding:10px 14px"><strong>1. Libere o acesso</strong><br>IAM no OCI</div>
  <div role="listitem" style="flex:1 1 120px;background:#e8f2ed;border-radius:8px;padding:10px 14px"><strong>2. Prepare o perfil</strong><br>Chave de API local</div>
  <div role="listitem" style="flex:1 1 120px;background:#e8f2ed;border-radius:8px;padding:10px 14px"><strong>3. Crie o AIDP</strong><br>Prompt do Claude</div>
  <div role="listitem" style="flex:1 1 120px;background:#e8f2ed;border-radius:8px;padding:10px 14px"><strong>4–5. Teste a conexão</strong><br>IDs e Ask AIDP</div>
</div>

Se a instância já existe, use a etapa 2 para conferir seu perfil e siga para os IDs na etapa 4.

## 1. Libere o acesso para criar o AIDP

**Você** copia o **OCID** em **Identity & Security → Compartments → compartimento do workshop**.

**O administrador OCI** faz o seguinte:

1. Em **Identity & Security → Domains → seu domínio → Groups**, abre ou cria o grupo `AIDP-Lab-Provisioners` e inclui seu usuário OCI.
2. Em **Identity & Security → Policies → Create Policy**, escolhe o compartimento do workshop e abre **Show manual editor**.
3. Clica em **Copy** no bloco abaixo. Em cada linha, troca o primeiro campo pelo **grupo** e o segundo pelo **OCID do compartimento**. Para domínio personalizado, usa `Domínio/Grupo`. Depois, salva a política.

```text
<copy>
allow group <SUBSTITUA AQUI> to manage ai-data-platforms in compartment id <SUBSTITUA AQUI>
allow group <SUBSTITUA AQUI> to manage autonomous-databases in compartment id <SUBSTITUA AQUI>
</copy>
```

A primeira linha libera a criação do **AIDP**. Use a segunda se for criar o **Autonomous Database** no Laboratório 1. Restrinja essas permissões ao compartimento do workshop. Antes de criar sua primeira instância, peça ao administrador para conferir as regras do serviço em **Create AI Data Platform → Add Policies → Advanced**. [Criar política no Console](https://docs.oracle.com/en-us/iaas/Content/Identity/policymgmt/managingpolicies_topic-To_create_a_policy.htm) · [Políticas do AIDP](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/iam-policies-oracle-ai-data-platform.html) · [Políticas do Autonomous Database](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/autonomous-database-iam-policies.html)

**Vault, se for usar no Laboratório 1.** Para permitir que a criação do banco use um segredo existente, o administrador preenche o **grupo**, o **OCID do compartimento do segredo** e o **OCID do segredo**. [Permissões do OCI Vault](https://docs.oracle.com/en-us/iaas/Content/Identity/Reference/keypolicyreference.htm)

```text
<copy>
allow group <SUBSTITUA AQUI> to read secret-bundles in compartment id <SUBSTITUA AQUI> where target.secret.id = '<SUBSTITUA AQUI>'
</copy>
```

**Workbench compartilhado.** Se outra pessoa criou a instância, peça ao administrador `CREATE_WORKSPACE` para criar workspaces, `PRIVILEGED_USER` no workspace para criar compute e `CREATE_CATALOG` no Master Catalog para criar catálogos. [Permissões do Workbench](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/permissions-model.html)

## 2. Prepare o perfil OCI e a chave de API

Se já tem um perfil OCI com chave de API e acesso ao compartimento do workshop, pule para a etapa 3. Se o instrutor indicar token de sessão, use a configuração correspondente. [Autenticação do Ask AIDP](https://github.com/oracle-samples/oracle-aidp-samples/tree/main/ai/claude-code-plugins/ask-aidp#configure)

<div style="background:#e8f2ed;border-left:4px solid #38624e;border-radius:6px;color:#213d34;padding:12px 14px;margin:1em 0">
  <strong>No Console OCI</strong><br>
  Ícone do perfil → User settings → Tokens and keys → API keys → Add API key
</div>

1. **Abra a tela da chave.** No canto superior direito do Console OCI, clique no ícone do perfil. Abra **User settings → Tokens and keys**. Em **API keys**, clique em **Add API key**. Se o menu mostrar **My profile**, procure **API Keys** em **Resources**.

    ![Console OCI, aba Tokens and keys. A seta aponta para o botão Add API key.](images/perfil-add-api-key.jpg)

2. **Baixe a chave privada.** Escolha **Generate API key pair → Download private key**. Guarde o arquivo `.pem` na pasta `.oci` do seu usuário. Se a pasta ainda não existir, crie-a com `mkdir -p ~/.oci` no macOS ou Linux, ou crie `.oci` dentro de `%USERPROFILE%` no Windows. Depois clique em **Add** para registrar a chave pública no OCI.

    ![Diálogo Add API key. A seta 1 aponta para Generate API key pair e a seta 2 para Download private key.](images/perfil-baixar-pem.jpg)

3. **Copie a configuração.** Na janela **Configuration File Preview**, clique em **Copy**. No seu computador, cole o bloco em `~/.oci/config` ou, no Windows, em `%USERPROFILE%\.oci\config`. Se o arquivo já existir, acrescente o bloco ao final e dê a ele um nome disponível, como `[AIDP-LAB]`.

    ![Prévia da configuração sem os dados da conta. A seta aponta para o botão Copy.](images/perfil-copiar-config.jpg)

4. **Aponte para o arquivo `.pem`.** Na linha `key_file=`, coloque o caminho completo da chave privada que você baixou, por exemplo `key_file=/Users/seu-usuario/.oci/aidp-lab.pem`. No macOS ou Linux, restrinja o acesso à chave com `chmod 600` seguido do caminho do arquivo. Mantenha a chave e a configuração no seu computador.
5. **Preencha o prompt.** Use somente o nome entre colchetes no campo **Perfil OCI**. Se o bloco começa com `[AIDP-LAB]`, digite **`AIDP-LAB`**. Se começa com `[DEFAULT]`, digite **`DEFAULT`**.

Para reabrir a configuração no OCI, volte a **API keys** e clique em **⋯ → View configuration file** na linha da chave. [Criar uma chave de assinatura](https://docs.oracle.com/en-us/iaas/Content/Identity/access/to_upload_an_API_signing_key.htm) · [Reabrir a configuração da chave](https://docs.oracle.com/en-us/iaas/Content/Identity/access/to_get_the_config_file_snippet_for_an_API_signing_key.htm)

## 3. Crie a instância AIDP no Claude Code

Abra o **Claude Code local** com sua conta conectada. Tenha o **OCI CLI** instalado. Clique em **Copy**, troque os quatro campos `<SUBSTITUA AQUI>` e envie o prompt. [Instalar OCI CLI](https://docs.oracle.com/en-us/iaas/Content/API/SDKDocs/cliinstall.htm)

- **Perfil OCI** — o nome entre colchetes no arquivo local, como `AIDP-LAB`.
- **Região** — o código da região do workshop, como `sa-saopaulo-1`.
- **Compartimento** — o OCID que você copiou na etapa 1.
- **Nome da instância** — o nome que você quer ver no Console OCI.

```text
<copy>
Crie ou reutilize uma instância Oracle AI Data Platform pelo OCI CLI.
Perfil OCI: <SUBSTITUA AQUI>
Região: <SUBSTITUA AQUI>
OCID do compartimento: <SUBSTITUA AQUI>
Nome da instância: <SUBSTITUA AQUI>

Se ainda não existir nesse compartimento, execute oci ai-data-platform ai-data-platform create
com workspace inicial workspace01 e AI Features desabilitado.
Acompanhe a criação e mostre o estado, a região, o OCID e o workspace inicial.
Se o OCI recusar a operação, informe a etapa e o erro retornado.
</copy>
```

**Continue quando a instância estiver Active.** Se preferir criar pelo Console, siga os prints do [Laboratório 1](https://isanjos.github.io/aidp-training/?lab=aidataplatform).

### Instale os plugins para continuar pelo Claude

Cole este segundo prompt para instalar o Ask AIDP antes de criar o cluster pelo Claude. Você também pode usá-lo se criou a instância pelo Console.

```text
<copy>
Instale os plugins AIDP deste repositório no Claude Code. Priorize o Ask AIDP.
https://github.com/oracle-samples/oracle-aidp-samples/tree/main/ai/claude-code-plugins
Se precisar, registre um marketplace local a partir do checkout da Oracle.
Se faltar aidp, instale o CLI e o SDK da mesma versão do release oficial:
https://github.com/oracle/aidataplatform-sdk/releases
</copy>
```

## 4. Reúna os IDs para o teste

Se acabou de criar a instância, siga a etapa **Cluster Spark spark01** do [Laboratório 1](https://isanjos.github.io/aidp-training/?lab=aidataplatform) e volte com o ID do cluster. Para criar pelo Claude, informe antes o perfil OCI, a região, o OCID da instância e o ID do workspace. Use o teste completo da etapa 5 depois de obter o ID do cluster.

### OCID e região da instância AIDP

No Console OCI, abra **Analytics & AI → AI Data Platform**. Selecione a região e o compartimento da instância. Na linha da instância, clique em **⋯ → Copy OCID**. Use o código da região do workshop, como `sa-saopaulo-1`.

![Console OCI. Seta 1 aponta para o menu de três pontos da instância. Seta 2 aponta para Copy OCID.](images/copiar-instancia.jpg)

### ID do workspace

Abra o Workbench pelo nome da instância. No menu lateral, abra **Workspaces**. Na linha do workspace que você vai usar, clique em **⋯ → Copy Id**.

![Workbench. Seta 1 aponta para o menu de três pontos do workspace. Seta 2 aponta para Copy Id.](images/copiar-workspace.jpg)

### ID do cluster Spark

Abra esse mesmo workspace e vá em **Compute → Clusters**. Na linha do cluster Spark, clique em **⋯ → Copy Id**.

![Workbench. Seta 1 aponta para o menu de três pontos do cluster Spark. Seta 2 aponta para Copy Id.](images/copiar-cluster.jpg)

## 5. Teste a conexão

Copie o prompt, preencha os cinco campos com a região, os IDs da etapa 4 e o nome do perfil OCI. Envie no Claude Code local.

```text
<copy>
Configure o Ask AIDP com os dados abaixo e com meu perfil OCI local.
Use autenticação por chave de API (api_key) para o perfil criado neste laboratório.
Região da instância: <SUBSTITUA AQUI>
OCID da instância AIDP: <SUBSTITUA AQUI>
ID do workspace: <SUBSTITUA AQUI>
ID do cluster Spark: <SUBSTITUA AQUI>
Perfil OCI: <SUBSTITUA AQUI>

Monte o endpoint da API usando a região informada, como https://aidp.sa-saopaulo-1.oci.oraclecloud.com.
Se precisar reabrir o Claude Code para carregar os plugins e as variáveis, diga como retomar.
Execute aidp_check_connection com includeCluster=true e mostre o nome e o estado
do workspace e do cluster. Faça apenas consultas de leitura.
</copy>
```

Se precisar reabrir a sessão, entre no Claude Code com as variáveis indicadas e peça: **“Execute o teste de conexão com o workspace e o cluster configurados.”**

<div style="background:#e8f2ed;border-left:4px solid #38624e;border-radius:6px;color:#213d34;padding:14px;margin:1em 0">
  <strong>Conexão confirmada</strong><br>
  ✓ Workspace identificado · <code>exitCode: 0</code><br>
  ✓ Cluster identificado · <code>exitCode: 0</code>
</div>

Um cluster `STOPPED` ainda pode ser consultado. Para rodar notebooks depois, ele precisa estar `ACTIVE`.
