# Roteiro para migração dos nós para o Besu 26.12.0 com o plugin de permissionamento

O Besu removeu o permissionamento *on chain* nativo na [versão 25.6.0](https://github.com/hyperledger/besu/releases/tag/25.6.0). Por isso a RBB ficou limitada à versão 25.5.0. Este roteiro leva um nó existente da 25.5.0 para a 26.12.0, em que o permissionamento passa a ser feito pelo [plugin de permissionamento da RBB](https://github.com/RBBNet/besu-permissioning-plugin).

Os contratos de permissionamento e os cadastros de nós e contas não mudam. O nó mantém a chave, o endereço e o banco de dados.

Para criar um nó novo, siga o [roteiro de adição de nós](roteiro_adicao_nos.md).

> [!IMPORTANT]
> Este roteiro depende da versão 1.3.0 do `start-network`, que ainda será publicada. O número da versão será confirmado na publicação.


## Premissas

- Os passos foram escritos para uma pasta `start-network` com **um nó só**. Se a sua pasta tem mais de um nó, use os comandos do [passo 8.1](#81---vários-nós-na-mesma-pasta-start-network). Nesse caso, **não execute `docker-compose down` nem `docker-compose up -d` sem o nome do nó**, porque eles atuam sobre todos os nós da pasta.
- O nó usa o `start-network` e está na versão 25.5.0. Se o nó já tem o plugin ou não usa o `start-network`, leia antes o [passo 8.2](#82---nó-com-start-network-em-que-o-plugin-foi-instalado-à-mão) ou o [passo 8.3](#83---nó-sem-start-network), conforme o caso.
- Onde este roteiro usa `docker-compose`, pode-se usar `docker compose` (versão 2 do Docker Compose), que é equivalente. Descubra qual dos dois existe no servidor com `docker-compose version` ou `docker compose version`.


## 1 - Planejamento

- Migre **um nó por vez** e só passe ao próximo depois das conferências do passo 4. A rede continua produzindo blocos durante a migração.
- Siga esta ordem: observer-boot, writers, boots e, por último, os validators.
- **Nunca pare todos os boots da rede ao mesmo tempo.** Depois de uma parada geral, os validators só voltam a se conectar entre si com pelo menos um boot no ar.
- Combine com o Comitê Técnico a janela de migração dos **validators**, para que duas organizações não parem os seus ao mesmo tempo.
- Nós na 25.5.0 e na 26.12.0 convivem na mesma rede. O `start-network` já liga a opção necessária para isso (`BESU_XBFT_LEGACY_PROTOCOL_ENCODING`).


## 2 - Preparação

Estes passos podem ser feitos com o nó no ar. Nos comandos deste roteiro, `<no>` é o nome do nó e `<porta-rpc>` é a porta RPC definida na criação dele.

- Verifique se o servidor consegue baixar arquivos de `github.com` e imagens do Docker Hub. As conferências deste passo usam também o `jq`.

- Baixe a imagem nova, para reduzir o tempo de parada:
```bash
docker pull hyperledger/besu:26.12.0
```

- Entre no diretório `start-network` do nó e guarde uma cópia dos arquivos que só existem nele. A pasta criada aqui recebe também as anotações e a cópia do banco:
```bash
cd start-network
mkdir -p ../backup-migracao-<no>
cp infra.json .env.configs/genesis.json ../backup-migracao-<no>/
```

- Anote o enode e o bloco atual do nó, para conferir depois da migração:
```bash
curl -s -X POST -H 'Content-Type: application/json' --data '{"jsonrpc":"2.0","method":"admin_nodeInfo","params":[],"id":1}' http://localhost:<porta-rpc> | jq -r '.result.enode | split("?")[0]' | tee ../backup-migracao-<no>/enode-antes.txt
curl -s -X POST -H 'Content-Type: application/json' --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' http://localhost:<porta-rpc> | jq -r '.result' | tee ../backup-migracao-<no>/bloco-antes.txt
```

- Confira se o banco de dados está na pasta esperada. O comando deve listar o arquivo e a pasta. Se não listar, **não prossiga**: o nó guarda os dados em outro lugar e, depois da migração, começaria a sincronizar do zero.
```bash
ls -d volumes/<no>/DATABASE_METADATA.json volumes/<no>/database
```

- Confira se há espaço em disco para uma cópia do banco, que será feita no passo 3:
```bash
du -sh volumes/<no>
df -h ..
```

- Em um **validator**, ou se o banco for grande, adiante a cópia com o nó no ar, para reduzir o tempo de parada. Avisos de arquivos que sumiram durante a cópia (`file has vanished`) são normais. Esta cópia só serve depois de completada no passo 3, com o nó parado:
```bash
rsync -a --delete volumes/<no>/ ../backup-migracao-<no>/volume/
```

- Se a sua organização alterou o `docker-compose.yml.hbs` ou o `.env.configs/log.xml`, copie-os para `../backup-migracao-<no>/` e anote as mudanças. Esses arquivos serão substituídos no passo 3. Se não alterou, não precisa copiá-los, pois estão no GitHub. Prefira refazer as mudanças com `./rbb-cli config set`, que grava no `infra.json` e não se perde nas atualizações.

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

- Copie o banco de dados, com o nó **parado**. O mesmo comando completa a cópia adiantada no passo 2, se ela foi feita:
```bash
rsync -a --delete volumes/<no>/ ../backup-migracao-<no>/volume/
```
Se o servidor não tiver o `rsync`, use `cp -a volumes/<no> ../backup-migracao-<no>/volume`. Guarde a cópia até o nó operar alguns dias na versão nova.

- Atualize o `start-network`. As chaves, o `infra.json`, o `genesis.json` e a pasta `volumes/` não são alterados:
```bash
curl -#SL https://github.com/RBBNet/start-network/archive/refs/tags/v1.3.0.tar.gz | tar xz --strip-components=1
```

- Baixe o plugin. O script confere o SHA-256 do arquivo:
```bash
./plugins/baixar-plugin.sh
ls plugins/*.jar
```
O único arquivo listado deve ser `plugins/besu-plugin-permissioning.jar`. Se houver outro, apague-o. O observer-boot não usa o plugin, mas executar o comando nele não tem efeito.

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

- Banco de dados. Faça esta conferência **logo depois de iniciar o nó**:
```bash
docker-compose logs <no> | grep -i 'existing database at'
```
Deve aparecer `Existing database at /var/lib/besu`. Se aparecer `No existing database at`, o nó não encontrou o banco e está sincronizando do zero. Pare-o com `docker-compose down` e confira a pasta `volumes/<no>`.

- Enode, que deve ser igual ao anotado no passo 2. O comando não mostra nada se os dois forem iguais. Ele ignora o sufixo `?discport=0`, que a versão nova acrescenta quando o *discovery* está desligado:
```bash
curl -s -X POST -H 'Content-Type: application/json' --data '{"jsonrpc":"2.0","method":"admin_nodeInfo","params":[],"id":1}' http://localhost:<porta-rpc> | jq -r '.result.enode | split("?")[0]' | diff ../backup-migracao-<no>/enode-antes.txt -
```

- Versão do Besu, que deve começar por `besu/v26.12.0`:
```bash
curl -s -X POST -H 'Content-Type: application/json' --data '{"jsonrpc":"2.0","method":"web3_clientVersion","params":[],"id":1}' http://localhost:<porta-rpc>
```

- Plugin carregado, na versão certa (exceto no observer-boot):
```bash
docker-compose logs <no> | grep 'On-Chain Permissioning Plugin'
```
Devem aparecer `Registering On-Chain Permissioning Plugin`, `Besu On-Chain Permissioning Plugin/1.0.0-rc.2` e `On-Chain Permissioning Plugin started`. **Não use a versão rc.1**: nela, uma falha momentânea na consulta aos contratos faz o nó recusar todas as conexões até ser reiniciado.

- Pares conectados. O nó deve recuperar os pares que tinha antes:
```bash
curl -s -X POST -H 'Content-Type: application/json' --data '{"jsonrpc":"2.0","method":"net_peerCount","params":[],"id":1}' http://localhost:<porta-rpc>
```

- Bloco atual. Não pode ser menor que o anotado em `../backup-migracao-<no>/bloco-antes.txt` e deve avançar. Execute mais de uma vez e compare com outro nó da rede:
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
| `No existing database at` | O nó não encontrou o banco e começou a sincronizar do zero | Pare o nó e confira se o banco está em `volumes/<no>` |
| `'FAST' is not a valid sync mode` | O `infra.json` define `BESU_SYNC_MODE=FAST`, que não existe mais | `./rbb-cli config set nodes.<no>.environment.BESU_SYNC_MODE=\"FULL\"`, `./rbb-cli config render-templates` e reinicie o nó |
| Validators sem pares depois de uma parada geral | Nenhum boot no ar | Inicie pelo menos um boot |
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
Se a sua organização tinha alterado o `docker-compose.yml.hbs` ou o `log.xml`, recupere-os de `../backup-migracao-<no>/`.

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

**Se o banco não abrir ou estiver danificado**, use a cópia feita no passo 3. Pare o nó com `docker-compose down` e troque a pasta. Com a cópia, não são necessários o `storage revert-code-format` nem a `BESU_VERSION_COMPATIBILITY_PROTECTION=false`. Os demais comandos deste passo continuam valendo:
```bash
mv volumes/<no> ../volume-<no>-com-problema
cp -a ../backup-migracao-<no>/volume volumes/<no>
```
O nó volta no bloco em que foi parado e sincroniza os seguintes.

Antes de migrar esse nó de novo, retire a `IMAGE_BESU` do arquivo `.env`. Se tiver desligado a proteção de compatibilidade, religue-a:
```bash
./rbb-cli config set nodes.<no>.environment.BESU_VERSION_COMPATIBILITY_PROTECTION=true
```


## 8 - Casos particulares

### 8.1 - Vários nós na mesma pasta `start-network`

Migre um nó por vez, na ordem do passo 1. Parar ou recriar um nó pelo nome não afeta os outros: cada contêiner continua com a versão e a configuração com que foi criado, mesmo que os arquivos da pasta mudem.

> [!WARNING]
> Depois que a pasta for atualizada no passo 3, um `docker-compose up -d` sem nome migra de uma vez todos os nós que faltam. Para reiniciar um nó que ainda não foi migrado, use `docker-compose restart <no>`, que não muda a versão.

Use estes comandos no lugar dos que atuam sobre a pasta toda:

| No roteiro | Com vários nós na pasta |
|---|---|
| `docker-compose down` | `docker-compose stop <no>` |
| `docker-compose up -d` | `docker-compose up -d <no>` |
| "reinicie o nó", no passo 5 | `docker-compose up -d --force-recreate <no>` |

**Passo 2.** Copie o `infra.json`, o `genesis.json` e, se for o caso, os arquivos alterados pela sua organização uma vez só, **antes de migrar o primeiro nó**. O enode, o bloco e o banco são de cada nó.

**Passo 3.** No primeiro nó, faça o passo completo. Nos seguintes, apenas pare o nó, copie o banco, execute `./rbb-cli config render-templates` e inicie o nó, porque o `start-network`, o plugin e a retirada da `IMAGE_BESU` já valem para a pasta. O `docker-compose config` mostra a 26.12.0 para todos os nós, inclusive os que ainda não migraram. A versão em uso por cada um aparece com:
```bash
docker ps --format '{{.Names}} {{.Image}}'
```

**Passo 7.** Os arquivos da pasta voltam à versão anterior só enquanto o nó com problema é recriado:

1. Siga o passo 7 com os comandos da tabela acima, até conferir que o nó voltou à 25.5.0. Os nós já migrados continuam na 26.12.0.
2. Em seguida, devolva a pasta à versão nova. Sem isso, um nó já migrado que for recriado tentaria voltar à 25.5.0. Se a sua organização tinha mudanças próprias no `docker-compose.yml.hbs`, refaça-as antes do último comando:
```bash
sed -i '/^IMAGE_BESU=/d' .env
curl -#SL https://github.com/RBBNet/start-network/archive/refs/tags/v1.3.0.tar.gz | tar xz --strip-components=1
./rbb-cli config render-templates
```
3. **Não** execute `up -d` depois disso. O nó que voltou segue na 25.5.0, inclusive com `docker-compose restart <no>`, até ser recriado pelo nome, o que o migra de novo.

### 8.2 - Nó com `start-network` em que o plugin foi instalado à mão

Siga este roteiro, com estes cuidados:

- No passo 2, veja o que foi definido no `infra.json`:
```bash
jq '.nodes[] | {image, volumes, environment}' infra.json
```
- Se aparecer uma `image`, ela prevalece sobre o padrão do `start-network`. Troque-a:
```bash
./rbb-cli config set nodes.<no>.image=\"hyperledger/besu:26.12.0\"
```
- Se houver em `environment` variáveis `BESU_PLUGINS`, `BESU_PERMISSIONS_*` ou `BESU_XBFT_LEGACY_PROTOCOL_ENCODING`, confira os valores com os do passo 8.3.

O passo 7 foi ensaiado para a volta à 25.5.0. Para voltar a outra versão, use a cópia do banco feita no passo 3.

### 8.3 - Nó sem `start-network`

Os passos 1, 2 e 4 valem com as adaptações do seu ambiente. No lugar do passo 3, garanta o seguinte:

- Imagem `hyperledger/besu:26.12.0`.
- **A mesma pasta de dados de antes**, com o mesmo `BESU_DATA_PATH` (ou `--data-path`), e a mesma chave do nó. Se a pasta mudar, o Besu não acusa erro: cria um banco vazio e sincroniza do zero. Se a chave mudar, o nó deixa de ser reconhecido pelo permissionamento.
- Cópia da pasta de dados, feita com o nó parado.
- Exceto no observer-boot, o arquivo [`besu-plugin-permissioning.jar` da versão v1.0.0-rc.2](https://github.com/RBBNet/besu-permissioning-plugin/releases/tag/v1.0.0-rc.2) na pasta `/opt/besu/plugins`, sem outro `.jar` do plugin. O SHA-256 está em [`plugins/baixar-plugin.sh`](https://github.com/RBBNet/start-network/blob/main/plugins/baixar-plugin.sh).
- Exceto no observer-boot, estas variáveis de ambiente:
```yml
BESU_PLUGINS: "PermissioningPlugin"
BESU_PERMISSIONS_ACCOUNTS_CONTRACT_ADDRESS: "0x0000000000000000000000000000000000008888"
BESU_PERMISSIONS_NODES_CONTRACT_ADDRESS: "0x0000000000000000000000000000000000009999"
BESU_PERMISSIONS_NODES_CONTRACT_VERSION: "1"
```
- Em **todos** os nós, a variável abaixo. Desde a 26.5.0, um validator sem ela não participa do consenso com os que estão na 25.x:
```yml
BESU_XBFT_LEGACY_PROTOCOL_ENCODING: "true"
```


## 9 - Origem deste procedimento

O procedimento foi ensaiado na [bancada de testes do plugin](https://github.com/RBBNet/bancada-plugin-permissionamento), em uma rede sintética que nasce com um validator e chega a 4 por votação, com mais 2 boots, observer-boot, writer de associado e writer de parceiro. O ensaio inclui a convivência entre versões, a volta de um validator, de um writer e do observer-boot à 25.5.0, a volta de outro validator pela cópia do banco e os dois primeiros erros do passo 5. A volta de uma parada geral foi ensaiada à parte. Os casos do passo 8 não foram ensaiados. A cadeia do ensaio tem poucas centenas de blocos. Os tempos não valem como referência para o Lab ou o Piloto.
