Code smells: 
- duplicated code - zduplikowany kod wewnątrz bloku if/else (wyciągnąć do osobnej metody część wspólną),
- long method - metoda ma zbyt wiele odpowiedzialności (osobna klasa dla warstwy prezentacji, przyjmowania danych, klasy umów),
- long parameter list (parametr podstawa mógłby zostać zastąpiony polem),
- comments - zmiana nazw pól na bardziej opisowe, usunięcie komentarzy, które nic nie wnoszą,
- data clumps - utworzenie klasy zawierającej pola ze składkami,
- shotgun surgery - wartości procentowe dla składek (wyciągnąć do pól).

Struktura projektu:
- klasa umowa, po której dziedziczyć będą klasy umowy o pracę oraz umowy o zlecenie zwierające obliczenia składek,
- abstrakcyjna klasa dla warstwy prezentacji zawierająca domyślną implementację przedstawienia wyników,
- klasa przyjmująca dane od użytkownika i przekazująca je do klas odpowiedzialnych za obliczenia.

Praca do wykonania:
- raport jakie zapachy znaleźliśmy i w jaki sposób mamy zamiar je usunąć,
- przedstawić nowy model struktury projektu,
- zrefaktoryzować projekt i dopisać do niego testy.

