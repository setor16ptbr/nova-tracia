# Nova Trácia — histórico de versões

Fork da tradução PT-BR **beta 5.1** de Fire Emblem: Thracia 776 (SnesTiny). As mudanças abaixo são em relação a essa
beta.

## v1.1

### Tradução: revisão de coerência da história
Duas rodadas novas sobre o roteiro inteiro: uma leitura em ordem, como jogador, conferindo continuidade e consistência,
e uma passada só contra o japonês, procurando diferenças de sentido. 540 mensagens revisadas no total (eram 471).
Principais correções:
- **Olwen × Kempf**: a discussão estava invertida e com fatos inventados. Agora é Olwen quem chama Kempf de
  covarde por ter fugido em Dundrum, como no original.
- **Raydrik e a filha do Finn** (cap. 4): Raydrik mandava "os gladiadores cuidarem dela". No original ele diz que
  quer ver o que ela vai fazer.
- **Encontro com Seliph**: acontece em Úlster, não em Connacht.
- **Julius e Hilda**: Julius deixou Hilda no comando de Miletos; não a fez rainha.
- **Diarmuid** já entra no exército com a aprovação de Seliph.
- **Ponte Trácia**: fica rio abaixo, não "ao norte, perto de Connacht".
- **Veld** (cap. 25): a ameaça final volta a ser a do original.
- **Cena Safy e Lifis** (cap. 2x) e **Eyvel ao acordar da pedra**: reescritas pelo japonês. A segunda tinha uma fala
  que nenhuma revisão mostrava.
- **Romeu** é filho da aldeã, não neto. **Linoan** é filha do duque, não "duquesa". **Miranda** é princesa de Úlster.
- **Moradora da água benta**: a balada de 14 caixas sobre a tragédia de Yied era do patch inglês. No japonês ela só
  pergunta se Leonster perdeu, se alegra com a resposta dos libertadores e dá a água benta, e agora é assim. A
  balada fica guardada para a versão mod.
- Falas inventadas pelo patch inglês retiradas: "Bispo das Chamas" (Saias), a piada da moradora do cajado, o
  "certificado de maestria" (agora o Certificado de cavaleiro, como no inventário), entre outras.

### Consistência
- **Conde Dórias** (no original ドリアス伯爵), não Duque.
- Grafias únicas: Eisenhau, Welkenrose, Novell, Monte Violeta, Trácia Setentrional.
- **Augusto** trata todos por "tu" sem misturar com "você". **Eyvel** chama Leif de "Príncipe", como o resto do
  elenco (リーフ様).
- Mantido "anel" nas falas dos aldeões que dão os anéis, para bater com o nome do item no inventário.

### Identidade
- Tela-título: "NOVA TRÁCIA v1.1".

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
