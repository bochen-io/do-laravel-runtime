# hotfix-MS-64-php-8.5.14

Zmiany z gałęzi hotfix/MS-64-php-8.5.14 (raport `.reports/changes/MS-64.md`, sekcja „Aktualizacja”).

## MS-64: PHP 8.4.29 / 8.5.14 (wydanie bezpieczeństwa z 17.12)

| Gałąź | Było | Jest |
|---|---|---|
| php8.4 | 8.4.28 | 8.4.29 |
| php8.5 | 8.5.13 | 8.5.14 |

Zmienia się tylko przypięta wersja patcha w macierzy CI. OpenSwoole, Composer, Node i ustawienia ini bez zmian.

Ryzyko: średnie (interpreter pod produkcjami Manufaktury i lupusa), wydanie patchowe. Konsumenci przypinają tag, więc nic nie zmienia się u nich samo. Wycofanie: konsument wraca do `main-e376710-php8.5`.
