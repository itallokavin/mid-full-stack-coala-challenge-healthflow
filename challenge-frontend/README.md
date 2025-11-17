# 🚀 HealthFlow - Frontend (Coala Saúde)

## 🖥️ Funcionalidades Implementadas

* **Página de Login**: Autentica usuários (Attendant ou Doctor) e armazena o token JWT.
* **Roteamento Protegido**: Redireciona usuários não logados para a página de login.
* **Dashboard do Atendente (Attendant)**:
    * Permite o **upload de novos exames**.
    * Exibe uma tabela com **todos os exames** e seus status (com auto-refresh).
* **Dashboard do Médico (Doctor)**:
    * Exibe a "fila de trabalho" contendo apenas exames com status `DONE`.
    * Permite **abrir um exame**, **escrever um laudo** e **submetê-lo**, mudando o status para `REPORTED`.

## ⚙️ Configuração e Execução

### Pré-requisitos

1.  **Node.js** (v18 ou superior) instalado.
2.  A **API Backend** (localizada na pasta `../backend`) deve estar em execução para que o frontend possa consumir os dados.

### Variáveis de Ambiente

Este projeto precisa de um arquivo `.env` na raiz da pasta `/frontend` para configurar a URL da API.

1.  Crie um arquivo chamado `.env`:
2.  Adicione a seguinte variável de ambiente, ajustando a porta se necessário (assumindo que o backend rode na porta `3000`):

    ```env
    # URL da API NestJS
    NEXT_PUBLIC_API_URL=http://localhost:3000
    NEXT_PUBLIC_POLLING_INTERVAL=3000
    ```

### Rodando o Projeto

1.  **Instale as dependências** (a partir da pasta `frontend/`):
    ```bash
    npm install
    # ou
    yarn install
    ```

2.  **Inicie o servidor de desenvolvimento**:
    ```bash
    npm run dev
    # ou
    yarn dev
    ```

3.  **Acesse a aplicação**:
    Abra [http://localhost:3005] no seu navegador.