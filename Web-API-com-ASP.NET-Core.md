# Introdução
ASP.NET é um framework para desenvolvimento de aplicações Web na plataforma .NET.

ASP.NET Core, por sua vez, é a versão _open-source_ do ASP.NET, compatível não só com o sistema operacional Windows (como as primeiras versões do ASP.NET), mas também com Linux e macOS.

Utilizaremos o framework ASP.NET Core versão 5.0 para desenvolvimento de uma REST API Web que interligará o aplicativo mobile e uma base de dados SQL, para persistência de dados. O diagrama abaixo mostra o design básico a ser seguido no desenvolvimento deste módulo da aplicação:

![](https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-web-api/_static/architecture.png?view=aspnetcore-5.0)

Os tutoriais deste módulo estão divididos em 2 partes: 
1) **Setup e Criação da API Web**: instalação do framework e ferramentas e criando uma nova API; [Video Tutorial](https://youtu.be/mLs-M0_Y0go)
2) **Conexão com Banco de Dados**: como conectar a API a um banco de dados SQL remoto. [Video Tutorial](https://www.youtube.com/watch?v=Jbs15qy4TYk&feature=youtu.be)

# Setup

## Instalando uma IDE
Para instalar o pacote .NET versão 5.0, é necessário ter uma IDE compatível, como Visual Studio ou Visual Code. 
Utilizaremos o [Visual Studio Community 2019 16.8](https://visualstudio.microsoft.com/downloads/?utm_medium=microsoft&utm_source=docs.microsoft.com&utm_campaign=inline+link&utm_content=download+vs2019) com os pacotes adicionais de ASP.NET Web Development. A mesma ferramenta possui versões para Linux e macOS. Clique [aqui](https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-web-api?view=aspnetcore-5.0&tabs=visual-studio-mac) para mais detalhes sobre como instalar os pré-requisitos nestes sistemas operacionais ou para utilizar outra IDE como Visual Code. 

O programa instalador do Visual Studio disponibiliza vários módulos que podem ser adicionados ao pacote padrão da IDE. Destes, utilizaremos 3:

![](https://github.com/ES2-UFPI/QuizMania/blob/main/Wiki/Images/modulos_VS.png)

O módulo Azure não será necessário nessa primeira parte do tutorial, mas será utilizado para conexão com um banco de dados SQL remoto em etapas futuras.

## .NET 5.0 SDK
Precisaremos, também, instalar a versão 5.0 da SDK .NET e do ASP.NET Core Runtime, ambos disponíveis [aqui](https://dotnet.microsoft.com/download/dotnet/5.0), para todos os sistemas operacionais suportados.

Em máquinas Windows, para rodar um servidor localmente, é necessário verificar se o Serviço de Informação da Internet está habilitado no menu "Recursos do Windows" (Windows 10):

![](https://github.com/ES2-UFPI/QuizMania/blob/main/Wiki/Images/ativar-iis.png)

Veja [aqui](https://teckangaroo.com/enable-iis-windows-10/) mais detalhes sobre como ativar o IIS no Windows 10.

## Postman
Para testar a nossa API enviando requisições HTTP, utilizaremos a ferramenta Postman. Qualquer outra ferramenta de envio de requisições poderá ser usada, sem ser necessária nenhuma alteração no projeto em si.

Versões para todos os sistemas operacionais suportados podem ser baixadas [aqui](https://www.postman.com/downloads/). O mesmo link também dá acesso à versão Web da ferramenta, sem ser necessária nenhuma instalação. Para criar um request a partir do Workspace na versão Web, por exemplo, basta clicar em "Create a Request" na barra lateral direita:

![](https://github.com/ES2-UFPI/QuizMania/blob/main/Wiki/Images/postman-create-request.png)

# Criando uma API Web
Agora que temos as ferramentas básicas instaladas, podemos criar um novo projeto Web com modelo de dados e então testar as funcionalidades da nossa API REST.

## Criando um template Web
No Visual Studio, podemos criar um novo projeto através do menu **Arquivo > Novo > Projeto**. 
Selecione o modelo **Aplicativo Web ASP.NET Core**, e nomeie um novo projeto.
Crie uma nova aplicação **API Web do ASP.NET Core**, não é necessário configurar um modelo de autenticação nesta primeira etapa:

![](https://github.com/ES2-UFPI/QuizMania/blob/main/Wiki/Images/web-new-application.png)

O template criado traz um exemplo de banco de dados de previsão do tempo.

Para testar, precisamos apenas Executar a solução. Após aceitar os certificados (na primeira execução) o servidor IIS Express será inicializado e uma aba do navegador será aberta com a interface do [Swagger](https://docs.microsoft.com/en-us/aspnet/core/tutorials/web-api-help-pages-using-swagger?view=aspnetcore-5.0), uma ferramenta para gerar documentação e descrever REST APIs.

## Adicionando um Model
Para testar as funcionalidades básicas de uma API REST, criaremos um exemplo de integração com um bando da dados de notas de alunos.

Inicialmente, devemos atualizar a URL da nossa API no aquivo `Properties/launchSettings.json`, substituindo a `launchURL` por alguma da nossa escolha. Neste exemplo, utilizaremos a URL `api/Notas`.

Para adicionar um novo modelo de dados, criaremos uma nova classe `Nota` em uma nova pasta `Models` no projeto (o arquivo pode ser criado em outro diretório, mas esta é uma convensão utilizada), contendo um identificador único, o nome do aluno e o valor da nota:
```cs
namespace Notas.Models
{
    public class Nota
    {
        public long Id { get; set; }
        public string Nome { get; set; }
        public float NotaValue { get; set; }
    }
}
```
 

## In-Memory Database
Nesta primeira etapa de desenvolvimento da API, utilizaremos um módulo do Entity Framework Core (parte do ASP.NET Core) que permite a criação de uma banco de dados em memória, não persistido. Isso nos permitirá facilmente testar as funcionalidades da API sem precisar realizar a conexão a um banco de dados remoto.

Para instalar o módulo no Visual Studio 2019, basta ir no menu **Ferramentas > Gerenciador de Pacotes do NuGet > Gerenciar Pacotes do NuGet para a Solução**, pesquisar por _Microsoft.EntityFrameworkCore.InMemory_ e instalar a versão 5.0 na solução do projeto:

![](https://github.com/ES2-UFPI/QuizMania/blob/main/Wiki/Images/entityframework-inmemory.png)

## Registrando um DB Context
O DB Context é responsável por coordenar as funcionalidades do _Entity Framework Core_ com o modelo especificado. Para criar um novo contexto, devemos criar uma classe que herda de `Microsoft.EntityFrameworkCore.DbContext`. Na pasta _Models_, vamos criar um novo arquivo para receber o nosso `NotaContext`, que possui um construtor padrão e um `DbSet`do modelo em questão:
```cs
using Microsoft.EntityFrameworkCore;

namespace Notas.Models
{
    public class NotaContext : DbContext
    {
        public NotaContext(DbContextOptions<NotaContext> options) : base(options)
        {

        }

        public DbSet<Nota> Notas { get; set; }
    }
}
```

Em seguida, precisamos registrar o DB Context criado. Em ASP.NET Core, serviços como esse devem ser registrados através de _Dependency Injection_ no container que provê os serviços para módulos controladores (próximo tópico). 

No arquivo `Startup.cs`, adicionamos os novos namespaces:
```cs
using Microsoft.EntityFrameworkCore;
using Notas.Models;
```

E em seguida registramos o DB Context, especificando o uso da database In-Memory:
```cs
public void ConfigureServices(IServiceCollection services)
{
    services.AddDbContext<NotaContext>(opt => opt.UseInMemoryDatabase("NotasDB"));
    services.AddControllers();
}
```

## Adicionando um Controller com Scaffolding
Scaffolding é uma funcionalidade para geração de código a partir de um determinado formato pré-definido. Podemos utilizar esta ferramenta provida pelo Entity Framework Core para criar um controlador da API REST com ações básicas. Para isso, adicionamos um novo item na pasta `Controllers` (criada pelo template Web), no menu **Adicionar > Novo Item com scaffold > Controlador API com ações, usando o Entity Framework** e preenchemos com as informações do modelo criado:

![](https://github.com/ES2-UFPI/QuizMania/blob/main/Wiki/Images/controller-scaffolding.png)

O código gerado provê ações básicas de uma API REST, além da criação de Tasks em threads:
```cs
// GET: api/Notas
[HttpGet]
public async Task<ActionResult<IEnumerable<Nota>>> GetNotas()
{
    return await _context.Notas.ToListAsync();
}
```

## Testando a API
Com a nossa API criada, podemos agora executar novamente o servidor e testá-la com o Postman.
Ao executar, uma nova aba do navegador será aberta, mostrando uma DB vazia (em memória). Podemos então copiar a URL para o Postman e testar algumas funcionalidades enviando, por exemplo, uma mensagem POST com o corpo de uma nova entrada na DB:

![](https://github.com/ES2-UFPI/QuizMania/blob/main/Wiki/Images/postman-test-post.png)

A resposta recebida deverá conter o código 201 e uma cópia do item inserido, agora com identificador.
Atualizando a página do navegador, podemos agora observar o novo item na DB:

![](https://github.com/ES2-UFPI/QuizMania/blob/main/Wiki/Images/browser-db.png)

# Conexão com Banco de Dados

Com todas as ferramentas em mãos é hora de testar uma persistência em um banco de dados. Para tal foi utilizado o banco de dados SQL da Azure que é hospedado na nuvem, sua criação não exige instalação, apenas a criação de uma conta. Mais detalhes estão disponíveis [aqui](https://docs.microsoft.com/pt-br/azure/azure-sql/database/single-database-create-quickstart?tabs=azure-portal).

A maneira de se criar e fazer uso de uma conexão com esse banco de dados através de uma API é especificada nesse [vídeo](https://www.youtube.com/watch?v=Jbs15qy4TYk&feature=youtu.be), esse exemplo segue o modelo dos exemplos anteriores e difere apenas na persistência e uso da ferramenta [Visual Code Studio](https://code.visualstudio.com), sendo que a última diferença é completamente opcional pois tudo que é realizado nela pode ser facilmente realizado através do Visual Studio.

## Recursos utilizados
Como ilustrado no vídeo, o layout de uma connection string é o seguinte:

```json
"CommanderConnectionAzure": "Server=dbservermain.database.windows.net;
                             Database=BD; User ID=log; Password=pass;
                             Trusted_Connection=False; Encrypt=True;" 
```

Os comandos necessários e que foram vistos durante o vídeo são detalhados a seguir:

- Para a instalação da Entity Framework que permite a manipulação do banco de dados: 
 
  `dotnet add package Microsoft.EntityFrameworkCore`

- Para a instalação da migração automática: 
 
  `dotnet tool install --global dotnet-ef`

- Para que a migração seja realizada: 

  `dotnet ef migrations add InitialMigration`
 
  `dotnet ef database update`

- Pacotes referentes ao banco de dados da Azure:
 
  `dotnet add package Microsoft.NET.Sdk.Functions`
 
  `dotnet add package Microsoft.Azure.Functions.Extensions`