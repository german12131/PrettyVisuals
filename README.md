# PrettyVisuals (Minecraft 1.8.9, Legacy Fabric)

Клиентский мод с меню визуалов. **Открыть меню: PageUp** (ЛКМ/ПКМ по пунктам, слайдеры тянутся мышью).

## Что есть

| Вкладка | Возможности |
|---|---|
| Aura | 6 стилей (Ring, Spiral, Halo, Wings, Orbit, Tornado), режимы цвета (Rainbow, Custom, Pulse, Gradient), оттенок, плотность, радиус, скорость |
| Particles | 12 типов частиц, искры вокруг игрока, взрыв частиц при прыжке |
| Trail | след за ногами: Dots, Ribbon, Helix, только при беге |
| Screen | свечение по краям экрана, радужная полоса сверху, ватермарка, список модулей, свой прицел (4 стиля) |
| Misc | скорость анимации цвета, сохранить / сбросить |

Настройки сохраняются в `.minecraft/config/prettyvisuals.json`.

## Сборка

Нужны JDK 17+ и интернет.

```
gradle wrapper --gradle-version 8.5
./gradlew build
```

Готовый мод: `build/libs/prettyvisuals-1.0.0.jar` -> в папку `mods`.
Для запуска нужен Legacy Fabric Loader для 1.8.9 (https://legacyfabric.net).

## Если сборка ругается

Проект писался без возможности скомпилировать его (в моём окружении не было сети), поэтому названия
классов и методов в yarn-маппингах 1.8.9 могли не совпасть. Типичные места:

- `Visuals.java`: `ParticleType`, `world.addParticle`, поля `player.x/y/z`, `player.yaw`, `player.onGround`
- `Hud.java`: класс `Window` (аналог ScaledResolution)
- `MenuScreen.java`: методы `init / render / mouseClicked / mouseDragged / mouseReleased / keyPressed`, `client.openScreen`
- `InGameHudMixin` / `MinecraftClientMixin`: имена методов `render` и `tick`
- `gradle.properties`: версия yarn (`yarn_mappings`) - проверьте актуальный build на https://legacyfabric.net

Пришлите текст ошибки - исправлю.
