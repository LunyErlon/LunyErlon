# FTECH / EngDiag — Estudo de Caso

> **Plataforma web para gestão de vistorias e ensaios de engenharia diagnóstica**  
> Estudo de caso técnico · Aplicação em evolução

O **EngDiag** é uma aplicação concebida para organizar etapas operacionais de vistorias de engenharia diagnóstica: cadastro de obras e contratantes, coleta de informações técnicas em campo, registro de evidências, revisão administrativa e preparação de laudos.

Este documento apresenta uma visão profissional e de alto nível do trabalho. **Não disponibiliza código-fonte, credenciais, dados reais de clientes, documentos técnicos privados, schema completo ou detalhes comerciais do produto.**

---

## Contexto e problema

Processos de vistoria podem envolver coleta de dados em campo, medições, fotografias, croquis, conferência técnica, aprovação e emissão de documentos. Quando essas etapas dependem de arquivos ou ferramentas desconectadas, torna-se mais difícil acompanhar o andamento, revisar informações e controlar o acesso aos resultados.

O EngDiag foi concebido para reunir esse fluxo em uma aplicação web, com uma experiência direcionada a três perfis de uso: equipe técnica de campo, administração e cliente contratante.

## Abordagem da solução

A aplicação organiza o fluxo em etapas:

1. **Cadastro e preparação:** organização de contratantes, obras e vistorias.
2. **Coleta em campo:** preenchimento de um assistente em etapas, com dados da vistoria, parâmetros de ensaio, localização e evidências fotográficas.
3. **Revisão técnica:** encaminhamento da vistoria para avaliação administrativa.
4. **Emissão do documento:** acionamento de um microsserviço Python para gerar o documento PDF.
5. **Consulta pelo cliente:** experiência planejada para permitir acesso aos documentos liberados para o contratante correspondente.

O fluxo e a integração estão em evolução. A interface e os dados de demonstração permitem explorar parte da jornada, enquanto a integração completa com autenticação, persistência em nuvem e armazenamento de documentos requer consolidação e validação.

## Arquitetura em alto nível

```mermaid
flowchart TD
    A[Equipe de campo / Administração / Cliente] --> UI[Aplicação Web - React e TypeScript]
    UI --> LOCAL[Camada local de demonstração]
    UI --> DB[Integração planejada com Supabase]
    UI --> API[Microsserviço Python / FastAPI]
    DB --> PG[(PostgreSQL)]
    API --> PDF[Renderização de documento PDF]
    PDF --> FILE[Arquivo gerado para download]
```

O diagrama distingue a persistência local de demonstração da integração prevista com Supabase. Ele é conceitual e não expõe endpoints internos, tabelas, políticas completas ou configurações de implantação.

## Componentes técnicos

### 1. Aplicação web e experiência de campo

O frontend utiliza **React 19, TypeScript, Vite e Tailwind CSS**. A estrutura contempla telas para autenticação, painel operacional, cadastro de contratantes, preenchimento de vistorias e visualização de laudos.

O fluxo de vistoria foi organizado em etapas para registrar:

- Dados do empreendimento e identificação da vistoria.
- Parâmetros de ensaio associados a elementos estruturais.
- Fotografias e arquivos de apoio, como croquis.
- Informações de localização obtidas pelo recurso de geolocalização do navegador, quando disponível.

Entre os tipos de ensaio previstos na interface estão esclerometria, carbonatação, detecção de cloretos, detecção magnética de armaduras, potencial de corrosão e ultrassom.

### 2. Fluxo de revisão

A experiência de produto contempla estados de acompanhamento, incluindo vistoria agendada, em andamento, aguardando revisão e concluída. A proposta de dupla checagem separa a coleta de campo da aprovação administrativa antes da emissão do documento.

### 3. Dados e persistência

O projeto possui modelagem SQL para **Supabase / PostgreSQL**, incluindo entidades relacionadas a contratantes, usuários, obras, vistorias, elementos de ensaio e fotografias. A migration documenta políticas de **Row Level Security (RLS)** associadas aos perfis de acesso e ao contratante.

**Estado atual da integração:** no código consultado, o frontend ainda utiliza uma camada local baseada em `localStorage` e dados simulados em partes importantes do fluxo. Existe configuração e listener para Supabase Auth, mas o método de login atualmente usa o fluxo local/mock. Portanto, o schema e as políticas documentadas devem ser entendidos como base de integração em evolução, e não como prova de que toda a autenticação e autorização em nuvem já estejam ativas e validadas ponta a ponta.

### 4. Microsserviço de geração de PDF

O projeto inclui um serviço separado em **Python e FastAPI**, com modelos de entrada validados por Pydantic e geração de documentos utilizando **ReportLab**.

O serviço consultado disponibiliza:
- Verificação de saúde do microsserviço.
- Recebimento de dados de uma vistoria aprovada para geração do documento.
- Renderização de um PDF com página A4.
- Rota para download do arquivo gerado.

**Estado atual da integração:** o código consultado grava o PDF em diretório local e disponibiliza o download pelo próprio serviço. Embora a documentação descreva sincronização com storage em nuvem, essa etapa não foi identificada na implementação consultada. A persistência remota e o controle de acesso aos arquivos permanecem como itens de integração a concluir e validar.

## Stack tecnológica

| Camada | Tecnologias |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS v4 |
| Roteamento e interface | React Router, Lucide React |
| Banco de dados planejado | Supabase / PostgreSQL |
| Backend especializado | Python, FastAPI, Uvicorn, Pydantic |
| Geração de documentos | ReportLab |
| Protótipo e persistência local | HTML, JavaScript, localStorage |

## Minha atuação

Minha atuação no desenvolvimento envolveu a construção e integração de componentes de software para apoiar o fluxo operacional, incluindo:

- Estruturação de telas e componentes React com TypeScript.
- Implementação do assistente de vistoria em etapas.
- Modelagem dos dados de vistorias, elementos de ensaio e evidências.
- Construção de estados de acompanhamento e revisão.
- Desenvolvimento do microsserviço FastAPI para geração de documentos PDF.
- Preparação da modelagem relacional e das políticas de acesso documentadas para Supabase.

## Desafios e próximos passos de engenharia

O projeto apresenta desafios relevantes de integração entre interface, persistência e serviços especializados. Os próximos passos técnicos incluem:

- Concluir a autenticação real e conectar o fluxo de login aos perfis persistidos no Supabase.
- Substituir os dados simulados e a persistência local pelo fluxo de dados remoto validado.
- Testar as políticas RLS com os três perfis e cenários de acesso cruzado.
- Integrar o armazenamento remoto dos PDFs e aplicar autorização no download dos documentos.
- Restringir CORS e proteger o microsserviço de geração de laudos.
- Adicionar testes automatizados para fluxos de vistoria, revisão, permissões e geração de documentos.
- Validar o tratamento de dados e os controles de segurança antes de qualquer uso com documentos ou dados reais de clientes.

Este estudo não afirma que o sistema esteja pronto para produção, certificado ou em conformidade regulatória validada. Essas condições dependem de implementação, testes, revisão técnica e avaliação apropriada.

## Proteção da propriedade intelectual

Este estudo de caso foi preparado para apresentação profissional. Por decisão de propriedade intelectual, não são publicados:

- Código-fonte e arquivos de configuração.
- Credenciais, tokens ou chaves de serviços.
- Dados reais de contratantes, obras, engenheiros ou vistorias.
- Schema integral, políticas completas ou detalhes privados de infraestrutura.
- Laudos, fotografias ou documentos técnicos de clientes.
- Regras comerciais e demais componentes proprietários.

**O repositório de desenvolvimento do FTECH permanece privado.** Este documento apresenta apenas o contexto, as tecnologias e os desafios técnicos em nível de portfólio.

---

**Autor:** Luny Erlon  
**Foco profissional:** Backend · Python · FastAPI · APIs · PostgreSQL · Integração de serviços

[LinkedIn](https://www.linkedin.com/in/lunyerlon-dev/) · [GitHub](https://github.com/LunyErlon) · [Portfólio](https://portfolioluny.deven.com.br)
