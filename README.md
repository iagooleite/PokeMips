# PokeMIPS

## Apresentação

**PokeMIPS** é um jogo de batalha por turnos no estilo Pokémon, feito em Assembly MIPS para o MARS, com gráficos no Bitmap Display e entrada pelo teclado (MMIO).

**Integrantes**
- Felipe Pereira Vergal Rostirola (185210)
- Iago da Silva Leite (185228)
- Luis Gustavo Cardoso (185627)
- Nicolas Zuchelli Recarte (187559)
- Rafael Damasceno Marques dos Santos (187561)

**Objetivo:** aplicar os conceitos de MIPS vistos na disciplina (procedimentos, pilha, vetores, laços, desvios e E/S mapeada em memória) em um jogo interativo.

**Funcionalidades**
- Modos Jogador vs Jogador e Jogador vs IA.
- 5 Pokémon para escolher: Pikachu, Eevee, Charmander, Squirtle e Bulbasaur.
- Cada jogador começa com 100 de HP e 15 de PP.
- 4 ações por turno:

| Opção | Ação | Efeito | Custo |
|---|---|---|---|
| 1 | Golpe 1 | 20 de dano | nenhum |
| 2 | Golpe 2 | 35 de dano | 1 PP |
| 3 | Defesa | bloqueia o golpe do adversário no turno | 1 PP |
| 4 | Item | recupera 30 HP (até 100) | 1 vez por batalha |

- Barras de HP, menus e mensagens na tela, com animação para cada golpe, defesa, cura e dano.
- Tela final com o vencedor ou empate. Qualquer tecla inicia outra partida.

## Como executar

- **Arquivo principal:** `src/pokemips_v3.mar`
- **Versão do MARS:** 4.6U

**Configuração**
1. Tools → Bitmap Display:
   - Unit Width e Unit Height: 4
   - Display Width e Display Height: 512
   - Base address: `0x10010000 (static data)`
2. Tools → Keyboard and Display MMIO Simulator

As duas janelas precisam ficar abertas durante a execução. Na versão 4.6U elas já se conectam ao programa ao serem abertas; em versões que mostram o botão **Connect to MIPS** (como a 4.5), é preciso clicar nele em cada ferramenta.

**Para iniciar:** abrir o arquivo no MARS, abrir as duas ferramentas, montar (F3) e executar (F5).

**Como jogar** (as teclas são digitadas na parte de baixo do Keyboard and Display MMIO Simulator)
1. Escolher o modo: `1` (Jogador vs Jogador) ou `2` (Jogador vs IA).
2. Escolher o Pokémon de `1` a `5`. Contra a IA, o Pokémon dela é sorteado.
3. Em cada turno, o J1 e depois o J2 (ou a IA) escolhem uma ação de `1` a `4`.
4. Defesa e item são aplicados primeiro, depois os golpes do J1 e do J2. A batalha acaba quando o HP de um dos dois (ou dos dois) chega a 0.

## Organização do código

### Principais procedimentos

| Procedimento | Função |
|---|---|
| `main` | Inicializa HP, PP e itens e chama as telas de modo e de escolha |
| `loop_batalha`, `coleta_de_inputs` | Laço dos turnos: desenha a arena, verifica fim de jogo e lê as ações |
| `vez_da_ia` | Sorteia a ação da IA (syscall 42) e sorteia de novo se ela for inválida |
| `fase_de_resolucao`, `processa_ataques`, `processa_ataques_j2` | Aplicam defesa, item e golpes |
| `le_opcao_mmio` | Lê uma tecla pelo MMIO e só aceita valores no intervalo `[$a0, $a1]` |
| `espera_qualquer_tecla`, `espera` | Espera uma tecla / pausa em ms (syscall 32) |
| `desenha_tela_modo`, `escolhe_pokemon_tela`, `desenha_menu_tela`, `mostra_log_tela`, `desenha_fim_tela` | Telas do jogo |
| `desenha_arena`, `desenha_info_box`, `desenha_barra_bitmap` | Arena, nomes e barras de HP |
| `limpa_tela_cor`, `pinta_fundo_arena`, `desenha_retangulo` | Desenho básico no framebuffer |
| `desenha_pokemon_1x`, `desenha_pokemon_2x` | Sprites |
| `desenha_char`, `desenha_texto`, `desenha_num` (e versões `2x`) | Texto e números |
| `anima_acao`, `anima_dano` | Animações dos golpes, defesa, cura e dano |

### Estruturas de dados

- `tela`: framebuffer de 128x128 words usado pelo Bitmap Display.
- `paleta`: 13 cores usadas nos sprites.
- `fonte`: fonte 3x5, com 5 bytes por caractere.
- `bmp_pikachu` a `bmp_bulbasaur`: sprites 16x16, com 1 byte por pixel (índice da paleta).
- `vet_nome`, `vet_bitmap`, `vet_golpe1`, `vet_golpe2`, `vet_defesa`, `vet_item`, `vet_anim1`, `vet_anim2`: vetores indexados pelo número do Pokémon.
- `j1_pp`, `j2_pp`, `modo_jogo`, `j1_especie`, `j2_especie`, `escolha_j1`, `escolha_j2`: estado do jogo na memória.
- Registradores: `$s0` = HP do J2, `$s1` = HP do J1, `$s4`/`$s5` = defesa do J1/J2, `$s6`/`$s7` = item disponível do J1/J2.

### Requisitos técnicos

| Requisito | Onde está |
|---|---|
| Procedimentos (`jal`/`jr`, argumentos em `$a0`–`$a3`, retorno em `$v0`) | Todos os procedimentos acima |
| Pilha (salvar `$ra` e `$s*`) | `le_opcao_mmio`, `escolhe_pokemon_tela`, `desenha_menu_tela`, `anima_acao`, entre outros |
| Vetores e acesso à memória | Vetores `vet_*`, `paleta`, `fonte`, sprites e `tela` |
| Laços | `loop_batalha`, `ept_loop`, `limpa_tela_cor`, `desenha_retangulo`, `desenha_pokemon_1x/2x` |
| Desvios condicionais | `coleta_de_inputs`, `fase_de_resolucao`, `processa_ataques`, `aa_despacho` |
| Teclado por MMIO (`0xFFFF0000`/`0xFFFF0004`) | `le_opcao_mmio`, `espera_qualquer_tecla` |
| Syscalls | 42 em `ia_escolhe_pokemon` e `vez_da_ia`; 32 em `espera` |
| Validação de entrada | `le_opcao_mmio`, `check_pp_*`, `check_item_*` |

**Linhas úteis:** 1961 linhas de instruções MIPS no `.text` (sem linhas em branco, rótulos sozinhos e diretivas).

## Testes

| Caso | Entradas / ações | Resultado esperado | Resultado observado |
|---|---|---|---|
| Normal | Modo `1`, J1 escolhe `1` (Pikachu), J2 escolhe `3` (Charmander). J1 usa `2` e J2 usa `1` | J2 fica com 65 de HP, J1 com 80 e o PP do J1 cai para 14 | HP J1 = 80, HP J2 = 65, PP J1 = 14, PP J2 = 15 |
| Entrada inválida | No menu de ação, digitar `7` e `a`. Depois, com HP cheio, digitar `4` | `7` e `a` são ignorados. O item não é usado e aparece "HP JA ESTA CHEIO!" | Teclas ignoradas, mensagem exibida, item não gasto. A escolha seguinte foi aceita |
| Situação limite | Modo `1`, os dois usam `2` por três turnos (HP 100 → 65 → 30 → 0) | Os dois HPs chegam a 0, sem ficar negativos, e aparece "EMPATE! AMBOS CAIRAM!" | HP J1 = 0, HP J2 = 0, PP de ambos = 12, tela de empate exibida |

## Vídeo

Demonstração (até 2 minutos): https://www.youtube.com/watch?v=5z9BZ_VZxwk

## Participação dos integrantes

O grupo se dividiu em duas equipes, e dentro de cada uma o trabalho foi dividido por igual.

| Integrante | Equipe | Contribuição |
|---|---|---|
| Iago da Silva Leite | Código | Desenvolvimento do programa em MIPS |
| Luis Gustavo Cardoso | Código | Desenvolvimento do programa em MIPS |
| Rafael Damasceno Marques dos Santos | Código | Desenvolvimento do programa em MIPS |
| Felipe Pereira Vergal Rostirola | Teórica e Qualidade | Testes e documentação: descrição dos procedimentos e definição e execução dos casos de teste |
| Nicolas Zuchelli Recarte | Teórica e Qualidade | README, instruções de execução, vídeo e validação do uso de IA |

A equipe de código cuidou do laço de turnos e dos desvios da batalha, do uso da pilha, dos vetores na `.data`, dos registradores de estado e da leitura do teclado com tratamento de entradas inválidas.

## Uso de IA e outras fontes

A lógica do jogo foi feita pelo grupo, com a IA como apoio. A parte gráfica, que é um extra do projeto, foi feita a partir da IA.

| Fonte | Uso | Verificação |
|---|---|---|
| Materiais da professora no Classroom: *MIPS Quick Reference*, *mips-ref* e *MIPS Code Examples: A Beginner's Guide to Assembly Programming* (UATeam, Medium) | Consulta de instruções, registradores, pilha e syscalls | Testando as instruções no MARS |
| IA: revisão e dúvidas | Tirar dúvidas sobre MIPS e MARS (MMIO, syscalls, pilha) e revisar trechos do código | Toda sugestão foi entendida antes de ser usada, comparada com os materiais de referência e testada no MARS |
| IA: parte gráfica | Rotinas de desenho, fonte, sprites, paleta, telas e animações | Partidas completas no MARS nos dois modos, conferindo cada tela e animação |
| IA: documentação | Apoio na escrita do README e na execução dos testes | Conferido com o código e com os resultados no MARS |

## Limitações conhecidas

- A IA escolhe as ações aleatoriamente, sem estratégia.
- Teclas inválidas são ignoradas sem aviso. Só há mensagem para falta de PP, item já usado e HP cheio.
- No modo Jogador vs Jogador, os dois jogadores usam o mesmo teclado.
- O jogo só funciona com o Bitmap Display e o Keyboard and Display MMIO Simulator abertos antes de executar.
