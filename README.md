# EventHub

Plataforma para gestão de eventos acadêmicos. Integra a experiência de participantes e organizações, desde a divulgação e inscrição em atividades até o credenciamento e a emissão de certificados.

![Página inicial do EventHub, com apresentação da plataforma e uma prévia da credencial digital.](docs/images/overview.webp)

## Funcionalidades

- Cadastro e autenticação de participantes e organizações.
- Catálogo de eventos, programação e inscrição em atividades.
- Painéis de organização, gestão de eventos e acompanhamento de inscrições.
- Fluxos de pagamento com provedor simulado para uso acadêmico.
- Credenciamento e registro de presença por QR Code.
- Emissão de certificados, notificações e relatórios.

## Tecnologias e arquitetura

| Camada | Tecnologias |
| --- | --- |
| Interface | React, TypeScript, React Router e Vite |
| Gateway e serviços Node.js | Node.js e JavaScript |
| Serviços Python | FastAPI |
| Persistência | PostgreSQL |
| Mensageria | RabbitMQ |
| Infraestrutura local | Docker Compose e Nginx |

O gateway encaminha as requisições para serviços de identidade, eventos, inscrições, pagamentos, notificações, presença, certificados e relatórios. O PostgreSQL mantém bancos separados por domínio; o RabbitMQ atende aos fluxos de mensageria.

## Executar localmente

Requer Git, Node.js 24 ou superior e Docker com Docker Compose.

```bash
git clone https://github.com/WallyAq/eventhub.git
cd eventhub
```

Crie o arquivo de configuração a partir do exemplo:

```powershell
# PowerShell
Copy-Item .env.example .env
```

No Linux ou macOS, use `cp .env.example .env`.

Gere a configuração local e inicie os serviços:

```bash
node scripts/init-backend-config.mjs
node scripts/init-identity-keys.mjs
node scripts/init-internal-key.mjs
docker compose up --build -d
docker compose ps
```

Os scripts preenchem as credenciais e chaves locais no `.env`. Aguarde os serviços ficarem saudáveis e acesse **http://localhost:8080**. A porta pode ser alterada pela variável `HTTP_PORT`.

Para acompanhar a inicialização ou encerrar os serviços:

```bash
docker compose logs -f
docker compose down
```

O encerramento acima preserva os volumes de dados. Para instalações que já tenham um volume PostgreSQL de uma versão anterior, o script `node scripts/provision-backend-databases.mjs` provisiona os bancos previstos no código sem remover o volume, após a atualização das variáveis do serviço.

### Desenvolvimento da interface

Com os serviços de back-end disponíveis:

```bash
cd frontend
npm ci
npm run dev
```

Confira o endereço exibido pelo Vite. Para verificar os tipos e gerar a interface de produção, execute `npm run build` dentro de `frontend/`.

## Estrutura

```text
frontend/  Interface React e integração com os serviços
gateway/   Entrada HTTP e encaminhamento das requisições
services/  Serviços por domínio de negócio
infra/     Configuração de Nginx e inicialização do PostgreSQL
scripts/   Configuração local e ferramentas de manutenção
docs/      Relatório acadêmico e imagens
```

## Contexto e desenvolvimento

Projeto acadêmico desenvolvido por [Wallison Aquino](https://github.com/WallyAq), graduando em Ciência da Computação na UECE. Atuei nas interfaces de participantes e organizações, nos fluxos de inscrição, nos painéis de gestão e na integração com os serviços de identidade e pagamentos.

O provedor de pagamentos incluído é simulado. Por padrão, `MAIL_MODE=mailbox` utiliza entrega de e-mails em arquivos locais; o envio por SMTP exige configuração própria.
