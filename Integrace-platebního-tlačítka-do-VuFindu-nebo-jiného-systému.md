## Popis nutných parametrů
Aby došlo k autorizaci požadavku a přesměrování na platební bránu je nutné vyplnit parametry:

* _userid_ - uživatelské jméno existujícího účtu v systému Koha
* _password_ - odpovídající heslo účtu v systému Koha
* _secretKey_ - klíč přidělený v konfiguraci platebního modulu
* _patron_ - systémový identifikátor čtenáře
* _returnUrl_ - návratové URL (sem bude prohlížeč přesměrován po dokončení platby)

Příklad kódu, který integruje tlačítko pro zaplacení. Ideální je umístit jej do konta uživatele na stránku se seznamem plateb.

```html
<html>
<body>
  <?php
    $userid = "TEST";
    $password = "*****";
    $patron = "1";
    $returnUrl = "http://URL_vaseho_vufindu/test/gopay";
    $secretKey = "tajny_klic";
    $hmac = hash_hmac('sha256', "$userid|$password|$patron|$returnUrl", $secretKey);
  ?>
  <form method="post" action="http://URL_vasi_kohy/cgi-bin/koha/svc/pay_api">
    <input type="hidden" name="userid" value="<?= $userid ?>">
    <input type="hidden" name="password" value="<?= $password ?>">
    <input type="hidden" name="patron" value="<?= $patron ?>">
    <input type="hidden" name="return_url" value="<?= $returnUrl ?>">
    <input type="hidden" name="hmac" value="<?= $hmac ?>">
    <input type="submit" value="Zaplatit">
  </form>
</body>
</html>
```