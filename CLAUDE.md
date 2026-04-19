# Mod: 大爱仙尊 (Guzhenren) — Hướng dẫn phát triển

## Tổng quan

Đây là Minecraft mod tu tiên tiếng Trung, được decompile từ file `.jar` gốc.
- **Mod ID:** `guzhenren`
- **Platform:** NeoForge (không phải Forge hay Fabric)
- **Thư viện animation:** GeckoLib
- **Java:** 21 (OpenJDK tại `~/jdk-21.0.2`)

## Cấu trúc thư mục

```
moddev/
├── mod_source/          ← File gốc đã giải nén từ .jar
│   ├── assets/guzhenren/
│   │   ├── textures/
│   │   │   ├── item/        ← 1684 texture item
│   │   │   ├── entities/    ← 400 texture entity/mob
│   │   │   ├── screens/     ← Texture HUD và UI
│   │   │   ├── block/       ← Texture block
│   │   │   └── models/armor/← Texture giáp
│   │   ├── models/
│   │   │   ├── item/        ← Model JSON của item
│   │   │   ├── block/       ← Model JSON của block
│   │   │   └── geo/         ← Model GeckoLib (.geo.json)
│   │   ├── animations/      ← Animation GeckoLib (.animation.json)
│   │   ├── lang/
│   │   │   └── en_us.json   ← Tên hiển thị của item/block/entity
│   │   └── sounds/          ← Âm thanh
│   └── net/guzhenren/       ← Bytecode .class gốc
│
├── cochannhan/              ← Java đã decompile (dùng để đọc/sửa)
│   └── net/guzhenren/
│       ├── GuzhenrenMod.java       ← Entry point chính
│       ├── init/                   ← Đăng ký item, block, entity...
│       │   ├── GuzhenrenModItems.java
│       │   ├── GuzhenrenModBlocks.java
│       │   ├── GuzhenrenModEntities.java
│       │   └── ...
│       ├── block/                  ← Logic block
│       ├── entity/                 ← Logic entity/mob
│       ├── client/
│       │   ├── gui/                ← Cửa sổ UI (Screen)
│       │   ├── screens/            ← HUD Overlay
│       │   └── renderer/           ← Renderer entity
│       └── procedures/             ← Logic skill/condition
│
├── cfr.jar                  ← Decompiler CFR
└── jdk21.tar.gz             ← OpenJDK 21 archive
```

## Tools đã cài

| Tool | Path | Dùng để |
|------|------|---------|
| Java 21 | `~/jdk-21.0.2/bin/java` | Chạy decompiler |
| CFR 0.152 | `~/moddev/cfr.jar` | Decompile .class → .java |

**JAVA_HOME đã được thêm vào `~/.bashrc`** — mở terminal mới là dùng được `java`.

## Decompile lại nếu cần

```bash
java -jar ~/moddev/cfr.jar ~/moddev/mod_source \
  --outputdir ~/moddev/cochannhan \
  --silent true
```

---

## Cách thêm Item mới

### 1. Tạo texture PNG
```
mod_source/assets/guzhenren/textures/item/ten_item_cua_ban.png
```
Kích thước chuẩn: **16x16** hoặc **32x32** pixel.

### 2. Tạo model JSON
Tạo file `mod_source/assets/guzhenren/models/item/ten_item_cua_ban.json`:
```json
{
  "parent": "item/generated",
  "textures": {
    "layer0": "guzhenren:item/ten_item_cua_ban"
  }
}
```

### 3. Đăng ký item trong Java
Mở [init/GuzhenrenModItems.java](cochannhan/net/guzhenren/init/GuzhenrenModItems.java), copy pattern item có sẵn:
```java
public static final RegistryObject<Item> TEN_ITEM_CUA_BAN = REGISTRY.register(
    "ten_item_cua_ban",
    () -> new Item(new Item.Properties())
);
```

### 4. Thêm tên hiển thị
Trong `mod_source/assets/guzhenren/lang/en_us.json`:
```json
"item.guzhenren.ten_item_cua_ban": "Tên Hiển Thị"
```

---

## Cách thêm Entity/Mob mới

Pattern chuẩn: xem [entity/BaDaoZhan2Entity.java](cochannhan/net/guzhenren/entity/BaDaoZhan2Entity.java)

- Entity dùng **GeckoLib** để animate → cần file `.geo.json` và `.animation.json`
- Đăng ký trong [init/GuzhenrenModEntities.java](cochannhan/net/guzhenren/init/GuzhenrenModEntities.java)
- Renderer đăng ký trong [client/renderer/](cochannhan/net/guzhenren/client/renderer/)

---

## Cách thêm UI/Giao diện

### HUD Overlay (vẽ lên màn hình game)
Pattern: xem [client/screens/Shazhaoui1Overlay.java](cochannhan/net/guzhenren/client/screens/Shazhaoui1Overlay.java)

```java
@EventBusSubscriber(value = {Dist.CLIENT})
public class MyOverlay {
    @SubscribeEvent
    public static void eventHandler(RenderGuiEvent.Pre event) {
        int w = event.getGuiGraphics().guiWidth();
        int h = event.getGuiGraphics().guiHeight();
        // Vẽ texture tại tọa độ (x, y)
        event.getGuiGraphics().blit(
            ResourceLocation.parse("guzhenren:textures/screens/icon.png"),
            x, y, 0, 0, 32, 32, 32, 32
        );
    }
}
```

### Cửa sổ UI (Screen có nút bấm)
Pattern: xem [client/gui/UISHAZHAOScreen.java](cochannhan/net/guzhenren/client/gui/UISHAZHAOScreen.java)

- Kế thừa `AbstractContainerScreen`
- Dùng `ImageButton` để thêm nút bấm có texture
- Cần kèm `Menu` class (xem folder `world/inventory/`)

---

## Lưu ý quan trọng

- **Code decompile không build được trực tiếp** — thiếu Minecraft/NeoForge libraries. Chỉ dùng để đọc logic rồi viết lại vào addon riêng.
- **Procedures** (`net/guzhenren/procedures/`) là các hàm điều kiện/logic skill — đọc tên file để biết chức năng (vd: `SZ20Procedure` = skill số 20).
- **Mod dùng NeoForge**, không tương thích Forge thường hay Fabric.
- Texture của UI screen nằm ở `assets/guzhenren/textures/screens/`, không phải `textures/gui/`.
