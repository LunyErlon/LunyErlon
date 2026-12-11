# CareNexus — Atendimento e automação via WhatsApp

> **Plataforma em desenvolvimento para gestão de consultórios de psicologia, com atendimento automatizado, agenda e painel administrativo.**  
> Projeto autoral independente · Repositório principal privado · Estudo de caso público

O **CareNexus** é uma plataforma concebida para apoiar a rotina administrativa de profissionais de psicologia. O projeto reúne um painel web, serviços Backend, fluxos de atendimento pelo WhatsApp, organização de agendamentos e automações operacionais.

Este estudo de caso apresenta a proposta, as tecnologias e os desafios de engenharia em nível de portfólio. **Não publica código-fonte, credenciais, dados pessoais ou clínicos, schema integral, regras comerciais nem detalhes operacionais proprietários.**

O projeto permanece em desenvolvimento. As funcionalidades descritas abaixo distinguem componentes implementados, caminhos alternativos existentes no código e partes que ainda dependem de integração ou validação.

---

## Problema e proposta

O atendimento inicial de um consultório pode envolver troca de mensagens, coleta de informações, consulta de horários, confirmação de presença e acompanhamento de pacientes. Quando essas atividades ficam distribuídas em ferramentas desconectadas, a equipe precisa repetir tarefas e manter informações sincronizadas manualmente.

O CareNexus busca reunir parte desse fluxo em uma plataforma: o WhatsApp funciona como canal de entrada e comunicação, o Backend organiza regras de negócio e integrações, e o painel administrativo oferece uma visão centralizada da agenda e das informações operacionais.

## Arquitetura em alto nível

A solução utiliza Python e FastAPI como camada de serviços. O repositório contém integrações de mensageria com a **Meta WhatsApp Business Cloud API** e a **Evolution API**, além de um modo de simulação para desenvolvimento.

O código atual mantém dois caminhos de processamento de mensagens, que ainda precisam ser consolidados:

1. **Fluxo Evolution com BotEngine:** recebe eventos da Evolution API, valida o payload, delega o processamento em segundo plano e utiliza o serviço de dados para consultar conversas e horários. Quando o Supabase está configurado, esse caminho consulta e reserva horários na camada PostgreSQL.
2. **Fluxo unificado com máquina de estados:** atende o simulador e os webhooks Meta/Evolution por meio de uma máquina de estados com etapas de triagem, agendamento e acompanhamento. Nesse caminho, o estado da conversa é mantido em memória e a consulta de horários ainda utiliza dados simulados; algumas operações tentam sincronizar o resultado com a camada de agenda.

Essa distinção é importante: a existência de conectores Meta/Evolution e de serviços Supabase no projeto não significa que todos os caminhos do bot estejam integrados ponta a ponta a uma agenda persistente.

```mermaid
flowchart TD
    WA[Paciente no WhatsApp] --> PROVIDER[Meta Cloud API ou Evolution API]
    PROVIDER --> ROUTER[Webhooks FastAPI]

    ROUTER --> EVO[Fluxo Evolution / BotEngine]
    EVO --> DB1[Serviço de conversas e agenda]
    DB1 --> PG[(Supabase / PostgreSQL)]

    ROUTER --> FSM[Fluxo unificado / FSM]
    FSM --> MEMORY[Estado de sessão em memória]
    FSM --> MOCK[Slots simulados no fluxo atual]
    FSM -. sincronização parcial .-> PG

    FSM --> DISPATCH[Despachante de mensagens]
    EVO --> DISPATCH
    DISPATCH --> PROVIDER

    DASH[Painel administrativo] --> API[API REST de agenda]
    API --> PG

    JOBS[APScheduler] --> PG
    JOBS --> DISPATCH
```

O diagrama representa a organização conceitual dos componentes e evidencia os dois caminhos de atendimento existentes. Ele não descreve todos os endpoints, tabelas ou detalhes privados de implementação.

## Bot de WhatsApp e máquina de estados

A automação foi concebida para conduzir etapas do atendimento inicial e do acompanhamento de consultas por mensagens estruturadas.

O fluxo de triagem implementado na máquina de estados contempla:

- Coleta de nome, idade, telefone e motivo do contato.
- Seleção da modalidade de atendimento.
- Apresentação de opções de horário.
- Coleta de e-mail e escolha de forma de pagamento.
- Confirmação e orientação ao paciente.

Para pacientes com consulta existente, o fluxo contempla confirmação de presença, remarcação e encaminhamento para atendimento humano. Há também regras de acompanhamento relacionadas à tolerância de 15 minutos, contato pós-sessão, avaliação opcional, proposta de recorrência e retorno após pausa.

A máquina de estados possui etapas numeradas até 18 e trata entradas de reinício, mensagens não reconhecidas e solicitações de atendimento humano. O projeto inclui simulador web para exercitar o comportamento conversacional sem depender de uma conversa real no WhatsApp.

### Integração com provedores

A camada de mensageria permite selecionar Meta Cloud API, Evolution API ou modo de simulação conforme a configuração do ambiente.

No caminho da Meta, o Backend implementa o handshake de verificação do webhook e a validação da assinatura `X-Hub-Signature-256` quando o segredo de aplicação está configurado. No caminho Evolution, a entrada usa validação de chave do webhook. O envio de mensagens é centralizado em funções de despacho para o provedor ativo.

O processamento de mensagens recebidas pode ser delegado a tarefas em segundo plano do FastAPI, separando o recebimento do evento da execução da lógica conversacional.

## Backend, dados e integrações

O Backend utiliza **Python, FastAPI, Pydantic e Uvicorn**. Os modelos Pydantic validam payloads e contratos de dados antes de encaminhar operações para os serviços.

A camada de dados foi estruturada para utilizar **Supabase / PostgreSQL**, com entidades relacionadas a profissionais, pacientes, agendamentos, conversas, prontuários e pagamentos. O serviço de dados aplica filtros por identificador do profissional em operações de agenda e conversas, enquanto o schema SQL documenta políticas de Row Level Security (RLS).

A configuração de RLS e os filtros existentes são elementos de arquitetura; não devem ser interpretados como auditoria independente nem como prova de isolamento validado em todos os fluxos. O projeto ainda precisa de testes integrados de autorização e acesso cruzado entre profissionais.

## Painel, agenda e automações

O painel web organiza informações operacionais e consome rotas REST do Backend para consultar horários e agendamentos. A API contempla operações de listagem, criação, reserva e liberação de horários.

O projeto também inclui um agendador **APScheduler** integrado ao ciclo de vida do FastAPI. Entre as rotinas documentadas estão a consulta periódica de agendamentos próximos para envio de lembretes e mensagens de aniversário.

Além do atendimento por WhatsApp, o repositório contém módulos para webhooks de pagamento, geração de recibos em PDF e processamento de registros de áudio. Esses componentes fazem parte do ecossistema, mas não são o foco principal deste estudo de caso.

## Infraestrutura e implantação

O ambiente do projeto utiliza Docker e Docker Compose para organizar Backend e camada web em serviços separados, com proxy reverso Nginx e opção de HTTPS via Caddy.

Na minha infraestrutura pessoal, configurei um **Orange Pi 3** com **Debian 13 em modo headless**, utilizando Docker Compose para executar aplicações em containers e Tailscale VPN para acesso remoto. O CareNexus foi implantado nesse ambiente de uso próprio, considerando os recursos limitados do dispositivo.

A documentação de implantação do Backend descreve imagens base compatíveis com arquiteturas `amd64` e `arm64/aarch64`. Essa experiência demonstra prática com Linux, containers, configuração de serviços e implantação self-hosted; não representa uma oferta de hospedagem comercial, garantia de disponibilidade ou ambiente clínico de produção.

## Testes e validação

O repositório inclui testes automatizados para o Backend Python e para o servidor Node.js. A documentação do projeto registra **13 testes de Backend** e **7 testes do servidor**, cobrindo, entre outros pontos:

- Validação de chave e assinatura em webhooks.
- Autenticação JWT nas rotas protegidas em ambiente de produção.
- Regras temporais da máquina de estados.
- Mapeamento de dados da agenda.
- Geração e resposta de documentos PDF.
- Rotas estáticas e proteção contra path traversal.

Esses testes cobrem partes específicas dos serviços. Ainda é necessário ampliar a validação ponta a ponta dos fluxos do bot, persistência de estados, integração real com provedores WhatsApp, reserva concorrente de horários e isolamento multi-tenant.

## Pontos de evolução técnica

Os próximos passos de engenharia mais relevantes são:

1. Consolidar os dois caminhos de processamento de mensagens em uma arquitetura conversacional única, removendo duplicidade de responsabilidades.
2. Substituir os slots simulados do fluxo FSM por consultas e reservas persistentes na agenda Supabase.
3. Persistir o estado conversacional e definir o comportamento de recuperação após reinício do Backend.
4. Criar testes de integração para Meta Cloud API, Evolution API, Supabase e fluxo de agendamento.
5. Validar autorização e RLS com cenários de acesso cruzado entre profissionais.
6. Revisar idempotência, repetição de webhooks, falhas de entrega e concorrência na reserva de horários.

Esses itens são apresentados como evolução pendente, não como funcionalidades concluídas.

## Minha atuação

No desenvolvimento independente do CareNexus, trabalhei na concepção da solução e na implementação de componentes do ecossistema, incluindo:

- Desenvolvimento de serviços e rotas Backend com FastAPI.
- Modelos de validação de payloads com Pydantic.
- Integração de webhooks e provedores de mensageria WhatsApp.
- Construção da máquina de estados para triagem e acompanhamento.
- Serviços de agenda e integração com Supabase / PostgreSQL.
- Rotinas automatizadas com APScheduler.
- Organização da aplicação com Docker Compose e implantação em servidor próprio baseado em Orange Pi 3.

## Proteção da propriedade intelectual e limites de uso

Este estudo de caso foi preparado para apresentação profissional. Por decisão de propriedade intelectual, não são publicados:

- Código-fonte e arquivos de configuração privados.
- Credenciais, tokens, segredos ou identificadores internos.
- Schema integral, políticas completas ou detalhes de infraestrutura.
- Dados pessoais, conversacionais ou clínicos.
- Regras comerciais e fluxos proprietários completos.

O projeto não passou por auditoria independente de segurança ou conformidade. A documentação não constitui declaração de conformidade regulatória, certificação, prontidão para produção clínica ou autorização para uso com dados reais de pacientes.

**O repositório principal do CareNexus permanece privado.** Este documento apresenta apenas uma visão técnica de portfólio e diferencia os componentes implementados das integrações ainda em consolidação.

---

**Autor:** Luny Erlon  
**Foco profissional:** Backend · Python · FastAPI · APIs REST · Webhooks · PostgreSQL · Docker · Linux

[LinkedIn](https://www.linkedin.com/in/lunyerlon-dev/) · [GitHub](https://github.com/LunyErlon) · [Portfólio](https://portfolioluny.deven.com.br)
