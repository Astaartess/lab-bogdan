# Політика версіонування

Ми використовуємо **семантичне версіонування (SemVer)** у форматі:
- **MAJOR** — змінюється при несумісних змінах (наприклад, 2.0.0).
- **MINOR** — змінюється при додаванні нових функцій без зламу сумісності (наприклад, 1.1.0).
- **PATCH** — змінюється при виправленні багів (наприклад, 1.1.1).
## Git-стратегія (GitFlow)

- `main` — стабільні релізи
- `develop` — активна розробка
- `feature/*` — нові функції
- `release/*` — підготовка до релізу
- `hotfix/*` — виправлення критичних багів у main
## Приклади команд

```bash
git checkout -b feature/add-login develop
git add .
git commit -m "feat(auth): add login endpoint"
git push origin feature/add-login
Після code review:

git checkout develop
git merge --no-ff feature/add-login
git push origin develop


Тегування релізу:

git tag -a v1.0.0 -m "Release 1.0.0"
git push origin v1.0.0
