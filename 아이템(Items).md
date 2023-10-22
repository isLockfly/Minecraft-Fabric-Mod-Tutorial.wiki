이 문서에서는 도구, 갑옷, 음식과 같은 아이템을 만드는 방법을 안내한다.
또한 도구의 인챈트와 제작법 문서도 포함되어 있다.

# 기본 아이템 만들기
## 아이템 만들기&등록하기
 `me.lockfly.모드명`파일 안에서 `item`폴더를 만들고 그 안에 `ModItem`클래스를 만든다.
그 안에서 필요한 경우 `registerModItems`메서드를 만들고 그 안에
`TutorialMod.LOGGER.info("Registering Mod Items for " + 모드 이름.MOD_ID);`
코드를 만든다. 이 코드는 메인 클래스의 `onInitialize()`메서드로 들어가 `ModItems.registerModItems()`코드를 입력하면 된다.
 이 코드는 아이템을 등록하는 과정이 담긴 메시지를 출력하는 것이다.

  그 다음으로 아이템들을 등록하는 함수를 `ModItem`클래스에 만든다.
```java
private static Item registerItem(String name, Item item) {
        return Registry.register(Registries.ITEM, new Identifier(모드 이름.MOD_ID, name), item);
    }
```

```java
public class ModItems {
    public static final Item RUBY = registerItem("ruby", new Item(new FabricItemSettings()));
    public static final Item RAW_RUBY = registerItem("raw_ruby", new Item(new FabricItemSettings()));

    private static void addItemsToIngredientItemGroup(FabricItemGroupEntries entries) {
        entries.add(RUBY);
        entries.add(RAW_RUBY);
    }

    private static Item registerItem(String name, Item item) {
        return Registry.register(Registries.ITEM, new Identifier(TutorialMod.MOD_ID, name), item);
    }

    public static void registerModItems() {
        TutorialMod.LOGGER.info("Registering Mod Items for " + TutorialMod.MOD_ID);

        ItemGroupEvents.modifyEntriesEvent(ItemGroups.INGREDIENTS).register(ModItems::addItemsToIngredientItemGroup);
    }
}
```
* 안녕
* 안녕

