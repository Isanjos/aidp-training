# Laboratório 0 — Configuração Claude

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

| Informação | Onde encontrar |
| --- | --- |
| **Região e OCID da instância AIDP** | No Console OCI, selecione a região da instância. Em **Analytics & AI → AI Data Platform Workbench**, escolha o compartimento, abra a instância e copie o **OCID** nos detalhes. |
| **ID do workspace** | No Workbench, abra **Workspaces** e clique em **⋯ → Copy ID** na linha do workspace. |
| **ID do cluster Spark** | No workspace, abra **Compute → Clusters** e clique em **⋯ → Copy ID** na linha do cluster. |
| **Perfil OCI** | Use o nome entre colchetes no arquivo local `~/.oci/config`, como `DEFAULT`. Se ainda não tiver um perfil, confirme com o instrutor se deve usar chave de API ou token de sessão. |

Cole somente o nome do perfil. Mantenha a chave privada, o token e o conteúdo do arquivo OCI no seu computador. [Acesso à instância](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/get-started-oracle-ai-data-platform.html) · [Como copiar IDs](https://docs.oracle.com/en/cloud/paas/ai-data-platform/aidug/known-issues.html) · [Configuração do Ask AIDP](https://github.com/oracle-samples/oracle-aidp-samples/tree/main/ai/claude-code-plugins/ask-aidp#configure)

## 3. Confira o resultado

O teste passa quando o Claude retorna os nomes do workspace e do cluster com `exitCode: 0` nas duas consultas. Um cluster `STOPPED` ainda pode ser consultado. Para rodar notebooks depois, ele precisa estar `ACTIVE`.
