이 문서에서는 도구, 갑옷, 음식과 같은 아이템을 만드는 방법을 안내한다.
또한 도구의 인챈트와 제작법 문서도 포함되어 있다.

# 기본 아이템 만들기
여기서는 바닐라 아이템을 만드는 방법을 서술한다. 바닐라 아이템은 그냥 아이템의 형상으로만 존재하고
따로 추가적인 함수가 존재하지 않는 '염료'같은 아이템을 말한다.

`me.lockfly.모드명`파일 안에서 `item`폴더를 만들고 그 안에 `ModItem`클래스를 만든다.
`ModItem`클래스가 아이템들이 들어갈 클래스이다.

## 아이템 등록 디버깅 하기
아이템 등록 코드를 디버깅 하려면 먼저 디버깅 함수를 `ModItem`클래스안에 넣어야 한다.
디버깅 함수는 다음과 같다.

## 아이템 만들기&등록하기
  아이템을 만들고, 등록하는 함수는 다음과 같다.

```java
public class ModItems {
    public static final Item item = registerItem("item_name", new Item(new FabricItemSettings()));
    // 아이템 추가를 원한다면: public static final Item item2 = registerItem("item_name_2", new Item(new FabricItemSettings()));

    private static void addItemsToIngredientItemGroup(FabricItemGroupEntries entries) {
        entries.add(item1);
        // 아이템 추가를 원한다면: entries.add(item2);
    }

    private static Item registerItem(String name, Item item) {
        return Registry.register(Registries.ITEM, new Identifier(Mod.MOD_ID, name), item);
    }

    public static void registerModItems() {
        TutorialMod.LOGGER.info("Registering Mod Items for " + Mod.MOD_ID);

        ItemGroupEvents.modifyEntriesEvent(ItemGroups.INGREDIENTS).register(ModItems::addItemsToIngredientItemGroup);
    }
}
```
* 각자 아이템에 다른 아이템 그룹을 넣고 싶다면 

