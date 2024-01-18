O Sale Web MVC utiliza o Entity Framework Code First. Execute as seguintes etapas para configurar o banco de dados:

1. Abra o terminal na raiz do projeto.
2. Execute o comando `dotnet ef migrations add InitialCreate` para criar a primeira migração.
3. Execute o comando `dotnet ef database update` para aplicar as migrações ao banco de dados.