# Sudoku em C

Sudoku jogável no terminal, feito em C para a apresentação final de Introdução à Lógica de Programação.

## O que tem

- **3 níveis de dificuldade**: fácil, médio e difícil (o jogo esconde 10, 20 ou 30 números)
- 3 tabuleiros resolvidos, sorteados a cada partida
- Números iniciais **fixos**, que não podem ser alterados
- Confere cada jogada e avisa se o número está certo ou errado
- Funciona no Windows, no Linux e no macOS (limpa a tela e espera com o comando certo de cada sistema)

## Como jogar

Escolha a dificuldade e depois digite a **linha**, a **coluna** e o **número**, cada um seguido de Enter:

```
1
1
8
```

Isso coloca o 8 na linha 1, coluna 1. O jogo termina quando o tabuleiro estiver completo.

## Como rodar

Com o GCC instalado:

```bash
gcc Codigo_em_C -x c -o sudoku
./sudoku
```

Também roda no Code::Blocks, que foi a IDE usada no projeto.

## Como o código está organizado

- `dificuldadeSudoku()` apaga números do tabuleiro conforme o nível
- `marcaFix()` marca quais posições vieram preenchidas
- `podeInserir()` valida a jogada
- `ganhou()` verifica se o tabuleiro foi completado
- `imprimirSudoku()` desenha o tabuleiro no terminal

## O que eu melhoraria

O programa assume que o usuário sempre digita números. Uma próxima versão trataria entradas inválidas (letras, por exemplo) sem travar a leitura.
