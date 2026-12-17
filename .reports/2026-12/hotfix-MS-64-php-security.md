# hotfix-MS-64-php-security

Zmiany z gałęzi hotfix/MS-64-php-security według raportów .reports/changes/ dodanych na niej względem main.

## MS-64: PHP 8.4.28 / 8.5.13 w obrazie runtime (wydanie bezpieczeństwa z 19.11)

### Co się zmienia

Obraz `do-laravel-runtime` budujemy na poprawionym PHP. Zmienia się tylko przypięta wersja patcha w macierzy CI (`.github/workflows/docker-publish.yml`):

| Gałąź | Było | Jest |
|---|---|---|
| php8.4 | 8.4.27 | 8.4.28 |
| php8.5 | 8.5.12 | 8.5.13 |

OpenSwoole, Composer, Node i ustawienia ini (wyłączone `session.upload_progress.enabled` i `fatal_error_backtraces` z MS-12) bez zmian. Dzisiejsze wydanie PHP (17.12) przyjdzie kolejnym commitem w tym samym zadaniu.

### Ryzyko

Średnie: zmienia się interpreter, na którym stoją produkcje (Manufaktura, lupus). Wydanie patchowe w obrębie tej samej wersji minor, bez zmian w API. Oba buildy macierzy zielone. Konsumenci przypinają tag `main-<sha>-php8.5`, więc nic nie zmienia się u nich samo; każdy sprawdza `php -v` i `octane:start` przed wdrożeniem.

### Jak się wycofać

Konsument wraca do poprzedniego tagu (`main-8a8915f-php8.5`). W tym repo: revert commita z przypięciem.
