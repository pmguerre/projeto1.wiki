# A sintaxe básica do Markdown

[Ir para a página extra](extra)

[Listas](#listas) | [Imagens](#imagens) | [Código](#bloco-de-código)

## Parágrafos

Acima está um cabeçalho de nivel 2.
fiz ENTER na linha acima...

para criar um paragrafo é uma linha em branco

## Listas

Existem listas ordenadas e listas não-ordenadas

### Listas Ordenadas

1. batatas
2. cebolas
   1. ola
   2. teste
3. ola
4. sal

### Listas não ordenadas

* Bases de Dados
* Matemática
* Estatística

+ STI
  + ADC
+ LESTI
+ LEEC

- ISE
- ESGHT
- ESEC

## Marcação "em linha"

_texto em itálico_ entre _ OU entre *asterisco* (*)

__texto em negrito__ entre dois __ OU dois **asteriscos**


texto ``monoespaçado`` (`print("ola mundo")`) entre UM ou DOIS acentos graves

texto ~~rasurado~~ entre dois tils ~~

## Ligações

Para criar um link é preciso indicar o texto que vai aparecer e o LINK de ligação, desta forma:
`[texto](link)`

* [UALG](https://www.ualg.pt)
* [Google search][google]


[google]: https://google.com

## Imagens

inserir uma imagem é através de um ponto de exclamação ! antes do link

![markdown](https://seekicon.com/free-icon-download/markdown_4.png)

## Bloco de código

```python
def soma(lista):
   s = sum(lista)
   return x
```

## Citações

> The Markdown Guide is a free and
> open-source reference guide that explains
> how to use Markdown, the simple and
> easy-to-use markup language you can use to
> format virtually any document.