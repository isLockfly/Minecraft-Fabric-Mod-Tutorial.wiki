이 문서에서는 마인크래프트의 블록에 대해 설명한다. 바닐라 블럭을 만드는 방법부터, 기능이 부여된 블럭, 사용자 모델, 사용자 컨테이너까지 서술한다.

# 기본 블록 만들기
기본 블럭이란 무엇일까? 한마디로 다이아몬드 블럭과 같은 정육면체로 이루어졌으며 텍스쳐 형태로 입혀진 것을 말한다.

## 기본 블럭 등록하기&만들기
기본 블럭과 블럭 아이템을 등록하고 만들어 보자. 다음 코드는 `block`의 `ModBlocks`클래스에 들어갈 내용이다.

```java
public class ModBlocks {
    public static final Block ITEM = registerBlock("blockid",
            new Block(FabricBlockSettings.copyOf(Blocks.IRON_BLOCK).sounds(BlockSoundGroup.AMETHYST_BLOCK)));
    // public static final Block ITEM2 = registerBlock("blockid",
            new Block(FabricBlockSettings.copyOf(Blocks.IRON_BLOCK).sounds(BlockSoundGroup.AMETHYST_BLOCK)));


    private static Block registerBlock(String name, Block block) {
        registerBlockItem(name, block);
        return Registry.register(Registries.BLOCK, new Identifier(mod.MOD_ID, name), block);
    }

    private static Item registerBlockItem(String name, Block block) {
        return Registry.register(Registries.ITEM, new Identifier(mod.MOD_ID, name),
                new BlockItem(block, new FabricItemSettings()));
    }

    public static void registerModBlocks() {
        TutorialMod.LOGGER.info("Registering ModBlocks for " + mod.MOD_ID);
    }
}
```

* 블럭의 속성을 다르게 설정하고 싶다면 `FabricBlockSettings`의 속성들을 바꾸면 된다.
* 블럭 아이템을 아이템 그룹에 넣고 싶다면 어떻게 할까? 바닐라 아이템 그룹에 넣고 싶다면 아이템 그룹 이벤트를 참조하여 넣으면 된다. 만일 사용자 지정 아이템 그룹에 넣고 싶다면 자신이 만든 아이템 그룹 클래스에 `entries.add()`코드를 사용하면 된다.

다음으로, 메인 클래스의 init메서드에 `registerModBlocks()`메서드를 추가하면 된다.

## 블록 모델&텍스쳐 추가하기
 블럭의 모델과 텍스쳐를 추가하려면 다음과 같은 과정을 따르면 된다.

1. 블럭의 효과를 추가한다. 기본 블럭에는 따로 블럭 효과가 없으므로 `""`을 사용하면 된다. 경로는 `assets.modid.blockstates`이다.
```json
{
  "variants": {
    "": {
      "model": "modid:block/blockid"
    }
  }
}
```

2. 블럭 모델을 추가한다. 기본 블럭이므로 따로 모델을 추가할 필요는 없다. 경로는 `assets.modid.models.block`이다.
```json
{
  "parent": "block/cube_all",
  "textures": {
    "all": "modid:block/blockid"
  }
}
```
여기서 `cube_all`이라는 말은 모든 블럭의 면이 한 텍스쳐로 만들어졌다는 뜻이다.

3. 블럭의 이름을 만든다. 경로는 `assets.modid.lang.en_us.json`이다.
```json
"block.modid.blockid" : "Block"
```

4. 블럭 아이템의 모델을 설정한다. 블럭 아이템이 무엇인가? 블럭 아이템이란 아이템으로 존재하는 블럭을 말하는 것이다. 경로는 `models.item`이다.
```json
{
  "parent": "modid:block/blockid"
}
```

5. 텍스쳐을 `textures.block`경로에 넣는다. 

# 루트 테이블 만들기
루트 테이블 이란 무엇일까? 블럭이 파괴되었을 때 아이템의 형태로 남기는 것을 말한다.

## 루트 테이블 만들기
 `data/모드ID`에서 새로운 폴더 `loot_tables`폴더와 하위 폴더인 `blocks`를 만든다. 그리고 `blocks`안에 `아이템ID.json`파일을 만든다. 해당 json파일에는 어떤 내용을 넣어야 할까?

모든 루트 테이블 경우를 알려주긴 힘들기 때문에 다음 3가지 방법을 참조하는 것이 좋다.
1. [마인크래프트 팬덤](minecraft.fandom.com/wiki/Loot_table)
2. [루트 테이블 생성기](misode.github.io/loot-table/)
3. 라이브러리의 Yarn 참조

## 블럭 태그 만들기
태그란 블럭 아이템 모음 또는 비슷한 목적을 가진 다른 것들의 모음. 우리의 경우 곡괭이, 도끼, 삽, 괭이로 채굴 할 수 있는지 여부를 결정하는 채굴 가능한 태그에 블록을 추가해야 한다.

 어떻게 만들어야 하냐면 `data`폴더에서 **`minecraft`**폴더를 만들고 그 안에 `tags`그 안에  그 안에`blocks` 그 안에`mineable`폴더를 만든다. 그리고 `mineable`폴더 안에 총 4개의 json 파일을 만든다. `axe.json`, `hoe.json`, `pickaxe.json`, `shovel.json`이다. 또한 `blocks`에 `needs_stone_tool.json`, `needs_iron_tool.json`, `needs_diamond_tool.json`을 만든다. 다시 `data`폴더로 돌아가서, `data`폴더에서 `fabric`폴더를 만들고 그 안에 `tags`폴더를 만들고 그 안에 `blocks`폴더를 만들고 그 안에 `needs_tool_level_4.json`파일을 만들면 된다.

