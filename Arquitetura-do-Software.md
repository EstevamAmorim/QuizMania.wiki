# Visão Geral
![](https://github.com/ES2-UFPI/QuizMania/blob/main/Wiki/Images/visao_geral.png)

Será utilizada uma arquitetura em camadas, sendo elas:
#### Camada do Cliente
Responsável pela interação do cliente com o sistema. Ela possui um módulo principal que é aplicação mobile, desenvolvida com React Native e Expo. Além disso, esse módulo possui dois submódulos: Interação e Conexão com a API Rest.
#### Camada Lógica
Essa camada é responsável pela implementação das regras de negócio do sistema. Ela é composta por um módulo principal: A API Rest. Esse módulo é composto por três submódulos: Controlador, Modelo e Acesso de Dados.
#### Camada de Dados
É a camada responsável por realizar a persistência de dados do sistema. Ela é composta por um módulo: O Banco de Dados SQL.

***


# Detalhamento dos Módulos
![](https://github.com/ES2-UFPI/QuizMania/blob/main/Wiki/Images/modulos-detalhamento.png)

## Aplicação Mobile
Este é um módulo da camada lógica responsável por permitir a interação do usuário com o sistema para cada interação, realizar uma ou mais requisições para a camada lógica. Esse módulo possui os seguintes submódulos:

### Interação
Submódulo responsável por permitir a envio de dados por parte do usuário para o servidor e exibir ao usuário dados enviados pelo servidor, bem como realizar a persistência e a captura de dados num armazenamento de dados local. 

### Conexão com a API Rest
Submódulo responsável por receber e enviar requisições para o servidor através de uma conexão HTTP/HTTPS. Os dados enviados para o servidor são obtidos através do submódulo de Interação e os dados recebidos do servidor são enviados também para o submódulo de Interação, para que ele possa exibi-los ao cliente.

## API Rest
Este é um módulo da camada lógica responsável por receber requisições HTTP da aplicação cliente, analisá-las e coordenar requisições e alterações à camada de dados persistida em um banco de dados SQL. O módulo será executado em uma aplicação em nuvem, como mostra em o Diagrama de Implantação (próximo tópico). Os principais sub-módulos incluem:

### Modelo
Determina quais dados definem um determinado objeto (por exemplo, o Personagem do Usuário) a ser persistido no banco de dados. Utiliza-se de um subconjunto de dados, chamado _Data Transfer Object_ (DTO), o qual contém as informações expostas para a aplicação cliente.

Ainda, o Modelo também guia o DB Context (mais detalhes no [tutorial](https://github.com/ES2-UFPI/QuizMania/wiki/Web-API-com-ASP.NET-Core)) sobre quais os tipos de dados persistidos no banco de dados, além de serializar as informações a serem devolvidas na resposta HTTP.

### Controle
O sub-módulo de controle é reponsável por disponibilizar uma API Rest na Web com métodos de consulta, criação, alteração e remoção de objetos camada de dados. É o sub-módulo de controle que aciona o DB Context para enviar e receber _queries_ ao banco de dados.

### DB Context
Este sub-módulo detém a conexão para com camada de persistência de dados. Através do seu conhecimento sobre o modelo de dados ao qual provê suas funcionalidades, é capaz de ler e escrever em entradas do banco de dados.

## Banco de Dados
A aplicação utilizará um banco de dados SQL hospedado na nuvem (Microsoft Azure), como mostra o Diagrama de Implantação.
Este módulo possui baixa complexidade, apenas fornecendo um serviço de persistência de dados a serem utilizados (lidos e escritos) pela camada lógica rodando da API Rest.


***
# Padrões de Projetos utilizados

## Facade
É uma classe que fornece uma interface simples para um subsistema complexo que contém muitas partes que se movem. Uma fachada pode fornecer funcionalidades limitadas em comparação com trabalhar com os subsistemas diretamente. Contudo, ela inclui apenas aquelas funcionalidades que o cliente se importa. A ideia de implementação desse padrão, é garantir que ao implementar funcionalidades mais complexas, não haja uma dependência forte.
## Singleton  
O Padrão Singleton tem como definição garantir que uma classe tenha apenas uma instância de si mesma e que forneça um ponto global de acesso a ela. Ou seja, uma classe gerencia a própria instância dela além de evitar que qualquer outra classe crie uma instância dela. Para criar a instancia tem-se que passar pela classe obrigatoriamente, nenhuma outra classe pode instanciar ela. O Padrão Singleton também oferece um ponto global de acesso a sua instância. A própria classe sempre vai oferecer a própria instância dela e caso não tenha ainda uma instância, então ela mesma cria e retorna essa nova instância criada. Ele será utilizado para evitar que várias instâncias do submódulo de Conexão com a API Rest sejam criadas, haja vista que, criada uma instância, não há problemas em compartilhar essa instância em vários locais diferentes da Interface.

***

# Diagrama de Implantação

![](https://github.com/ES2-UFPI/QuizMania/blob/main/Wiki/Images/diagrama-implantacao.png)