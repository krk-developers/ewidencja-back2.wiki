Wszystkie zasoby w aplikacji wymagają uwierzytelnienia.

Użytkownik, zakładając konto, otrzymuje token.
Jest to przypadkowy ciąg znaków o długości równej 60.
Token jest przechowywany w bazie danych.
Po zarejestrowaniu się, użytkownik zostaje przekierowany na podstronę home, gdzie do przeglądarki, wysyłany jest nagłówek z tokenem, jak również uprawnienia.
Nazwa nagłówka z tokenem: API-Token.
Nazwa nagłówka z uprawnieniami: User-Type.
Token i uprawnienia zapisywane są także w ciastku, pod nazwą **rectok** (od record token) i **usertype**.
Możliwe uprawnienia: **superadmin, admin, employer, worker**.
Czas trwania ciastka wynosi obecnie 60 minut. Jest to wartość do celów testowych.
Długość ważności ciastka, w działającej aplikacji, prawdopodobnie powinna być dłuższa.
Ciastko jest zaszyfrowane i podpisane cyfrowo. Manipulowanie nim, w celu przejęcia tokenu jest bezskuteczne.

Aplikacja korzystająca z zasobów, musi podać wartość tego tokenu, wysyłając go w nagłówku żądania.
Może to wyglądać w ten sposób -
Authorization: "Bearer {api-token}"

### Proponowany scenariusz uwierzytelnienia:
* Użytkownik wchodzi na dowolną podstronę aplikacji. Ta sprawdza ważność tokenu zapisanego w ciastkach. W przypadku sukcesu, pobiera oczekiwane przez użytkownika dane.
* Gdy token wygasł, użytkownik zostaje przekierowany na podstronę logowania. Po zalogowaniu się, przeglądarka zyskuje nagłówki i ciastka, w których jest zapisany token i uprawnienia.
Wówczas może pobrać oczekiwane prze użytkownika programu dane.
