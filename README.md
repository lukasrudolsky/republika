# dobyj.cz — prototyp

Klikatelný prototyp mapy krajů České republiky. Jeden statický HTML soubor, žádný build, žádné závislosti.

## Spuštění lokálně

```bash
python3 -m http.server 8000
```

Pak otevři http://localhost:8000

## Co to dělá

- 14 krajů na SVG mapě, volné jsou šrafované
- klik na kraj (nebo řádek v tabulce) otevře detail v panelu
- „Dobýt / Přebít“ otevře formulář: částka, název projektu, odkaz, popisek, barva
- minimální příhoz = aktuální částka +10 %, nejméně o 50 Kč; volný kraj startuje na 100 Kč
- držitel má 48 h zámek, po něj ho nikdo nepřebije

Data jsou smyšlená a drží se jen v paměti stránky — po refreshi se vše vrátí do výchozího stavu.
