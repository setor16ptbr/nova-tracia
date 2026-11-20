# Nova Trácia — histórico de versões

Fork da tradução PT-BR **beta 5.1** de Fire Emblem: Thracia 776 (SnesTiny). As mudanças abaixo são em relação a essa
beta.

## v1.0

### Correções de bugs
- **Sprites que sumiam na tela de preparação.** Depois de abrir qualquer opção de Itens (Lista, Trocar, Arsenal,
  Depósito), os bonecos das unidades sumiam da lista. A beta tinha movido uma variável do menu de itens para um endereço
  que o jogo já usava para os sprites da lista.
- **Troca de itens que às vezes ficava impossível na preparação.** Mesma causa do item anterior (provável; o bug não se
  repetiu nos testes).
- **Caixas de descrição de itens no Depósito e na Troca.** A moldura fechava antes do texto, e a descrição apagava a
  borda. As caixas agora comportam descrições de até quatro linhas.
- **Cajado Silêncio com animação completa.** A ponta do cajado se desfazia em pedaços. Um bloco de gráficos de armas
  tinha sido sobrescrito ao ser movido na beta; foi restaurado o original.
- **Títulos de capítulo no mapa.** Os capítulos 4, 19, 20, 21x, 23, 24 e o Final mostravam pedaços de outras falas
  (no capítulo 4, "vez?!") na caixa do título.
- **Manuais de habilidade 164-167** (Milagre, Anular, Sol, Luna) sem nome e tabela de ordenação de itens corrompida
  pelos nomes longos.

### Identidade
- **Nome e versão na tela-título**: "NOVA TRÁCIA v1.0", no estilo do rodapé, entre o letreiro e o "aperte start".

### Tradução
- **Introdução inteira em português**, inclusive "13 anos depois..." e "aperte start".
- **Revisão do roteiro contra o japonês original**, em três rodadas, com apoio do roteiro literal de FireLizard e do
  Project Exile. 471 mensagens corrigidas: falas inventadas pelo patch inglês voltaram ao sentido original,
  erros de português e de tratamento foram corrigidos. Critério: fiel ao japonês, com adaptações que ajudem quem joga.
- **Nomes:** Raydrik (grafia oficial), Duque de Munster; Tahra; Nanna como filha adotiva de Finn no prólogo.
- **Abertura do capítulo 2** reescrita conforme o japonês, combinando com os retratos que aparecem na cena.
- **Faixas de turno:** "Seu turno", "Turno inimigo" e "Turno aliado".
- **Gráficos traduzidos:**
  - janela de unidade no mapa: "HP" → "PV";
  - janela de terreno: "AVO" → "ESQ";
  - previsão de combate: "AS" → "VA";
  - janela de batalha: "ATL"/"CRT" → "ATQ"/"CRI";
  - tela de troca: "Inventory" → "Inventário";
  - ficha da unidade: "Combat Stats", "Skills", "Inventory", "Personal Data", "Weapon Levels" e "prisoner" →
    "Atributos", "Dons", "Itens", "Dados Pessoais", "Proficiência" e "Preso";
  - status no balão do mapa: "SLEEP", "STONE", "SILENCE", "POISON" e "BERSERK" → "SONO", "PEDRA", "SILÊNCIO",
    "VENENO" e "FÚRIA".
