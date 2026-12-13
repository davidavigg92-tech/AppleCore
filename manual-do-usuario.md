# Manual do usuário — AppleCore 1.0.0

**Guia simples de instalação, configuração inicial e uso.**  
Atualizado em 13/12/2026.

> **Atenção:** o pacote desta pasta é um protótipo executável de proxy. O JAR fornecido neste workspace é iniciado como um programa separado; não o copie para a pasta `plugins/` de um servidor Paper. Consulte a página do Hangar para confirmar as instruções da publicação que estiver disponível lá.

## 1. O que é o AppleCore?

AppleCore é uma base de proxy para reunir vários servidores Minecraft Java em uma rede. A ideia é apresentar um ponto de entrada para a comunidade, encaminhar conexões para mundos diferentes, mostrar uma mensagem personalizada na lista de servidores e ajudar a acompanhar a disponibilidade dos backends.

Esta versão é experimental. Leia os avisos de segurança e limitações deste manual antes de abrir o acesso ao público.

## 2. Antes de começar

- Um computador ou servidor onde o AppleCore possa ficar em execução.
- **JDK 25 ou superior** instalado.
- Um ou mais servidores de backend acessíveis a partir da máquina do AppleCore.
- A porta escolhida para o proxy liberada no firewall somente para os jogadores que devem acessá-la.
- Um segredo de forwarding próprio, diferente do exemplo distribuído.

O JAR que acompanha este workspace contém biblioteca nativa para **Linux x86_64**. Para Windows, macOS ou ARM64, gere um pacote nativo para o sistema e arquitetura de destino.

## 3. Primeira inicialização

A partir da pasta do projeto, no Linux:

```bash
java -jar dist/applecore-1.0.0.jar
```

No primeiro início, o AppleCore cria no diretório de dados os arquivos `config.yml`, `server.yml`, `antivpn.yml`, `rust.yml`, `motd.yml` e a pasta `iconserver/` com o favicon padrão. Arquivos já existentes não são sobrescritos.

Para manter dados e configurações em uma pasta fixa:

```bash
java -Dapplecore.data=/srv/applecore -jar dist/applecore-1.0.0.jar
```

A pasta `/srv/applecore` será criada se necessário. Faça cópia de segurança dessa pasta, principalmente antes de trocar o JAR ou editar as configurações.

## 4. Configure o acesso com segurança

Abra `config.yml` e revise, no mínimo:

```yaml
bind: "0.0.0.0:25577"
online-mode: false
forwarding-mode: modern
forwarding-secret: "SUBSTITUA-POR-UM-SEGREDO-ALEATORIO-LONGO"
```

- `bind` define o endereço e a porta do AppleCore; o padrão é `0.0.0.0:25577`.
- Troque `forwarding-secret` por um valor aleatório e longo antes de usar `modern` ou `bungeeguard`.
- Restrinja as portas dos backends no firewall para que somente a máquina do AppleCore consiga acessá-las.
- Sincronize as configurações correspondentes no backend seguindo a documentação da plataforma usada.

### Limitação de autenticação importante

O modo `modern` desta versão **não autentica contas Microsoft/Mojang, não valida uma sessão online completa e não encaminha skins**. Ele usa UUID offline e propriedades de perfil vazias. `online-mode: true` com `modern` ou `bungeeguard` é recusado pelo motor atual.

**Não exponha um servidor em modo offline diretamente à Internet.** Use o AppleCore apenas em ambiente isolado de testes até que o fluxo de autenticação adequado à sua rede esteja implementado e validado. Com `forwarding-mode: none`, o login é encaminhado ao backend sem o payload de forwarding do AppleCore; o backend precisa fazer a autenticação e continuar protegido por firewall.

## 5. Aponte a rede para seus servidores

Edite `server.yml`. O exemplo inicial encaminha para um lobby local:

```yaml
ping-interval-seconds: 3
try:
  - lobby
forced-hosts:
  play.example.com:
    - lobby
servers:
  lobby:
    ip: 127.0.0.1
    port: 25566
    forced-status: none
    description: "Lobby principal"
    bypass-permission: "applecore.manutencao.bypass"
```

Troque o IP, a porta, o nome do host e a lista `try` pelos valores da sua rede. `forced-hosts` associa um endereço de entrada a uma lista de backends; se não houver uma correspondência, o AppleCore usa `try`. O endereço do backend deve ser alcançável a partir do host do proxy.

O estado `forced-status: none` deixa o monitor TCP determinar se o backend está acessível. Os estados forçados `on`, `off`, `manutencao` e `semdados` são explicados no [Manual técnico](manual-tecnico.md).

## 6. Personalize a lista de servidores

Abra `motd.yml`. Um exemplo básico:

```yaml
enabled: true
server-name: "AppleCore Network"
description:
  enabled: true
  lines:
    - "<red><bold>APPLECORE NETWORK</bold></red>"
    - "<gold>Survival · Eventos · Comunidade</gold>"
  cycle-seconds: 0
  presets: []
version:
  enabled: true
  name: "AppleCore 1.0.0"
  protocol: null
players:
  enabled: true
  max: 1000
  online: null
  hide-sample: true
  sample: []
iconserver:
  enabled: true
  path: "iconserver/server-icon.png"
  fallback-if-invalid: true
```

O texto aceita cores como `<red>` e `<gold>`, cor hexadecimal como `<color:#12ABEF>`, estilos como `<bold>` e quebra de linha com `<newline>`. Placeholders úteis:

- `{server}` — nome da rede;
- `{online}` — jogadores acompanhados pelo proxy;
- `{max}` — limite anunciado;
- `{players}` — combinação de jogadores online e limite;
- `{version}` e `{protocol}` — versão e protocolo anunciados.

O favicon precisa ser **PNG 64×64**. O arquivo padrão fica em `iconserver/server-icon.png`. Se trocar o ícone, mantenha esse tamanho. Com `fallback-if-invalid: true`, um ícone ausente ou inválido é ignorado e o ping continua sem favicon; com `false`, a inicialização falha.

Para alternar mensagens, adicione presets em `description.presets` e configure `cycle-seconds` para um valor maior que zero. Cada preset precisa conter pelo menos uma linha.

## 7. Comandos disponíveis

O console do processo inicia com permissões administrativas para executar operações de administração. Exemplos:

```text
/applecore status lobby on
/applecore status lobby manutencao
/applecore vpn check 203.0.113.10
/applecore vpn whitelist 203.0.113.10
/applecore vpn clearcache
/applecore vpn reload
```

- `/applecore status <servidor> <on|off|manutencao|semdados>` altera o estado forçado do backend.
- `/applecore vpn check <ip>` consulta as fontes AntiVPN configuradas.
- `/applecore vpn whitelist <ip>` adiciona um endereço autorizado.
- `/applecore vpn clearcache` limpa o cache.
- `/applecore vpn reload` relê `antivpn.yml` e recarrega provedores e listas.

O dispatcher também conhece `/server` e `/server <nome>`, mas a integração de comandos com uma sessão/jogador Minecraft e a troca real entre backends ainda não estão concluídas nesta versão. Não conte com esses comandos como uma troca funcional dentro do jogo.

## 8. AntiVPN

`antivpn.yml` controla a proteção opcional. O exemplo vem com SQLite e `strict-mode: 2`, ou seja, são necessárias pelo menos duas detecções para bloquear um endereço. Provedores com chave ficam desativados até serem habilitados e receberem as chaves de ambiente correspondentes.

- Não publique chaves de API no YAML ou no repositório.
- Confira limites, formato de resposta, termos e privacidade de cada serviço.
- O endereço `ip-api` do exemplo usa HTTP; reveja a fonte e o transporte antes de enviar endereços IP de jogadores.
- A lista CIDR de exemplo está desativada e aponta para um endereço demonstrativo. Substitua por uma fonte confiável antes de habilitar.
- Se o banco falhar, pode haver cache em memória, mas whitelist e persistência podem deixar de funcionar.

## 9. Encerrar, atualizar e fazer cópia de segurança

Encerre o processo normalmente para que o hook de desligamento feche os recursos. Antes de atualizar, copie a pasta de dados e o JAR atual. Não apague `server.yml`, `motd.yml` ou `antivpn.yml` sem guardar uma cópia: eles contêm os endereços e preferências da sua rede.

Depois da atualização, confira o log de inicialização e faça um teste de status e de conexão em uma rede isolada antes de reabrir o acesso.

## 10. Problemas comuns

| Sintoma | O que conferir |
|---|---|
| A JVM não inicia | JDK 25+, nome/caminho do JAR e permissões de leitura. |
| Biblioteca nativa não encontrada | O JAR precisa corresponder ao sistema e à arquitetura; o pacote deste workspace é Linux x86_64. |
| Porta já está ocupada | Altere `bind` ou libere a porta configurada. |
| Erro de segredo | `forwarding-secret` não pode ficar vazio em `modern` ou `bungeeguard`. |
| Não conecta ao lobby | Confira IP/porta em `server.yml`, firewall e se o backend está ligado. |
| Ícone não aparece | Use PNG exatamente 64×64 e confira `iconserver.path` relativo à pasta de dados. |
| Login recusado em modern | Esta build não implementa autenticação online completa; consulte a seção de segurança. |
| MOTD não reflete a alteração | Edite o `motd.yml` da pasta de dados usada no início e reinicie o processo. |

## 11. Links do projeto

- [Hangar — AppleCore](https://hangar.papermc.io/AppleCore)
- [GitHub — AppleCore](https://github.com/davidavigg92-tech/AppleCore)
- [Manual técnico](manual-tecnico.md)
- [Changelog](../CHANGELOG.md)
