_Este projeto foi criado como parte do currículo da 42 por bcosta-b, osousa-d._

## Descrição

O cub3D é um visualizador de labirintos em primeira pessoa, escrito em C com a MiniLibX. Cada coluna da janela corresponde a um raio que percorre a grade com DDA até atingir uma parede. A distância determina a altura da parede na tela, e a face atingida determina a textura.

## Instruções

### Preparação no Linux (Debian/Ubuntu)

Abra o terminal e entre na raiz do projeto:

```sh
cd /caminho/para/cub3d
```

Antes de compilar, instale as ferramentas e as bibliotecas usadas pelo projeto:

```sh
sudo apt update
sudo apt install build-essential libx11-dev libxext-dev zlib1g-dev libbsd-dev git
```

Os pacotes `build-essential`, `libx11-dev`, `libxext-dev`, `zlib1g-dev` e `libbsd-dev` que foram informados no subject do projeto,
fornecem o compilador, o `make`, os headers do X11/Xext e a zlib necessários para
compilar o cub3D e a MiniLibX.

Confirme que os programas principais estão disponíveis:

```sh
cc --version
make --version
git --version
```

Depois, clone a MiniLibX Linux dentro da raiz do projeto:

```sh
git clone --depth 1 https://github.com/42Paris/minilibx-linux.git mlx_linux
```
(a biblioteca que a propria 42 fornece para desenvolvermos o projeto)

O diretório `mlx_linux/` precisa ficar na raiz do projeto e conter o arquivo
`mlx_linux/mlx.h`.

Confira a instalação da MiniLibX:

```sh
test -f mlx_linux/mlx.h && echo "MiniLibX pronta"
```

Se uma pasta incompleta chamada `mlx_linux` já existir, remova-a antes de repetir o clone:

```sh
rm -rf ./mlx_linux
git clone --depth 1 https://github.com/42Paris/minilibx-linux.git mlx_linux
```

Não execute `make` antes de confirmar que `mlx_linux/mlx.h` existe.

### Compilação e execução no Linux

Após instalar as dependências e confirmar o arquivo `mlx_linux/mlx.h`, execute na raiz do projeto:

```sh
make
./cub3D maps/test.cub
```

Se `make` informar que `mlx_linux/mlx.h` não existe, a MiniLibX não foi instalada corretamente ou o comando está sendo executado fora da raiz do projeto.

A execução requer uma sessão gráfica X11.

Use W e S para avançar e recuar, A e D para se deslocar lateralmente e as setas esquerda e direita para girar. Esc ou o botão de fechar encerra o programa.

O arquivo `.cub` define as texturas XPM das quatro faces com `NO`, `SO`, `WE` e `EA`, e as cores RGB do chão e do teto com `F` e `C`. Os caminhos relativos das texturas partem do diretório de execução. O mapa vem por último, fechado por paredes `1`, com espaços transitáveis `0` e exatamente um ponto de partida `N`, `S`, `E` ou `W`.

## Divisão do projeto

| Frente | Pasta | Responsabilidade |
| --- | --- | --- |
| Cena e validação | `src/scene/` | Ler o `.cub`, validar as diretivas e o mapa, definir a posição e a orientação iniciais e liberar os dados da cena. |
| Motor e interação | `src/engine/` | Controlar o jogador, renderizar paredes e texturas e gerenciar a janela. O código fica em `controls/`, `render/` e `platform/`, respectivamente. |

Cada pessoa pode assumir uma frente. O ponto de integração em `src/main.c` chama `parse_cub` para preencher o estado compartilhado definido em `includes/cub3d.h` e inicia o motor com a cena validada. A cena lê os caminhos das texturas, e o motor carrega os XPMs na MiniLibX.

## Recursos

- Lode Vandevenne, *Raycasting Tutorial*.
- John Amanatides e Andrew Woo, *A Fast Voxel Traversal Algorithm for Ray Tracing*.
- Manuais da MiniLibX em `mlx_linux/man/` e `mlx_mac/man/`.
- O Codex foi usado para completar a leitura e validação de cenas, integrar o mapa e as cores ao raycaster, revisar os controles e a liberação de recursos, ajustar o Makefile e verificar a compilação e o comportamento do programa.
