Zdecydowałem się na rejestrację i logowanie w PHP ze względu na:
1. szybkość napisania aplikacji, 
2. niezależny rozwój aplikacji.

Nic nie stoi na przeszkodzie, aby w przyszłości, gdy aplikacja się sprawdzi, rejestracja i logowanie, było wykonane w JavaScript lub innej, dowolnej technologii.
Z drugiej strony, program może być rozwijany w PHP.

Uważam, że nie złamałem żadnego z wzorców projektowych, w tym podziału na frontend i backend.
Wiele frameworków, w tym, Symfony i Laravel, mające największy udział w rynku, jako najprostszy sposób na autoryzację, podaje właśnie powyższy.

Docelowo, do autoryzacji, chciałbym użyć biblioteki [OAuth 2.0 Server](https://oauth2.thephpleague.com/), która jest zaimplementowana w [Laravel Passport](https://laravel.com/docs/5.8/passport) i korzysta z komponentów Vue.
Jest to autoryzacja wymagająca większych nakładów czasowych stąd moja decyzja o odroczeniu jej na dalszą perspektywę.
