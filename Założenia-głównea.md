* Co: Gra na komputery osobiste;
* System: Windows 10;
* Język programowania: C++, (opcjonalnie) hlsl;
* IDE: Visual Studio;
* API: DirectX 12;
* Gatunek: Przygodowy, point and click;

***

Właściwości techniczne projektu:
* Silnik gry własnego wykonania:
     1. Silnik graficzny oparty na DirectX 12;
         - renderowane scen 2D złożonych z warstwy tła i 3-4 warstw interakcji;
         - prosty kontroler animacji wrażliwej na kontekst;
         - grafika i animacja oparta na obrazach sprite;
         - (opcjonalnie) pixel shader;
     2. Kontroler zdarzeń audio dla wrażliwych na kontekst efektów dźwiękowych; 
     3. Obsługa I/O, (opcjonalne) zapis gry;
     4. Prosty logger zwracający informacje minimum o czterech stopniach (FATAL, ERROR, WARN, INFO);
     5. (opcjonalne) Prosty edytor poziomów - pokoi;

***

Opis gry:
Celem gry jest rozwiązanie 4 głównych zagadek w określonym limicie czasowym. Istnieje jedno dodatkowe zadanie. 
Zagadki rozmieszczone są pojedynczo, w czterech pokojach rozmieszczonych w czterech kierunkach, połączonych z jednym pokojem, Hub'em.
Gracz zostaje umieszczony w Hub'ie, ma dowolność kolejności rozwiązywania. Każdy pokój ma swój odmienny styl, klimat. Gracz ma możliwość przechowania przedmiotów i używania ich na obiektach interaktywnych w celu wykonania zadań. Do wykonania zadania dodatkowego wymagane jest użycie przedmiotów z każdego pokoju w innym.  