# Site do Ateliê Tilinda

Esse é o site do ateliê da minha mãe, a Paula. Ela faz figurino e uniforme sob
medida para dança e ginástica, trabalha de portas fechadas e vai até a escola
tirar as medidas. O site antigo era um Canva, e a ideia aqui foi ter algo mais
bonito, mais rápido e que desse para atualizar sem depender de ninguém.

Está no ar em **https://atelietilinda.github.io**.

É um site estático, HTML, CSS e JavaScript puro. Sem build, sem dependência,
sem instalar nada. Para ver no computador é só abrir o `index.html` no
navegador.

São três páginas:

- `index.html`, a inicial, com as especialidades, seis fotos de vitrine, o
  texto sobre a Paula e os quatro passos do atendimento
- `portfolio.html`, a galeria inteira, com as 33 fotos
- `cuidados.html`, que repete em texto o que vai na etiqueta de lavagem

## Onde está cada coisa

```
index.html                  página inicial
portfolio.html              galeria completa
cuidados.html               como lavar e conservar o figurino
assets/
  css/style.css             todo o visual
  js/galeria.js             o arquivo que você edita para trocar as fotos
  js/main.js                menu, lightbox, animações
  img/
    logo-tilinda-rosa.png   logo do cabeçalho
    logo-tilinda-branco.png logo do rodapé
    ramo.png                ramo da marca, usado como detalhe
    favicon.png             ícone da aba
    og-image.png            imagem que aparece ao compartilhar no WhatsApp
    hero.jpg                foto grande do topo
    galeria/                as fotos do portfólio
    sobre/paula.jpg         retrato da Paula
```

Fiz de propósito assim: tudo que precisa mudar de um ano para o outro está em
**um arquivo só**, o `assets/js/galeria.js`.

## Trocando as fotos do portfólio

Isso aqui acontece mais ou menos uma vez por ano.

Primeiro, cubra o rosto das crianças. O selo redondo da marca, igual ao das
fotos que já estão lá, resolve bem e é o que evita problema com os pais.

Depois salve as fotos em `assets/img/galeria/`, em `.jpg`, com o lado maior em
torno de 1600 px, e com nome sem acento e sem espaço, tipo
`figurino-ballet-01.jpg`.

Por último, abra o `assets/js/galeria.js` no Bloco de Notas e acrescente uma
linha por foto:

```js
{ arquivo: "figurino-ballet-01.jpg", legenda: "Figurino de ballet, espetáculo de encerramento", colecao: "2026" },
```

Salve e atualize a página. Pronto.

A ordem da lista importa: a página inicial mostra só as **seis primeiras**,
numa grade de 3 por 2. Havendo mais que isso, aparece o botão *"Veja mais
trabalhos"*, que leva para o `portfolio.html`, e lá aparecem todas. Então
coloque na frente da lista o que você quer como vitrine.

Se quiser mudar quantas aparecem na inicial, o número está no `index.html`:

```html
<div class="galeria galeria-home" id="galeria" data-limite="6" data-vazios="6" ...>
```

Não precisa fazer conta para a grade fechar certinho. Se sobrar espaço na
última fileira, a última foto se estica sozinha para preencher, em vez de
ficar sozinha num cantinho. Isso vale para qualquer quantidade, nas duas
páginas, e foi justamente o que mais deu trabalho de acertar.

Enquanto a lista estiver vazia o site mostra seis quadros de "foto em breve",
que somem sozinhos quando a primeira foto de verdade entrar.

O campo `colecao` ainda não aparece na tela. Deixei ele preenchido desde já
para que, no futuro, dê para separar o portfólio em abas por ano ou por
espetáculo sem ter que recadastrar nada.

## As duas fotos grandes

São duas fotos que não estão na galeria: a do topo da página inicial e o
retrato da Paula na seção "Sobre o ateliê". As duas ficam melhor em retrato,
proporção 3:4. Os nomes dos arquivos estão no começo do `galeria.js`:

```js
window.TILINDA_FOTOS = {
  hero:  "hero.jpg",
  sobre: "paula.jpg"
};
```

A do topo hoje é uma cópia da `figurino-14.jpg`, aquele figurino laranja no
palco, e fica em `assets/img/`. A do "Sobre" é o retrato em preto e branco da
Paula e fica em `assets/img/sobre/`. Para trocar qualquer uma, salve a nova
imagem na mesma pasta e mude o nome aqui.

Se deixar um desses campos vazio (`""`), o site mostra uma moldura pontilhada
com o ramo da marca no lugar. Nada quebra e nenhum erro aparece.

## Preparar as fotos antes de subir

As 33 fotos atuais vieram da pasta `fotos/editadas para o site` e eu reduzi
todas para no máximo 1600 px no lado maior, com qualidade 82. Isso levou o
conjunto de **22 MB para 5 MB**, que é o que faz o site abrir rápido no
celular. É o passo mais chato e o que mais faz diferença.

Faça o mesmo com as fotos novas. Em qualquer editor, Paint, Fotos do Windows
ou Canva, redimensione para 1600 px antes de salvar na pasta. Evite jogar a
foto original da câmera direto lá dentro.

## Mudar os textos

Pode editar direto no HTML, com o Bloco de Notas ou qualquer editor de texto.
Só três cuidados:

1. Mexa só no que está entre as tags, nunca nas tags em si. Em
   `<h3>Figurinos de dança</h3>`, troque apenas `Figurinos de dança`.
2. Salve sempre em UTF-8, senão os acentos viram símbolo estranho. No Bloco de
   Notas é em *Arquivo, Salvar como, Codificação: UTF-8*.
3. Não apague `class="..."`, `id="..."` nem `data-...`. É o que dá o visual e
   faz o site funcionar.

Para achar cada trecho no `index.html`:

| Trecho | Procure por |
|---|---|
| Título e frase do topo | `<section class="hero"` |
| Os 4 cartões de especialidade | `<ul class="cards">` |
| Texto sobre a Paula | `<section class="sobre"` |
| Os 4 passos do atendimento | `<ol class="passos">` |
| Chamada final e contato | `<section class="contato"` |
| Rodapé | `<footer class="site-footer">` |

Se quebrar alguma coisa, Ctrl+Z resolve. E se não resolver, é só me chamar.

### Trocar o telefone

O número aparece em vários lugares, em duas formas diferentes. Use *Localizar
e substituir* nos arquivos HTML e troque as duas:

- `5548988545421`, nos links do WhatsApp
- `(48) 98854-5421`, no texto que aparece na tela

## A página de cuidados

O `cuidados.html` existe porque cada peça sai etiquetada com as instruções de
lavagem, e a etiqueta é pequena. A página diz a mesma coisa com espaço para
explicar.

Os três primeiros ícones, não lavar na máquina, lavar à mão e não passar a
ferro, eu redesenhei em SVG copiando os da etiqueta de verdade, então eles
mudam de tamanho sem perder nitidez. Os outros dois, secar na sombra e não
usar água sanitária, são os símbolos internacionais de conservação.

As cinco regras ficam numa grade de 3 em cima e 2 embaixo. Se acrescentar ou
tirar uma regra, me avise que eu reequilibro a grade.

## Publicar uma alteração

O site é publicado pelo GitHub Pages, a partir do repositório
`atelietilinda/atelietilinda.github.io`, branch `main`, pasta raiz.

Depois de salvar os arquivos, rode dentro da pasta do site:

```bash
git add -A && git commit -m "descreva a mudança" && git push
```

O GitHub leva um ou dois minutos para atualizar o site depois do envio.

Se você atualizar e não ver a mudança, é o navegador segurando os arquivos
antigos. **Ctrl + F5** força o recarregamento.

O `Tilinda.zip` fica fora do repositório, pelo `.gitignore`. Por ser um site
estático, se um dia quiser sair do GitHub, qualquer hospedagem simples serve.
No Netlify ou no Cloudflare Pages dá para arrastar a pasta inteira para o
painel e acabou.

## Dados usados no site

- WhatsApp: (48) 98854-5421, nos links como `https://wa.me/5548988545421`
- Instagram: [@atelietilinda](https://www.instagram.com/atelietilinda/)
- Cor da marca: `#BD548C`, tirada da arte original da etiqueta
- Fontes: Cormorant Garamond nos títulos e Jost no texto, via Google Fonts
- Regiões atendidas: Grande Florianópolis, Santo Amaro da Imperatriz, Garopaba
  e Imbituba
