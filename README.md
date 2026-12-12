# 🔨 CraftForge

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)
![Arquivo único](https://img.shields.io/badge/arquivo-%C3%BAnico-green)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-brightgreen)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-yellow)
![CI](https://github.com/allyxzs/craftforge/actions/workflows/ci.yml/badge.svg)

**Editor de receitas de crafting para jogos**, direto no navegador: arquivo único, zero dependências, em pt-BR. É a peça que faltava na família Forge — o ItemForge define os itens, e o CraftForge define **como eles se transformam uns nos outros**: minério vira lingote, lingote vira espada, espada + cristal vira espada flamejante. Com **custo total calculado recursivamente**, **árvore de dependências visual**, **detector de ciclos** e um **simulador de inventário** para saber o que dá para craftar agora e o que falta.

![Demo](assets/demo.gif)

## ✨ O que ele faz

- **Itens com ícone pixel 16×16 desenhado por código** — 14 ícones distintos (minério, carvão, madeira, erva, água, couro, lingote, tábua, espada, escudo, armadura, poção, cristal e genérico), 5 categorias (matéria-prima, componente, equipamento, consumível, especial) e valor de venda em ouro. Criar, editar, duplicar e excluir (item usado numa receita não pode ser excluído até a receita sair).
- **Receitas completas** — item resultante + quantidade produzida (receita pode render 2, 3…), ingredientes com quantidades, estação de crafting (🪚 bancada, 🔥 forja, ⚗️ alquimia, 🍳 cozinha, ✨ encantamento), tempo em segundos e nível requerido.
- **Custo recursivo e margem** — o custo de craftar 1 unidade desce a árvore inteira até as matérias-primas (a Espada de Ferro do exemplo custa 42 de ouro: 3 lingotes + 1 tábua + 1 madeira, com o lingote custando 12 e a tábua 3). Cada item e receita mostra a **margem** (venda − custo) e receita no prejuízo ganha alerta ⚠️ — no exemplo, o Escudo de Madeira custa 24 e vende por 20.
- **🌳 Árvore de crafting visual (SVG)** — selecione um item e veja a dependência completa com quantidades totais em cada nó, da Espada Flamejante até o minério.
- **🛒 Lista de compras** — “quero craftar N unidades”: lista só as matérias-primas necessárias, com quantidades arredondadas para cima e custo total em ouro.
- **🧺 Simulador “tenho no inventário”** — informe o que você tem e veja o que **dá para craftar agora** e **o que falta** de matéria-prima para um item alvo (quantas unidades quiser).
- **Detector de ciclos** — receita que cria dependência circular (A precisa de B, B precisa de A) é **bloqueada ao salvar**, com a mensagem nomeando o ciclo inteiro. Auto-ingrediente e ingrediente repetido também são recusados, e JSON importado com ciclo é rejeitado.
- **Busca e filtros** por nome, categoria e estação; **estatísticas ao vivo** (total de itens/receitas, receita mais cara, ingrediente mais usado, quantas receitas estão no prejuízo).
- **Biblioteca + autosave** — vários conjuntos salvos no `localStorage`, exemplo genérico **“Forja de Aurel”** (14 itens, 7 receitas encadeadas — não é cânone de Lia Adventure), criar/duplicar/excluir conjuntos e exportar/importar **JSON** próprio com validação (`{app:"craftforge", version, name, items, recipes}`; JSON de outro app, quebrado, com referência inválida ou com ciclo é recusado sem travar). Mascote Lia no cabeçalho, no mesmo mapa 16×16 dos outros Forges. Responsivo, sem rolagem horizontal no celular.

![Editor](assets/print-editor.png)
![Árvore de crafting e lista de compras](assets/print-arvore.png)
![Simulador de inventário](assets/print-simulador.png)

## ▶️ Como usar

Abra o `index.html` no navegador ou use a versão publicada: **https://allyxzs.github.io/craftforge/**. Não precisa instalar nada. Clique num item para ver a árvore e o custo dele, ajuste valores e receitas para equilibrar a economia do seu jogo, teste no simulador o que o jogador consegue craftar com o que ele coleta, e exporte o JSON para guardar ou usar no seu jogo.

## ⚠️ Limites honestos

- O JSON é o formato **próprio do CraftForge** — não é formato de Godot, Unity ou RPG Maker.
- Os dados vivem só no `localStorage` **daquele navegador**; limpar os dados do navegador apaga os conjuntos (exporte o JSON para guardar).
- **Uma receita por item** no cálculo de custo/árvore: se você criar duas receitas para o mesmo item, vale a primeira da lista. O custo usa frações exatas quando a receita rende mais de 1 (meia receita de tábua custa meia receita de madeira); só a lista de compras arredonda para cima.
- O simulador de “dá para craftar agora” olha os **ingredientes diretos** da receita — ele não crafta intermediários sozinho (se você tem minério e carvão, ele mostra o lingote, mas não finge que você já tem o lingote para a espada). Já o “o que falta” desce até as matérias-primas.
- Ícones são desenhos 16×16 **por código**, não sprites originais; tempo e nível da receita são dados de design, sem simulação de fila de crafting.
- O exemplo “Forja de Aurel” é genérico, **não é cânone** de Lia Adventure.

## 🛠️ Família Forge

PixelForge (sprites) · PaletteForge (paletas) · TileForge (mapas em tiles) · CharForge (personagens) · AnimForge (animação) · SfxForge/BeatForge (som) · StoryForge (diálogos) · QuestForge (missões) · ItemForge (itens) · MapForge (mundo) · BossForge (inimigos e chefes) · SkillForge (habilidades) · ParticleForge (partículas) · DungeonForge (masmorras) · **CraftForge (receitas de crafting)**

Feito com 💙 no Brasil 🇧🇷
