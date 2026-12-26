# Wyścig słów

Gra dla 2–10 osób na jednym telefonie. Statyczny prototyp HTML, bez instalacji i backendu.

## Uruchomienie
Otwórz index.html lub podłącz repozytorium do Netlify (publish directory: `.`; bez komendy build).

## Słownik
Wybierz plik TXT UTF-8 z listą słów SJP.PL: https://sjp.pl/sl/growy/ . Sprawdź warunki licencji przed redystrybucją. Słownik nie jest dołączony. Wczytywanie tylko w bieżącej sesji strony.

## Zasady prototypu
7 liter, dokładnie 2 samogłoski (Y liczone jako samogłoska), punkty literowe jak w polskim Scrabble, bez premii za planszę i wszystkie litery. Pierwsza poprawna odpowiedź startuje 60 sekund; następne odnawiają czas. Na wpisanie 20 sekund; zegar rundy nie biegnie podczas wpisywania. Wyniki lokalne w localStorage.

## Ograniczenia
Brak multiplayer online, serwera i synchronizacji. Tryb próbny ma bardzo mały słownik. Brak automatycznego wczytywania słownika. Nie używać wyników trybu próbnego jako pełnej walidacji językowej.


## Adres strony
https://slowa.racibo.pl
