# Laboratório 0 — Configuração Claude

**Uma pessoa cria a instância. Cada pessoa conecta seu Claude com a própria conta OCI.**

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:1em 0 1.5em;color:#213d34">
  <div style="flex:1 1 230px;background:#e8f2ed;border-radius:8px;padding:12px 14px">
    <strong><a href="#AVoucriareusaroAIDP">A · Vou criar e usar o AIDP</a></strong><br>
    IAM → Criar → Compartilhar → Conectar
  </div>
  <div style="flex:1 1 230px;background:#eef2f8;border-radius:8px;padding:12px 14px">
    <strong><a href="#BVouusaroAIDPjcriado">B · Vou usar o AIDP já criado</a></strong><br>
    Receber acesso → Conectar
  </div>
</div>

## A. Vou criar e usar o AIDP

### <span style="display:inline-block;background:#254e40;color:#fff;border-radius:5px;padding:.15em .45em;margin-right:.3em;font-weight:700;line-height:1.25">A1</span> Copie o OCID do compartimento e peça a liberação no IAM

**Quem cria o AIDP:** no Console OCI, abra **☰ → Identity & Security → Compartments**. Abra o compartimento do workshop e clique em **Details → OCID → Copy**. Se o compartimento estiver dentro de outro, abra primeiro o compartimento pai. Você também pode buscar pelo nome na barra superior. O print usa **IsabelleAnjos** como referência.

![Compartimentos do OCI. A seta aponta para o botão Copy ao lado do OCID ocultado.](images/iam-copiar-ocid.jpg)

**Administrador OCI:** em **Identity & Security → Domains → seu domínio → Groups**, confirme que o criador e a turma estão no mesmo grupo OCI do workshop. Se a política desse grupo já inclui `manage ai-data-platforms` no compartimento do workshop, siga para A2. Para configurar a política pela primeira vez:

1. Abra **Identity & Security → Policies**. Selecione o compartimento do workshop e clique em **Create Policy**.

    ![Policies do OCI. Seta 1 aponta para o filtro Compartment e seta 2 para o botão Create Policy.](images/iam-criar-politica.jpg)

2. Preencha **Name** e **Description**, confira **Compartment** e clique em **Show manual editor**.

    ![Formulário Create Policy. Seta 3 aponta para Compartment e seta 4 para Show manual editor.](images/iam-editor-manual.jpg)

3. Copie a política abaixo. Troque o primeiro `<SUBSTITUA AQUI>` pelo **grupo** e o segundo pelo **OCID do compartimento**. Se o grupo estiver em um domínio personalizado, use `Domínio/Grupo`. Cole no editor e clique em **Create**.

    ![Editor manual. Seta 5 aponta para onde colar as regras e seta 6 para Create.](images/iam-colar-e-criar.jpg)

```text
<copy>
allow group <SUBSTITUA AQUI> to manage ai-data-platforms in compartment id <SUBSTITUA AQUI>
allow group <SUBSTITUA AQUI> to manage autonomous-databases in compartment id <SUBSTITUA AQUI>
</copy>
```

A primeira linha permite que todos os membros do grupo criem, alterem e excluam instâncias **AIDP** no compartimento. Use a segunda se for criar o **Autonomous Database** no Laboratório 1. Restrinja essas permissões ao compartimento do workshop. Antes de criar sua primeira instância, peça ao administrador para conferir as regras do serviço em **Create AI Data Platform → Add Policies → Advanced**. [Criar política no Console](https://docs.oracle.com/en-us/iaas/Content/Identity/policymgmt/managingpolicies_topic-To_create_a_policy.htm) · [Políticas do AIDP](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/iam-policies-oracle-ai-data-platform.html) · [Políticas do Autonomous Database](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/autonomous-database-iam-policies.html)

**Vault, se for usar no Laboratório 1.** Para permitir que a criação do banco use um segredo existente, o administrador preenche o **grupo**, o **OCID do compartimento do segredo** e o **OCID do segredo**. [Permissões do OCI Vault](https://docs.oracle.com/en-us/iaas/Content/Identity/Reference/keypolicyreference.htm)

```text
<copy>
allow group <SUBSTITUA AQUI> to read secret-bundles in compartment id <SUBSTITUA AQUI> where target.secret.id = '<SUBSTITUA AQUI>'
</copy>
```

### <span style="display:inline-block;background:#254e40;color:#fff;border-radius:5px;padding:.15em .45em;margin-right:.3em;font-weight:700;line-height:1.25">A2</span> Prepare seu perfil e crie a instância

<div style="background:#e8f2ed;border-left:4px solid #254e40;border-radius:6px;color:#213d34;padding:12px 14px;margin:1em 0">
  <strong>Primeiro, <a href="#ParatodosPrepareseuperfilOCI">configure seu perfil OCI</a>. Depois volte aqui para criar a instância.</strong>
</div>

Abra o **Claude Code local** com sua conta conectada. Tenha o **OCI CLI** instalado. Clique em **Copy**, troque os quatro campos `<SUBSTITUA AQUI>` e envie o prompt. [Instalar OCI CLI](https://docs.oracle.com/en-us/iaas/Content/API/SDKDocs/cliinstall.htm)

- **Perfil OCI** — o nome entre colchetes no arquivo local, como `AIDP-LAB`.
- **Região** — o código da região do workshop, como `sa-saopaulo-1`.
- **Compartimento** — o OCID que você copiou em A1.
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

### <span style="display:inline-block;background:#254e40;color:#fff;border-radius:5px;padding:.15em .45em;margin-right:.3em;font-weight:700;line-height:1.25">A3</span> Prepare o ambiente para a turma e conecte seu Claude

1. Se precisar criar o cluster pelo Claude, [instale o Ask AIDP](#ParatodosConecteoClaudeaoAIDP) primeiro. Crie ou reutilize o workspace e o cluster Spark do [Laboratório 1](https://isanjos.github.io/aidp-training/?lab=aidataplatform).
2. [Copie a região e os três IDs](#ParatodosOndecopiarosIDs) e passe esses quatro dados à turma. Com seu próprio perfil OCI, [conecte seu Claude e teste o acesso](#ParatodosConecteoClaudeaoAIDP) também.

<details markdown="1">
<summary><strong>Só se o teste falhar por falta de acesso no Workbench</strong></summary>

O `manage ai-data-platforms` vale para a instância no OCI. O Workbench controla o acesso ao workspace e ao cluster. Se o teste da turma passar, siga com o workshop.

- **Workspace** → em **Workspaces → ⋯ → Permissions → New Permission**, conceda `USER` à turma.
- **Cluster** → em **Compute → cluster → Permissions → New Permission**, conceda `Read` para consultar e anexar notebooks ou `Use` se a turma também for iniciar ou parar o cluster.

[Permissões do Workbench](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/permissions-model.html)

</details>

## B. Vou usar o AIDP já criado

1. **Confirme seu acesso.** Fale com a pessoa responsável e confira que seu **usuário OCI** está no mesmo grupo do criador. Peça a **região**, o **OCID da instância**, o **ID do workspace** e o **ID do cluster**. Se o workspace ou o cluster não aparecer, peça a liberação no **Workbench**. Se já tem acesso e quer localizar os IDs, [veja os prints](#ParatodosOndecopiarosIDs).
2. **Configure seu perfil OCI.** [Siga os passos](#ParatodosPrepareseuperfilOCI) com sua própria conta.
3. **Conecte seu Claude.** [Rode o teste](#ParatodosConecteoClaudeaoAIDP) com os dados recebidos.

## Para todos · Prepare seu perfil OCI

Use sua própria conta OCI. Se já tem um perfil com chave de API para essa conta, use o perfil existente. Se o instrutor indicar token de sessão, siga a configuração correspondente. [Autenticação do Ask AIDP](https://github.com/oracle-samples/oracle-aidp-samples/tree/main/ai/claude-code-plugins/ask-aidp#configure)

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

## Para todos · Conecte o Claude ao AIDP

### 1. Instale o Ask AIDP no Claude Code

Se já instalou o plugin, vá direto para o teste. Caso contrário, cole este prompt no Claude Code local.

```text
<copy>
Instale os plugins AIDP deste repositório no Claude Code. Priorize o Ask AIDP.
https://github.com/oracle-samples/oracle-aidp-samples/tree/main/ai/claude-code-plugins
Se precisar, registre um marketplace local a partir do checkout da Oracle.
Se faltar aidp, instale o CLI e o SDK da mesma versão do release oficial:
https://github.com/oracle/aidataplatform-sdk/releases
</copy>
```

### 2. Teste a conexão

Copie o prompt, preencha os cinco campos com a região, os IDs do ambiente compartilhado e o nome do seu perfil OCI. Envie no Claude Code local.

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

## Para todos · Onde copiar os IDs

### OCID e região da instância AIDP

No Console OCI, abra **Analytics & AI → AI Data Platform**. Selecione a região e o compartimento da instância. Na linha da instância, clique em **⋯ → Copy OCID**. Use o código da região do workshop, como `sa-saopaulo-1`.

![Console OCI. Seta 1 aponta para o menu de três pontos da instância. Seta 2 aponta para Copy OCID.](images/copiar-instancia.jpg)

### ID do workspace

Abra o Workbench pelo nome da instância. No menu lateral, abra **Workspaces**. Na linha do workspace que você vai usar, clique em **⋯ → Copy Id**.

![Workbench. Seta 1 aponta para o menu de três pontos do workspace. Seta 2 aponta para Copy Id.](images/copiar-workspace.jpg)

### ID do cluster Spark

Abra esse mesmo workspace e vá em **Compute → Clusters**. Na linha do cluster Spark, clique em **⋯ → Copy Id**.

![Workbench. Seta 1 aponta para o menu de três pontos do cluster Spark. Seta 2 aponta para Copy Id.](images/copiar-cluster.jpg)
