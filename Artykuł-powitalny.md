Witam serdecznie kolegów winiarzy!

## Jak tego używać?

Masz przed sobą nasze wspólne repozytorium i być może zadajesz sobie powyższe pytanie.
Śpieszę z odpowiedzią.

### Wstępna Konfiguracja

Najpierw upewnij się, że masz skonfigurowany klucz RSA, czyli masz klucz prywatny w ~/.ssh a klucz publiczny na githubie.
Masz wlasny klucz RSA podpiety do konta? Swietnie, git bedzie mogl cie laczyc z repo przez protokol ssh.

Odpal terminal i przejdź do jakiegoś folderu, np. ~/Documents.
Wpisz tam 'git clone git@github.com:mpyzik/winery.git'.
Efekt powinien być taki, ze skopiowałeś właśnie repozytorium do folderu winery w folderze bieżacym.
Ponadto, wie już ono, gdzie jest jego oryginalna wersja.

Niestety, nie mozesz jeszcze wysyłać modyfikacji do wspolnego repo.
Musisz najpierw uzyskać do tego uprawnienia od administatora repo, innymi słowy, zagadnij go na korytarzu, telefonicznie, lub listownie.

### Co dalej?

Dowiedz się, co się stanie, gdy odpalisz program *git* z argumentami:
 * branch - tworzy/usuwa gałąź (raczej nie używać samowolnie, by nie robić bałaganu)
 * checkout - zmienia aktywną (aktualnie pokazywaną) gałąź
 * add - zaznacza pliki, których zmiany chcesz zaraz zapamiętać
 * commit - po użyciu add można zapisać zmiany tą komendą i nadać im zbiorczy opis
 * push - wysyła zapamiętane lokalnie zmiany do zdalnego repo (tego tutaj)
 * fetch - sciąga zmiany z glównego repo do lokalnego
 * pull - to samo, co fetch, ale jeszcze od razu przechodzi do nowej wersji

Niestety, czesem dwie osoby zmienią ten sam plik. Do takich nieszczęść wymyślono poniższe narzędzia:
 * merge - łaczenie skonfliktowanych wersji projektu (grubsza sprawa, obyś nie musiał z tym walczycć
 * rebase - do rozwiązywania pewnego rodzaju łatwych, wręcz pozornych konfliktów (choć może też napsuć)

## Gałęzie

Doświadczenie uczy, ze każdy _feature_ powinien byc rozwijany w innej gałęzi, a zatem uprasza się, by:
 * nie pushować na gałąź master bez dobrego powodu - ta gałąź jest główna i ma zawierać tylko stabilny kod
 * każda z dwóch grup miała własną gałąź, której zawartość będzie czasem synchronizowana z masterem
 * każda z podgrup pracujących nad pewną fukcjonalnościa miała oddzielną gałąź, synchronizowaną z gałęzią grupy raczej pod koniec prac nad funkcjonalnością, a nie co chwilę
