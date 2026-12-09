# Laboratório 0 — Configuração Claude

**Uma pessoa prepara o AIDP. Cada participante conecta o Claude Code com sua própria conta OCI.**

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:1em 0 1.5em;color:#213d34">
  <div style="flex:1 1 230px;background:#e8f2ed;border-radius:8px;padding:12px 14px">
    <strong><a href="#AVoucriareusaroAIDP">A · Vou criar e usar o AIDP</a></strong><br>
    Confira o IAM → Crie a instância → Compartilhe e teste
  </div>
  <div style="flex:1 1 230px;background:#eef2f8;border-radius:8px;padding:12px 14px">
    <strong><a href="#BVouusaroAIDPjcriado">B · Vou usar o AIDP já criado</a></strong><br>
    Receba os dados → Prepare seu perfil → Teste a conexão
  </div>
</div>

## A. Vou criar e usar o AIDP

<details class="workshop-step" markdown="1">
<summary><strong>Ver etapas A1 a A3</strong></summary>

### <span style="display:inline-block;background:#254e40;color:#fff;border-radius:5px;padding:.15em .45em;margin-right:.3em;font-weight:700;line-height:1.25">A1</span> Copie o OCID e confirme o IAM

- **Você:** em **Console OCI → ☰ → Identity & Security → Compartments**, abra o compartimento do workshop e clique em **Details → OCID → Copy**. Também dá para buscar o compartimento pelo nome na barra superior.
- **Administrador OCI:** em **Domains → seu domínio → Groups**, confirme que o criador e a turma estão no mesmo grupo. Se o grupo já tem `manage ai-data-platforms` no compartimento do workshop, siga para **A2**. Na primeira instância do workshop, confira também **Create AI Data Platform → Add Policies → Advanced**.

<details markdown="1">
<summary><strong>Ver o print do botão Copy</strong></summary>

![Compartimentos do OCI. A seta aponta para o botão Copy ao lado do OCID ocultado.](images/iam-copiar-ocid.jpg)

</details>

<details markdown="1">
<summary><strong>Administrador · Criar a política pela primeira vez</strong></summary>

1. Em **Identity & Security → Policies**, selecione o compartimento do workshop e clique em **Create Policy**.

    ![Policies do OCI. Seta 1 aponta para o filtro Compartment e seta 2 para o botão Create Policy.](images/iam-criar-politica.jpg)

2. Preencha **Name** e **Description**. Confira **Compartment** e clique em **Show manual editor**.

    ![Formulário Create Policy. Seta 3 aponta para Compartment e seta 4 para Show manual editor.](images/iam-editor-manual.jpg)

3. Copie a regra, preencha **grupo** e **OCID do compartimento** e clique em **Create**. Para um domínio personalizado, use `Domínio/Grupo`.

    ![Editor manual. Seta 5 aponta para onde colar as regras e seta 6 para Create.](images/iam-colar-e-criar.jpg)

```text
<copy>
allow group <SUBSTITUA AQUI> to manage ai-data-platforms in compartment id <SUBSTITUA AQUI>
allow group <SUBSTITUA AQUI> to manage autonomous-databases in compartment id <SUBSTITUA AQUI>
</copy>
```

A primeira regra permite aos membros do grupo criar, alterar e excluir instâncias AIDP no compartimento. Use a segunda apenas se for criar o Autonomous Database no Lab 1. [Políticas do AIDP](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/iam-policies-oracle-ai-data-platform.html)

**Se o Lab 1 usar um segredo do Vault**, preencha **grupo**, **OCID do compartimento do segredo** e **OCID do segredo**. [Permissões do OCI Vault](https://docs.oracle.com/en-us/iaas/Content/Identity/Reference/keypolicyreference.htm)

```text
<copy>
allow group <SUBSTITUA AQUI> to read secret-bundles in compartment id <SUBSTITUA AQUI> where target.secret.id = '<SUBSTITUA AQUI>'
</copy>
```

</details>

### <span style="display:inline-block;background:#254e40;color:#fff;border-radius:5px;padding:.15em .45em;margin-right:.3em;font-weight:700;line-height:1.25">A2</span> Crie a instância

<div style="background:#e8f2ed;border-left:4px solid #254e40;border-radius:6px;color:#213d34;padding:12px 14px;margin:1em 0">
  <strong>Primeiro, <a href="#ParatodosPrepareseuperfilOCI">configure seu perfil OCI</a>. Depois volte à etapa A2 para criar a instância.</strong>
</div>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Copiar prompt</strong></summary>

**1. Crie a instância**

**Faça no Claude Code.** Instale o **OCI CLI**, clique em **Copy** e preencha os quatro campos. Use o OCID de **A1**, o nome do seu perfil OCI, o código da região e um nome para a instância. [Instalar OCI CLI](https://docs.oracle.com/en-us/iaas/Content/API/SDKDocs/cliinstall.htm)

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

</details>

<details markdown="1" style="background:#eef2f8;color:#263b57;border:1px solid #d6dfeb;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Caminho manual · Criar a instância no Console OCI</strong></summary>

1. No Console, abra **Analytics & AI → AI Data Platform → Create AI Data Platform instance**.
2. Selecione o compartimento do workshop, nomeie a instância e use **workspace01** como workspace inicial.
3. Confira **Add Policies**, deixe **AI Features** para a etapa de agentes e clique em **Create**.

![Menu Analytics & AI com AI Data Platform](images/link_aidp.png)

![Formulário com nome da instância e workspace inicial](images/form01.png)

![Opções de Lakehouse, Add Policies e botão Create](images/form02.png)

</details>

**Avance quando a instância estiver `Active`.**

### <span style="display:inline-block;background:#254e40;color:#fff;border-radius:5px;padding:.15em .45em;margin-right:.3em;font-weight:700;line-height:1.25">A3</span> Compartilhe o ambiente e teste seu Claude

1. **Prepare o workspace e o cluster Spark** no [Laboratório 1](https://isanjos.github.io/aidp-training/?lab=aidataplatform#1Prepareoworkspaceeocluster). Se for criar o cluster no Claude, [instale o Ask AIDP](#ParatodosConecteoClaudeaoAIDP) primeiro.
2. **Envie os dados à turma.** [Veja onde copiar](#ParatodosOndecopiarosIDs) a região, o OCID da instância, o ID do workspace e o ID do cluster.
3. **Teste com sua própria conta.** [Conecte seu Claude Code](#ParatodosConecteoClaudeaoAIDP) usando esses dados.

<details markdown="1">
<summary><strong>Só se o teste falhar por falta de acesso no Workbench</strong></summary>

O `manage ai-data-platforms` vale para a instância no OCI. O Workbench controla o acesso ao workspace e ao cluster. Se o teste da turma passar, siga com o workshop.

- **Workspace** → em **Workspaces → ⋯ → Permissions → New Permission**, conceda `USER` à turma.
- **Cluster** → em **Compute → cluster → Permissions → New Permission**, conceda `Read` para consultar e anexar notebooks ou `Use` se a turma também for iniciar ou parar o cluster.

[Permissões do Workbench](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/permissions-model.html)

</details>

</details>

## B. Vou usar o AIDP já criado

<details class="workshop-step" markdown="1">
<summary><strong>Ver passos para participar</strong></summary>

1. **Receba os dados.** Confirme com o responsável que sua conta OCI está no grupo do workshop. Peça **região**, **OCID da instância**, **ID do workspace** e **ID do cluster**.
2. **[Prepare seu perfil OCI](#ParatodosPrepareseuperfilOCI)** com sua própria conta.
3. **[Conecte o Claude Code e rode o teste](#ParatodosConecteoClaudeaoAIDP)** com os dados recebidos.

</details>

## Para todos · Prepare seu perfil OCI

<details class="workshop-step" markdown="1">
<summary><strong>Ver configuração do perfil OCI</strong></summary>

**Já tem um perfil com chave de API?** Abra `~/.oci/config` (Windows: `%USERPROFILE%\.oci\config`) e anote o nome entre colchetes. Exemplo: `[DEFAULT]` → `DEFAULT`.

<details markdown="1">
<summary><strong>Ainda preciso criar minha chave de API</strong></summary>

1. **Abra API keys.** No Console OCI, siga **Perfil → User settings → Tokens and keys → API keys → Add API key**. Se vir **My profile**, procure **API Keys** em **Resources**.

    ![Console OCI, aba Tokens and keys. A seta aponta para o botão Add API key.](images/perfil-add-api-key.jpg)

2. **Baixe o `.pem`.** Escolha **Generate API key pair → Download private key**. Guarde o arquivo na pasta `.oci` do seu usuário e clique em **Add** para registrar a chave pública. Crie a pasta se precisar (`mkdir -p ~/.oci` no macOS/Linux).

    ![Diálogo Add API key. A seta 1 aponta para Generate API key pair e a seta 2 para Download private key.](images/perfil-baixar-pem.jpg)

3. **Copie o perfil.** Em **Configuration File Preview**, clique em **Copy**. Cole no arquivo `config` da pasta `.oci`. Se o arquivo já existir, adicione o bloco ao final com um nome livre, por exemplo `[AIDP-LAB]`.

    ![Prévia da configuração sem os dados da conta. A seta aponta para o botão Copy.](images/perfil-copiar-config.jpg)

4. **Aponte para a chave.** Em `key_file=`, informe o caminho completo do `.pem`. No macOS/Linux, rode `chmod 600 caminho/da-chave.pem` com o caminho da sua chave. Guarde a chave localmente e anote o nome do perfil sem os colchetes.

Para reabrir a prévia, clique em **API keys → ⋯ → View configuration file**. [Chave de API no OCI](https://docs.oracle.com/en-us/iaas/Content/Identity/access/to_upload_an_API_signing_key.htm) · [Autenticação do Ask AIDP](https://github.com/oracle-samples/oracle-aidp-samples/tree/main/ai/claude-code-plugins/ask-aidp#configure)

</details>

**Seu próximo passo:** [volte ao caminho A](#AVoucriareusaroAIDP) para criar a instância ou [conecte o Claude Code](#ParatodosConecteoClaudeaoAIDP) se já recebeu os dados.

</details>

## Para todos · Conecte o Claude ao AIDP

<details class="workshop-step" markdown="1">
<summary><strong>Ver instalação e teste de conexão</strong></summary>

<details markdown="1" style="background:#e8f2ed;color:#213d34;border:1px solid #cbded4;border-radius:8px;padding:10px 14px;margin:.5em 0">
<summary><strong>Faça no Claude · Ver prompts da etapa</strong></summary>

**1. Instale o Ask AIDP**

**Faça no Claude Code.** Clique em **Copy** e cole o prompt. Se o plugin já estiver instalado, vá para o teste.

```text
<copy>
Instale os plugins AIDP deste repositório no Claude Code. Priorize o Ask AIDP.
https://github.com/oracle-samples/oracle-aidp-samples/tree/main/ai/claude-code-plugins
Se precisar, registre um marketplace local a partir do checkout da Oracle.
Se faltar aidp, instale o CLI e o SDK da mesma versão do release oficial:
https://github.com/oracle/aidataplatform-sdk/releases
</copy>
```

**2. Teste a conexão**

Separe os **quatro dados do ambiente** e o **nome do seu perfil OCI**. Se precisar localizar algum dado, [veja os prints](#ParatodosOndecopiarosIDs).

**Faça no Claude Code.** Clique em **Copy**, troque os cinco campos `<SUBSTITUA AQUI>` e envie.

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

</details>

<div style="background:#e8f2ed;border-left:4px solid #254e40;border-radius:6px;color:#213d34;padding:12px 14px;margin:1em 0">
  <strong>Deu certo?</strong><br>
  ✓ O teste retornou <code>exitCode: 0</code> para o workspace e o cluster.
</div>

<details markdown="1">
<summary><strong>Se precisar reabrir o Claude ou o cluster estiver parado</strong></summary>

Reabra o Claude Code com as variáveis indicadas pelo plugin e peça **“Execute o teste de conexão com o workspace e o cluster configurados.”**

O cluster `STOPPED` pode aparecer no teste. Para rodar notebooks, ele precisa estar `ACTIVE`.

</details>

</details>

## Para todos · Onde copiar os IDs

<details class="workshop-step" markdown="1">
<summary><strong>Ver onde copiar cada ID</strong></summary>

### OCID e região da instância AIDP

**Console OCI → Analytics & AI → AI Data Platform → ⋯ → Copy OCID.** Selecione a região e o compartimento da instância. Anote também o código da região, como `sa-saopaulo-1`.

![Console OCI. Seta 1 aponta para o menu de três pontos da instância. Seta 2 aponta para Copy OCID.](images/copiar-instancia.jpg)

### ID do workspace

Abra a instância e siga **Workbench → Workspaces → ⋯ → Copy Id** na linha do workspace.

![Workbench. Seta 1 aponta para o menu de três pontos do workspace. Seta 2 aponta para Copy Id.](images/copiar-workspace.jpg)

### ID do cluster Spark

No mesmo workspace, siga **Compute → Clusters → ⋯ → Copy Id** na linha do cluster Spark.

![Workbench. Seta 1 aponta para o menu de três pontos do cluster Spark. Seta 2 aponta para Copy Id.](images/copiar-cluster.jpg)

</details>
