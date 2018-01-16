## Výběr platební metody

Prvník krokem je výběr platební metody. Můžete si předem nadefinovat jen ty, které chcete skutečně nabízet. Ideální je volit "rychlé metody". Mezi ně patří platba kartou nebo rychlý převod z účtu.

![Platebni metody](https://www.koha.cz/images/go_pay/GoPay_platebni_metoda.png)

## Shrnutí objednávky

Po kliknutí na tlačítko "Objednávka" se zobrazí shrnutí, kde jsou zobrazeny jednotlivé položky, za které uživatel platí a celková nezaokroulená částka. Před platbou dojde k zaokrouhlení na celé koruny.

![Shrnuti objednavky](https://www.koha.cz/images/go_pay/GoPay_objednavka.png)

## Zadání platebních údajů

Následně je uživatel vyzván k zadání platebních údajů. Zde je zobrazený příklad pro platební kartu. Uživatel si může jednou zadnou kartu uložit a při příštích platbách opisuje jen bezpečnostní CVC kód.

![Platebni udaje](https://www.koha.cz/images/go_pay/GoPay_udaje_o_karte.png)

Po kliknutí dojde k přesměrování na 3D Secure server, pokud jej karta podporuje. U jiných platebních metod většinou dojde k přesměrování na rozhraní dané služby, kde je umožněno dokočení platby.
V případě, že vše proběhne bez chyb, je platba potvrzena a projeví se okamžitě v knihovním systému jako uhrazená. Jen pro upřesnění, do platby jsou vždy zahrnuty všechny dosud neuhrazené položky. Uživatel nemá možnost vybírat, které položky chce uhradit. 

## Úspěšné zaplacení
V případě, že autorizace platby proběhne na straně vydavatele úspěšně, dojde k zaplacení a návratu do prostředí konta uživatele. Zobrazí se také okno, povrzující úspěšné uhrazení poplatků.
![Potvrzeni uspesnosti platby](https://www.koha.cz/images/go_pay/gopay_uspech.png)

## Chyba při platbě
V případě, že autorizace neproběhne úspěšně, bude zobrazeno okno upozorňující na chybu.

![Chyba pri platve](https://www.koha.cz/images/go_pay/gopay_chyba.png)


Zpět na [rozcestník](https://github.com/open-source-knihovna/GoPay/wiki)