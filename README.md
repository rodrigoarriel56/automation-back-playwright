# API Testing Framework with Playwright and Cucumber

Framework de automação de testes de API construído com Playwright e Cucumber, com foco em reusabilidade, clareza e manutenibilidade.

## Tecnologias

- [Node.js](https://nodejs.org/) v18+
- [Playwright](https://playwright.dev/) ^1.44.0
- [@playwright/test](https://playwright.dev/docs/test-intro) ^1.44.0
- [@cucumber/cucumber](https://github.com/cucumber/cucumber-js) ^10.3.2
- [node-fetch](https://github.com/node-fetch/node-fetch) ^2.7.0

## Funcionalidades

- **Gerenciamento de Token**: geração centralizada e reutilização do token em todos os testes.
- **Isolamento de Contexto**: novo contexto criado por teste, viabilizando execução paralela.
- **Steps Dinâmicos**: suporte a múltiplos métodos HTTP em um único step reutilizável.
- **Data Tables**: entrada de dados estruturada para maior legibilidade e manutenção.
- **Componentes Reutilizáveis**: interações com a API encapsuladas na classe `ApiClient`.

## Instalação

1. Clone o repositório:
   ```bash
   git clone https://github.com/your-username/api-testing-framework.git
   ```
2. Acesse o diretório do projeto:
   ```bash
   cd api-testing-framework
   ```
3. Instale as dependências:
   ```bash
   npm install
   ```

## Uso

Execute os testes com:
```bash
npm test
```

## Estrutura de Arquivos

```
src/
├── features/          # Arquivos .feature escritos em Gherkin
├── step_definitions/  # Step definitions do Cucumber
├── helpers/           # Utilitários, como geração de token
└── utils/             # Classes reutilizáveis, como ApiClient
cucumber.js            # Configuração do Cucumber
package.json
```

## Exemplo

### Feature File

```gherkin
Feature: User Management API Testing
  Scenario: Creating a new user
    When I send a "POST" request to "/posts" with the following data:
      | title  | body                  |
      | Sample | This is a sample post |
    Then the response status code should be 201
    And the response should contain "Sample"
```

### Step Definition

```javascript
When('I send a {string} request to {string} with the following data:', async function (method, endpoint, dataTable) {
  const data = dataTable.rowsHash();
  this.response = await this.apiClient[method.toLowerCase()](endpoint, data);
});
```

## Customização

- **`TokenManager`** (`src/helpers/tokenManager.js`): substitua o endpoint de simulação pelo endpoint real de autenticação da sua API.
- **`ApiClient`** (`src/utils/apiClient.js`): adicione novos métodos HTTP conforme necessário (`put`, `patch`, `delete`).
- **Steps** (`src/step_definitions/steps.js`): crie novos steps para cobrir outros cenários.

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).
