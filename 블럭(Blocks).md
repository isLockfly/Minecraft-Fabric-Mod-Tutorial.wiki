이 문서에서는 마인크래프트의 블록에 대해 설명한다. 바닐라 블럭을 만드는 방법부터, 기능이 부여된 블럭, 사용자 모델, 사용자 컨테이너까지 서술한다.

# 기본 블록 만들기
기본 블럭이란 무엇일까? 한마디로 다이아몬드 블럭과 같은 정육면체로 이루어졌으며 텍스쳐 형태로 입혀진 것을 말한다.

## 기본 블럭 등록하기&만들기
기본 블럭을 등록하고 만들어 보자. 다음 코드는 `block`의 `ModBlocks`클래스에 들어갈 내용이다.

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
* 