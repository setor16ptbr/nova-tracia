# Fire Emblem: Thracia 776 — Nova Trácia (PT-BR)

![Nova Trácia](docs/banner.jpg)

Por **Epion** e **Setor16**.

**Nova Trácia** continua a tradução PT-BR **beta 5.1** da Famitino (Jadan, Chatterine Snuggles, Tsumi, Johannmikes,
Miacis). Corrige bugs conhecidos da beta, revisa o roteiro inteiro contra o japonês e traduz os gráficos que ainda estavam em
inglês.

Traz também recursos de qualidade de vida dos jogos mais novos da série, sem mudar a dificuldade: modo automático, fim
de turno automático, avisos de arma quebrando e quebrada, condições escondidas na tela de objetivo, zona de perigo com
cajados e ligada ao mover, aviso de fuga e a balada de Yied. Eles já vêm ativos, e o fim de turno automático pode ser
desligado nas Opções. Os detalhes estão no [`LEIAME.txt`](LEIAME.txt), e as mudanças de cada versão no
[`CHANGELOG.md`](CHANGELOG.md).

> **Uma versão só.** Até a v1.1.4 havia duas: a Nova Trácia e a Nova Trácia+. A partir da v1.2, a Nova Trácia+ é a Nova
> Trácia, e só ela recebe atualizações. Os saves das duas continuam valendo.

## Como jogar
1. Baixe o patch `.bps` da versão mais nova em [**Releases**](../../releases/latest).
2. Arranje a ROM japonesa original, sem header: *Fire Emblem - Thracia 776 (Japan)*, 4 MB, CRC32 `FC519952`.
   Este repositório não distribui ROMs.
3. Aplique o patch com um aplicador de BPS (Flips, Floating IPS, Rom Patcher JS).
4. Jogue no Snes9x ou no OpenEmu. A ROM final tem 6 MB (ExLoROM). O Mesen 2 não abre essa ROM, e emuladores antigos
   podem não abrir.

A tela-título mostra só os dois primeiros números da versão (v1.2): as versões de correção, como uma 1.2.1, não
mudam a tela.

Os saves da beta 5.1, da Nova Trácia e da antiga Nova Trácia+ continuam funcionando.

## Por que um fork
A Nova Trácia parte da tradução da Famitino, e todo o crédito da tradução original é deles. Pegamos o texto da beta
5.1 e o conferimos, mensagem por mensagem, contra o roteiro original em japonês. A beta veio do patch em inglês, que
em vários pontos acrescenta ou muda falas. Quando o japonês diz outra coisa, ficamos com o japonês,
menos em algumas piadas de aldeões, mantidas de propósito.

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
  - o código do mod, as ferramentas e os testes automatizados no Snes9x.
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
- Nova Trácia: Epion e Setor16.
