# Instanciar nó `Boot de observer`

Este roteiro guia na criação de nós `observer-boots` para o laboratório da RBB usando Docker. Algumas premissas: 
- Observer-boot conecta-se com um ou mais nós boots, dependendo do caso (mais detalhes à frente);
- Observer-boot realiza a comunicação entre os nós da rede e observers;
- Observers são nós de consulta, externos à rede, sobre os quais não temos nenhum controle;
- Observers não podem enviar transações para rede. Desta forma, o observer-boot deve bloquear tentativas de envio de transações.

## Instanciar os nós

> [!IMPORTANT]
> Pré-requisitos
> 	- Rede com nós de núcleo funcionando (boot, validadores, writers)
> 	- A porta 30303 do host do observer-boot deve estar **aberta para conexões externas a partir da Internet**. A liberação de acesso deve ser feita para os protocolos **TCP e UDP** (este último necessário para o protocolo de discovery).

### Boot de Observer

Use a versão 1.3.0 ou superior do `start-network`, baixada conforme o [passo 1.2 do roteiro de adição de nós](roteiro_adicao_nos.md#12---download-do-repositório-start-network).

**1.** Crie um nó chamado `observer-boot` com o comando abaixo:
```
./rbb-cli node create observer-boot
./rbb-cli config set nodes[\"observer-boot\"].ports+=[\"8545:8545\"]
./rbb-cli config set nodes[\"observer-boot\"].address=\"<IP-externo-observer-boot>:30303\"
```

**2.** Vamos ajustar o arquivo genesis.json. Acesse o `observer-boot`, baixe o arquivo genesis.json disponível na URL a seguir e cole em `start-network/.env-configs`: `https://github.com/RBBNet/participantes/tree/main/`**${rede}**`/genesis.json` onde `${rede}` pode ser Lab, Piloto, etc.


Aqui temos duas situações para o observer-boot:

 	1. A empresa não possui nó boot
  
	2. A empresa possui nó boot
 
- Para o caso `1. A empresa não possui nó boot`, o observer-boot se conectará aos boot de outras instituições via discovery. Neste caso, garanta que a seção `discovery` do `genesis.json` contenha todos os boot nodes das outras instituições (ele pode estar vazio ou com uma lista - verifique).
  
- Para o caso `2. A empresa possui nó boot`, o observer-boot se conectará ao boot da sua própria instituição, usando static-nodes. Neste caso será preciso excluir o trecho `discovery` mostrado na imagem abaixo do arquivo genesis.json:

![](https://i.imgur.com/mdU0lYT.png))

 Crie o arquivo `volumes/observer-boot/static-nodes.json` e inclua o enode do boot da própria instituição (usando **IP interno**).

  Modelo:

  ```json
  [ 
  "enode://<chave-pública-SEM-0x>@<ip-interno>:<porta-P2P>"
  ]
  ```

**3.** Desabilite o permissionamento **on chain** de contas e nós, executando o comando abaixo. Você deve estar dentro do diretório start-network:
```
./rbb-cli config set nodes[\"observer-boot\"].environment.BESU_PERMISSIONS_ACCOUNTS_CONTRACT_ENABLED=false
./rbb-cli config set nodes[\"observer-boot\"].environment.BESU_PERMISSIONS_NODES_CONTRACT_ENABLED=false

```
Com essas opções, o `start-network` não carrega o plugin de permissionamento neste nó.

**4.** Habilite o permissionamento **de contas** no modo "local", ou seja, usando um arquivo. 
```
./rbb-cli config set nodes[\"observer-boot\"].environment.BESU_PERMISSIONS_ACCOUNTS_CONFIG_FILE_ENABLED=true
./rbb-cli config set nodes[\"observer-boot\"].environment.BESU_PERMISSIONS_ACCOUNTS_CONFIG_FILE=\"/var/lib/besu/permissioned-accounts.toml\"

```
Crie o arquivo `volumes/observer-boot/permissioned-accounts.toml` com o seguinte conteúdo (a lista é vazia mesmo):
```
accounts-allowlist=[]
```

**5.** Em seguida , a partir do nó `observer-boot` execute o comando:
```
./rbb-cli config render-templates
docker-compose up -d
```

e aguarde o container iniciar. 

> [!IMPORTANT]
> O observer-boot precisa ser permissionado na blockchain. Caso contrário, o nó não irá sincronizar os blocos. Faça o cadastro **antes** de iniciar o nó e espere pelo menos 10 blocos, cerca de 1 minuto.
