# DuskBound

Akční hra pro jednoho hráče s pohledem shora. V ruinách pevnosti čelíš devíti vlnám protivníků. Na začátku máš místo pro dvě kouzla. Za každého poraženého bosse získáš další místo.

[Dokumentace hry v PDF](docs/DuskBound.pdf) · [Verze pro doplnění autorů](docs/DuskBound.html) · [Kontrola před odevzdáním](docs/Pred_odevzdanim.md)

## Spuštění projektu

1. Použij Unreal Engine 5.8 pro Windows. Projekt používá Blueprinty a vestavěné pluginy uvedené ve `WimbyWombo.uproject`.
2. Stáhni [větev MrA/ambience](https://github.com/Hiikimy/THP_Game/tree/MrA/ambience) přes **Code → Download ZIP** a rozbal ji. Případně použij `git clone --depth 1 --branch MrA/ambience https://github.com/Hiikimy/THP_Game.git`. Prostředí používá vlastní sadu modelů CourtyardKit. Další soubory z Fab kvůli nim stahovat nemusíš.
3. Otevři `WimbyWombo.uproject`. Editor standardně otevírá herní mapu `Lvl_TopDown`. Pro hru od hlavní nabídky otevři v Content Browseru `OurContent/Characters/UI/MainMenu/Lvl_MainMenu` a stiskni **Play**.
4. Vyber **Start Run → Tier 0 → Enter Dungeon**. V nabídce **Upgrades** lze za získané zlato nakupovat trvalá vylepšení.

| Vstup | Akce |
|---|---|
| W, A, S, D | Pohyb |
| Pravé tlačítko myši | Přesun k cíli |
| Levé tlačítko myši | Útok mečem nebo výběr v nabídce |
| P | Pozastavení a pokračování |

## Kde hledat herní logiku

- `Content/OurContent/Characters/Logic` obsahuje řízení vln, nepřátel a bossů.
- `Content/OurContent/Abilities` obsahuje schopnosti a jejich vylepšení.
- `Content/OurContent/Terrain` obsahuje generování částí mapy, staveb a vegetace.
- `Content/OurContent/Meta` obsahuje ukládání postupu mezi výpravami.
