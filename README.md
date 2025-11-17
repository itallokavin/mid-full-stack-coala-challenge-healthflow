Itallo Kavin | Data de Finalização (17-11-2025)

## Descrição

Olá, equipe Coala Saúde!

Este Pull Request contém a implementação completa do MVP "HealthFlow", conforme os requisitos do desafio técnico. O projeto está estruturado com o Backend em NestJS e o Frontend em Next.js.

Foram implementados todos os fluxos de usuário (Atendente e Médico), o sistema de autenticação e autorização, e o processamento assíncrono com RabbitMQ.

## Decisões Técnicas e Trade-offs

    Durante o desenvolvimento, fiz algumas escolhas técnicas para priorizar a entrega da lógica de negócio dentro do prazo, mantendo a consciência de como essas soluções evoluiriam em um ambiente de produção:

    ## Banco de Dados (SQLite):

        Decisão: Optei pelo SQLite para este desafio.

        Trade-off: Acelera drasticamente a configuração e o setup local (zero-config), permitindo focar mais tempo na lógica de negócio e nos fluxos assíncronos.

        Evolução: Em um ambiente de produção, a migração para um banco de dados mais robusto e escalável, como PostgreSQL ou MySQL, seria o próximo passo natural.

    ## Atualização de Status (Polling):

        Decisão: A dashboard do Atendente utiliza short polling (uma requisição GET /exams a cada 3 segundos) para exibir as mudanças de status dos exames.

        Trade-off: É uma solução simples e eficaz para demonstrar a reatividade da interface em um MVP.

        Evolução: Para uma solução mais robusta e eficiente em larga escala, eu implementaria WebSockets (utilizando o Gateway do NestJS, por exemplo). Isso permitiria ao backend notificar o frontend em tempo real sobre mudanças de status, eliminando a carga desnecessária de requisições contínuas.

    ## Armazenamento de Arquivos (Local):

        Decisão: Os arquivos de exame (simulados no upload) estão sendo salvos em um diretório local (/files) no servidor backend.

        Trade-off: Simplifica o ambiente de desenvolvimento e remove a necessidade de configurar credenciais de serviços de nuvem.

        Evolução: Em produção, esta abordagem não é escalável nem resiliente. O ideal seria desacoplar o armazenamento, utilizando um serviço de object storage como Amazon S3, Google Cloud Storage ou Azure Blob Storage, que oferece maior durabilidade e escalabilidade.

## URL de Deploy
    
    https://challenge-frontend-kohl.vercel.app/login

## Como executar o projeto localmente

    ## Backend

        # 1. Navegue até a pasta do backend

            cd challenge-backend

        # 2. Instale as dependências

            npm install

        # 3. Inicie o container do RabbitMQ

            docker-compose up -d

        # 4. Crie as variáveis de ambiente no arquivo .env
            Example:
            
            DATABASE_URL='file:./dev.db'
            JWT_SECRET=54564sada16a54sdasa65
            JWT_EXPIRES_IN=1d
            FRONTEND_URL=http://localhost:3005

        # 5. Aplique as migrações do Prisma para criar o banco SQLite
       
            npx prisma generate
            npx prisma migrate deploy

        # 6. Inicie a aplicação backend
            npm run start
    
    ## FrontEnd
        
        # 1. Navegue até a pasta do frontend
            cd challenge-frontend

        # 2. Instale as dependências
            npm install

        # 3.Crie as variáriveis de ambiente no arquivo .env
            
            NEXT_PUBLIC_API_URL=http://localhost:3000
            NEXT_PUBLIC_POLLING_INTERVAL=3000

        # 4. Realize o build da aplicação
        
            npm run build

        # 5. Inicie a aplicação frontend
            
            npm start
    
    ## Logins:

        email: atendente@gmail.com
        password: 123456

        email: doctor@gmail.com
        password: 123456


## Comentários Adicionais ou implementação dos requisitos bonus

    Bônus Implementado:

        Observabilidade (Logging Interceptor): Foi implementado um interceptor global no NestJS (LoggingInterceptor) que registra os detalhes de todas as requisições HTTP (método, URL, status code e tempo de resposta) no console. Em produção, este interceptor seria a base para enviar dados estruturados para uma plataforma de observabilidade (como ELK Stack, Datadog ou New Relic).

    Bônus Não Implementado:

        Dead Letter Queue (DLQ): Optei por focar na implementação correta do fluxo principal ("happy path" e a simulação de erro ERROR) dentro do prazo. A configuração da DLQ seria o próximo passo para aumentar a resiliência do processamento assíncrono, permitindo que mensagens com falha persistente (erros inesperados) sejam tratadas separadamente sem bloquear a fila principal.

    Obrigado pela oportunidade. Fico à disposição para discutir o projeto!

    Checklist

    - [x] O código segue as diretrizes e padrões de estilo do projeto.
    - [x] Eu revisei o código e verifiquei a presença de bugs ou problemas.
    - [x] Eu verifiquei que todas as funcionalidades estão funcionando como esperado.
    - [x] Eu realizei o deploy da aplicação para um ambiente de produção.
