# Introdução
Expo é uma framework e uma plataforma para aplicações React Native. É um conjunto de ferramentas e serviços criados em torno de plataformas React Native e nativas que ajudam você a desenvolver, construir, implantar e iterar rapidamente em aplicativos iOS, Android e web a partir da mesma base de código JavaScript / TypeScript.

Os tutoriais deste módulo estão divididos em 3 partes: 
1) **Setup**: instalação do framework e ferramentas adicionais; [Vídeo Tutorial aqui](https://youtu.be/mywurxy-Eqs)
2) **Criando um app**: como partir de um template criar um app; [Vídeo Tutorial aqui](https://youtu.be/mywurxy-Eqs?t=299)
3) **Iniciando o servidor Expo, testando no dispositivo móvel e persistindo dados localmente**: como ver em tempo real o código que está sendo desenvolvido na plataforma mobile; [Vídeo Tutorial aqui](https://youtu.be/xQ13uabSQlc)
4) **Realizando requisições para uma API Rest**: como realizar acessos a endpoint de uma API Rest através do aplicativo [Vídeo Tutorial aqui](https://youtu.be/FarE9Eavp8Q)

# Setup
Para iniciar a configuração, devemos instalar a versão mais atual do NodeJS na nossa máquina. Abaixo temos os passos para realizar essa instalação de acordo com seu sistema operacional.

## Windows
1) Acesse o site do [NodeJS](https://nodejs.org/)
2) Faça o download da versão LTS(mais estável)
3) Instale na sua máquina
4) Pronto. Node e NPM estão instalados na sua máquina
## Linux
1) Execute os seguintes comandos:

`sudo apt-get update`

`sudo apt-get install nodejs`

2) Aguarde a instalação
3) Pronto. Node e NPM estão instalados na sua máquina

## Verificando a instalação do Node
Para sabermos se a instalação foi feita com sucesso, digite o seguinte comando no seu terminal e veja se o retorno é a versão do node que você instalou

`node -v`


## Instalando o Expo
1) Para realizar a instalação é bem simples: Basta abrir seu terminal e digitar o seguinte comando:

`npm install -g expo-cli`

2) Aguarde o download e a instalação do Expo.
3) Após concluída a instalação, digite o seguinte comando para verificar se a instalação do Expo foi feita com sucesso:

`expo whoami`

O resultado esperado é que apareça uma mensagem dizendo que você não está logado com sua conta do Expo.



# Criando um app e persistindo dados localmente
## Criando nosso primeiro projeto
1) Para criar um novo projeto, digite o seguinte comando no seu terminal:

`expo init nome_do_projeto`

2) Selecione o template que você irá utilizar (Recomendamos o blank)
3) Aguarde o download e a instalação das dependências do projeto
4) Concluída a etapa 3, se tudo ocorrer bem, digite o seguinte comando:

`cd nome_do_projeto`

5) Pronto. Você já está na pasta raiz do seu projeto.
 
# Iniciando o servidor Expo e teste no dispositivo móvel
1) Dentro da pasta do seu projeto, digite o seguinte comando:

`expo start`

2) Feito isso, na página que será aberta no navegador, selecione uma das 3 opções de conexão:
* Tunnel: Faz uma conexão entre o servidor Expo e o dispositivo móvel através da internet
* Lan: Faz uma conexão entre o servidor Expo e o dispositivo móvel através de uma rede local
* Local: Faz uma conexão entre o servidor Expo e o dispositivo móvel através de uma conexão USB

3) Faça o download do aplicativo Expo na [App Store](https://apps.apple.com/br/app/expo-client/id982107779) ou na [Google Play Store](https://play.google.com/store/apps/details?id=host.exp.exponent&hl=pt_BR&gl=US)

4) Abra o aplicativo e clique em 'Scan QRCode'
5) Escaneie o QRCode que estará aparecendo no seu navegador
6) Aguarde enquanto o Expo faz o build e o download do seu código JavaScript
7) Pronto. Nesse momento qualquer mudança feita no seu código, será refletida de forma quase instantânea no seu dispositivo

## Persistindo dados localmente
1) Instale a dependência 'react-native-async-storage' através do seguinte comando:

`expo install @react-native-async-storage/async-storage`

2) Realize a importação do AsyncStorage no seu código através da seguinte forma:

```javascript
import AsyncStorage from '@react-native-async-storage/async-storage';
```
3) O AsyncStorage, armazena dados tomando como base a ideia 'chave': valor(Esse valor deve ser uma String). Então sempre que formos adicionar, remover ou obter algum dado armazenado localmente, devemos passar essa chave como parâmetro. Veja os exemplos a seguir:

* Adicionando um novo valor
```javascript
...
await AsyncStorage.setItem("chave", valor);
...
```
No trecho de código acima, se a chave informada não existir no armazenamento local, ele irá criá-la e associará o valor passado a ela. Caso já exista ele sobrescreverá o valor dessa chave com o novo valor.

* Obtendo um valor
```javascript
...
const result = await AsyncStorage.getItem("chave");
...
```
No trecho de código acima, result receberá o valor associado a chave, se houver, mas caso contrário, ele receberá null.

* Removendo um valor
```javascript
...
await AsyncStorage.removeItem("chave");
...
```
No trecho de código acima, se houver uma chave chamada "chave", ela será removida, bem como o seu valor. Mas caso não exista, nada será feito.

# Realizando requisições para uma API Rest
Nessa parte do tutorial, iremos utilizar o 'axios' para fazermos nossas requisições HTTP. Ele consegue realizar todos os tipos de requisição que o HTTP suporta. Usaremos para exemplificar a API do GitHub. Para usar o axios, siga os passos abaixo: 

1) Instale a dependência 'axios' através do seguinte comando:

`expo install axios`

2) Realize a importação do axios no seu código através da seguinte forma:

```javascript
import axios from 'axios';
```
3) Crie uma baseURL para evitar sempre digitar a URL completa da sua API da seguinte forma:

```javascript
const api = axios.create({
  baseURL: "https://api.github.com",
});
```
4) Realizando requisições do tipo GET:

```javascript
...
try {
   const response = await api.get('users')
   return response
}catch (error) {
   alert(error)
}
...
```

5) Realizando requisições do tipo POST:

```javascript
...
try {
   const body = {image, title, content }
   const response = await api.post("posts", body);
   return response
}catch (error) {
   alert(error)
}
...
```

5) Realizando requisições do tipo DELETE:

```javascript
...
try {
   const response = await api.delete('files', { id });;
   return response
}catch (error) {
   alert(error)
}
...
```
6) Realizando requisições do tipo PUT:

```javascript
...
try {
   const response = await api.put(`person/${person.id}`, { name: "carlos" });
   return response
}catch (error) {
   alert(error)
}
...
```
