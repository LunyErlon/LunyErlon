# Deven Wealth — Estudo de Caso

> **Aplicação desktop para gestão de finanças pessoais e carteira de investimentos**  
> Projeto pessoal, público e não comercial · Python / PyQt6 · Offline-first

O **Deven Wealth** é uma aplicação desktop desenvolvida em Python para reunir controle financeiro pessoal, acompanhamento de carteira de investimentos e análise de rendimentos em um único ambiente local.

Diferentemente de uma solução centrada em sincronização na nuvem, o projeto prioriza uma experiência **offline-first**, com armazenamento local e um cofre de dados criptografado.

O código-fonte está disponível publicamente em [github.com/LunyErlon/deven_wealth](https://github.com/LunyErlon/deven_wealth).

---

## Problema e proposta

Acompanhar finanças pessoais e investimentos costuma exigir alternância entre planilhas, extratos bancários, plataformas de mercado e registros manuais. O Deven Wealth procura consolidar essas atividades e oferecer pontos de validação antes de transformar dados importados em lançamentos definitivos.

Um princípio de UX do projeto é o **“atrito positivo”**: em vez de importar silenciosamente todos os lançamentos, o usuário revisa, classifica e confirma as transações antes de consolidá-las.

## Funcionalidades principais

### 1. Visão geral e carteira

- Dashboard de patrimônio e saldo livre.
- Organização de ativos por classe, incluindo ações, FIIs, criptomoedas, moedas e renda fixa.
- Registro de compras e vendas.
- Cálculo de quantidade, preço médio e posição consolidada.
- Metas de alocação por classe de ativos, com feedback visual.

### 2. Importação e triagem de transações

O módulo financeiro aceita extratos e faturas em **CSV e OFX**, utilizando Pandas e OfxParse para leitura e tratamento dos dados.

Antes da gravação, as transações passam por uma etapa intermediária de revisão, na qual o usuário pode classificar despesas individualmente ou em lote. O código também contempla identificação de padrões de compras parceladas por meio de expressões regulares.

### 3. Orçamento e despesas recorrentes

- Orçamento baseado na regra 50/30/20, com percentuais personalizáveis.
- Categorias dinâmicas de receitas e despesas.
- Alertas visuais relacionados aos limites definidos.
- Detecção de despesas recorrentes entre períodos.
- Confirmação e ajuste de valores variáveis antes de gerar os lançamentos do novo mês.

### 4. Acompanhamento de rendimentos

- Registro e histórico de dividendos e outros proventos.
- Consulta a provedores externos de dados de mercado.
- Uso de Brapi e fallback por yfinance em determinados cenários.
- Execução da consulta em segundo plano com QThread.
- Gráfico de evolução dos rendimentos acumulados.

### 5. Relatórios e exportações

- Exportação de dados para planilhas Excel com OpenPyXL.
- Geração de um relatório auxiliar para organizar informações relevantes ao preenchimento da declaração anual de IRPF.
- Backup local cifrado em formato próprio.

O relatório é uma ferramenta de organização de dados e não substitui a conferência das regras e informações oficiais aplicáveis a cada contribuinte.

---

## Arquitetura em alto nível

```mermaid
flowchart TD
    UI[Interface desktop - PyQt6] --> P[Views / módulos funcionais]
    P --> DBM[DBManager]
    P --> API[MarketAPI]
    DBM --> SQL[(SQLite em memória)]
    SQL --> SER[Serialização do banco]
    SER --> ENC[Derivação de chave + Fernet]
    ENC --> VAULT[(Cofre cifrado local)]
    API --> BR[ Brapi ]
    API --> YF[ yfinance - fallback ]
    P --> ETL[Importação CSV / OFX]
    ETL --> REVIEW[Triagem e classificação]
    REVIEW --> DBM
    P --> EXPORT[Excel / backup cifrado]
```

O diagrama representa o fluxo conceitual do aplicativo, não todos os detalhes internos de implementação.

## Decisões técnicas

### 1. Aplicação desktop modular

A interface foi construída com **PyQt6** e organizada em módulos funcionais, como visão geral, carteira, análise de ativos, finanças pessoais, rendimentos e configurações.

A janela principal coordena a navegação, injeta as dependências compartilhadas e agenda tarefas auxiliares para não concentrar toda a lógica em uma única tela.

### 2. Persistência SQLite em memória

O `DBManager` mantém uma conexão SQLite criada com `:memory:`. O código utiliza serialização e desserialização do banco para carregar os dados descriptografados diretamente na memória durante o fluxo normal de login.

O gerenciador centraliza consultas e operações de escrita, utiliza `threading.RLock` para coordenar o acesso e oferece operações em lote com `executemany`.

### 3. Cofre local criptografado

O `SecurityManager` deriva uma chave a partir da senha-mestra com **PBKDF2-HMAC-SHA256**, salt aleatório de 16 bytes e 480.000 iterações, conforme os parâmetros encontrados no código.

O resultado é utilizado com **Fernet** para proteger os bytes serializados do SQLite. A implementação Fernet da biblioteca `cryptography` utiliza AES-128-CBC para cifragem e HMAC-SHA256 para autenticação; portanto, não é correto descrever essa implementação como AES-256. Consulte a [documentação oficial de Fernet](https://cryptography.io/en/stable/fernet/).

Após operações de escrita, o banco é serializado e o cofre cifrado é persistido por meio de arquivo temporário e substituição com `os.replace`. Isso busca reduzir o risco de corromper o último arquivo cifrado durante uma gravação interrompida.

**Limites importantes:** o modelo protege o arquivo persistido em repouso, mas não elimina riscos durante a execução, quando os dados estão na memória do processo. O código também contém métodos legados de compatibilidade que escrevem uma cópia descriptografada em disco; o fluxo normal de login observado utiliza a restauração em memória. A rotina de sobrescrita de arquivos residuais é uma tentativa de higienização, não uma garantia de apagamento forense em SSDs, sistemas com snapshots ou dispositivos com wear leveling.

### 4. Integrações de mercado resilientes

A camada `MarketAPI` integra provedores externos para obter cotações e dados de rendimentos. O fluxo documentado tenta usar Brapi e recorre ao yfinance quando necessário ou quando a primeira fonte não fornece os dados esperados.

As consultas auxiliares de rendimentos são executadas em segundo plano, mantendo a interface desktop responsiva.

### 5. Processamento em lote

O importador de extratos e o fluxo de triagem são exemplos de processamento de dados aplicado a um problema real. Após a revisão do usuário, os lançamentos podem ser gravados em lote, evitando persistências individuais desnecessárias.

---

## Stack tecnológica

| Camada | Tecnologias |
|---|---|
| Linguagem | Python 3.12+ |
| Interface desktop | PyQt6, QtAwesome |
| Banco de dados | SQLite3 |
| Criptografia | cryptography, PBKDF2-HMAC, Fernet |
| ETL e dados | Pandas, OfxParse |
| Planilhas | OpenPyXL |
| Gráficos | Matplotlib |
| Integrações de mercado | Requests, Brapi, yfinance |
| Concorrência de interface | QThread |
| Distribuição | PyInstaller e scripts de compilação |

## Minha atuação

No desenvolvimento independente do Deven Wealth, trabalhei na concepção e implementação de componentes do aplicativo, incluindo:

- Arquitetura desktop modular e navegação entre módulos.
- Gerenciamento de persistência SQLite e operações em lote.
- Fluxo de abertura do cofre e proteção dos dados locais.
- Importação, normalização e classificação de transações.
- Gestão de carteira, preço médio, orçamento e rendimentos.
- Integração com fontes externas de dados de mercado.
- Tarefas em segundo plano e exportação de relatórios.

## Aprendizados e próximos passos de engenharia

O Deven Wealth reúne desafios práticos de engenharia de software: arquitetura desktop, persistência, processamento de arquivos financeiros, integração externa e proteção de dados locais.

Próximas melhorias técnicas recomendadas:

- Adicionar testes automatizados para derivação de chave, abertura do cofre, persistência e recuperação após falhas.
- Testar fluxos de importação CSV/OFX com diferentes codificações, formatos e dados inválidos.
- Rever o uso do token de provedor nas requisições HTTP e evitar sua exposição acidental em logs ou ferramentas de diagnóstico.
- Documentar e restringir métodos legados que gravam o banco descriptografado em disco.
- Tratar a sobrescrita de arquivos como medida de melhor esforço, sem prometer sanitização física garantida.
- Validar a precisão dos dados de mercado e a reconciliação de proventos antes de usá-los em decisões financeiras.

## Repositório público

O projeto é mantido público para que recrutadores e desenvolvedores possam consultar o código, a organização dos módulos, a documentação e os scripts de execução.

**Repositório:** [github.com/LunyErlon/deven_wealth](https://github.com/LunyErlon/deven_wealth)

---

**Autor:** Luny Erlon  
**Foco profissional:** Python · PyQt6 · SQLite · Processamento de dados · Segurança aplicada

[LinkedIn](https://www.linkedin.com/in/lunyerlon-dev/) · [GitHub](https://github.com/LunyErlon) · [Portfólio](https://portfolioluny.deven.com.br)
