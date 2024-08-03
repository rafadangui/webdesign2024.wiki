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
    - [Seletor de ID](#Seletor-de-ID)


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
Seleciona todos os elementos com uma classe específica. Utiliza-se um ponto (.) seguido do nome da classe. Para ser utilizado, este seletor, 