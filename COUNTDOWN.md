# Como ligar o relógio

A faixa e o preço antigo riscado já aparecem no site. O relógio está pronto, mas desligado.
Para ver como fica, abra http://localhost:5190/preview.html (precisa do Claude aberto).

Há dois jeitos de ligar. Use um de cada vez.

## Jeito 1: promoção igual para todo mundo (mais fácil)

Não precisa mexer no site.

1. No itch.io, abra **Sales** e crie uma promoção com o jogo.
2. Escolha a porcentagem de desconto, o começo e o fim.
3. Deixe **Coupon code** vazio e salve.

O site liga a faixa sozinho e conta até o fim da promoção. Quando ela acaba, tudo some sozinho.

## Jeito 2: 1 hora para cada pessoa (com cupom)

A hora conta da primeira visita de cada pessoa. Recarregar a página não reinicia.

**No itch.io**
1. Em **Sales**, crie uma promoção com o jogo e o desconto que quiser.
2. Em **Coupon code**, escreva um nome, por exemplo `primeira-hora`.
3. Coloque o fim bem longe, por exemplo daqui a 1 ano.
4. Salve e copie o link gerado, por exemplo `https://aerostudios.itch.io/primeira-hora`.
5. Confira se o preço do jogo é o preço normal, sem desconto. É ele que aparece riscado e volta quando a hora acaba.

**No site**
1. Abra `index.html` e procure por `const COUPON`.
2. Troque a linha por esta, com o seu link e o preço com desconto que o itch.io mostra (use ponto, não vírgula):

   `const COUPON = "https://aerostudios.itch.io/primeira-hora", COUPON_PRICE = 4.93;`

3. Salve e envie para o Git. Em alguns minutos aparece no site.

**Para desligar:** volte para `const COUPON = "", COUPON_PRICE = 4.95;`, envie para o Git e depois apague a promoção no itch.io.

## Testar de novo no seu navegador

A sua hora fica guardada no navegador. Para recomeçar, abra o site numa aba anônima.

## Não apareceu?

- O jogo precisa estar **Public** no itch.io.
- No jeito 2, o preço normal precisa ser maior que `COUPON_PRICE`.
- Se a sua 1 hora já passou, o relógio não volta. Teste numa aba anônima.
- Se há uma promoção sem cupom ativa, ela vale no lugar da 1 hora por pessoa.

## Preço riscado

Sem o relógio, o riscado é o preço antigo, na linha `const OLD_PRICE = 10;` do `index.html`. Use `0` para esconder.
Com o relógio ligado, o riscado passa a ser o preço normal que está no itch.io, porque é para ele que o preço volta.
