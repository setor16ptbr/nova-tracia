# Fire Emblem: Thracia 776 — Nova Trácia (PT-BR)

**Nova Trácia** é um fork da tradução PT-BR **beta 5.1** da SnesTiny (Jadan, Chatterine Snuggles, Tsumi, Johannmikes,
Miacis), que por sua vez se apoia no patch em inglês. Corrige os bugs da beta, revisa o roteiro contra o japonês e
traduz os gráficos que estavam em inglês. Versão atual: ver `VERSION`; mudanças em `CHANGELOG.md`.

Planos: depois da tradução "vanilla" (fiel ao jogo original), uma versão mod com melhorias, em separado.

## Build
Requisitos: ROM japonesa original com CRC32 `FC519952` (4 MB, sem header) em `rom/base.sfc`, o patch original em `rom/fe5 PT-BR beta 5.1.bps` e Python 3 com Pillow e NumPy (`.venv`).

```
./build.sh
```
Gera `out/fe5_ptbr_fork.sfc` e `out/fe5_ptbr_fork.bps` (para aplicar sobre a ROM japonesa), a ROM de teste
`out/fe5_ptbr_fork_teste.sfc` (exército sem dano, só para beta test) e o pacote de lançamento em
`release/nova_tracia_vX.Y/` (patch, LEIAME.txt e CHANGELOG.md) com o zip ao lado.

## Estrutura
- `text/`: textos editáveis (`intro_p1.txt`, `intro_p2.txt`, `13anos.txt`).
- `font/intro_font.txt`: fonte da introdução em texto (um glifo por bloco, editável à mão).
- `tools/`: compressão FE5 (`fe5lz.py`), BPS, disassembler 65816, renderização de tiles e scripts Lua para o Mesen.
- `docs/NOTAS.md`: engenharia reversa e endereços.

## Progresso
- [x] Intro, páginas 1-2, em português
- [x] Restante da intro (cenas seguintes), "13 years later...", "press start"
- [x] Nomes dos manuais 164-167 (Milagre, Anular, Sol, Luna) e tabela de ordenação de itens restaurada
- [x] Sprites que somem na preparação (e provavelmente a troca impossível)
- [x] Caixas de descrição no depósito e na troca
- [x] Cajado Silêncio (gráfico do cajado na animação completa)
- [x] Rótulo "Inventário" na tela de troca
- [x] Gráficos em inglês: PV, ESQ, VA, ATQ/CRI, plaquinhas da ficha, nomes de status
- [x] v1.0 (ver `CHANGELOG.md`)
