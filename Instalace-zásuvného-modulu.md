## Zprovoznění Zásuvných modulů

Institut zásuvných modulů umožňuje rozšiřovat vlastnosti knihovního systému Koha dle specifických požadavků konkrétní knihovny. Zásuvný modul se instaluje prostřednictvím balíčku KPZ (Koha Plugin Zip), který obsahuje všechny potřebné soubory pro správné fungování modulu.

**POZOR: Pokud nepoužíváte instalační balíčky KohaCZ budete muse na svůj server vložit soubor, který umožní propojit Kohu a zásuvný modul. Jde o pay_api.zip a stáhnout jej můžete ze stejného místa jako samotný modul. Archiv rozzipujte a obsažený soubor zkopíujte do adresáře .../koha/svc/. Vlastníka (příkaz chown) a práva k souboru (příkaz chmod) definujte stejně, jako mají ostatní soubory v tomto adresáři. Tato procedura se vás netýká, pokud používáte balíček KohaCZ.**

Pro využití zásuvných modulů je nutné, aby správce systému tuto možnost povolil v nastavení.

Nejprve je zapotřebí provést několik změn ve vaší instalaci Kohy:

* V souboru koha-conf.xml změňte `<enable_plugins>0</enable_plugins>` na `<enable_plugins>1</enable_plugins>`
* Ověřte, že cesta k souborům ve složce `<pluginsdir>` existuje, je správná a že do této složky může webserver zapisovat
* Pokud je hodnota `<pluginsdir>` např. `/var/lib/koha/kohadev/plugins`, vložte následující kód do konfigurace webserveru:
```
Alias /plugin/ "/var/lib/koha/kohadev/plugins/"
<Directory "/var/lib/koha/kohadev/plugins">
  Options +Indexes +FollowSymLinks
  AllowOverride All
  Require all granted
</Directory>
```
* Načtěte aktuální konfiguraci webserveru příkazem `sudo service apache2 reload`

Jakmile je nastavení připraveno, budete potřebovat změnit systémovou konfigurační hodnotu UseKohaPlugins v administraci Kohy. Na stránce Nástroje pak najdete odkaz Zásuvné moduly. Aktuální verzi pluginu [stahujte v sekci Releases](https://github.com/open-source-knihovna/SmartWithdrawals/releases).

## Nastavení specifické pro modul GoPay
**Vyžaduje Kohu verze 16.05 a vyšší.**

Zpět na [rozcestník](https://github.com/open-source-knihovna/GoPay/wiki)