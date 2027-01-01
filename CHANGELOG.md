# Nova Trácia — histórico de versões

Fork da tradução PT-BR **beta 5.1** de Fire Emblem: Thracia 776 (Famitino). As mudanças abaixo são em relação a essa
beta.

## Estado atual e problemas conhecidos

A Nova Trácia ainda não foi jogada do começo ao fim nesta versão. O texto foi revisado várias vezes contra o japonês,
mas com certeza ainda há erros que não achamos. Se encontrar algo, mande um print com o capítulo e a situação.

- **Texto**
  - Pode haver erros de português, frases pouco naturais ou linhas que passam da caixa. Os capítulos de rota
    alternativa (os "x") e os epílogos foram os menos jogados.
  - Floreios do patch inglês que não mudam a história foram mantidos de propósito, como algumas piadas de aldeões.
  - "Capitã Misha" (no japonês, General) foi mantido.
  - Um ancião fala do que o povo sofreu "nesses últimos treze anos"; não achamos esse número no original para
    conferir.
- **Gráficos e interface**: a interface conhecida está toda em português. Pode ainda sobrar alguma palavra em inglês
  num gráfico que não encontramos. Os mapas da narração usam os letreiros do jogo original, e alguns nomes
  de lugar aparecem neles com outra grafia (Meath, no mapa, é Meace no texto).
- **Qualidade de vida**: a campanha inteira ainda não foi jogada com esses recursos. Os limites conhecidos estão no
  `LEIAME.txt`.
- **Bugs da beta**: a troca de itens que às vezes ficava impossível na preparação não se repetiu nos testes, mas a
  correção é presumida.
- **Compatibilidade**
  - Testado só em emulador: Snes9x atual e OpenEmu. Não foi testado em console real nem em flashcart.
  - A ROM tem 6 MB (ExLoROM): emuladores antigos ou simplificados podem não abrir.
  - Saves da v1.0 e da antiga Nova Trácia+ continuam valendo nas versões seguintes.

## v1.2.4

193 trocas em 119 mensagens, para o texto seguir uma regra só. Nenhuma muda a história.

### Tradução
- **"Tu" e "você"**: personagens que usam "você" às vezes escorregavam para "tu" no meio da conversa, como a Ishtar, o
  Reinhardt, o Galzus e o Saias. Esses trechos foram acertados, e Reinhardt chama o general Baráth de "o senhor". Quem fala
  em "tu", como o August, continua assim.
- **Cargos**: em minúscula quando se fala de alguém ("o general", "a princesa") e em maiúscula quando se chama a pessoa
  ("Sim, General!") ou antes do nome ("General Hannibal").
- **Lugares, casas nobres e ordens** em maiúscula: Castelo de Leonster, Casa de Friege, Floresta de Millefeuille, Rio
  Trácia, Cavaleiros de Ulster. "Cruzado" também.
- **"Lorde"** vem sem artigo: "Lorde Leif", e não "o Lorde Leif".
- **Epílogo do Asbel**: a cidade natal dele é Frest, como no japonês. Antes saía "Hrest".

## v1.2.3

### Correções
- **Epílogo de quem morreu ou foi preso**: nos capítulos de título longo, o título saía numa linha só, por cima do retrato.
  Agora sai em duas linhas. O defeito vinha do patch em inglês.
- **Epílogos de Ilios, Miranda, Shiva e Mareeta**: o começo do texto aparecia com letras estragadas.
- **Conversa de Sara e Leif (cap. 16B)**: uma fala do Leif saía por cima da outra.
- **Falas que passavam da caixa**: a casa do Remédio (cap. 2), a casa do Jubel (cap. 3), Fred e Olwen (cap. 11x), Sleuf e o
  sacerdote (cap. 15) e a fala de batalha do Zyle.
- **Fim do capítulo 17A**: uma fala do August sumia antes de dar para ler.

### Tradução
- **82 trechos corrigidos** numa nova verificação: fatos que não batiam com o japonês, erros de português e personagens que
  trocavam de tratamento no meio da conversa. Alguns exemplos:
  - cap. 22: no fim da conversa com a Olwen, Reinhardt não a elogia mais; ele encerra o assunto, como no japonês;
  - cap. 12x: quando Lifis pede para ficar de fora, August recusa em nome do príncipe.
- **Dryas** chama Leif de "o senhor" no jogo inteiro. Antes alternava com "você", "tu" e "milorde".

## v1.2.2

### Correções
- **Abertura do capítulo 5**: a conversa acabava antes da hora e pulava três falas, uma da Eyvel, uma do Raydrik e uma da
  Nanna. O defeito vinha da v1.0. A cena agora vai até o fim.

### Tradução: nova revisão contra o japonês
- **229 falas corrigidas**, em 161 mensagens de todo o jogo. A maior parte mudava ou perdia o sentido do original, e 28
  delas mudavam um fato da história. Alguns exemplos:
  - cap. 12: a menina que devolve um objeto à Olwen não tem irmã mais velha; a irmã era invenção do patch em inglês;
  - cap. 20: Diarmuid nunca tinha visto a Nanna, então não fala mais em "ver de novo";
  - epílogo: volta a comparação entre a fama de Leif e a de Seliph, que tinha sumido.
- O título do capítulo 11x agora é "As Seteiras da Morte".

### Mudanças
- **Nomes padronizados com os outros Fire Emblem do Setor 16.** Vale o nome do Fire Emblem Heroes em português; quando não
  há, o da Fire Emblem Wiki.
  - Personagens: Aníbal → Hannibal; Augusto → August; Dórias → Dryas; Dean → Deen (nas falas); Cairpre → Coirpre;
    Gortach → Coulter; Roberto → Robert; Alba → Alva; Kane → Cain; Callion → Carrion; Schroff → Sleuf; Trude → Troude;
    Tânia → Tanya; Homero → Homer; Macha → Machyua; Ralph → Ralf; Gomes → Gomez; Tinni → Tine; Júlia → Julia;
    Claude → Claud.
  - Inimigos e chefes: Eisenhau → Eisenau; Lemay → Rumei; Merloch → Merlock; Colho → Cullough; Liszt → List;
    Baldach → Baldack; Codha → Codda; Nicolov → Nikalaf; Muller → Mueller; Gustav → Gustaf; Seimetz → Seimetol;
    Zaun → Zaom; Faden → Farden; Bandole → Bandol; Tolman → Truman; Eichner → Eichmann; Seil → Zyle; Wolfe → Wolf.
  - Lugares: Tahra → Tarrah; Úlster → Ulster; Meath → Meace; Mergen → Melgen.
  - Exércitos: Gelbenritter → Gelbritter; Manos do Colho → Bando Cullough. A espada Bhárat virou Baráth.
  - Itens: Espada maldita → Espada sombria ("Esp. sombria" no menu); Vouge → Voulge; Vulcão → Bolganone;
    Grande Trovoada → Trovão terrível; Man. Fúria → Man. Ira; Man. Anular → Man. Nulidade; Man. Luna → Man. Lua.
  - Habilidades: Fúria → Ira; Pavise → Pavês; Astra → Astro; Luna → Lua. O cajado continua Fúria, e o estado, Loucura.
  - Classe: Cav. Lorde → Lorde Cav.

## v1.2.1

### Mudanças
- Pequeno ajuste de texto.

## v1.2

### Uma versão só
- **A Nova Trácia+ agora é a Nova Trácia.** Até a v1.1.4 havia duas versões, a tradução pura e a tradução com qualidade
  de vida. A partir daqui há uma só, com tudo o que a Nova Trácia+ tinha, e só ela recebe atualizações.
- **Para quem vinha da Nova Trácia**, entram o modo automático, o fim de turno automático (dá para desligar nas
  Opções), os avisos de arma quebrando e quebrada, as condições escondidas na tela de objetivo, a zona de perigo com
  cajados e ligada ao mover, o aviso de fuga e a balada de Yied no capítulo 19. A dificuldade não muda.
- **Para quem vinha da Nova Trácia+ v1.1.3**, só muda o nome na tela-título.
- **Saves**: os das duas versões continuam valendo. Aplique o patch novo na ROM japonesa original e siga de onde parou.
- O histórico da Nova Trácia+ até a v1.1.3 está em
  [`docs/historico-nova-tracia-mais.md`](https://github.com/setor16ptbr/nova-tracia/blob/main/docs/historico-nova-tracia-mais.md).

## v1.1.4

### Correções
- **Balão de status no mapa**: na v1.1.3, "SONO" e "FÚRIA" apareciam com um resto de letra no fim ("SONOa."). Os dois
  estão limpos. O balão da Fúria agora diz "LOUCURA", o mesmo nome da ficha da unidade.

### Mudanças
- **Nomes iguais aos de A Espada do Selo (Fire Emblem 6)**, também do Setor 16:
  - Classes: Mestre Espada → Mestre Esp. (de Espadachim); Bispo → Sacerdote; Acólito → Clérigo, com os femininos;
    Bispo Lopt. → Sacerdote Lopt.; Acólito Lopt. → Clérigo Lopt.
  - Comandos: Soltar (unidade carregada) → Largar; Pegar → Receber; Dar → Entregar; Depósito → Cofre;
    Segredo → Secreta (a loja secreta). "Soltar" continua no menu de itens, para jogar um item fora.
  - Terrenos: Estrada → Trilha; Floresta → Bosque; Matagal → Mata; Montanha → Monte; Cume → Pico; Penhasco → Abismo;
    Ponte lev. → Ponte; Ermo → Plano; Vila → Aldeia; Depósito → Cofre.
  - Cajado: Observação → Vigia.
  - Sala de som: "Bispos de Loptous" → "Sacerdotes de Loptous".
- **47 falas e textos de epílogo** acompanham os nomes novos: "vila" virou "aldeia", e "Bispo" virou "Sacerdote" onde o
  japonês diz 司祭 (Saias, Oltoph, Reinkoch). Veld e Moore continuam Bispo, porque o japonês usa outro título (司教).

## v1.1.3

### Mudanças
- **Nomes de itens padronizados.** Quando o item existe no Fire Emblem Heroes em português, vale o nome de lá; os outros
  seguem o mesmo padrão nas traduções de Fire Emblem do Setor 16. Mudaram 37 nomes:
  - Espadas: Espada esguia → Espada fina; Espada larga → Espad. de ferro; Espada matadora → Espada letal;
    Esp. venenosa → Espada veneno; Esp. de luz → Esp. luminosa; Espada heróica → Espada altiva;
    Corta-aço → Aniquiladura.
  - Lanças: Lança esguia → Lança fina; Lança venenosa → Lança veneno; Lança heróica → Lança altiva;
    Azagaia → Dardo; Mata-cavalos → Findaginete; Lança matadora → Lança letal.
  - Machados: Mac. venenoso → Machado veneno; Mac. matador → Machado letal; Machado heróico → Machado altivo;
    Mac. diabólico → Mac. do mal.
  - Arcos e balistas: Arco venenoso → Arco veneno; Arco matador → Arco letal; Arco heróico → Arco altivo;
    Bal. matadora → Balista letal.
  - Magias: Incêndio → Elfire; Luz → Relâmpago; Relâmpago → Rajada.
  - Cajados: Remendo → Regeneração; Recuperar → Recuperação; Cura distante → Reparo; Reparo → Conserto;
    Fortificar → Fortaleza; Resgatar → Resgate; Adormecer → Sono; Tocha mágica → Tocha; Enlouquecer → Fúria;
    Abrir → Destranca.
  - Itens: Anel encorpador → Anel do corpo; Solução → Remédio; Cartão VIP → Cart. membro.
- **Atenção a dois nomes que mudaram de dono.** "Reparo" agora é o cajado que cura à distância; o que conserta armas
  é o "Conserto". "Relâmpago" agora é a magia de luz; a de trovão à distância é a "Rajada".
- As falas dos caps. 12x, 13, 16B e 24 que citam esses itens usam os nomes novos.

## v1.1.2

### Correções
- **Narração do capítulo 9**: a linha "de veraneio do general Aníbal, onde os remanescentes de Leonster" era larga
  demais, saía da tela e sujava a frase seguinte. Agora quebra depois de "Aníbal,".
- **Galzus solto como prisioneiro** (caps. 5 e 6): dois dos três usos da fala ainda mostravam o texto anterior à
  revisão ("a mercê de alguém"). Agora todos dizem "à mercê do inimigo", como no japonês (敵に情けをかけられる).
- **Falas com 4 linhas numa caixa de 3** (caps. 11, 14, 16A, 17B e 19): a primeira linha sumia antes de o jogador
  apertar A. As cinco cabem em 3 linhas agora.

## v1.1.1

### Correções
- **Objetivo do capítulo 20** (tela "Estado"): aparecia "Derrotar o chefe E defender 15 turnos / E derrotar
  Bharat.", pedindo para derrotar o chefe duas vezes. A revisão da v1.0 tinha traduzido a linha 1 inteira do japonês
  (敵将の撃破 かつ 15ターン防衛) sem tirar a linha 2, que veio do patch inglês. Agora fica só a linha 1, como no
  japonês.

## v1.1

### Correções de bugs
- **Faixa "TURNO INIMIGO"**: aparecia uma "vírgula" depois do "O". Cada fase tem seu próprio mapa de tiles para o
  brilho da faixa, ajustado às palavras em inglês; agora as três usam o mesmo. A mesma causa deslocava o brilho do
  "TURNO ALIADO", que deixava um traço entre as palavras.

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
- **Notas do tradutor da beta**: o código-fonte da beta tem 70 notas do tradutor ao lado do texto (acréscimos,
  omissões, dúvidas e piadas). Todas foram conferidas contra o japonês, e a maioria já estava resolvida ou fiel.
  Corrigidas:
  - o General Largo "corre perigo", em vez de "não irá resistir";
  - no cap. 17A, o soldado que ironiza o Comandante Reinhardt não inventa mais que a Princesa estava fora de perigo;
  - no cap. 16A, o veterano não chama o exército de "Libertadores da Trácia" e dá uma medalha (勲章), não um
    certificado.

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
  Depósito), os bonecos das unidades sumiam da lista. A base em inglês da beta (Lil' Manster) tinha movido uma variável do menu
  de itens para um endereço que o jogo já usava para os sprites da lista.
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
