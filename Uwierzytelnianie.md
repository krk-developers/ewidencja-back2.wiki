Wszystkie zasoby w aplikacji wymagają uwierzytelnienia.

Użytkownik, zakładając konto, otrzymuje token.
Jest to przypadkowy ciąg znaków o długości równej 60.
Token jest przechowywany w bazie danych.
Po zalogowaniu się, użytkownik zostaje przekierowany na podstronę home, gdzie do przeglądarki, wysyłany jest nagłówek z tokenem.
Nazwa nagłówka: API-Token.
Token zapisywany jest również w ciastku, pod nazwą rectok. (Od record token)
Czas trwania ciastka wynosi obecnie 60 minut. Jest to wartość do celów testowych.
Długość ważności ciastka, w działającej aplikacji, prawdopodobnie powinna być dłuższa.
Ciastko jest zaszyfrowane i podpisane cyfrowo. Manipulowanie nim, w celu przejęcia tokenu jest bezskuteczne.

Aplikacja korzystająca z zasobów, musi podać wartość tego tokenu, wysyłając go w nagłówku żądania.
Może to wyglądać w ten sposób -
Authorization: "Bearer {api-token}"
