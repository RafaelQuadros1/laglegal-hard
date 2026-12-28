# laglegal-hard

Datapack que deixa a progressão do servidor [LagLegal](https://github.com/RafaelQuadros1/laglegal) mais lenta: menos equipamento de diamante pronto, menos Mending, menos blaze rod e ender pearl.

Funciona no Minecraft **26.3** (pack format 121). Entra no `laglegal` como submodule, em `server\world\datapacks\laglegal-hard`. Só contém dados: não tem funções e não depende do plugin nem do `laglegal-mobs`.

## O que muda

As chances são por sorteio, comparadas com os dados do 26.3. Os outros itens de cada baú ocupam o espaço que sobrou.

### Mobs e escambo

| Fonte | Mudança |
| --- | --- |
| Blaze | 50% de chance de rolar o drop de blaze rod |
| Enderman | 50% de chance de rolar o drop de ender pearl |
| Escambo com Piglin | ender pearl de 2,1% para 1,1% |

### Villagers

75% das ofertas abaixo são descartadas quando o villager as sorteia. As que sobram têm o preço normal.

| Profissão | Ofertas |
| --- | --- |
| Librarian (níveis 1 a 4) | livro encantado, só quando o encantamento é Mending |
| Armorer | botas e calças (nível 4), peitoral e capacete (nível 5) de diamante |
| Toolsmith | enxada (3), machado e pá (4), picareta (5) de diamante |
| Weaponsmith | machado (4) e espada (5) de diamante |

### Baús

| Baú | Diamante | Equipamento de diamante (soma) |
| --- | --- | --- |
| Acampamento abandonado (baú secreto) | 20,0% → 11,1% | – |
| Mineshaft | 3,1% → 1,6% | – |
| Ancient city | – | 7,1% → 1,9% |
| Bastion: estábulo | – | 27,0% → 8,5% |
| Bastion: outros | – | 13,5% → 3,8% |
| Bastion: tesouro | 4,5% → 4,3% | 60,7% → 29,1% |
| Tesouro enterrado | 33,3% → 20,0% | 1,1% → 0,3% |
| Pirâmide do deserto | 2,0% → 1,0% | 2,0% → 0,5% |
| End City | 5,6% → 3,7% | 28,1% → 9,2% |
| Templo da selva | 3,4% → 1,7% | 1,1% → 0,3% |
| Fortaleza do Nether | 6,4% → 3,4% | 3,8% → 1,0% |
| Naufrágio: mapa | – | 1,1% → 0,3% |
| Naufrágio: suprimentos | – | 1,1% → 0,3% |
| Naufrágio: tesouro | 3,3% → 1,7% | 1,1% → 0,3% |
| Dungeon | – | 3,5% → 0,9% |
| Stronghold: corredor | 3,0% → 1,5% | 1,0% → 0,3% |
| Ruína submersa grande | – | 1,1% → 0,3% |
| Ruína submersa pequena | – | 1,1% → 0,3% |
| Mansão | – | 18,7% → 5,4% |
| Trial chambers: interseção | 11,6% → 6,8% | 11,6% → 3,4% |
| Trial chambers: barril | 3,0% → 1,6% | 6,1% → 1,6% |
| Trial vault: comum | 4,0% → 2,0% | – |
| Ominous vault: comum | 13,3% → 7,1% | – |
| Ominous vault: raro | – | 20,7% → 6,1% |
| Trial vault: raro | – | 8,7% → 2,3% |
| Vila: ferramenteiro | 1,9% → 1,0% | – |
| Vila: armeiro | 2,8% → 1,4% | 0,9% → 0,2% |

"Equipamento" inclui armas, ferramentas, armaduras e armaduras de cavalo e nautilus de diamante.

As receitas de craft são as do vanilla.

## Aplicar uma mudança

**Baús, mobs e escambo** (`loot_table`): edite o JSON e rode no console, sem reiniciar. Vale para baús ainda não abertos e mobs que morrerem depois.

```
minecraft:reload
```

**Villagers** (`villager_trade`): reinicie o servidor, porque o jogo só lê as ofertas ao ligar. Vale para ofertas que o villager ainda não sorteou.

## Estrutura

```text
data\minecraft\
├── loot_table\
│   ├── chests\       baús de estruturas, vilas e trial chambers
│   ├── entities\     blaze e enderman
│   └── gameplay\     escambo com Piglin
└── villager_trade\   uma oferta por arquivo: profissão\nível\oferta
```

Cada arquivo **substitui o do vanilla inteiro**. Por isso os 44 arquivos são cópias do 26.3 com poucos valores trocados.

## Atualizar o Minecraft

Uma versão nova pode mudar essas tabelas, e o datapack manteria as antigas sem dar erro. A cada atualização:

1. Extraia os arquivos equivalentes de `data/minecraft/` do jar em `server\versions\<versão>\`.
2. Compare com os daqui. As diferenças esperadas são só pesos de itens nos baús e no escambo, o `random_chance` de 0,5 dos mobs, o descarte de 0,75 nas ofertas e um dano aleatório (15% a 80%) em um item do `intersection_barrel`.
3. Reaplique essas diferenças sobre os arquivos novos.
4. Atualize `min_format` e `max_format` no `pack.mcmeta`.

O datapack fica dentro do mundo. Se for apagar ou trocar a pasta `world`, guarde-o antes.
