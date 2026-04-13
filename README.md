# Prolog
## aula 13 (13/04/2026)
***Prolog*** é uma linguagem de programação baseada no `paradigma lógico`, a execução de um programa em ***Prolog*** ocorre por meio de consultas (queries), nas quais o interpretador utiliza um mecanismo de inferência para determinar se determinada afirmação é verdadeira com base nas informações fornecidas.
## Perguntas

### Qual a diferença prática entre um fato e uma regra em Prolog? Quando eu usaria cada um?
Em Prolog, fatos expressam verdades diretas e incondicionais são declarações sobre o que existe ou é verdadeiro no domínio do problema, sem depender de nenhuma outra condição. Regras, por outro lado, expressam verdades condicionais: algo é verdade se outra coisa também for verdade. Na prática, são usados fatos para montar a "base de dados" do programa as informações que o sistema conhece de antemão. Usamos regras para expressar o raciocínio sobre essa base, deduzindo novas informações a partir do que já foi declarado. Por exemplo: declarar que ```estudante(alice)```. é um fato Alice é estudante. Já ```aprovado(X) :- estudante(X), nota(X, N), N >= 5```. é uma regra X está aprovado se for estudante e tiver nota maior ou igual a 5. A distinção se relaciona com a diferença entre dados e lógica: fatos são os dados, regras são a lógica aplicada sobre eles.

### Como se dá o loop de reptição em ***Prolog***?
Prolog não possui estruturas de repetição explícitas como for ou while (como em C) nem combinadores como map e foldl como primeiro recurso (como em Haskell). A repetição em Prolog acontece de duas formas principais. A primeira é a recursão de predicados: define-se um caso base e um caso recursivo, de forma análoga ao Haskell. O predicado chama a si mesmo até atingir a condição de parada. A segunda é o backtracking forçado com fail: ao forçar uma falha depois de processar uma solução, o Prolog retrocede e busca a próxima, percorrendo assim todas as possibilidades como se fosse um loop. Essa abordagem não tem equivalente direto em C ou Haskell e é característica do paradigma lógico. O que muda em relação aos outros paradigmas é que em Prolog não se controla como a repetição ocorre, declara-se o que deve ser verdade em cada passo, e o mecanismo de inferência cuida da execução.


### Variáveis em ***Prolog*** podem mudar de valor depois de instanciadas? Como isso se compara à imutabilidade do Haskell e à mutabilidade do C?
Não, uma vez que uma variável em Prolog é instanciada com um valor, ela não pode receber outro dentro do mesmo caminho de execução. Tentar unificar uma variável já instanciada com um valor diferente não gera erro, mas causa uma falha de unificação, e o Prolog tenta outro caminho via backtracking. Comparando com os outros paradigmas: em C, uma variável é uma região de memória que pode ser sobrescrita livremente ```x = 5``` seguido de ```x = 10``` é válido. Em Haskell, valores são imutáveis por princípio não existe reatribuição. Em Prolog, a variável se comporta mais como uma incógnita matemática: ao ser instanciada, ela "se torna" aquele valor, e qualquer tentativa de contradição resulta em falha. O aspecto único de Prolog é o backtracking: embora uma variável não possa mudar de valor dentro de um caminho, o mecanismo de busca pode desfazer instanciações ao explorar caminhos alternativos. É como se o Prolog usasse lápis ele escreve um valor, testa, e apaga para tentar outro se necessário. Isso não existe em C nem em Haskell.


---
## Prática: Árvore genealógica de deuses gregos
A prática se deu ao executar no interpretador swipl o código de regras e fatos (Árvore Genealógica Deuses Gregos¹), esse foi um trabalho que consistia na criação de um banco de regras que estruturam a árvore genealógica de alguns dos principais deuses e criaturas da mitologia grega. Foram secionadas alguns dos exercícios propostos para exemplificar a execução do Prolog.

### Exemplos:
1. Atena é a deusa do que?
2. Atena é filha de quem?
3. Quais são os deuses primordiais?
4. Zeus é um deus do Olimpo?

### Regras que geram as consultas:
```

god(atena, sabedoria).

parent(metis, atena).
parent(zeus, atena).

primordialis(caos).
primordialis(gaia).
primordialis(tartaro).
.
.
.

olimpois(zeus).

```
![](/Animation.gif)

## Referências
1. [link do repositório Árvores Genealógicas com Prolog: https://github.com/elc117/t2-2022a-eduardo_gilson](https://github.com/elc117/t2-2022a-eduardo_gilson)
2. [Documentação do interpretador SWI Prolog (2.1 Getting started quickly)](https://www.swi-prolog.org/pldoc/man?section=quickstart)
3. [página Wikipédia Prolog (Syntax and semantics)](https://en.wikipedia.org/wiki/Prolog )
4. [livro Introdução à linguagem PROLOG (1. Elementos Básicos), Silvio Lago](https://www.ime.usp.br/~slago/slago-prolog.pdf)
