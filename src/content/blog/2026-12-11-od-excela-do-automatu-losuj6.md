---
title: "Od Excela do automatu: jak powstał Losuj6"
description: "Dziesięć lat temu zaczął się od arkusza w Excelu. Dziś Losuj6 to retro automat Arcade 49 z historią 7 311 losowań Lotto, filtrami i kartami wszystkich 49 liczb, zbudowany razem z Claude."
date: 2026-12-11
category: artykul
tags: [losuj6, arcade-49, lotto, claude, analiza-danych]
draft: false
image: /blog/losuj6-naglowek.jpg
imageAlt: "Strona Arcade 49: retro automat losujący z bębnem i przyciskiem LOSUJ 6"
linkedin: "Od Excela do automatu: jak powstał Losuj6. Stary arkusz z wynikami Lotto zamienił się w retro automat Arcade 49 z historią 7 311 losowań od 1957 roku, filtrami i kartami wszystkich 49 liczb. Zbudowałem go razem z Claude. Zapraszam do lektury: https://www.unclekyoshi.is-not-a.dev/blog/2026-12-11-od-excela-do-automatu-losuj6/"
---

Zaczęło się od Excela. Jakieś dziesięć lat temu siedziałem nad arkuszem, do którego ręcznie wklepywałem wyniki Lotto. Po co? Dobre pytanie. Trochę z ciekawości, trochę z czystej analitycznej przekory. Chciałem po prostu zobaczyć, czy w tych liczbach jest jakiś porządek, czy to totalny chaos. Były kolumny, były formuły LICZ.JEŻELI, było formatowanie warunkowe, które kolorowało mi „gorące” liczby na czerwono. Wyglądało to jak każdy arkusz, który żyje za długo: dziesięć zakładek, połowa formuł się sypała, a jak coś dodałem, to coś innego przestawało działać.

I ten Excel sobie leżał. Co jakiś czas go odkurzałem, dopisywałem kilka losowań, patrzyłem na wykresy i zamykałem. Klasyka.

## Wchodzi Claude

W pewnym momencie pomyślałem: dobra, a gdyby z tego zrobić normalną stronę? Taką, na którą można wejść, poklikać i coś z tego mieć. Problem był taki, że ja jestem analitykiem, nie programistą od frontendów. Wiem, czego chcę, umiem to opisać, umiem napisać warunek w Pythone, umiem sprawdzić, czy liczby się zgadzają, ale klepanie całego portalu od zera to był dla mnie temat na „kiedyś”.

To „kiedyś” przyszło razem z Claude. Działało to mniej więcej tak: ja mówiłem, co ma być, jak ma działać i co mi się nie podoba, a Claude pisał kod, poprawiał, tłumaczył, dlaczego coś się wywala, i proponował rozwiązania, na które sam bym nie wpadł. Ja pilnowałem sensu i danych, on robotę techniczną. Trochę jak praca z bardzo cierpliwym programistą, który nie obraża się, kiedy dziesiąty raz mówisz „a jednak przesuń ten przycisk”.

Najpierw trzeba było ogarnąć dane. Mój stary Excel to było za mało, więc zebraliśmy pełną historię: w tej chwili portal ma 7 311 losowań Lotto 6 z 49, od 27 stycznia 1957 roku aż do teraz. Prawie 70 lat losowań w jednym miejscu. Mój arkusz by przy tym umarł.

Potem pojawił się pomysł na klimat. Skoro to ma być zabawa, a nie kolejny nudny serwis z tabelkami, to postawiłem na retro automat jak z gier arcade. Stąd nazwa Arcade 49, stąd sekcja „Automat” z wielkim przyciskiem NACIŚNIJ LOSUJ 6, stąd „PLAYER SELECT” z kartami wszystkich 49 liczb i tablica „High score”. Jest nawet muzyczka, którą można wyłączyć, jak komuś działa na nerwy. Jako gość, który lubi gry, nie mogłem sobie tego odmówić.

## Filtry, czyli tryb dla nerdów

Najwięcej zabawy (i najwięcej poprawek) było przy filtrach. Sam generator już na starcie ma kilka swoich reguł: waży liczby według tego, jak często padały w historii, pomija kombinacje, które już kiedyś wypadły od 1957 roku, i nie wypuszcza trzech kolejnych liczb pod rząd. Do tego jest suwak MOC STATYSTYK: od zera, czyli czystego losu, aż do trójki, gdzie generator bierze pod uwagę praktycznie tylko „legendy”, czyli liczby, które padały najczęściej.

A dla tych, którym to mało, jest TRYB EKSPERT. Domyślnie jest wyłączony, żeby nie straszyć ludzi, ale jak go włączysz, możesz zawęzić pulę kombinacji, na przykład po sumie liczb, po tym, ile ma być parzystych, czy po tym, jak „popularny” jest dany zestaw. Najfajniejsze w tym jest to, że przy każdym filtrze od razu widać dwie rzeczy: ile kombinacji zostaje w puli i jaki procent historycznych losowań przeszedłby przez taki filtr. Czyli od razu wiesz, czy nie przesadziłeś. Bo jak ustawisz filtr, przez który przeszło by 3% wszystkich losowań w historii, to sam widzisz, że to raczej słaby pomysł.

Filtry można łączyć, a te, które się nawzajem wykluczają, same się blokują, żeby nie dało się ustawić czegoś bez sensu. Jak się zakręcisz, jest przycisk „Wyłącz wszystkie” i wracasz do zera.

Wiadomo: filtry nie zwiększają szansy na wygraną. Każda z 13 983 816 kombinacji ma dokładnie taką samą szansę. Filtry są po to, żeby było ciekawiej i żeby zobaczyć, jak wyglądały historyczne losowania, a nie po to, żeby „przechytrzyć” maszynę.

## Statystyki, czyli każda liczba ma swoją kartę

To jest chyba moja ulubiona część, bo to właśnie było to, co lata temu próbowałem robić w Excelu, tylko teraz wygląda to jak należy. Każda z 49 liczb ma swoją kartę postaci, jak w grze. Na karcie są trzy główne statystyki:
- Poziom, czyli ile razy liczba padła od 1957 roku,
- Forma, czyli ile razy padła w ostatnich 100 losowaniach,
- Nieobecność, czyli ile losowań minęło od jej ostatniego pojawienia się.

Do tego karty mają rzadkość, zupełnie jak w karciankach: Legenda, Epicka, Rzadka, Zwykła i Underdog. Możesz je filtrować i sortować po numerze, poziomie, formie albo nieobecności. Każda liczba ma też swoją osobną podstronę, więc jak ktoś ma swoją „szczęśliwą” liczbę, może sobie wejść i zobaczyć jej całą historię.

![Karta liczby 17 w Arcade 49: legenda z 968 wystąpieniami, 13,24% losowań i wykresem po dekadach](/blog/losuj6-liczba-17.jpg)

*Karta liczby 17, „legendy” Losuj6: 968 wystąpień od 1957 roku i wykres częstości w kolejnych dekadach.*

## Na koniec

Losuj6 to dla mnie fajny przykład tego, jak stary pomysł, który latami kurzył się w arkuszu, może w końcu ożyć, jak dostaniesz do ręki odpowiednie narzędzie. Nie musiałem nagle zostać programistą. Musiałem wiedzieć, czego chcę, umieć to opisać i pilnować, żeby liczby się zgadzały. Resztę zrobiliśmy razem z Claude.

Jak macie chwilę, wpadnijcie na [losuj6.localplayer.dev](https://losuj6.localplayer.dev/), naciśnijcie wielki przycisk i pooglądajcie karty liczb. Tylko pamiętajcie: to projekt hobbystyczny, niezwiązany z Totalizatorem Sportowym, gra jest dla osób 18+, a historia liczb to historia, a nie prognoza. Bęben nie pamięta, co wylosował tydzień temu.
