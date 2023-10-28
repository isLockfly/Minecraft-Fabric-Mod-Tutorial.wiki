이 문서에서는 도구, 갑옷, 음식과 같은 아이템을 만드는 방법을 안내한다.
또한 도구의 인챈트와 제작법 문서도 포함되어 있다.

# 기본 아이템 만들기
여기서는 바닐라 아이템을 만드는 방법을 서술한다. 바닐라 아이템은 그냥 아이템의 형상으로만 존재하고
따로 추가적인 함수가 존재하지 않는 '염료'같은 아이템을 말한다.

`me.lockfly.모드명`파일 안에서 `item`폴더를 만들고 그 안에 `ModItem`클래스를 만든다.
`ModItem`클래스가 아이템들이 들어갈 클래스이다.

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
## 아이템 이름 만들기
 아이템의 이름을 정할 수 있다. `en_us`파일로 들어가 그 안에 다음과 다음과 같이 적으면 된다.

```json
{
  "item.modid.itemid" : "Item"
}
```

## 아이템 모델&텍스쳐 적용하기
 먼저 아이템의 모델을 정하는 방법은 먼저 `assets`폴더에서 `models.item`에서 새로운 폴더를 만들고, 그 다음으로 파일명은 '아이템ID.json'으로 한다. 그 안에 코드는 다음과 같다.

```json
{
  "parent": "item/generated",
  "textures": {
    "layer0": "modid:item/itemid"
  }
}
```

 텍스쳐는 어떻게 적용할까? 바로 `textures`폴더의 `item`에 들어가 이번에는 새로운 파일을 만든다. 파일명은 기존과 동일하다. png파일로 만들면 된다.

# 아이템 그룹 만들기
 아이템 그룹은 아이템이 모여있는 카테고리를 말하는 것이다.

## 아이템 그룹 생성&등록하기
 아이템 그룹을 생성하려면 클래스를 만들어야 한다. `item`폴더에서 `ModItemGroup`클래스를 만들고 그 안에 다음과 같은 코드를 만들면 된다.

```java
public static final ItemGroup ITEM_GROUP = Registry.register(Registries.ITEM_GROUP,
                new Identifier(mod.MOD_ID, "item_group"),
                FabricItemGroup.builder().displayName(Text.translatable("itemgroup.item_group"))
                        .icon(() -> new ItemStack(ModItems.ITEM)).entries((displayContext, entries) -> {
                            entries.add(ModItems.ITEM);

                        }).build());


        public static void registerItemGroups() {
            ExperimentalMod.LOGGER.info("Registering Item Groups for " +ExperimentalMod.MOD_ID);
    }
```

이제 메인 클래스에 `ModItemGroup.registerItemGroups();`를 init 메서드에 넣는다.

`en_us`파일에 들어가서 다음 코드를 추가한다.

```json
"itemgroup.item_group": "Item Group"
```

# 아이템 레시피 만들기
흔히 말하는 '제작'을 말하는 것이다. 제작법을 레시피를 라고 한다.

## 레시피 만들기
 `resources`폴더에서 `data`폴더를 만들고 그 안에 `data/모드ID/recipes/이름.json`형식의 폴더와 파일을 만든다. 여기서 `이름.json`의 '이름'은 아무거나 해도 문제 없다. 다만 보다 'diamond_block'이나 'diamond_block_from_diamond'와 같은 직관적인 형식을 쓰는 것이 좋다.
 
 그렇다면 그 json파일 코드는 어떻게 짤까? 가장 좋은 방법은 yarn을 참고하는 것이다. yarn에서 minecraft가 만든 여러 레시피들을 참초하여 자기가 원하는 레시피를 만드는 것이 좋다는 것이다.

tip: 
* **category** 는 레시피의 종류를 뜻한다.


  
