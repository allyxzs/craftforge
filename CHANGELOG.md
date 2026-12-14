# Changelog — CraftForge

## Não lançado

### Acessibilidade

- O botão só-ícone de remover um ingrediente da receita (✕) ganhou
  `aria-label="Remover ingrediente"`; antes só tinha `title`.

## 1.0.0

Versão atual descrita no README: editor de receitas de crafting para jogos em
pt-BR, em arquivo único (`index.html`), sem dependências.

### Adicionado

- Itens com ícone pixel 16×16 desenhado por código (14 ícones), 5 categorias
  e valor de venda em ouro; criar, editar, duplicar e excluir (item usado numa
  receita não pode ser excluído até a receita sair).
- Receitas com item resultante e quantidade produzida, ingredientes com
  quantidades, estação de crafting, tempo em segundos e nível requerido.
- Custo total calculado recursivamente até as matérias-primas e margem
  (venda − custo) por item e receita, com alerta em receita no prejuízo.
- Árvore de crafting visual em SVG, com quantidades totais em cada nó.
- Lista de compras para craftar N unidades: só matérias-primas, quantidades
  arredondadas para cima e custo total em ouro.
- Simulador "tenho no inventário": o que dá para craftar agora e o que falta
  de matéria-prima para um item alvo.
- Detector de ciclos: receita com dependência circular, auto-ingrediente ou
  ingrediente repetido é bloqueada ao salvar, e JSON importado com ciclo é
  recusado.
- Busca e filtros por nome, categoria e estação, e estatísticas ao vivo.
- Biblioteca de conjuntos com autosave no navegador e export/import em JSON
  próprio validado; exemplo genérico "Forja de Aurel" (14 itens, 7 receitas).
