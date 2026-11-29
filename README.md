# Fire Emblem: Thracia 776 — Nova Trácia (PT-BR)

![Nova Trácia e Nova Trácia+](docs/banner.jpg)

Por **Epion** e **Setor16**.

**Nova Trácia** continua a tradução PT-BR **beta 5.1** da Famitino (Jadan, Chatterine Snuggles, Tsumi, Johannmikes,
Miacis). Corrige os bugs da beta, revisa o roteiro inteiro contra o japonês e traduz os gráficos que ainda estavam em
inglês.

| Versão | O que é |
|---|---|
| **Nova Trácia** (v1.1.1) | Tradução fiel ao japonês, sem mudanças no jogo. Versão em `VERSION`, mudanças em [`CHANGELOG.md`](CHANGELOG.md). |
| **Nova Trácia+** (v1.0) | A mesma tradução com recursos de qualidade de vida (modo automático, fim de turno automático, avisos de arma quebrando e quebrada, condições escondidas na tela de objetivo, zona de perigo com cajados e ligada ao mover, aviso de fuga, balada de Yied), sem mudar a dificuldade. Os recursos já vêm ativos; só o fim de turno automático tem chave nas Opções. Versão em `VERSION_MOD`, mudanças em [`mod/CHANGELOG.md`](mod/CHANGELOG.md). |

## Como jogar
1. Baixe o patch `.bps` da versão que quiser em **Releases**.
2. Arranje a ROM japonesa original, sem header: *Fire Emblem - Thracia 776 (Japan)*, 4 MB, CRC32 `FC519952`.
   Este repositório não distribui ROMs.
3. Aplique o patch com um aplicador de BPS (Flips, Floating IPS, Rom Patcher JS).
4. Jogue no Snes9x ou no OpenEmu. A ROM final tem 6 MB (ExLoROM). O Mesen 2 não abre essa ROM, e emuladores antigos
   podem não abrir.

A tela-título mostra só os dois primeiros números da versão (v1.1): as versões de correção, como a 1.1.1, não
mudam a tela.

Os saves da beta 5.1 funcionam nas duas versões, e um mesmo save abre na Nova Trácia e na Nova Trácia+.

## Por que um fork
A Nova Trácia parte da tradução da Famitino, e todo o crédito da tradução original é deles. Pegamos o texto da beta
5.1 e o conferimos, mensagem por mensagem, contra o roteiro original em japonês. A beta veio do patch em inglês, que
em vários pontos acrescenta ou muda falas. Quando o japonês diz outra coisa, ficamos com o japonês.

Por isso, muitas das nossas escolhas são diferentes das da equipe original. Elas não são correções de erros, e sim
outro critério: o purismo, que é a nossa assinatura. Ficamos fiéis ao original e só adaptamos quando isso ajuda quem
joga. Como é um caminho diferente do deles, ele fica num fork separado, e a tradução da Famitino continua sendo dela.

## Uso de inteligência artificial
A Nova Trácia foi feita com ajuda de IA, sob direção e revisão humana:

- **Claude (Anthropic), modelos Opus e Sonnet:**
  - revisão do roteiro contra o japonês, em lotes, com o texto japonês da ROM, o roteiro de FireLizard e o Project
    Exile lado a lado, e cada correção anotada com o original;
  - engenharia reversa e correção dos bugs da beta;
  - os gráficos traduzidos, montados a partir das letras originais;
  - o código do mod, as ferramentas deste repositório e os testes automatizados no Snes9x.
- **Revisão humana (Epion):** direção do projeto, o critério de tradução, as decisões de nomes, títulos e tratamento,
  e os testes jogando no emulador.

A revisão **não é total**: o jogo ainda não foi zerado com a Nova Trácia. Achou um erro?
[Abra uma issue](../../issues) dizendo onde foi e, se puder, com um print.

## Créditos
- Tradução original PT-BR (beta 5.1): Famitino — Jadan, Chatterine Snuggles, Tsumi, Johannmikes, Miacis.
- Lil' Manster, o patch em inglês em que a beta se baseia (Miacis, Zane Avernathy, Ultimage e equipe).
- Project Exile (Cirosan), usado como referência.
- Nomes de rotinas e variáveis: VoltEdge e a desmontagem FireEmblem5, de Zane Avernathy.
- Roteiro literal do japonês: FireLizard (GameFAQs).
- Nova Trácia e Nova Trácia+: Epion e Setor16.

## Build
Requisitos: macOS ou Linux com zsh, Python 3 com Pillow e NumPy em `.venv`, a ROM japonesa em `rom/base.sfc` e o
patch original da beta em `rom/fe5 PT-BR beta 5.1.bps`.

```
./build.sh
```

O build gera:
- `out/fe5_ptbr_fork.sfc` e `.bps`: a Nova Trácia;
- `out/nova_tracia_mod.sfc` e `.bps`: a Nova Trácia+;
- `out/fe5_ptbr_fork_teste.sfc`: uma ROM de teste em que o exército do jogador não leva dano;
- `release/`: os pacotes de lançamento (patch, LEIAME e changelog).

## Estrutura
- `review/`: revisões do roteiro em JSON (rodadas 2 a 6), aplicadas por `tools/apply_review.py`.
- `text/`, `font/`: textos e fonte da introdução.
- `mod/`: código 65816 do mod (`mod/asm/`), LEIAME e changelog.
- `tools/`: compressão FE5, BPS, montador e disassembler 65816, gráficos e testes no Snes9x (stable-retro).
- `docs/NOTAS.md` e `docs/MOD.md`: engenharia reversa, endereços e decisões.
