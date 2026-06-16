# CRM OZE

Pierwsza wersja MVP CRM dla firmy OZE: sprzedaż PV, magazynów energii i pomp ciepła + zarządzanie realizacją/montażami.

## Moduły

- Dashboard zarządu
- Leady
- Klienci
- Inwestycje
- Produkty: PV, magazyny energii, pompy ciepła
- Zaliczki i płatności końcowe
- Harmonogram montaży
- Checklisty realizacji: zaliczka, towar, termin, protokół, płatność 100%, OSD, PSP, dotacje
- Dokumenty
- Dotacje
- Zadania
- Role użytkowników

## Uruchomienie lokalnie

```bash
cp .env.example .env
npm install
npm run prisma:generate
npm run prisma:migrate -- --name init
npm run prisma:seed
npm run dev
```

Aplikacja będzie dostępna pod adresem:

```bash
http://localhost:3000
```

## Baza danych

Domyślnie projekt używa PostgreSQL. Ustaw `DATABASE_URL` w pliku `.env`.

## Następne kroki

- Logowanie i sesje użytkowników
- Formularze tworzenia leadów i inwestycji
- Edycja checklisty realizacji
- Upload dokumentów
- Automatyzacje i alerty
- Integracje: Facebook Lead Ads, formularze WWW, VoIP, SMS, e-mail
