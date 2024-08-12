# Elementos de Exibição
Os elementos/_tag_ de exibição são responsáveis por exibir conteúdo para o usuário, em sua grande maioria textos.

## Sumário
- [P](#P)
- [H1-H6](#H1-H6)
- [HR](#HR)
- [SPAN](#SPAN)
- [DIV](#DIV)
- [Listas](#Listas)
  - [Lista Não Ordenada](#Lista-Não-Ordenada)
  - [Item de Lista](#Item-de-Lista)
  - [Lista Ordenada](#Lista-Ordenada)
  - [Lista de Definição](#Lista-de-Definição)
  - [Termo de Definição](#Termo-de-Definição)
  - [Descrição de Definição](#Descrição-de-Definição)
- [Link](#Link)
  - [Conceito de Link](#Conceito-de-Link)
  - [Tipos de Links](#Tipos-de-Links)
  - [Importância dos Links](#Importância-dos-Links)


## P
O elemento **P** é responsável por colocar o conteúdo, dentro das _tags_ de abertura e fechamento, em um parágrafo no documento **HTML**. Esse parágrafo pode conter quantas linhas, caracteres e palavras que forem necessárias. Também podendo existir quantos blocos de _tag_ **p** forem necessárias no documento **HTML**.
- Exemplo 1:
```html
<!DOCTYPE html>
<html lang="pt-br">
  <head>
    <title>Minha página web</title>
    <meta charset="utf-8">
  </head>
  <body>
    <p>Essa é minha primeira página web</p>
  </body>
</html>
```
- Exemplo 2:
```html
<!DOCTYPE html>
<html lang="pt-br">
  <head>
    <title>Minha página web</title>
    <meta charset="utf-8">
  </head>
  <body>
    <p>Essa é minha primeira página web</p>
    <p>Ela foi feita utilizando HTML 5</p>
  </body>
</html>
```
[:arrow_up: Voltar ao início](#sumário)

## H1-H6
O elemento **H** é responsável pela criação de títulos no conteúdo **HTML**. A _tag_ **H** necessita de um número após, esse número identifica o nível do título, podendo ir do 1 ao 6, sendo o primeiro o mais alto e o segundo o mais baixo. De forma geral o número identifica o tamanho que o título será exibido para o usuário. O conteúdo deve estar entre as _tags_ de abertura e fechamento.
```html
<!DOCTYPE html>
<html lang="pt-br">
  <head>
    <title>Minha página web</title>
    <meta charset="utf-8">
  </head>
  <body>
    <h1>Página Web</h1>
    <p>Essa é minha primeira página web</p>
  </body>
</html>
```
[:arrow_up: Voltar ao início](#sumário)

## HR
O elemento **HR** destina-se a criar uma linha horizontal no navegador, usado especialmente como separação de conteúdo no documento **HTML**. A _tag_ **hr** é uma _tag_ simples, não necessitando de fechamento.
```html
<!DOCTYPE html>
<html lang="pt-br">
  <head>
    <title>Minha página web</title>
    <meta charset="utf-8">
  </head>
  <body>
    <p>Essa é minha primeira página web</p>
    <hr>
    <p>Ela foi feita utilizando HTML 5</p>
  </body>
</html>
```
[:arrow_up: Voltar ao início](#sumário)

## SPAN
O elemento **SPAN** é um elemento do tipo _inline_, destinado a criar um container geral para outros elementos, ou sejá, não tem uma destinação específica. A _tag_ **span** não é renderizada no navegador do usuário, parecendo não estar presente. A _tag_ **span** é utilizada em níveis mais avançados, principalmente para formação, podendo aplica formatação apenas ao conteúdo que estiver dentro dela. É um elemento **HTML** que necessita de abertura e fechamento e seu conteúdo fica entre as duas _tags_.
```html
<!DOCTYPE html>
<html lang="pt-br">
  <head>
    <title>Minha página web</title>
    <meta charset="utf-8">
  </head>
  <body>
    <p>Essa é minha <span>primeira</span> página web</p>
    <hr>
    <p>Ela foi feita utilizando HTML 5</p>
  </body>
</html>
```
[:arrow_up: Voltar ao início](#sumário)

## DIV
O elemento **DIV** também um elemento que cria um container geral, podendo receber outros elementos **HTML** dentro dele. Não tem aspecto visual na renderização, mas é muito utilizado em níveis avançado como elemento de separação e formatação de seções da página web. A _tag_ **div** contém abertura e fechamento, podendo deceber outros elementos **HTML** entre as _tags_.
```html
<!DOCTYPE html>
<html lang="pt-br">
  <head>
    <title>Minha página web</title>
    <meta charset="utf-8">
  </head>
  <body>
    <div>
      <h2>Sub seção da página</h2>
      <p>Essa é minha <span>primeira</span> página web</p>
    </div>
    <hr>
    <div>
      <h3>Outra seção na página</h3>
      <p>Ela foi feita utilizando HTML 5</p>
    </div>
  </body>
</html>
```
[:arrow_up: Voltar ao início](#sumário)

## Listas
As listas são uma maneira comum de organizar informações em uma página web. No **HTML**, existem três tipos principais de listas: listas não ordenadas, listas ordenadas e listas de definição. Cada uma dessas listas utiliza diferentes _tags_ para estruturar seu conteúdo.

### Lista Não Ordenada
A _tag_ ```<ul>``` é usada para criar uma lista não ordenada, onde os itens da lista são apresentados com marcadores (geralmente pontos). Essa _tag_ necessita de uma abertura e um fechamento e entre as _tags_ incluí-se os itens da lista.

### Item de Lista
A _tag_ ```<li>``` é usada para definir um item dentro de uma lista (```<ul>```, ```<ol>``` ou ```<menu>```). Cada item da lista é representado por uma _tag_ ```<li>```.

**Exemplo**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Item de Lista</title>
</head>
<body>
    <ul> -> lista não ordenada
        <li>Item 1</li> -> item da lista
        <li>Item 2</li> -> item da lista
        <li>Item 3</li> -> item da lista
    </ul>
</body>
</html>
```
[:arrow_up: Voltar ao início](#sumário)

### Lista Ordenada
A _tag_ ```<ol>``` é usada para criar uma lista ordenada, onde os itens são apresentados com números ou letras sequenciais. Essa _tag_ necessita de uma abertura e um fechamento e entre as _tags_ incluí-se os itens da lista.

***Exemplo:***

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Lista Ordenada</title>
</head>
<body>
    <ol>
        <li>Primeiro item</li>
        <li>Segundo item</li>
        <li>Terceiro item</li>
    </ol>
</body>
</html>
```
[:arrow_up: Voltar ao início](#sumário)

### Lista de Definição
A _tag_ ```<dl>``` é usada para criar uma lista de definição. Essa lista é composta por pares de termos e descrições. Essa _tag_ necessita de uma abertura e um fechamento e entre as _tags_ incluí-se os itens da lista.

### Termo de Definição
A _tag_ ```<dt>``` é usada para definir um termo em uma lista de definição. É usada dentro da _tag_ ```<dl>```.

### Descrição de Definição
A _tag_ ```<dd>``` é usada para fornecer a descrição ou definição de um termo em uma lista de definição. É usada junto com ```<dt>``` dentro da _tag_ ```<dl>```.

***Exemplo:***

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Descrição de Definição</title>
</head>
<body>
    <dl>
        <dt>HTML</dt>
        <dd>Hypertext Markup Language</dd>
        <dt>CSS</dt>
        <dd>Cascading Style Sheets</dd>
    </dl>
</body>
</html>
```
[:arrow_up: Voltar ao início](#sumário)

## Link
Um _link_, no contexto da web, é um elemento clicável que permite ao usuário navegar de uma página para outra, acessar recursos, ou realizar uma ação específica. Ele é geralmente implementado utilizando a tag ```<a>``` (de "anchor" ou âncora) no HTML, que cria uma referência de hipertexto. 

### Conceito de Link
- **Navegação:** A função principal de um link é conectar páginas da web, permitindo a navegação entre elas. Isso é fundamental para a estrutura da internet, que é basicamente uma rede de documentos interligados.
- **Ação:** Além de redirecionar o usuário para outra página, um link também pode desencadear outras ações, como o download de um arquivo, o envio de um e-mail, ou o redirecionamento para uma seção específica da mesma página.

### Tipos de Links
1. **Link Interno:** Aponta para uma página ou recurso dentro do mesmo domínio.
   - **Uso:** Navegação entre páginas do mesmo site.
2. **Link Externo:** Aponta para uma página ou recurso em um domínio diferente.
   - **Uso:** Navegação para um site externo ou recurso fora do domínio atual.
3. **Link de Âncora:** Aponta para uma seção específica dentro da mesma página, utilizando um identificador (id).
   - **Uso:** Facilitando a navegação em páginas longas.
4. **Link para E-mail:** Abre o cliente de e-mail do usuário para enviar um e-mail para o endereço especificado.
   - **Uso:** Facilitar o contato direto via e-mail.
5. **Link para Download:** Aponta para um arquivo que o usuário pode baixar.
   - **Uso:** Disponibilizar arquivos para download.
6. **Link com Atributo target:** Define onde o link será aberto.
   - **Uso:** Controlar o comportamento do navegador ao abrir o link.

### Importância dos Links
- **Estrutura da Web:** Links são a base da navegação na web, conectando páginas e recursos de forma estruturada.
- **SEO (Search Engine Optimization):** Links ajudam motores de busca a indexar e avaliar a relevância das páginas, influenciando o posicionamento nos resultados de busca.
- **Acessibilidade:** Links bem descritos ajudam usuários com deficiência visual ou outros problemas de acessibilidade a navegar de forma eficiente usando leitores de tela ou outros dispositivos assistivos.

[:arrow_up: Voltar ao início](#sumário)