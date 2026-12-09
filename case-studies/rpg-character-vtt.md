# RPG Character VTT — Estudo de Caso

> **Virtual Tabletop e gerenciador de personagens para sessões de RPG**  
> Projeto proprietário em desenvolvimento comercial · Showcase público conceitual

O **RPG Character VTT** é uma aplicação interativa concebida para apoiar sessões de RPG de mesa online, combinando gerenciamento de personagens, ferramentas para organização de campanhas e sincronização de eventos entre participantes.

Este estudo de caso apresenta a proposta e os desafios técnicos em nível de portfólio. **Não publica código-fonte, regras proprietárias completas, conteúdo comercial, credenciais, dados de usuários ou detalhes operacionais internos.**

---

## Visão geral

A aplicação reúne dois contextos de uso: a preparação e manutenção de personagens e a experiência compartilhada durante uma sessão. A interface permite trabalhar com informações de personagens e elementos da campanha, enquanto o Backend oferece persistência e comunicação em tempo real entre participantes.

O produto permanece em desenvolvimento. Este documento descreve a implementação e o escopo técnico documentados no repositório privado; não representa uma declaração de lançamento comercial ou validação de prontidão para produção.

## Problema

Em sessões de RPG online, participantes frequentemente precisam alternar entre ferramentas para consultar fichas, atualizar atributos, acompanhar progressão, organizar encontros e compartilhar mudanças durante a partida.

O projeto busca reunir essas atividades em uma experiência integrada, reduzindo a atualização manual e aproximando o gerenciamento de personagens da dinâmica da sessão.

## Abordagem da solução

A aplicação foi organizada em três componentes principais:

- **Frontend:** interface React para gerenciamento de personagens e interação com os recursos da mesa virtual.
- **Backend:** API Python com FastAPI para operações de domínio, validação de dados e persistência.
- **Comunicação em tempo real:** WebSockets para distribuir eventos da sessão entre conexões associadas à mesma sala.

## Arquitetura em alto nível

```mermaid
flowchart TD
    A[Participantes e Mestre] --> B[Frontend React]
    B --> C[API Backend - FastAPI]
    B <--> D[Canal WebSocket por sessão]
    C --> E[Validação de dados - Pydantic]
    E --> F[(MySQL)]
    D --> B
    C --> G[Recursos e modelos 3D]
```

O diagrama é conceitual. Ele não apresenta endpoints, estrutura de tabelas, eventos internos completos, regras de jogo proprietárias ou detalhes de infraestrutura.

## Funcionalidades representadas no projeto

### Gerenciamento de personagens

O domínio de personagens contempla dados de identificação, atributos, perícias, pontos de vida, experiência, nível e informações de inventário e equipamentos. O Backend inclui operações para criar, consultar e atualizar informações de personagens.

### Progressão e regras de jogo

A aplicação contém operações relacionadas à experiência, evolução de nível e atualização de atributos. Parte da lógica de cálculo e da resposta visual é executada no cliente para oferecer feedback imediato na interface.

### Organização de sessões

O projeto contempla recursos para criar e consultar sessões, organizar capítulos e manter informações associadas à campanha.

### Interação multiplayer

A camada WebSocket organiza conexões por sessão e distribui eventos para os participantes conectados. A implementação contempla notificações de entrada e saída, mensagens de atualização e um mecanismo de heartbeat para acompanhar a comunicação.

### Recursos visuais 3D

A aplicação contempla suporte a modelos 3D de personagens e equipamentos, com organização de recursos por usuário e personagem.

## Decisões e desafios técnicos

### 1. API e contratos de dados

O Backend utiliza **Python, FastAPI e Pydantic**. Os modelos de dados definem contratos para operações de personagens, sessões, capítulos e elementos de jogo, permitindo validar a estrutura das requisições recebidas.

### 2. Persistência relacional

A camada de dados utiliza **MySQL**, com operações parametrizadas para leitura e alteração dos registros. O modelo relacional dá suporte às informações de personagens, usuários e sessões.

### 3. Comunicação em tempo real

O gerenciamento de conexões WebSocket organiza participantes por identificador de sessão, distribui mensagens para os demais participantes e trata desconexões. Esse componente é importante para sincronizar eventos da mesa durante a partida.

### 4. Separação entre interface e serviços

O frontend utiliza **React e Vite**, enquanto o Backend concentra operações de dados e comunicação. Essa separação permite evoluir a experiência de interface sem misturar toda a lógica de persistência à camada visual.

### 5. Integração de recursos 3D

A aplicação contempla carregamento e organização de modelos 3D em formatos utilizados por ferramentas gráficas web, ampliando as possibilidades de personalização visual.

## Stack tecnológica

| Camada | Tecnologias |
|---|---|
| Backend | Python, FastAPI, Pydantic |
| Frontend | React.js, Vite, JavaScript |
| Banco de dados | MySQL |
| Comunicação | WebSockets |
| Recursos visuais | Modelos 3D GLB / glTF |
| Integração com dados | MySQL Connector |

## Minha atuação

No desenvolvimento independente do projeto, trabalhei na concepção e implementação de componentes da aplicação, incluindo:

- Desenvolvimento de rotas Backend e modelos de dados.
- Operações de persistência e atualização de informações.
- Gerenciamento de conexões WebSocket por sessão.
- Distribuição de eventos entre participantes conectados.
- Implementação de regras de progressão de personagens.
- Integração entre a API, a interface React e os recursos visuais.

## Aprendizados de engenharia

O projeto reúne desafios práticos de desenvolvimento Backend: modelagem de domínio, desenho de APIs, persistência relacional, comunicação bidirecional, gerenciamento do ciclo de vida de conexões e integração entre serviços e interface.

Um ponto de evolução arquitetural é avaliar a necessidade de um mecanismo compartilhado de publicação e distribuição de eventos caso a aplicação passe a executar múltiplas instâncias do Backend. A implementação atual mantém o registro de conexões ativas no processo da aplicação.

## Proteção da propriedade intelectual

Este estudo de caso foi preparado para apresentação profissional. Por decisão de propriedade intelectual, não são publicados:

- Código-fonte ou arquivos de configuração.
- Credenciais, tokens ou identificadores internos.
- Schema completo do banco de dados.
- Implementação integral das regras de jogo.
- Conteúdo, assets exclusivos ou lógica comercial proprietária.
- Detalhes de implantação e infraestrutura privada.

**O repositório principal do RPG Character VTT permanece privado.** Este documento apresenta apenas uma visão pública de alto nível do projeto.

---

**Autor:** Luny Erlon  
**Foco profissional:** Backend · Python · FastAPI · MySQL · WebSockets

[LinkedIn](https://www.linkedin.com/in/lunyerlon-dev/) · [GitHub](https://github.com/LunyErlon) · [Portfólio](https://portfolioluny.deven.com.br)
