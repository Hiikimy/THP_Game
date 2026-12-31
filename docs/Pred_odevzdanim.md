# DuskBound – kontrola před odevzdáním

Pro odevzdání použijte [větev MrA/ambience](https://github.com/Hiikimy/THP_Game/tree/MrA/ambience). Výchozí větev main má jiný obsah.

## Stav projektu

1. **Prostředí.** Z původních 176 chybějících souborů mělo 28 přímé odkazy z projektu. Konfigurace v `DefaultEngine.ini` je přesměrovává na 27 vlastních modelů a materiál v `CourtyardKit`. Tím odpadá i dalších 148 nepřímých závislostí. Vzhled ruin a dekorací se může lišit od snímků v dokumentaci. [Přehled náhrad](Zavislosti.csv) uvádí původní cesty a jejich použití.
2. **Lokální boss odstraněn.** Při startu mapy v PIE už není žádný předem umístěný Elder Treant. Plánované vyvolání v čase 10:00 zůstalo beze změny. Při testu pohybu skrz kořen se hráč zastavil po 265 cm, boss prošel celou trasu 700 cm. Plný průchod do druhého bosse ještě ověřte v odevzdávané verzi.
3. **Vzhled a zvuk mapy.** Větev obsahuje i aktéry `PostProcessVolume` a `AmbientSound`.
4. **Aktuální verze.** Místní balíček ve složce `Windows` je ze 14. 12. 2026 a předchází pozdějším změnám nepřátel i vegetace. Pokud budete předvádět spustitelnou verzi, připravte nový Shipping build pro Windows a vyzkoušejte ho mimo editor. Nepřepisujte poslední funkční build, dokud nový neprojde kontrolou.

## Dokončení dokumentace

- [ ] Doplňte jména obou autorů na titulní straně [PDF](DuskBound.pdf). Uložte kopii a po otevření zkontrolujte české znaky. Pokud prohlížeč PDF nezachová diakritiku, použijte následující postup.
- [ ] Alternativně otevřete [HTML](DuskBound.html) lokálně v Chromu nebo Edge, klikněte na jména a vyberte **Uložit jako PDF**. Zvolte A4, 100 %, žádné okraje, zapnutou grafiku pozadí a vypnutá záhlaví a zápatí. Zapsaná jména zůstávají v otevřené stránce pouze do jejího obnovení.
- [ ] Ověřte, že odkaz v PDF vede k odevzdávané verzi. Buď ji zpřístupněte na výchozí větvi, nebo přiložte i přímý odkaz na správnou větev či revizi.
- [ ] Zkontrolujte pravidla školy pro uvedení převzatých assetů a využití AI. Doplňte názvy autorů a odkazy z vlastní knihovny tam, kde jsou vyžadovány.

## Závěrečný test v čisté kopii

| Scénář | Očekávaný výsledek |
|---|---|
| Otevřít projekt bez místních složek Saved a Intermediate | Mapy se načtou bez hlášek o chybějících balíčcích. Sloupy, zdi, materiály, vegetace a zvuk prostředí fungují. |
| Spustit Tier 0 z menu | Hráč začíná bez testovacího bosse. Fungují oba způsoby pohybu, útok, pauza a návrat ze hry. |
| Získat dvě různá kouzla | Před prvním bossem nelze získat třetí různé kouzlo. Vylepšení stávajících zůstávají dostupná. |
| Porazit bosse v čase 05:00, 10:00 a 15:00 | Čas během souboje stojí a po vítězství pokračuje. Po každém bossovi se limit kouzel zvýší o jedno místo. |
| Zasáhnout kořeny Elder Treanta | Po zničení kořene nevzniká chyba přístupu k neplatnému cíli. |
| Dohrát výpravu a vyzkoušet také prohru | Zobrazí se příslušný výsledek. Zlato i zakoupená vylepšení se po restartu správně obnoví. |

**Co už bylo ověřeno.** V editoru se načetlo menu, volba obtížnosti a herní mapa. Klávesa P zobrazila pauzu. Začátek souboje s Treantem zachycují snímky v PDF. Kontrola neobsahovala celý osmnáctiminutový průchod, nový distribuční build ani spuštění na jiném počítači.

**Diagnostika.** Editor hlásil i starší varování o chybějících identifikátorech komentářů a dvě blíže neurčená selhání automatických kontrol při startu. Pomocný proces pro čtení dat skončil po vypsání hodnot chybou v Pythonu. Obě samostatné relace editoru pro snímky hry se zavřely korektně. Před vydáním projděte výstup balení a odlište chyby načítání assetů od těchto hlášení.
