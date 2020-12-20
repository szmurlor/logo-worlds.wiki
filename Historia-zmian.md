**v1.2** (20.12.2020)

* Poprawka błędu [#3](https://github.com/szmurlor/logo-worlds/issues/3) - niezgodność nazwy atrybutu `fields` z biblioteką `flask-restx`; pole zmienione na `list`

**v1.1** (17.12.2020)

* Poprawka błędu związanego z wchodzeniem do świata gdy pierwsza część nazwy pasowała do innego świata. Zlikwidowane sprawdzanie świata w trakcie pisania.
* Poprawka błędu związanego z resetowaniem świata - teraz czyszczony jest również board.
* Poprawka rejestrowania kroku gdy ktoś chce wejść na ścianę. Wcześniej nic to nie kosztowało.