## Pojęcia

Przez komponent rozumiem zestaw klas - widok, kontroler do widoku, modele, które wspólnie implementują pewną fukcjonalność, np. tworzenie dokumentów.

## Główna procedura

Sercem programu jest... klasa Program, dokładnie metoda main().
Tam odpalany jest konstruktor klasy Program, powstaje jedyna instancja klasy.
Metodę main() należy rozumieć jako skrypt rozruchowy programu, który powienien tworzyć wszystkie niezbędne instancje
kontrolerów i ewentualnie współdzielonych przez nie modeli (modele "na wyłączność" można utworzyć w konstruktorze kontrolera). Wspomniany konstruktor klasy Program oczekuje jako parametrów właśnie utworzonych kontrolerów - aby Twój komponent zadziałał, dopisz go do listy argumentów konstruktora, wówczas ten dopisze go do zakładek.

Twórca komponentu powienien dopisać odpowiednie wywołania w procedurze main() w miarę potrzeb, ale nie ruszać reszty klasy Program. W razie obaw, piszcie do 

Odpowiedzialnością konstruktora kontrolera (pisze go autor komponentu) jest utworzenie instancji widoku z nim powiązanego oraz potrzebnych modeli. Jeżeli ten sam model jest współdzielony przez kontrolery, utwórz instancję bezpośrednio w Program.main() i wyślij jako parametr do konstruktorów.

## Kontroler

W proponowanej architekturze ma duże znaczenie dla inicjalizacji systemu.
Udostępnia dwie rzeczy istotne dla programu: swój widok oraz przyjazną dla użytkownika nazwę, wyświetlaną na górze zakładki.
Konstruktor (podklasy) kontrolera inicjuje konstrukcję widoku oraz wiąże go z modelem, w razie potrzeby - to tutaj należy odpalić rejestrację widoków w listach obserwatorów modeli.
W zasadzie kontroler powienien implementować rozmaite Listenery i jako taki wysyłać się jako parametr do konstruktora widoku, ewentualnie można otwarzyć dedykowane klasy nasłuchujące zdarzeń użytkownika i je wysłać jako parametry dal konstrukcji widoku.

## Widok

Widok jest trochę inteligentniejszym JPanelem. W konstruktorze należy utowrzyć wszystkie kontrolki i labelki GUI i je umieścić na panelu-widoku w ergonomiczny sposób. Konstruktor może przyjmować jako parametry takie rzeczy jak listenery i je rejestrować w kontrolkach, a także modele, jeśli zachodzi potrzeba ich rozróżniania i podejmowania różnych zachowań zależnie od instancji modelu. Ważną rzeczą jest metoda update(). Jest zawsze odpalana zdalnie, pośrednio przez model, gdy coś się w nim zmieni. Wówczas należy wykonać niesbędnych modyfikacji wyświetlanej na panelu zawartości. *Na upartego, widok może być jednocześnie kontrolerem, wówczas ma obowiązki obydwu.*

## Model

Modele należy pisać tak, żeby nie miały zależności od widoków, kontrolerów, etc. Modele powinny być nieświadome tego, w jakim matriksie żyją... Modele to klasy reprezentujące dane. Mogą stanowić na przykład proxy do rzeczywistego rekordu w bazie danych, tak, by ani widok, ani kontroler nie zawracał sobie głowy zapytaniami bazy.
Takie proxy samo będzie się łączyć i łądować dane z/do bazy. Z uwagi na to, może być konieczne utworzenie jakichś globalnie istniejących obiektów służących do łaczenia się z bazą. Umówmy się, że w takim przypadku zrobimy specjalną klasę singletonową z wszystkimi potrzebnymi rzeczami, tak by każde takie proxy mogło się połączyć. *Ostatnie uwagi mogą nie mieć zastosowania, jeżeli użyjemy jakiegoś zaaawansowanego frameworka do __Object Relational Mapping__, jak Hibernate lub coś podobnego, ale mogę się mylić.*

## Pytania?

Pytania słać do twórcy tej architektury, M. Pyzika. W miarę ujawniania niedciągnięc i niejasności ta strona wiki i sam projekt może ulec ulepszeniom.