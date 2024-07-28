# Folha de Estilo em Cascata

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

## Referência de CSS
No site da Fundação Mozilla podemos ter acesso a todos as propriedades que podem ser utilizadas para estilização dos elementos **HTML**.

[Acesso as Referências do CSS](https://developer.mozilla.org/pt-BR/docs/Web/CSS/Reference)