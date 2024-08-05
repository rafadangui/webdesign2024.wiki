# Folha de Estilo em Cascata

## Sumário
- [Introdução](#Introdução)
- [Regra CSS](#Regra-CSS)
- [Referência de CSS](#Referência-de-CSS)
- [Ligando o HTML com o CSS](#Ligando-o-HTML-com-o-CSS)
- [Seletores simples no CSS](#Seletores-simples-no-CSS)
  - [Conceito de Seletores Simples](#Conceito-de-Seletores-Simples)
    - [Seletor de Elemento \(Tag\)](#Seletor-de-Elemento-(Tag))
    - [Seletor de classe](#Seletor-de-classe)
      - [Vantagens do Uso de Classes](#Vantagens-do-Uso-de-Classes)
      - [Combinação de Classes](#Combinação-de-Classes)
    - [Seletor de ID](#Seletor-de-ID)
      - [Vantagens do Uso de IDs](#Vantagens-do-Uso-de-IDs)
      - [Combinação com Outros Seletores](#Combinação-com-Outros-Seletores)


## Introdução
Mais conhecida como **CSS**, é utilizada como estilização ou seja, formatação dos elementos contidos em um documento **HTML**. O **HTML** foi criado para ser uma linguagem exclusivamente de marcação e estruturação de conteúdo, isso significa que, segundo seus idealizadores não cabe ao **HTML** fornecer informações ao navegador do usuário sobre a apresentação dos elementos, por exemplo: cores de letras, tamanhos, posicionamentos e todos os aspectos visuais. Cabe ao **CSS** essa função de apresentação de um documento.


## Regra CSS
Regra **CSS** (ou regra de estilo ou estilização) é a unidade básica de uma folha de estilo. Uma regra **CSS** é composta de duas partes: o _seletor_ e a _declaração_. A declaração compreende uma _propriedade_ e um _valor_. 

[[https://raw.githubusercontent.com/rafadangui/webdesign2024/main/sintaxe.png|alt=Sintaxe CSS]]

- **Seletor** - É o elemento ou elementos de marcação **HTML** nos quais a regra será aplicada.
- **Declaração** - Determina os parâmetros de estilização. Compreende a propriedade e o valor.
- **Propriedade** - Define qual será a característica do seletor a ser estilizada.
- **Valor** - É a quantificação ou a qualificação de estilização da propriedade.

***Exemplo:***
```CSS
p { -> Seletor
  color: blue; -> Propriedade: valor;
  font-size: 14px; -> Propriedade: valor;
}
``` 
O exemplo acima nos mostra o _seletor_ **p**, o qual faz referência a _tag_ **P** do **HTML**, irá ter sua cor alterada para azul e o tamanho da sua letra alterada para 14 pixels.

[:arrow_up: Voltar ao início](#sumário)

## Referência de CSS
No site da Fundação Mozilla podemos ter acesso a todos as propriedades que podem ser utilizadas para estilização dos elementos **HTML**.

[Acesso as Referências do CSS](https://developer.mozilla.org/pt-BR/docs/Web/CSS/Reference)

[:arrow_up: Voltar ao início](#sumário)

## Ligando o HTML com o CSS
Mesmo existindo a possibilidade de inserir o **CSS** no próprio documento **HTML**, o ideal é fazê-los em arquivos separados. Todo arquivos **CSS** tem como extensão, ou seja, tipo de arquivo o _.css_. Para linga-los utilizamos a _tag_ **HTML** de _cabeçalho_ **LINK**. Essa _tag_ tem como parâmetros o tipo de conteúdo do _link_ ```(rel="stylesheet")``` e o caminho até o arquivo ```(href="estilo.css")```.

index.html
```html
<!DOCTYPE html>
<html lang="pt-br">
  <head>
    <link rel="stylesheet" href="estilo.css">
    <title>Minha página web</title>
    <meta charset="utf-8">
  </head>
  <body>
    <p>Essa é minha primeira página web</p>
  </body>
</html>
```

estilo.css
```CSS
p {
  color: blue;
  font-size: 14px;
}
```

[:arrow_up: Voltar ao início](#sumário)

## Seletores Simples no CSS

### Conceito de Seletores Simples

Os seletores simples são a base da maioria das folhas de estilo CSS. Eles permitem que você selecione elementos HTML específicos para aplicar estilos. Os principais seletores simples são os de elemento (tag), classe e ID. 

[:arrow_up: Voltar ao início](#sumário)

#### Seletor de Elemento (Tag)

O seletor de elemento, também conhecido como seletor de tag, seleciona todos os elementos de um determinado tipo dentro de um documento HTML. Isso significa que, quando você aplica um estilo a um seletor de elemento, todos os elementos desse tipo receberão o estilo especificado. 

Por exemplo, se você usar o seletor `p`, todos os parágrafos (`<p>`) no documento serão estilizados conforme definido no CSS.

**Exemplo:**

```css
/* estilo.css */
p {
    color: blue;
    font-size: 18px;
}
```

[:arrow_up: Voltar ao início](#sumário)

#### Seletor de classe
O seletor de classe é usado para selecionar e aplicar estilos a todos os elementos HTML que possuem um determinado valor de atributo class. Ao contrário do seletor de elemento (tag), que se aplica a todos os elementos de um tipo específico, o seletor de classe permite uma maior flexibilidade ao estilizar elementos específicos, independentemente do seu tipo.

Para utilizar um seletor de classe, você deve preceder o nome da classe com um ponto (.) no CSS. No HTML, você atribui a classe aos elementos desejados usando o atributo class.

**Sintaxe**

1 - No CSS:

```css
.nome-da-classe {
    propriedade: valor;
}
```
2 - No HTML:

```html
<elemento class="nome-da-classe">Conteúdo</elemento>
```
[:arrow_up: Voltar ao início](#sumário)

**Exemplo:**

**Arquivo CSS (estilo.css):**
```css
.destaque {
    color: red;          
    font-size: 20px;     
}
```
**Arquivo HTML (index.html):**
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <link rel="stylesheet" href="estilo.css">
    <title>Seletores Simples no CSS</title>
</head>
<body>
    <p class="destaque">Este parágrafo é destacado.</p>
    <p>Este parágrafo não é destacado.</p>
    <div class="destaque">Este div é destacado.</div>
</body>
</html>

```
##### Vantagens do Uso de Classes
- **Reutilização:** Você pode aplicar a mesma classe a múltiplos elementos, permitindo a reutilização de estilos.
- **Especificidade:** Classes permitem aplicar estilos a elementos específicos sem afetar outros elementos do mesmo tipo.
- **Flexibilidade:** Classes podem ser usadas em combinação com outros seletores para criar estilos mais complexos.

##### Combinação de Classes
Você pode adicionar várias classes a um único elemento, separando os nomes das classes por um espaço. Isso permite combinar estilos de diferentes classes em um único elemento.

**Exemplo Arquivo (estilo.css):**
```css
.importante {
    font-weight: bold;
}

.destaque {
    background-color: yellow;
}
```
**Exemplo Arquivo (index.html):**
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <link rel="stylesheet" href="estilo.css">
    <title>Seletores Simples no CSS</title>
</head>
<body>
    <p class="importante destaque">Este parágrafo é importante e destacado.</p>
</body>
</html>

```
[:arrow_up: Voltar ao início](#sumário)

#### Seletor de ID
O seletor de ID é usado para selecionar e estilizar um único elemento que possui um identificador único (id). No HTML, o atributo id deve ser único dentro de uma página, o que significa que não deve haver dois elementos com o mesmo valor de id em um documento HTML.

Para utilizar um seletor de ID no CSS, você deve preceder o nome do ID com um símbolo de jogo da velha (#).

**Sintaxe**

1 - No CSS:

```css
#nome-do-id {
    propriedade: valor;
}
```

2 - No HTML:

```html
<elemento id="nome-do-id">Conteúdo</elemento>
```

**Exemplo:**

**Arquivo CSS (estilo.css):**

```css

#unico {
    color: green;        
    font-size: 22px;     
}
```

**Arquivo HTML (index.html):**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <link rel="stylesheet" href="estilo.css">
    <title>Seletores Simples no CSS</title>
</head>
<body>
    <p id="unico">Este parágrafo tem um ID único.</p>
</body>
</html>
```

##### Vantagens do Uso de IDs
- **Especificidade Alta:** O seletor de ID tem uma especificidade maior do que o seletor de classe ou de elemento, o que significa que os estilos definidos para um ID terão precedência sobre estilos de classes ou elementos quando aplicados ao mesmo elemento.
- **Unicidade:** Garantir que um ID seja único dentro de um documento HTML ajuda a evitar conflitos e a tornar a estrutura do documento mais clara e organizada.
- **Facilidade de Seleção:** IDs são frequentemente usados em JavaScript para selecionar e manipular elementos de forma rápida e eficiente.

##### Combinação com Outros Seletores
IDs podem ser combinados com outros seletores para criar regras de estilo ainda mais específicas.

**Exemplo:**

**Arquivo CSS (estilo.css):**
```css
/* Seleciona um parágrafo com o ID "unico" */
p#unico {
    color: green;
    font-size: 22px;
}

/* Seleciona um elemento dentro de um div com o ID "container" */
#container p {
    color: blue;
    font-size: 18px;
}
```

**Arquivo HTML (index.html):**

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Seletores Simples no CSS</title>
    <link rel="stylesheet" href="estilo.css">
</head>
<body>
    <div id="container">
        <p>Este parágrafo está dentro do container.</p>
    </div>
    <p id="unico">Este parágrafo tem um ID único.</p>
</body>
</html>
```
[:arrow_up: Voltar ao início](#sumário)