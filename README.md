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
- `text/`: textos editáveis (`intro_p1.txt`, `intro_p2.txt`, `13anos.txt`).
- `font/intro_font.txt`: fonte da introdução em texto (um glifo por bloco, editável à mão).
- `tools/`: compressão FE5 (`fe5lz.py`), BPS, disassembler 65816, renderização de tiles e scripts Lua para o Mesen.
- `docs/NOTAS.md`: engenharia reversa e endereços.

## Progresso
- [x] Intro, páginas 1-2, em português
- [ ] Restante da intro (cenas seguintes), "13 years later...", "press start"
- [x] Nomes dos manuais 164-167 (Milagre, Anular, Sol, Luna) e tabela de ordenação de itens restaurada
- [x] Sprites que somem na preparação (e provavelmente a troca impossível)
- [x] Caixas de descrição no depósito e na troca
- [x] Cajado Silêncio (gráfico do cajado na animação completa)
- [x] Rótulo "Inventário" na tela de troca
