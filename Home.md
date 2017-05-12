- duplicated code - zduplikowany if i else (wyciagnac do metody czesc wspolna),
- long method - metoda ma zbyt wiele odpowiedzialnosci (rozbicie ifa na dwie metody, osobna metoda do logowania)
- long parameter list (parametr podstawa moglby zostac zastapiony polem)
- comments - zmiana naz pol na bardziej opisowe
- data clumps - utworzenie klasy zawierajacej pola ze skladkami
- shotgun surgery - wartosci procentowe dla skladek (wyciagnac do pol)
------------
klasa umowa -> praca/zlecenie (zawiera obliczenia)
klasa abstrakcyjna do loggera umow
klasa io
------------
napisac co i jak zmienic (model?) + implementacja i testy