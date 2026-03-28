# Monitora EDOO (introdução à C++)

**Obs:** Os códigos “esqueleto” são fornecidos como guia para a estrutura esperada da solução. Eles foram incluídos para direcionar a implementação, já que as questões poderiam ser resolvidas sem o uso de ponteiros ou referências. Utilize-os como base, mas sinta-se livre para modificá-los conforme necessário.

## 1. Soma Acumulada

**Contexto** <br>
Você precisa atualizar um valor acumulado sem usar retorno de função.

**O Problema** <br>
Implemente a função:

``` cpp
void acumular(int& total, int valor);
```

A função deve somar `valor` ao `total`, modificando diretamente a variável original.

**Input** <br>
A primeira linha contém um inteiro n, a quantidade de _test cases_. Cada uma das próximas n linhas contém um inteiro `valor`.

**Output** <br>
Após cada inserção, imprima o valor atualizado de `total`.

**Sample Input** <br>
5 <br>
10 <br>
-3 <br>
7 <br>
0 <br>
2 <br>

**Sample Output** <br>
10 <br>
7 <br>
14 <br>
14 <br>
16 <br>

**Código base** <br>
_(apenas uma direção de como a questão foi pensada; não se prenda a ela e altere o quanto quiser)_

``` cpp
#include <iostream>

void acumular(int& total, int valor);

int main(void)
{
    int n;
    int total = 0;
    int valor;

    // implemente

    for (int i = 0; i < n; i++)
    {
        // implemente

        std::cout << total << '\n';
    }

    return 0;
}
```

## 2. Relógio

**Contexto** <br>
Você precisa criar uma função que adicione exatamente 1 segundo a um horário dado. A função **não deve retornar valor**, devendo atualizar diretamente as variáveis recebidas.

**O Problema** <br>
Implemente a função:

``` cpp
void proximoSegundo(int& h, int& m, int& s);
```

A função deve lidar corretamente com:

- virada de segundos (59 -> 00),
- virada de minutos,
- virada de horas,
- virada de dia (23 59 59 -> 00 00 00).

**Input**  <br>
A primeira linha contém um inteiro n, a quantidade de _test cases_. Cada _test case_ contém 3 inteiros H, M, S que representam horas, minutos e segundos, respectivamente.

**Output**  <br>
Para cada _test case_, uma linha contendo o horário atualizado no formato H, M, S separados por espaço.

**Sample Input** <br>
4 <br>
23 59 59 <br>
10 30 20 <br>
12 59 59 <br>
00 31 59 <br>

**Sample Output** <br>
00 00 00 <br>
10 30 21 <br>
13 00 00 <br>
00 32 00 <br>

**Código base** <br>
_(apenas uma direção de como a questão foi pensada; não se prenda a ela e altere o quanto quiser)_

``` cpp
#include <iostream>

void proximoSegundo(int& h, int& m, int& s);

int main(void)
{
    int n;
    int h, m, s;

    // implemente
    
    for (int i = 0; i < n; i++)
    {
        // implemente

        std::cout
        << h << " "
        << m << " "
        << s << '\n';
    }

    return 0;
}

```

## 3. Ordem

**Contexto** <br>
Três inteiros precisam ser ordenados, mas você só pode manipulá-los através de ponteiros.

**O Problema** <br>
Implemente a função:

``` cpp
void ordenar(int* pa, int* pb, int* pc);
```

A função recebe ponteiros para três inteiros e deve reorganizar os valores diretamente nas variáveis originais, de modo que:

- `A` contenha o menor valor,
- `B` o valor intermediário,
- `C` o maior valor.

**Input** <br>
A primeira linha contém um inteiro n, a quantidade de _test cases_. Cada _test case_ contém 3 inteiros A, B, C que representam os valores de A, B e C, respectivamente.

**Output** <br>
Para cada _test case_, uma linha contendo os 3 inteiros A, B, C com os valores trocados, ordenados entre si e separados por espaço.

**Sample Input** <br>
6 <br>
1 12 30 <br>
30 32 31 <br>
25 -10 30 <br>
-3 -50 -32 <br>
-2 3 -10 <br>
89 12 3 <br>

**Sample Output** <br>
1 12 30 <br>
30 31 32 <br>
-10 25 30 <br>
-50 -32 -3 <br>
-10 -2 3 <br>
3 12 89 <br>

**Código base** <br>
_(apenas uma direção de como a questão foi pensada; não se prenda a ela e altere o quanto quiser)_

``` cpp
#include <iostream>

void ordenar(int* pa, int* pb, int* pc);

int main(void)
{
    int n;
    int a, b, c;

    // implemente

    for (int i = 0; i < n; i++)
    {
        // implemente

        std::cout
        << a << " "
        << b << " "
        << c << '\n';
    }

    return 0;
}

```

**Dica** <br>
Crie uma função auxiliar `swap(int* x, int* y)` que troque os valores apontados pelos ponteiros.