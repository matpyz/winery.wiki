Witam serdecznie kolegów winiarzy!

## Jak tego używać?

Masz przed sobą nasze wspólne repozytorium i być może zadajesz sobie powyższe pytanie.
Śpieszę z odpowiedzią.

### Wstępna Konfiguracja

Najpierw upewnij się, że masz skonfigurowany klucz RSA, czyli masz klucz prywatny w ~/.ssh a klucz publiczny na githubie.
Masz wlasny klucz RSA podpiety do konta? Swietnie, git bedzie mogl cie laczyc z repo przez protokol ssh.

Odpal terminal i przejdź do jakiegoś folderu, np. ~/Documents.
Wpisz tam 'git clone git@github.com:mpyzik/winery.git'.
Efekt powinien być taki, ze skopiowałeś wlaśnie repozytorium do folderu winery w folderze bieżacym.
Ponadto, wie już ono, gdzie jest jego oryginalna wersja.

Niestety, nie mozesz jeszcze wysyłać modyfikacji do wspolnego repo.
Musisz najpierw uzyskać do tego uprawnienia od administatora repo, innymi słowy, zagadnij go na korytarzu, telefonicznie, lub listownie.

### Co dalej?

Dowiedz sie, co sie stanie, gdy odpalisz program *git* z argumentami:
 * branch - tworzy/usuwa galaz (raczej nie uzywac samowolnie, by nie robic balaganu)
 * checkout - zmienia aktywna (aktualnie pokazywana) galaz
 * add - zaznacza pliki, ktorych zminay chcesz zaraz zapamietac
 * commit - po uzyciu add mozna zapisac zmiany ta komeda i nadac im zbiorczy opis
 * push - wysyla zapamietane lokalne zmiany do zdalnego repo (tego tutaj)
 * fetch - sciaga zmiany z glownego repo do lokalnego (uzyj tego przed rozpoczeciem pracy)
 * pull - to co fetch, ale jeszcze od razu przechodzi do nowej wersji (o ile sie da tak latwo)

Niestety, czesem dwie osoby zmienia ten sam plik. Do takich nieszczesc wymyslono ponizsze narzedzia:
 * merge - laczenie skonfliktowanych wersji projektu (grubsza sprawa, obys nie musial z tym walczyc)
 * rebase - do rozwiazywania latwych, wrecz pozornych konfliktow (choc moze tez napsuc)

## Galezie

Doswiadczenie uczy, ze kazdy "feature" powinien byc rozwijany w innej galezi, a zatem uprasza sie, by:
 * nie rzucac pull request na galaz master bez dobrego powodu - ta galaz jest glowna i ma zawierac tylko stabilny kod
 * kazda z dwoch grup miala swoja galaz, ktorych zawartosc bedzie czasem synchronizowana z masterem
 * kazda z podgrup pracujacych nad pewna fukcjonalnoscia miala oddzielna galaz, synchronizowana z galezia grupy raczej pod koniec prac nad funkcjonalnoscia, a nie co chwilę
