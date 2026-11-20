# Fire Emblem: Thracia 776 — PT-BR (fork)

Fork da tradução PT-BR **beta 5.1** da SnesTiny (Jadan, Chatterine Snuggles, Tsumi, Johannmikes, Miacis), que por sua vez se apoia no patch em inglês.
O objetivo é corrigir bugs e traduzir o que ainda está em inglês.

## Build
Requisitos: ROM japonesa original com CRC32 `FC519952` (4 MB, sem header) em `rom/base.sfc`, o patch original em `rom/fe5 PT-BR beta 5.1.bps` e Python 3 com Pillow e NumPy (`.venv`).

```
./build.sh
```
Gera `out/fe5_ptbr_fork.sfc` e `out/fe5_ptbr_fork.bps` (para aplicar sobre a ROM japonesa).

## Estrutura
- `text/`: textos editáveis (ex.: `intro_p1.txt`, páginas 1-2 da introdução).
- `font/intro_font.txt`: fonte da introdução em texto (um glifo por bloco, editável à mão).
- `tools/`: compressão FE5 (`fe5lz.py`), BPS, disassembler 65816, renderização de tiles e scripts Lua para o Mesen.
- `docs/NOTAS.md`: engenharia reversa e endereços.

## Progresso
- [x] Intro, páginas 1-2, em português
- [ ] Restante da intro (cenas seguintes), "13 years later...", "press start"
- [ ] Nome do "Manual de Sol" e tabela de ordenação de itens sobrescrita
- [ ] Sprites que somem na preparação, caixas de descrição, cajado Silêncio
