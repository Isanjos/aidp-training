# Laboratório 0 — Configuração Claude

<div role="list" aria-label="Roteiro do laboratório" style="display:flex;flex-wrap:wrap;gap:8px;margin:1em 0 1.5em;color:#213d34">
  <div role="listitem" style="flex:1 1 160px;background:#e8f2ed;border-radius:8px;padding:10px 14px"><strong>1. Claude Code</strong><br>Cole o prompt</div>
  <div role="listitem" style="flex:1 1 160px;background:#e8f2ed;border-radius:8px;padding:10px 14px"><strong>2. Console OCI</strong><br>Copie os dados</div>
  <div role="listitem" style="flex:1 1 160px;background:#e8f2ed;border-radius:8px;padding:10px 14px"><strong>3. Conexão AIDP</strong><br>Confira o resultado</div>
</div>

## 1. Cole este prompt no Claude Code

Abra uma sessão **local** do Claude Code com sua conta conectada. Troque cada `<SUBSTITUA AQUI>` pelo valor indicado na linha. Os prints abaixo mostram onde copiar cada ID.

```text
<copy>
Instale os plugins do Oracle AI Data Platform deste repositório no meu Claude Code:
https://github.com/oracle-samples/oracle-aidp-samples/tree/main/ai/claude-code-plugins

Priorize o Ask AIDP, que vou usar no teste. Se algum plugin não estiver no
marketplace público, registre um marketplace local a partir do checkout da Oracle.
Se faltar o comando aidp, instale o CLI e o SDK da mesma versão do release oficial:
https://github.com/oracle/aidataplatform-sdk/releases

Configure o Ask AIDP com os dados abaixo e com meu perfil OCI local.
Região da instância: <SUBSTITUA AQUI>
OCID da instância AIDP: <SUBSTITUA AQUI>
ID do workspace: <SUBSTITUA AQUI>
ID do cluster Spark: <SUBSTITUA AQUI>
Perfil OCI: <SUBSTITUA AQUI>

Monte o endpoint da API usando a região informada, como https://aidp.sa-saopaulo-1.oci.oraclecloud.com.
Se eu precisar fazer login no OCI ou reabrir o Claude Code, me diga em qual etapa.
Execute aidp_check_connection com includeCluster=true e mostre o nome e o estado
do workspace e do cluster. Faça apenas consultas de leitura.
</copy>
```

Se precisar reabrir o Claude Code, peça que o Claude indique como iniciar a nova sessão com as variáveis configuradas. Nela, confira o **Ask AIDP** com `/mcp` e envie: **“Execute o teste de conexão com o workspace e o cluster configurados e me mostre o resultado.”**

## 2. Encontre os dados no OCI

### OCID e região da instância AIDP

No Console OCI, abra **Analytics & AI → AI Data Platform**. Selecione a região e o compartimento da instância. Na linha da instância, clique em **⋯ → Copy OCID**. Use a região que aparece no topo do Console no campo **Região da instância** do prompt.

![Console OCI. Seta 1 aponta para o menu de três pontos da instância. Seta 2 aponta para Copy OCID.](images/copiar-instancia.jpg)

### ID do workspace

Abra o Workbench pelo nome da instância. No menu lateral, abra **Workspaces**. Na linha do workspace que você vai usar, clique em **⋯ → Copy Id**.

![Workbench. Seta 1 aponta para o menu de três pontos do workspace. Seta 2 aponta para Copy Id.](images/copiar-workspace.jpg)

### ID do cluster Spark

Abra esse mesmo workspace e vá em **Compute → Clusters**. Na linha do cluster Spark, clique em **⋯ → Copy Id**.

![Workbench. Seta 1 aponta para o menu de três pontos do cluster Spark. Seta 2 aponta para Copy Id.](images/copiar-cluster.jpg)

### Perfil OCI

No seu computador, abra `~/.oci/config` e use apenas o nome do perfil entre colchetes, como `DEFAULT`. Se ainda não tiver um perfil, confirme com o instrutor se deve usar chave de API ou token de sessão. [Configuração do Ask AIDP](https://github.com/oracle-samples/oracle-aidp-samples/tree/main/ai/claude-code-plugins/ask-aidp#configure)

## 3. Confira o resultado

<div style="background:#e8f2ed;border-left:4px solid #38624e;border-radius:6px;color:#213d34;padding:14px;margin:1em 0">
  <strong>Conexão confirmada</strong><br>
  ✓ Workspace identificado · <code>exitCode: 0</code><br>
  ✓ Cluster identificado · <code>exitCode: 0</code>
</div>

Um cluster `STOPPED` ainda pode ser consultado. Para rodar notebooks depois, ele precisa estar `ACTIVE`.
