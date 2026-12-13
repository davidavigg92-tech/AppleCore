# Changelog — AppleCore

Este arquivo registra alterações incluídas no workspace. A entrada da versão não significa, por si só, que uma publicação no Hangar/GitHub foi lançada.

## [Unreleased]

- Nenhuma alteração registrada.

## [1.0.0] — 2026-12-13

### Adicionado

- Listener Minecraft Java em Rust/Tokio com handshake, status ping e túnel TCP para backends.
- Configurações YAML separadas para proxy, backends, AntiVPN, tuning Rust e MOTD.
- Extração dos YAML e do ícone padrão no primeiro início, sem sobrescrever arquivos existentes.
- MOTD personalizável com presets, placeholders, estilos de texto, contagem de jogadores e favicon PNG 64×64.
- Registry de backends com verificação de saúde TCP, estados `on`, `off`, `manutencao` e `semdados`, e persistência de `forced-status`.
- Controles AntiBot básicos: limite por IP, ping prévio opcional e denylist temporária em memória.
- Módulo AntiVPN com fontes HTTP configuráveis, listas CIDR, cache, whitelist e opção SQLite/MySQL.
- API Java com snapshots, mudança de status e eventos básicos.
- Documentação de usuário e técnica em Markdown e Word.

### Limitações registradas

- O fluxo `modern` não autentica sessão Mojang/Microsoft nem encaminha propriedades/skins; usa UUID offline. Login online com forwarding diferente de `none` é recusado.
- O adaptador de plugins Velocity é experimental e não implementa a superfície completa do runtime Velocity.
- Registro de comandos/chat e handoff real de jogadores entre backends não estão integrados.
- `limbo-enabled`, alteração de firewall do sistema e entrega de notificações a jogadores não estão implementados como funcionalidades completas.
- Os testes Rust não terminaram no ambiente de build: o harness foi encerrado com `SIGKILL` durante a linkagem com fat LTO, por limite de memória.
