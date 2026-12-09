# Laboratório 0 — Configuração Claude

Neste laboratório, você vai instalar os plugins públicos do Oracle AI Data Platform (AIDP) no Claude Code e fazer uma consulta autenticada ao seu workspace e ao seu cluster Spark.

## Pré-requisitos

- Uma sessão local do **Claude Code** com acesso à Anthropic ou ao provedor configurado pela sua organização. Este passo a passo usa o terminal no macOS ou Linux. No Windows, os mesmos comandos podem ser usados dentro do WSL com as ferramentas instaladas nele.
- Git, Python 3 e Node.js 18 ou superior. Tenha também `curl` e `unzip` para baixar e extrair os pacotes.
- Um perfil OCI com permissão de leitura no AIDP, o endpoint regional da API, o OCID da instância AIDP e os IDs do workspace e do compute Spark. Use os recursos criados na configuração do ambiente do workshop.

Confira as ferramentas e a sessão no terminal. Se o Claude Code ainda precisar de autenticação, execute `claude auth login` e conclua o login antes de fazer o teste dentro do Claude. [Instalação e autenticação do Claude Code](https://code.claude.com/docs/en/setup)

```bash
claude --version
claude auth status
node --version
python3 --version
git --version
```

## 1. Instale os plugins Oracle no Claude Code

Use uma pasta local que você possa manter após a instalação. Os comandos montam um índice local a partir dos manifestos do repositório da Oracle para que você possa instalar todos os plugins do mesmo checkout. O **Ask AIDP** será usado para checar a conexão. Os demais plugins oferecem skills de engenharia de dados, conectores Spark e fluxos de migração e integração. [Plugins publicados pela Oracle](https://github.com/oracle-samples/oracle-aidp-samples/tree/main/ai/claude-code-plugins) · [Marketplaces no Claude Code](https://code.claude.com/docs/en/plugins/install)

```bash
git clone --depth 1 --filter=blob:none --sparse \
  https://github.com/oracle-samples/oracle-aidp-samples.git \
  oracle-aidp-claude-lab
cd oracle-aidp-claude-lab
git sparse-checkout set ai/claude-code-plugins

python3 - <<'PY'
import json
from pathlib import Path

base = Path("ai/claude-code-plugins")
plugins = []
for config in sorted(base.glob("*/.claude-plugin/plugin.json")):
    metadata = json.loads(config.read_text(encoding="utf-8"))
    plugins.append({
        "name": metadata["name"],
        "source": f"./{config.parent.parent.as_posix()}",
    })

if not plugins:
    raise SystemExit("Nenhum plugin encontrado no checkout da Oracle.")

index = Path(".claude-plugin/marketplace.json")
index.parent.mkdir(exist_ok=True)
with index.open("x", encoding="utf-8") as file:
    json.dump({
        "name": "aidp-workshop",
        "description": "Índice local dos plugins da Oracle para este laboratório",
        "owner": {"name": "AIDP Workshop"},
        "plugins": plugins,
    }, file, indent=2)
PY

claude plugin validate .claude-plugin/marketplace.json
claude plugin marketplace add "$PWD" --scope user

python3 -c 'import json; print("\n".join(p["name"] for p in json.load(open(".claude-plugin/marketplace.json"))["plugins"]))' |
while IFS= read -r plugin; do
  claude plugin install "${plugin}@aidp-workshop" --scope user --yes || exit 1
done

claude plugin list
```

Na lista, confirme que `ask-aidp@aidp-workshop` aparece habilitado. Você pode rodar `claude plugin details ask-aidp` para conferir os componentes do plugin.

## 2. Instale o AIDP CLI em um ambiente Python separado

O **AIDP CLI** executa as consultas à plataforma. O **OCI CLI** configura e mantém a autenticação OCI, especialmente se você usar um token de sessão. A instalação dos plugins não instala esses clientes. [Guia do SDK e AIDP CLI](https://github.com/oracle/aidataplatform-sdk#cli) · [Instalação do OCI CLI](https://docs.oracle.com/en-us/iaas/Content/API/SDKDocs/cliinstall.htm)

Na página de releases do SDK, baixe os ZIPs `aidp-python-client-<versão>.zip` e `aidp-py-cli-<versão>.zip` da **mesma versão** e confira os checksums publicados. No terminal, entre na pasta onde você salvou os dois arquivos e substitua `<versão>` pelo número do release, sem o prefixo `v`. [Releases oficiais do SDK](https://github.com/oracle/aidataplatform-sdk/releases)

```bash
AIDP_RELEASE='<versão>'
unzip "aidp-python-client-${AIDP_RELEASE}.zip" -d sdk
unzip "aidp-py-cli-${AIDP_RELEASE}.zip" -d cli
python3 -m venv "$HOME/.venvs/aidp-workshop"
source "$HOME/.venvs/aidp-workshop/bin/activate"
python -m pip install sdk/*.whl cli/*.whl
aidp --help
export AIDP_CLI_BIN="$(command -v aidp)"
```

## 3. Configure a autenticação AIDP

Reutilize um perfil OCI válido com chave de assinatura de API. O arquivo `~/.oci/config` aponta para a chave privada local pelo campo `key_file`. Use o nome do perfil que tem acesso ao ambiente do workshop. Peça ao instrutor ou consulte os detalhes da instância, do workspace e do compute no console para preencher os identificadores. Mantenha a chave, o token e o arquivo OCI fora do chat e do Git. [Chaves de assinatura da OCI](https://docs.oracle.com/en-us/iaas/Content/API/Concepts/apisigningkey.htm)

No mesmo terminal em que você executou `aidp --help`, preencha os valores entre `< >`. O endpoint é o da API do AIDP na região do recurso. O domínio da interface do Workbench é usado para navegar no navegador.

```bash
export OCI_PROFILE='DEFAULT'
export OCI_CONFIG_FILE="$HOME/.oci/config"
export AIDP_AUTH='api_key'
export AIDP_ENDPOINT='https://aidp.<região>.oci.oraclecloud.com'
export AIDP_OCID='<OCID da instância AIDP>'
export AIDP_WORKSPACE_KEY='<ID do workspace>'
export AIDP_CLUSTER_KEY='<ID do compute Spark>'
```

Se sua organização usar token de sessão, autentique-se com `oci session authenticate --profile AIDP-LAB --region <região>` e use `OCI_PROFILE=AIDP-LAB` e `AIDP_AUTH=security_token`. Se o token expirar, tente `oci session refresh --profile AIDP-LAB` ou autentique-se novamente. [Tokens de sessão da OCI](https://docs.oracle.com/en-us/iaas/Content/API/SDKDocs/clitoken.htm)

## 4. Teste a conexão no Claude Code

Inicie `claude` **no mesmo terminal** em que você exportou as variáveis. Se já havia uma sessão aberta, inicie uma nova para o servidor MCP herdar a configuração. Na sessão, digite `/mcp` e verifique se o servidor do Ask AIDP está disponível. Depois envie este pedido. [Configuração e verificação do Ask AIDP](https://github.com/oracle-samples/oracle-aidp-samples/tree/main/ai/claude-code-plugins/ask-aidp#verify)

```text
Use o plugin Ask AIDP e execute aidp_check_connection com includeCluster=true.
Use o workspace e o cluster configurados no ambiente. Faça apenas consultas
de leitura e me retorne o nome e o estado dos dois recursos.
```

O teste passa quando o MCP retorna `exitCode: 0` para **workspace** e **cluster** e mostra os nomes esperados. Um cluster que ainda está iniciando pode aceitar a consulta e retornar um estado diferente de `ACTIVE`. Aguarde `ACTIVE` antes de executar notebooks.

Se a atividade usar apenas um workspace, peça `includeCluster=false`. Esse modo valida somente o acesso ao workspace.

## Se o teste falhar

| Sintoma | O que verificar |
| --- | --- |
| O Ask AIDP não aparece em `/mcp` | Confirme que o plugin está habilitado em `claude plugin list` e que `node --version` funciona no terminal. Abra uma nova sessão do Claude Code. |
| O MCP diz que não encontrou o AIDP CLI | Execute `"$AIDP_CLI_BIN" --help` no mesmo terminal e abra o Claude novamente após configurar a variável. |
| O endpoint, o OCID ou uma chave está faltando | Confira as variáveis locais e se a instância, o workspace e o cluster pertencem ao mesmo ambiente. |
| A OCI rejeita a autenticação ou o acesso | Confira o perfil, a validade da chave ou do token e as permissões IAM. Um erro de recurso não encontrado também pode indicar ID de outro ambiente ou falta de permissão. |

Para testar a mesma consulta pelo terminal quando o workspace falha, rode o comando abaixo. Se o terminal funcionar, confira se o Claude foi aberto com as mesmas variáveis.

```bash
aidp workspace get "$AIDP_WORKSPACE_KEY" \
  --endpoint "$AIDP_ENDPOINT" --instance-id "$AIDP_OCID" \
  --profile "$OCI_PROFILE" --config-file "$OCI_CONFIG_FILE" \
  --auth "$AIDP_AUTH"
```
