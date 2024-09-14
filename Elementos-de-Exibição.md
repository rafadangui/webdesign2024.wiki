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
  - [Tag `<a>` no HTML](#Tag-a-no-HTML)
    - [Estrutura Básica](#Estrutura-Básica)
    - [Tipos de Links com `<a>`](#Tipos-de-Links-com-a)
    - [Usabilidade e Acessibilidade](#Usabilidade-e-Acessibilidade)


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

### Tag `<a>` no HTML

A tag `<a>` (abreviação de "anchor" ou âncora) é utilizada para criar links em uma página **HTML**. Ela é essencial para a navegação na web, pois permite que o usuário clique em um texto, imagem ou outro elemento e seja redirecionado para outra página, uma seção da mesma página, ou até mesmo um recurso externo.

#### Estrutura Básica

A estrutura básica de um link usando a tag `<a>` é:

```html
<a href="URL">Texto do Link</a>
```
- **href**: O atributo href (Hypertext Reference) define o destino do link. Pode ser uma URL absoluta (completa) ou relativa (relativa ao caminho da página atual).
- **Texto do Link**: O conteúdo entre as _tags_ `<a>` e `</a>` é o texto que será exibido e clicável pelo usuário.
Atributos da Tag <a>
href: Define o endereço de destino. Se não for especificado, o link não será clicável.

***Exemplo:***

```html
<a href="https://www.exemplo.com">Visitar Exemplo.com</a>
```
1. **target:** Especifica onde o link será aberto. Os valores comuns incluem:
  - "_blank": Abre o link em uma nova aba ou janela.
  - "_self": Abre o link na mesma janela ou aba (padrão).
  - "_parent": Abre o link no contexto do pai (em um frame).
  - "_top": Abre o link na janela principal, ignorando frames.

**Exemplo:**

```html
<a href="https://www.exemplo.com" target="_blank">Abrir em Nova Aba</a>
```
2. **title:** Fornece um texto de dica que aparece quando o usuário passa o mouse sobre o link.

***Exemplo:***

```html
<a href="https://www.exemplo.com" title="Visite Exemplo.com">Exemplo.com</a>
```

3. **rel:** Define a relação entre a página atual e a página vinculada. Pode ser útil para SEO e segurança.
  - "nofollow": Indica aos motores de busca para não seguirem o link.
  - "noopener" e "noreferrer": Melhoram a segurança ao abrir links em novas abas ou janelas.

***Exemplo:***

```html
<a href="https://www.exemplo.com" target="_blank" rel="noopener noreferrer">Visitar Exemplo</a>
```

4. **download:** Permite que o link seja utilizado para baixar um arquivo, em vez de abrir a URL especificada.

***Exemplo:***

```html
<a href="arquivo.pdf" download>Baixar PDF</a>
```
5. **hreflang:** Especifica o idioma do destino do link. Isso é útil em sites multilíngues.

**Exemplo:**

```html
<a href="https://es.exemplo.com" hreflang="es">Versão em Espanhol</a>
```

6. **type:** Define o tipo de conteúdo que será carregado (usado principalmente para downloads).

**Exemplo:**

```html
<a href="documento.pdf" type="application/pdf">Baixar Documento PDF</a>
```

#### Tipos de Links com `<a>`
1. Link para Outra Página:

```html
<a href="https://www.google.com">Ir para o Google</a>
```

2. Link Interno (Para uma Seção da Mesma Página):

```html
<a href="#sobre">Ir para a Seção Sobre</a>
<h2 id="sobre">Sobre Nós</h2>
<p>Descrição sobre a empresa...</p>
```

3. Link para Enviar E-mail:

```html
<a href="mailto:email@exemplo.com">Enviar E-mail</a>
```
4. Link para Download de Arquivo:

```html
<a href="relatorio.pdf" download>Baixar Relatório</a>
```

#### Usabilidade e Acessibilidade
Texto Descritivo: É importante que o texto entre as _tags_ `<a>` e `</a>` seja descritivo. Evitar textos genéricos como "Clique aqui". Isso ajuda tanto na usabilidade quanto na acessibilidade para pessoas que usam leitores de tela.

**Exemplo Ruim:**

```html
<a href="sobre.html">Clique aqui</a>
```
[:arrow_up: Voltar ao início](#sumário)

## IMG

A tag `<img>` é utilizada para incorporar imagens em uma página HTML. Ao contrário de outras _tags_ **HTML**, a `<img>` é auto-fechada, ou seja, não tem uma tag de fechamento.

### Estrutura Básica

A estrutura básica da tag `<img>` é:

```html
<img src="caminho/da/imagem.jpg" alt="Descrição da imagem">
```
- **src:** O atributo src (source) é obrigatório e define o caminho do arquivo de imagem. Pode ser um caminho relativo ou absoluto.
- **alt:** O atributo alt (alternative text) é altamente recomendado e oferece uma descrição da imagem, usada por leitores de tela e exibida quando a imagem não pode ser carregada.

### Atributos Comuns
1. **src:** Define a URL ou caminho do arquivo de imagem.

**Exemplo:**

```html
<img src="imagem.jpg" alt="Descrição da Imagem">
```

2. **alt:** Texto alternativo que descreve a imagem.

**Exemplo:**

```html
<img src="foto.jpg" alt="Uma bela paisagem">
```

3. **width e height:** Definem a largura e a altura da imagem, em pixels ou porcentagem.

**Exemplo:**

```html
<img src="imagem.jpg" alt="Descrição" width="500" height="300">
```

4. **title:** Adiciona um texto de dica (tooltip) que aparece quando o usuário passa o mouse sobre a imagem.

**Exemplo:**

```html
<img src="imagem.jpg" alt="Descrição" title="Título da Imagem">
```

5. loading: Define o comportamento de carregamento da imagem.
  - "lazy": Carrega a imagem somente quando estiver visível na página.
  - "eager": Carrega a imagem imediatamente.

**Exemplo:**

```html
<img src="imagem.jpg" alt="Descrição" loading="lazy">
```

6. **srcset:** Define múltiplas fontes de imagem para diferentes resoluções de tela.

**Exemplo:**

```html
<img src="imagem-baixa.jpg" alt="Descrição" 
     srcset="imagem-media.jpg 600w, imagem-alta.jpg 1200w"
     sizes="(max-width: 600px) 480px, 800px">
usemap: Associa a imagem a um mapa de imagem interativo (imagem clicável).

Exemplo:

html
Copy code
<img src="mapa.jpg" alt="Mapa" usemap="#imagem-mapa">

<map name="imagem-mapa">
    <area shape="rect" coords="34,44,270,350" alt="Área" href="link.html">
</map>
Exemplos de Uso
Imagem Simples:

html
Copy code
<img src="foto.jpg" alt="Foto de Paisagem">
Imagem com Dimensões Especificadas:

html
Copy code
<img src="foto.jpg" alt="Paisagem" width="600" height="400">
Imagem Responsiva com srcset:

html
Copy code
<img src="imagem-pequena.jpg" alt="Descrição"
     srcset="imagem-media.jpg 800w, imagem-grande.jpg 1200w"
     sizes="(max-width: 600px) 480px, 800px">
Imagem com Carregamento Preguiçoso:

html
Copy code
<img src="imagem.jpg" alt="Imagem Preguiçosa" loading="lazy">
Imagem Mapa:

html
Copy code
<img src="mapa.jpg" alt="Mapa Interativo" usemap="#mapa-exemplo">

<map name="mapa-exemplo">
    <area shape="rect" coords="34,44,270,350" alt="Seção" href="secao.html">
</map>
Considerações Importantes
Acessibilidade: Sempre use o atributo alt para descrever a imagem para pessoas com deficiência visual e para o caso de falha no carregamento da imagem.
Performance: Utilize o atributo loading="lazy" e o srcset para carregar imagens de forma otimizada e melhorar o desempenho da página.
Dimensões: Definir width e height ajuda a evitar o "layout shift", onde a página se reorganiza enquanto as imagens estão sendo carregadas.

