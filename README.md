# openbot-deploy

Arquivos que o Easypanel do Caio usa para rodar o OpenBot (serviço `agentes/openbot`).

- `compose.yaml`: cópia do `docker/compose.yaml` oficial de [nightly-labs/openbot](https://github.com/nightly-labs/openbot), com uma linha a mais (`pull_policy: always`) para que cada implantação baixe a versão estável mais nova (`ghcr.io/nightly-labs/openbot:latest`).
- `seccomp.json`: cópia do perfil de segurança oficial. O atualizador do Orca compara com o oficial todo dia e abre um cartão se mudar.

Nada secreto aqui: os dados do OpenBot ficam no volume `openbot-data` da VPS.
