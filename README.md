# Microsoft-Serverless-Azure-Functions

## 📋 Conteúdo dos Conceitos Aprendidos

### 1. Diferenças Funcionais

Comparativo direto entre as três principais ferramentas de automação e execução do Azure:

* **Azure Functions:** Computação serverless baseada em código e disparada por eventos.
* **Azure Logic Apps:** Integração baseada em fluxos de trabalho visuais (*low-code/no-code*).
* **Azure WebJobs:** Scripts executados no contexto de um Azure App Service (PaaS tradicional).

### 2. Planos de Hospedagem (Azure Functions)

Análise detalhada dos modelos de computação disponíveis para execução de funções:

* **Plano de Consumo (Consumption):** Cobrança por execução e tempo de uso; escala a zero.
* **Plano Premium:** Evita *cold starts*, permite conectividade VNet e oferece instâncias dedicadas.
* **Plano Dedicated (App Service):** Execução em hardware reservado; ideal para reutilizar recursos existentes.

### 3. Mecanismo de Escalabilidade

Explicação técnica de como o Azure Functions gerencia demandas voláteis de negócios:

* **Scale Controller:** Componente que monitora a taxa de eventos e decide quando adicionar instâncias.
* **Escalabilidade Elástica:** Criação automática de novas instâncias para processar gargalos de mensagens.
* **Limites de Escala:** Configuração de tetos de concorrência para proteger bancos de dados downstream.

---

## 🎯 Objetivos de Negócio

* **Otimização de Custos:** Escolher o plano correto evita desperdício financeiro.
* **Arquitetura Correta:** Definir entre código (Functions) ou design visual (Logic Apps).
* **Alta Disponibilidade:** Garantir que o sistema suporte picos de acessos sem intervenção manual.

---

## 🛠️ Tecnologias Utilizadas

* Microsoft Azure
* Azure Functions Core Tools
* JSON / ARM Templates (para infraestrutura como código)
