# Concessionária BzS ERP · Dealer Management System (DMS)

**Link do Sistema (Produção):** [https://mellifluous-twilight-062212.netlify.app](https://mellifluous-twilight-062212.netlify.app)  
**Equipe / Autoria:** Emanuel Bezerra Santos  
**Ambiente de Hospedagem:** Vercel (Frontend & Deploy Contínuo) / Supabase (Backend Database Serverless)

---

## 📑 Resumo Executivo

O BzS ERP é um Dealer Management System (DMS) completo, projetado para o gerenciamento integral de concessionárias e locadoras de veículos. Construído sob uma arquitetura puramente assíncrona baseada em JavaScript Vanilla (ES6 Modules), o sistema prescinde de bundlers pesados e adota uma interface "Liquid Glass Light" inspirada no visionOS. 

A aplicação destaca-se pela sua infraestrutura resiliente, garantindo a integridade transacional (ACID) através do padrão Unit of Work em memória, que orquestra a persistência híbrida entre o cache de latência zero via `localStorage` e a nuvem via API RESTful nativa do PostgreSQL (Supabase).

---

## 🎯 Visão Geral e Objetivos do Sistema

Desenvolvido como artefato avaliativo para a 1ª VA, o BzS ERP tem como objetivo central unificar as operações de gestão de pátio, relacionamento com clientes (CRM), transações comerciais (Vendas e Locações), cadeia de suprimentos (Aquisições) e governança financeira. 

O sistema foi arquitetado para não permitir operações fragmentadas ou "órfãs". Todo o ecossistema opera sob regras de integração estritas: uma ação comercial gera rebatimentos automáticos e obrigatórios no pátio físico, no livro-razão financeiro e na trilha de auditoria. Caso qualquer elo desta corrente falhe ou infrinja uma regra de domínio, todo o ciclo sofre *Rollback*, assegurando que a base de dados nunca alcance um estado inconsistente.

---

## 🏗️ Arquitetura de Software e Estrutura de Diretórios

A aplicação implementa um padrão de arquitetura em camadas rígidas (N-Tier/Clean Architecture adaptada para o Frontend), orientada a Separação de Conceitos (SoC). O fluxo de dependência aponta exclusivamente de fora para dentro: *Controllers* conhecem *Services*, que conhecem *Models* e abstrações de *Repositories*. A DOM está isolada na camada de apresentação.

```text
/
├── index.html (Estrutura semântica SPA pura; zero CSS/JS inline)
├── css/
│   └── style.css (Design System Liquid Glass Light, backdrop-filter, orbs animados)
└── js/
    ├── main.js (Composition Root: orquestra a Injeção de Dependências e inicializa o app)
    ├── config/
    │   └── supabase.js (Credenciais, API Key e endpoint REST do banco)
    ├── models/ (Entidades de domínio anêmicas/ricas, invariantes e estado)
    │   ├── Veiculo.js, Cliente.js, Fornecedor.js, Transacao.js, Venda.js, Locacao.js, Aquisicao.js, LogAuditoria.js, DomainError.js
    ├── repositories/ (Acesso a dados, Unit of Work e transacionabilidade)
    │   └── DatabaseRepository.js
    ├── services/ (Regras de negócio, casos de uso isolados da DOM/Browser)
    │   ├── EstoqueService.js, VendaService.js, LocacaoService.js, CompraService.js, FinanceiroService.js, CrmService.js, DashboardService.js, AuditoriaService.js, SistemaService.js
    ├── controllers/ (Apresentação, listeners DOM, EventBus)
    │   ├── DashboardController.js, PatioController.js, CrmController.js, ComercialController.js, ComprasController.js, FinanceiroController.js, AuditoriaController.js
    └── utils/ (Módulos transversais e utilitários puros)
        ├── dates.js (Manipulação ISO 8601)
        ├── formatters.js (Máscaras BRL, CPF, CNPJ, Tel, Placa)
        ├── validators.js (Algoritmos de módulo 11 para documentos, Regex VIN/Mercosul)
        ├── eventBus.js (Pub/Sub para desacoplamento de Controllers)
        └── uiHelper.js (Toasts, Modais, Navegação SPA)
```

O uso de **ES6 Modules nativos** (`import`/`export`) garante que cada arquivo possua seu próprio escopo léxico, eliminando a poluição do objeto global `window` e viabilizando o carregamento sob demanda pelos navegadores modernos.

---

## ⚙️ Aplicação dos Princípios de Engenharia de Software

O código fonte foi concebido com foco absoluto em **Alta Coesão** (cada módulo faz apenas uma coisa) e **Baixo Acoplamento** (módulos não dependem de implementações concretas de outros módulos periféricos).

| Princípio SOLID | Aplicação no Sistema BzS ERP |
| :--- | :--- |
| **S**ingle Responsibility (SRP) | Arquivos estritamente segregados. Um `Validator` apenas valida, um `Formatter` apenas formata, um `Model` apenas detém as regras da entidade. |
| **O**pen/Closed (OCP) | O barramento de eventos (`EventBus.js`) permite que novos *Controllers* escutem ações (ex: `vendaRealizada`) e reajam sem modificar o *Controller* de origem. |
| **L**iskov Substitution (LSP) | O uso do `DomainError.js` estendendo a classe nativa `Error` garante que exceções de domínio possam ser tratadas genericamente sem quebrar o fluxo. |
| **I**nterface Segregation (ISP) | Cada módulo de *Service* expõe apenas os contratos necessários para sua área, não sobrecarregando os *Controllers* com dependências inúteis. |
| **D**ependency Inversion (DIP) | A camada lógica não instancia repositórios concretos. O `main.js` injeta o `DatabaseRepository` nos *Services*, facilitando a testabilidade. |

---

## ☁️ Persistência de Dados (PostgreSQL Híbrido)

A estratégia de dados emprega uma topologia híbrida de **Sincronização com Debounce** e **Offline-First**:

*   **Supabase / PostgreSQL Serverless:** O estado centralizado vive em nuvem. A comunicação ocorre diretamente via API RESTful do Supabase (`/rest/v1/erp_database`). Todo o schema relacional é projetado no frontend, mas armazenado no backend em uma coluna `JSONB` sob a chave `bzs_erp_db_v2`, garantindo flexibilidade e I/O otimizado em bloco.
*   **Cache de Latência Zero:** O `DatabaseRepository` grava localmente (`localStorage`) para operações imediatas de leitura e agenda o commit assíncrono para a nuvem.
*   **Controle Transacional:** O método `transaction()` atua como *Unit of Work*. Antes das execuções lógicas, um *Deep Clone* do estado é guardado. Se houver falha de integridade, a transação aborta e o estado original é restaurado.

---

## 🔄 Módulos do Sistema e Fluxos Transacionais (ACID)

O sistema possui 7 interfaces (SPA) estritamente integradas:

1.  **Dashboard (BI):** Monitora 4 KPIs em tempo real e exibe gráficos Chart.js do fluxo financeiro histórico e status da frota.
2.  **Pátio & Frota:** Gerencia o ciclo de vida físico dos ativos pelo status (`Disponível`, `Alugado`, `Vendido`, `Manutenção`).
3.  **Clientes & Montadoras (CRM):** Gestão de entidades com verificadores matemáticos rigorosos (CPF módulo 11, CNPJ 14 dígitos, CNH 11 dígitos).
4.  **Comercial (Vendas & Locações):**
    *   *Vendas:* Rota `Comercial → Pátio → Financeiro → Auditoria`. Altera status para `Vendido`, emite `RECEITA` e calcula margem de lucro.
    *   *Locações / Devolução:* Altera para `Alugado`. Na devolução, um modal calcula atrasos (multa de R$ 150/dia) e avarias (R$ 2.500) em tempo real, gerando novos títulos e liberando o carro.
5.  **Aquisições (Compras):** Rota `Compras → Pátio → Financeiro → Auditoria`. Insere carro físico e gera `DESPESA` imediata.
6.  **Financeiro:** Monitora passivos e ativos. Totalizadores dinâmicos e filtros para conciliação bancária (`Liquidado`, `Em aberto`, `Vencido`).
7.  **Auditoria:** Loga metadados com tags de `COMMIT` (integração multi-módulo) e `ROLLBACK` (operação abortada), permitindo rastreabilidade ponta a ponta.

---

## 🛡️ Regras de Negócio e Cálculos de Integridade

O DMS implementa robustos escudos (*Guards*), acionando o mecanismo de Rollback caso regras sejam violadas:

*   **Bloqueios de Estado:** Impossível negociar veículos fora do status `Disponível`.
*   **Unicidade:** Bloqueio de Chassi, Placas, CPFs e CNPJs duplicados.
*   **Validação Matemática:** Rejeição de CPFs e CNPJs com formatação ou padrão falso (ex: "111.111.111-11").
*   **Rollback Seguro:** Falhas na inserção de recebíveis (Financeiro) durante uma Venda abortam todo o processo, devolvendo o carro ao Pátio automaticamente e logando a falha.

---

## 🧪 Roteiro Prático de Homologação (Para o Avaliador)

Para auditar as integrações e critérios da 1ª VA, siga este roteiro de 3 minutos:

1.  **Boot Inicial:** Clique no atalho "Popular Dados de Demo" para pré-carregar Clientes, Fornecedores e Veículos.
2.  **Teste de Compra (Aquisição):** Simule a compra de 1 veículo a prazo. Vá ao **Pátio** e confirme que ele está `Disponível`. Vá ao **Financeiro** e confirme a `DESPESA` `Em aberto`.
3.  **Teste de Venda (Integração ACID):** Venda um veículo no **Comercial**. Verifique o travamento no **Pátio** (`Vendido`), a `RECEITA` no **Financeiro** (`Liquidado`) e o impacto no gráfico do **Dashboard**.
4.  **Teste de Devolução Complexa:** Alugue um veículo. Acione a **Devolução** marcando atraso (datas) e avaria (checkbox). Confirme as receitas adicionais lançadas automaticamente e o retorno do carro ao Pátio.
5.  **Teste de Rollback:** Tente cadastrar um veículo no **Pátio** com placa duplicada ou um cliente com CPF inválido ("123.456.789-00"). A interface emitirá um alerta.
6.  **Auditoria e Nuvem:** Navegue até a aba **Auditoria**. Verifique as tags `COMMIT` e o `ROLLBACK` de sua tentativa de fraude. Atualize a página (F5) para confirmar a persistência dos dados carregados a partir do banco de nuvem Supabase.