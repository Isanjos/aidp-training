# Laboratório 0 — Configuração Claude

<div role="list" aria-label="Roteiro do laboratório" style="display:flex;flex-wrap:wrap;gap:8px;margin:1em 0 1.5em;color:#213d34">
  <div role="listitem" style="flex:1 1 160px;background:#e8f2ed;border-radius:8px;padding:10px 14px"><strong>1. Claude Code</strong><br>Cole o prompt</div>
  <div role="listitem" style="flex:1 1 160px;background:#e8f2ed;border-radius:8px;padding:10px 14px"><strong>2. Console OCI</strong><br>Copie os dados</div>
  <div role="listitem" style="flex:1 1 160px;background:#e8f2ed;border-radius:8px;padding:10px 14px"><strong>3. Conexão AIDP</strong><br>Confira o resultado</div>
</div>

## 1. Cole este prompt no Claude Code

Abra uma sessão **local** do Claude Code com sua conta conectada. Preencha os campos entre `< >` com os dados da seção seguinte.

```text
Instale os plugins do Oracle AI Data Platform deste repositório no meu Claude Code:
https://github.com/oracle-samples/oracle-aidp-samples/tree/main/ai/claude-code-plugins

Priorize o Ask AIDP, que vou usar no teste. Se algum plugin não estiver no
marketplace público, registre um marketplace local a partir do checkout da Oracle.
Se faltar o comando aidp, instale o CLI e o SDK da mesma versão do release oficial:
https://github.com/oracle/aidataplatform-sdk/releases

Configure o Ask AIDP com os dados abaixo e com meu perfil OCI local.
Região da instância: <região, por exemplo sa-saopaulo-1>
OCID da instância AIDP: <OCID>
ID do workspace: <workspace ID>
ID do cluster Spark: <cluster ID>
Perfil OCI: <nome do perfil, por exemplo DEFAULT>

Use o endpoint regional https://aidp.<região>.oci.oraclecloud.com.
Se eu precisar fazer login no OCI ou reabrir o Claude Code, me diga em qual etapa.
Execute aidp_check_connection com includeCluster=true e mostre o nome e o estado
do workspace e do cluster. Faça apenas consultas de leitura.
```

Se precisar reabrir o Claude Code, peça que o Claude indique como iniciar a nova sessão com as variáveis configuradas. Nela, confira o **Ask AIDP** com `/mcp` e envie: **“Execute o teste de conexão com o workspace e o cluster configurados e me mostre o resultado.”**

## 2. Encontre os dados no OCI

<div>
<div role="list" aria-label="Onde encontrar os dados" style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,270px),1fr));gap:12px;margin:1em 0;color:#213d34">
  <div role="listitem" style="background:#f3f6f3;border-left:4px solid #38624e;border-radius:6px;padding:14px">
    <strong>Região e OCID da instância</strong><br>
    Console OCI → Analytics &amp; AI → AI Data Platform Workbench<br>
    Escolha a região e o compartimento. Abra a instância e copie o <strong>OCID</strong>.
  </div>
  <div role="listitem" style="background:#f3f6f3;border-left:4px solid #38624e;border-radius:6px;padding:14px">
    <strong>ID do workspace</strong><br>
    Workbench → Workspaces<br>
    Na linha do seu workspace, clique em <strong>⋯ → Copy ID</strong>.
  </div>
  <div role="listitem" style="background:#f3f6f3;border-left:4px solid #38624e;border-radius:6px;padding:14px">
    <strong>ID do cluster Spark</strong><br>
    Seu workspace → Compute → Clusters<br>
    Na linha do seu cluster, clique em <strong>⋯ → Copy ID</strong>.
  </div>
  <div role="listitem" style="background:#f3f6f3;border-left:4px solid #38624e;border-radius:6px;padding:14px">
    <strong>Perfil OCI</strong><br>
    No seu computador, abra <code>~/.oci/config</code>.<br>
    Copie apenas o nome entre colchetes, como <code>DEFAULT</code>.
  </div>
</div>
</div>

Se ainda não tiver um perfil, confirme com o instrutor se deve usar chave de API ou token de sessão. Mantenha a chave privada, o token e o conteúdo do arquivo OCI no seu computador. [Acesso à instância](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/get-started-oracle-ai-data-platform.html) · [Como copiar IDs](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/known-issues.html) · [Configuração do Ask AIDP](https://github.com/oracle-samples/oracle-aidp-samples/tree/main/ai/claude-code-plugins/ask-aidp#configure)

## 3. Confira o resultado

<div style="background:#e8f2ed;border-left:4px solid #38624e;border-radius:6px;color:#213d34;padding:14px;margin:1em 0">
  <strong>Conexão confirmada</strong><br>
  ✓ Workspace identificado · <code>exitCode: 0</code><br>
  ✓ Cluster identificado · <code>exitCode: 0</code>
</div>

Um cluster `STOPPED` ainda pode ser consultado. Para rodar notebooks depois, ele precisa estar `ACTIVE`.
