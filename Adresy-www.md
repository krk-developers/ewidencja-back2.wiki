# Dostępne zasoby

##### Wszystkie typy wydarzeń:
[get] [https://ewidencja.vipserv.org/backend/public/api/legends](https://ewidencja.vipserv.org/backend/public/api/legends)

##### Dodawanie typu wydarzenia
[post] [https://ewidencja.vipserv.org/backend/public/api/legends](https://ewidencja.vipserv.org/backend/public/api/legends)
###### Oczekiwane dane: name, display_name, description, working_day.

##### Usuwanie typu wydarzenia
[delete] [https://ewidencja.vipserv.org/backend/public/api/legends{legend}](https://ewidencja.vipserv.org/backend/public/api/legends/1)

***

##### Wszystkie typy użytkowników:
[get] [https://ewidencja.vipserv.org/backend/public/api/user_types](https://ewidencja.vipserv.org/backend/public/api/user_types)

***

##### Wszystkie województwa:
[get] [https://ewidencja.vipserv.org/backend/public/api/provinces](https://ewidencja.vipserv.org/backend/public/api/provinces)

***

##### Wszyscy użytkownicy aplikacji:
[get] [https://ewidencja.vipserv.org/backend/public/api/users](https://ewidencja.vipserv.org/backend/public/api/users)

***

##### Wszyscy pracodawcy:
[get] [https://ewidencja.vipserv.org/backend/public/api/employers](https://ewidencja.vipserv.org/backend/public/api/employers)

##### Dodawanie pracodawcy:
[post] [https://ewidencja.vipserv.org/backend/public/api/employers](https://ewidencja.vipserv.org/backend/public/api/employers)
###### Oczekiwane dane: name, email, password, password_confirmation[, company, nip, street, zip_code, city, province_id]

##### Edycja pracodawcy:
[put] [https://ewidencja.vipserv.org/backend/public/api/employers/{employer}](https://ewidencja.vipserv.org/backend/public/api/employers/1)
###### Oczekiwane dane: name, lastname, company, nip, street, zip_code, city, province_id

##### Usuwanie pracodawcy:
[delete] [https://ewidencja.vipserv.org/backend/public/api/employers/{employer}](https://ewidencja.vipserv.org/backend/public/api/employers/1)

##### Dodawanie pracownika do pracodawcy:
[post] [https://ewidencja.vipserv.org/backend/public/api/employers/{employer}/workers](https://ewidencja.vipserv.org/backend/public/api/employers/1/workers)
###### Oczekiwane dane: employer_id, worker_id, contract_from, contract_to, part_time

##### Usuwanie pracownika z listy zatrudnionych u pracodawcy:
[delete] [https://ewidencja.vipserv.org/backend/public/api/employers/{employer}/workers/{worker}](https://ewidencja.vipserv.org/backend/public/api/employers/1/workers/1)

***

##### Wszyscy pracownicy:
[get] [https://ewidencja.vipserv.org/backend/public/api/workers](https://ewidencja.vipserv.org/backend/public/api/workers)

##### Dodawanie pracownika:
[post] [https://ewidencja.vipserv.org/backend/public/api/workers](https://ewidencja.vipserv.org/backend/public/api/workers)
###### Oczekiwane dane: name, email, password, password_confirmation, [lastname, pesel, equivalent, equivalent_amount, effective]

##### Edycja pracownika:
[put] [https://ewidencja.vipserv.org/backend/public/api/workers/{worker}](https://ewidencja.vipserv.org/backend/public/api/workers/1)
###### Możliwe dane: name, lastname, pesel, equivalent, equivalent_amount, effective

##### Usuwanie pracownika:
[delete] [https://ewidencja.vipserv.org/backend/public/api/workers/{worker}](https://ewidencja.vipserv.org/backend/public/api/workers/1)

##### Dodawanie pracodawcy do pracownika:
[post] [https://ewidencja.vipserv.org/backend/public/api/workers/{worker}/employers](https://ewidencja.vipserv.org/backend/public/api/workers/1/employers)
###### Oczekiwane dane: employer_id, worker_id, contract_from, contract_to, part_time
###### contract_from w formacie YYYY-MM-DD, contract_to ustawiony na pusty ciąg oznacza umowę bezterminową, part_time to wartość ze zbioru: 0.25, 0.5, 0.75, 1
***
##### Dni ustawowo wolne od pracy:
[get] [https://ewidencja.vipserv.org/backend/public/api/public_holidays](https://ewidencja.vipserv.org/backend/public/api/public_holidays)

##### Najbliższy dzień ustawowo wolny od pracy:
[get] [https://ewidencja.vipserv.org/backend/public/api/nearest_public_holidays](https://ewidencja.vipserv.org/backend/public/api/nearest_public_holidays)

***

##### Wszystkie wydarzenia:
[get] [https://ewidencja.vipserv.org/backend/public/api/events](https://ewidencja.vipserv.org/backend/public/api/events)

##### Dodawanie wydarzenia:
[post] [https://ewidencja.vipserv.org/backend/public/api/events](https://ewidencja.vipserv.org/backend/public/api/events)
###### Oczekiwane dane: legend_id, worker_id, start, end, [title]

##### Usuwanie wydarzenia:
[delete] [https://ewidencja.vipserv.org/backend/public/api/events/{event}](https://ewidencja.vipserv.org/backend/public/api/events/1)

##### Wydarzenia dla konkretnego pracownika:
[get] [https://ewidencja.vipserv.org/backend/public/api/workers/{worker}](https://ewidencja.vipserv.org/backend/public/api/workers/1)

***

##### Pracownicy konkretnego pracodawcy:
[get] [https://ewidencja.vipserv.org/backend/public/api/employers/{employer}](https://ewidencja.vipserv.org/backend/public/api/employers/1)

##### Wydarzenia konkretnego pracodawcy i pracownika:
[get] [https://ewidencja.vipserv.org/backend/public/api/employers/{employer}/workers/{worker}](https://ewidencja.vipserv.org/backend/public/api/employers/1/workers/2)