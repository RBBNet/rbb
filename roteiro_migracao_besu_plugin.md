# Roteiro para migração dos nós para o Besu 26.12.0 com o plugin de permissionamento

O Besu removeu o permissionamento *on chain* nativo na [versão 25.6.0](https://github.com/hyperledger/besu/releases/tag/25.6.0). Por isso a RBB ficou limitada à versão 25.5.0. Este roteiro leva um nó existente da 25.5.0 para a 26.12.0, em que o permissionamento passa a ser feito pelo [plugin de permissionamento da RBB](https://github.com/RBBNet/besu-permissioning-plugin).

Os contratos de permissionamento e os cadastros de nós e contas não mudam. O nó mantém a chave, o endereço e o banco de dados.

Para criar um nó novo, siga o [roteiro de adição de nós](roteiro_adicao_nos.md).

> [!IMPORTANT]
> Este roteiro depende da versão 1.3.0 do `start-network`, que ainda será publicada. O número da versão será confirmado na publicação.


## Premissas

- Cada nó tem a **sua própria pasta `start-network`**, como no roteiro de adição de nós. Comandos como `docker-compose down` atuam sobre todos os nós da pasta. Se a sua organização mantém mais de um nó na mesma pasta, traga o caso ao Comitê Técnico antes de começar.
- Onde este roteiro usa `docker-compose`, pode-se usar `docker compose` (versão 2 do Docker Compose), que é equivalente. Descubra qual dos dois existe no servidor com `docker-compose version` ou `docker compose version`.


## 1 - Planejamento

- Migre **um nó por vez** e só passe ao próximo depois das conferências do passo 4. A rede continua produzindo blocos durante a migração.
- Siga esta ordem: observer-boot, writers, boots e, por último, os validators.
- Combine com o Comitê Técnico a janela de migração dos **validators**, para que duas organizações não parem os seus ao mesmo tempo.
- Nós na 25.5.0 e na 26.12.0 convivem na mesma rede. O `start-network` já liga a opção necessária para isso (`BESU_XBFT_LEGACY_PROTOCOL_ENCODING`).


## 2 - Preparação

Estes passos podem ser feitos com o nó no ar.

- Verifique se o servidor consegue baixar arquivos de `github.com` e imagens do Docker Hub. As conferências deste passo usam também o `jq`.

- Baixe a imagem nova, para reduzir o tempo de parada:
```bash
docker pull hyperledger/besu:26.12.0
```

- Entre no diretório `start-network` do nó e guarde uma cópia da configuração atual:
```bash
cd start-network
mkdir -p ../backup-migracao
cp docker-compose.yml.hbs docker-compose.yml infra.json .env.configs/genesis.json .env.configs/log.xml ../backup-migracao/
```

- Se a sua organização alterou o `docker-compose.yml.hbs` ou o `.env.configs/log.xml`, anote as mudanças. Esses arquivos serão substituídos no passo 3. Prefira refazer as mudanças com `./rbb-cli config set`, que grava no `infra.json` e não se perde nas atualizações.

- Para **boots** e para writers e observer-boots de **partícipes parceiros**, confira se a lista de boots do `.env.configs/genesis.json` está em dia. Baixe o `nodes.json` de `https://github.com/RBBNet/participantes/blob/main/`**${rede}**`/nodes.json` e execute:
```bash
comm -13 \
  <(jq -r '.config.discovery.bootnodes[]' .env.configs/genesis.json | sed 's|^enode://||; s|@.*||' | tr 'A-F' 'a-f' | sort) \
  <(jq -r '.[].nodes[] | select(.nodeType == "boot" and .deploymentStatus == "deployed") | .pubKey | ltrimstr("0x")' nodes.json | tr 'A-F' 'a-f' | sort)
```
O comando lista as chaves públicas dos boots que **faltam** no `genesis.json`. Em um boot, é normal aparecer a chave do próprio nó. Se faltar algum outro, inclua-o conforme o [passo 3 do roteiro de adição de nós](roteiro_adicao_nos.md#3---configuração-de-novos-nós).

- Para writers de **partícipes parceiros**, confira se o *discovery* está ligado:
```bash
jq '.nodes[].environment.BESU_DISCOVERY_ENABLED' infra.json
```
Se o resultado for `false`, ligue-o:
```bash
./rbb-cli config set nodes.writer<sequencial>.environment.BESU_DISCOVERY_ENABLED=true
```
Esse writer só conhece os boots pelo `genesis.json`, lista que o Besu ignora com o *discovery* desligado. Nos validators e nos writers de partícipes associados, o *discovery* continua desligado.


## 3 - Migração do nó

Execute os comandos dentro do diretório `start-network`.

**Observação**: Neste roteiro, se o nome do nó contiver hífen, use `nodes[\"<no>\"]` no lugar de `nodes.<no>` nos comandos `rbb-cli config set`. Exemplo: `nodes[\"observer-boot01\"]`.

- Pare o nó:
```bash
docker-compose down
```

- Atualize o `start-network`. As chaves, o `infra.json`, o `genesis.json` e a pasta `volumes/` não são alterados:
```bash
curl -#SL https://github.com/RBBNet/start-network/archive/refs/tags/v1.3.0.tar.gz | tar xz --strip-components=1
```

- Baixe o plugin. O script confere o SHA-256 do arquivo:
```bash
./plugins/baixar-plugin.sh
```
O observer-boot não usa o plugin, mas executar o comando nele não tem efeito.

- Retire a variável `IMAGE_BESU=hyperledger/besu:25.5.0` do perfil do usuário (`~/.bashrc`, `~/.profile` ou equivalente) e de onde mais ela estiver definida, como um arquivo `.env`. Retire também da sessão atual:
```bash
unset IMAGE_BESU
```

- Aplique a configuração e confira a imagem, que deve ser `hyperledger/besu:26.12.0`:
```bash
./rbb-cli config render-templates
docker-compose config | grep 'image:'
```

- Inicie o nó:
```bash
docker-compose up -d
```

**Observação**: No observer-boot, **não** repita os comandos `sed` sobre o `docker-compose.yml.hbs` que constavam do roteiro antigo. Com o arquivo novo eles são desnecessários e o corrompem.


## 4 - Conferência

Nos comandos a seguir, `<no>` é o nome do nó e `<porta-rpc>` é a porta RPC definida na criação dele.

- Versão do Besu, que deve começar por `besu/v26.12.0`:
```bash
curl -s -X POST -H 'Content-Type: application/json' --data '{"jsonrpc":"2.0","method":"web3_clientVersion","params":[],"id":1}' http://localhost:<porta-rpc>
```

- Plugin carregado (exceto no observer-boot):
```bash
docker-compose logs <no> | grep 'On-Chain Permissioning Plugin'
```
Devem aparecer `Registering On-Chain Permissioning Plugin` e `On-Chain Permissioning Plugin started`.

- Pares conectados. O nó deve recuperar os pares que tinha antes:
```bash
curl -s -X POST -H 'Content-Type: application/json' --data '{"jsonrpc":"2.0","method":"net_peerCount","params":[],"id":1}' http://localhost:<porta-rpc>
```

- Bloco atual. Execute mais de uma vez e compare com outro nó da rede:
```bash
curl -s -X POST -H 'Content-Type: application/json' --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:<porta-rpc>
```

- Mesma cadeia. Escolha um bloco recente, que os dois nós já tenham, e compare o `hash` e o `stateRoot` com os de outro nó da rede. O número do bloco vai em hexadecimal, como no resultado do comando anterior:
```bash
curl -s -X POST -H 'Content-Type: application/json' --data '{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["<bloco>",false],"id":1}' http://localhost:<porta-rpc> | jq '.result | {number, hash, stateRoot}'
```

- Em um **validator**, confira também se ele voltou a propor blocos. O valor de `lastProposedBlockNumber` do seu nó deve avançar:
```bash
curl -s -X POST -H 'Content-Type: application/json' --data '{"jsonrpc":"2.0","method":"qbft_getSignerMetrics","params":[],"id":1}' http://localhost:<porta-rpc>
```

- Em um **writer**, envie uma transação com uma conta permissionada.


## 5 - Problemas comuns

| Sintoma no log | Causa | Solução |
|---|---|---|
| `The following requested plugins were not found: PermissioningPlugin` | O jar do plugin não está em `plugins/` | Execute `./plugins/baixar-plugin.sh` e reinicie o nó |
| `NoClassDefFoundError` e reinícios seguidos | A `IMAGE_BESU` antiga continua definida | Retire a variável, conforme o passo 3, e reinicie o nó |
| O nó não encontra pares | *Discovery* desligado em writer de partícipe parceiro ou lista de boots defasada | Refaça as conferências do passo 2 |

Nos dois primeiros casos o nó não sobe. É proposital: sem o plugin, ele ficaria sem o permissionamento *on chain*.


## 6 - Uso de outra versão do Besu em um nó

O `start-network` define a 26.12.0 como padrão. Para usar outra versão em um nó específico:
```bash
./rbb-cli config set nodes.<no>.image=\"hyperledger/besu:<versao>\"
./rbb-cli config render-templates
docker-compose up -d
```

A imagem definida no nó prevalece sobre a `IMAGE_BESU`, que prevalece sobre o padrão. Este comando não serve para voltar à 25.5.0. Para isso, siga o passo 7.


## 7 - Volta à versão 25.5.0

Use este procedimento apenas se o nó tiver problemas na versão nova.

- Pare o nó:
```bash
docker-compose down
```

- Ainda com a configuração da 26.12.0, desfaça a mudança no formato do banco. O comando informa se não houver nada a desfazer:
```bash
docker-compose run --rm <no> storage revert-code-format
```

- Volte ao `start-network` anterior:
```bash
curl -#SL https://github.com/RBBNet/start-network/archive/refs/tags/v1.2.0.tar.gz | tar xz --strip-components=1
```
Se a sua organização tinha alterado o `docker-compose.yml.hbs` ou o `log.xml`, recupere-os de `../backup-migracao/`.

- Defina a versão antiga em um arquivo `.env`, dentro do diretório `start-network`:
```bash
echo 'IMAGE_BESU=hyperledger/besu:25.5.0' >> .env
```

- Descubra o formato do banco:
```bash
grep -oE 'FOREST|BONSAI' volumes/<no>/DATABASE_METADATA.json
```
Se for `FOREST`, execute o comando a seguir. Sem ele, a 25.5.0 se recusa a abrir um banco já usado pela 26.12.0:
```bash
./rbb-cli config set nodes.<no>.environment.BESU_VERSION_COMPATIBILITY_PROTECTION=false
```

- **Apenas no observer-boot**, que com o `start-network` anterior ainda precisa deste ajuste:
```bash
sed -i '/BESU_PERMISSIONS_ACCOUNTS_CONTRACT_ENABLED/d' docker-compose.yml.hbs
sed -i '/BESU_PERMISSIONS_NODES_CONTRACT_ENABLED/d' docker-compose.yml.hbs
```

- Aplique a configuração e inicie o nó:
```bash
./rbb-cli config render-templates
docker-compose up -d
```

- Refaça as conferências de versão, pares e blocos do passo 4. A versão deve ser `besu/v25.5.0`.

Antes de migrar esse nó de novo, retire a `IMAGE_BESU` do arquivo `.env`. Se tiver desligado a proteção de compatibilidade, religue-a:
```bash
./rbb-cli config set nodes.<no>.environment.BESU_VERSION_COMPATIBILITY_PROTECTION=true
```


## 8 - Origem deste procedimento

O procedimento foi ensaiado na [bancada de testes do plugin](https://github.com/RBBNet/bancada-plugin-permissionamento), em uma rede sintética que nasce com um validator e chega a 4 por votação, com mais 2 boots, observer-boot, writer de associado e writer de parceiro. O ensaio inclui a convivência entre versões, a volta de um validator, de um writer e do observer-boot à 25.5.0 e os dois primeiros erros do passo 5. A cadeia do ensaio tem poucas centenas de blocos. Os tempos não valem como referência para o Lab ou o Piloto.
