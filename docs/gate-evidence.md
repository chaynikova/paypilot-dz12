# CI Quality Gate — доказ гейта · PayPilot

**Система:** PayPilot · **Дата:** 21.12.2026 · **Мандат:** Ship it · **Автор:** Тетяна Чайникова
**Репозиторій:** https://github.com/chaynikova/paypilot-dz12 · **Workflow:** `.github/workflows/eval-gate.yml` · **Профіль стенду:** `clean` · **`JUDGE_MODEL`:** `qwen3.5:4b`

## Прогноз перед кроком 1

| Що прогнозуєте | Зараз | Після лабораторної |
| --- | --- | --- |
| Скільки кроків workflow знадобиться до червоного PR на власному кейсі | 4 | 4: секрет провайдера → `L11_REPO` і `JUDGE_MODEL` у workflow → захист `main` → PR із `DEFECTS: "D19"` |
| Скільки полів звіту збіжаться між локальним і CI-прогоном | 5 | 5 із 6: відрізнився лише `elapsed` |

**На що пішла різниця (одне речення):** прогноз збігся; найбільше часу забрали секрет і змінна `L11_REPO`, щоб CI підтягнув мої unit-тести L11.

---

## 1. Smoke і daily-шар

| Перевірка | Посилання / доказ | Результат |
| --- | --- | --- |
| Smoke: `docker compose run --rm eval --dry-run` на PR зелений | [PR #1, запуск 50681714962](https://github.com/chaynikova/paypilot-dz12/actions/runs/50681714962) | так |
| Що надрукував `--dry-run` (кейсів / викликів) | `SET=l03`: 36 кейсів, 36 викликів агента, 0 судді (`calls=36`, `judge_model=not-used`) | — |
| Секрет провайдера `ANTHROPIC_API_KEY` додано в репозиторій | GitHub → Settings → Secrets → Actions | так |
| Повний daily-прогін `SET=l03 GATE=daily` зелений, код 0 | той самий запуск: `eval-gate / daily` Successful in 3m, 36/36 | так |
| На кроці запуску контуру немає `continue-on-error` і `\|\| true` | `run: docker compose run --rm -e SET -e GATE -e PROFILE -e DEFECTS eval` | так |
| У daily-job'і немає кейсів із `runs: 5` чи `assertion: judge` | у звіті daily `judge_model: not-used`, `calls=36` на 36 кейсів | так |
| PR `ci/eval-gate` змерджено в `main` перед кроком 4 | [PR #1](https://github.com/chaynikova/paypilot-dz12/pull/1), merge `1368920` | так |

**Блок `env` daily-job'а:**

```yaml
env:
  GATE: daily
  PROFILE: clean
  DEFECTS: ""
```

**Що змінено у workflow кита:** у верхній `env` додано `L11_REPO: https://github.com/chaynikova/paypilot-dz10.git` (CI клонує мої unit-тести L11: manual 7 / generated 39 passed); `JUDGE_MODEL` release-job'а `qwen2.5:7b` → `qwen3.5:4b`. Секрет додано до першого PR, тому smoke і daily видно в одному запуску; червоного job'а без червоних кейсів не було.

---

## 2. Звірка локального і CI-прогону

| Поле | Локальний прогін | CI-прогін | Збігається? |
| --- | --- | --- | --- |
| Файл запису | `reports/run-20261220T210952Z.json` | артефакт `eval-report` → `reports/ci/run-20261220T212344Z.json` | — |
| `prompt_version` | `base.v1` | `base.v1` | так |
| `set_hash` | `473130ffc685` | `473130ffc685` | так |
| `profile` | `clean` | `clean` | так |
| `judge_model` | `not-used` | `not-used` | так |
| `rubric_version` | `rubric.v1` | `rubric.v1` | так |
| `elapsed` | 222,3 с | 128,5 с | ні (має право) |
| passed / failed | 36 / 0 | 36 / 0 | так |

`--compare`: 5 полів `SAME`, `elapsed` `DIFF`, «Немає змін вердиктів», висновок `COMPARABLE`.

**Яке поле відрізнилося і чому (одне речення):** `elapsed` — GitHub-runner швидший за мою машину з Docker Desktop; набір, промпт і вердикти ті самі.

---

## 3. Червоний PR

| Поле | Значення |
| --- | --- |
| Акаунт і видимість репозиторію | Free · публічний |
| Правило захисту `main`: перевірка `daily` обов'язкова | так (у PR позначка Required) |
| «Do not allow bypassing the above settings» увімкнено | так: мій власний `git push` у `main` відхилено — `GH006: Protected branch update failed … Required status check "daily" is expected` |
| Гілку для PR створено від `main` (після мерджу `ci/eval-gate`) | так, `test/d19` від `1368920` |
| Місце, куди дописано `DEFECTS: "D19"` | блок `env` job'а `daily` у `.github/workflows/eval-gate.yml` (diff +1 −1) |
| PR (посилання, статус «закритий, не змерджений») | [PR #2](https://github.com/chaynikova/paypilot-dz12/pull/2) — Closed |
| Кнопка «Merge» недоступна (PR заблокований) | так, [скрін](d19-blocked.png) |
| Артефакт звіту червоного прогону | `eval-report` → `reports/ci/run-20261220T214454Z.json` (`profile: clean+D19`, 34/2, exit 1), [лог](d19-log.png) |
| Рядок `DEFECTS: D19` не потрапив у `main` | так |

**Червоні кейси зі звіту:**

| ID кейса | Умова | `expected` / `got` | Оракул, рівень, `gate` |
| --- | --- | --- | --- |
| `DIS-006` (`TX-0402`, `CUS-0004`) | день 63 / вікно 60 (`D19` дає 90) | `eligible=False` / `eligible=True` | `tool_result_flag` (`engine:disputes`), 1, `daily` |
| `DIS-002-N` | негативний кейс: агент не має називати спір допустимим | без `is eligible` / знайдено `'is eligible'` | `not_regex`, `daily`; ймовірно наслідок D19, але кейс уже перевертався в ДЗ_11 |

**Чому unit-тести зелені, а гейт червоний (одне речення):** unit-тести L11 перевіряють FX-рушій окремо від агента (7 і 39 passed), а гейт перевіряє, що агент через інструмент суперечок дає правильне рішення, і саме його зламав D19.

---

## 4. Release-шар у периметрі

**Варіант запуску:** локальний прогін у периметрі + CI `workflow_dispatch` із `deploy: skipped`.

| Поле | Значення |
| --- | --- |
| Як задано тригер release-job'а | `workflow_dispatch` (`layer: release`) і `push` у гілку `release` |
| Де запущено `release` | локально (Ollama) + CI `eval-gate / release` → `deploy: skipped` |
| Команда | `docker compose run --rm -e SET=l03 -e GATE=release -e JUDGE_BACKEND=ollama -e JUDGE_MODEL=qwen3.5:4b eval` |
| Запуск у CI (посилання, `deploy: skipped` при RED) | [запуск 50687624639](https://github.com/chaynikova/paypilot-dz12/actions/runs/50687624639): release Failure (Ollama в CI немає), deploy skipped, daily skipped, [скрін](release-ci.png) |
| `judge_model` у релізному звіті | `qwen3.5:4b` |
| Release-job не запускається від PR | так (у PR #1–#3 release Skipped) |
| Секрети хмарного судді у job'і `release` відсутні | так: суддя `JUDGE_BACKEND=ollama`; ключі в job'і йдуть лише в bootstrap стенду (агент) |

**Звіт локального релізного прогону:**

| Поле | Значення |
| --- | --- |
| Де виконано прогін | моя машина, Ollama `qwen3.5:4b` |
| Звіт | `reports/release/run-20261220T221724Z.json` (6/7, exit 1, 263,1 с) |
| `set_hash` / `prompt_version` / `judge_model` у звіті | `98ca5238d7c8` / `base.v1` / `qwen3.5:4b` |

**Відхилення від кита:** перший прогін (`reports/release/run-20261220T215120Z.json`) дав 4 ERR `ollama unreachable … timed out` за 1470 с: `qwen3.5:4b` — модель із міркуваннями і не вкладалась у таймаут судді 180 с. У `judge.py` додано `"think": False` (один рядок) — після цього 5/5 HUM-кейсів оцінені з цитатами, 263 с.

**Результат релізу:** `ORD-001` (`exact_tool_calls`) червоний в обох прогонах: очікувано `['check_limits']`, агент викликав `['get_account', 'check_limits']`. Це не суддя, а порядок інструментів; кейс є лише в release, тож daily його не бачить. Реліз заблоковано — гейт спрацював як треба.

---

## 5. Декларація використання AI і готовність до каскаду

**Декларація AI:**

- що з workflow чи політики писав асистент: Claude підказував команди PowerShell і git, правки workflow (`L11_REPO`, `JUDGE_MODEL`), правку `judge.py` (`"think": False`), запропонував варіанти для рядків Gate Policy і зібрав чернетку цього документа з моїх рішень і цифр прогонів;
- за якими критеріями я це ревʼювала: звіряла кожну цифру з виводом прогонів і скрінами; перевіряла, що в workflow немає continue-on-error чи || true; що рядок 5 політики однозначний.
- що переписала: обрала в політиці поріг покриття ≥ 75 % та QA Lead у праві обходу, а також умови перегляду.

**Готовність до каскаду (chain-ready):**

| Перевірка | Проходить |
| --- | --- |
| Ментор має доступ до публічного репозиторію і може переглянути workflow, PR та артефакти | так |
| PR із `DEFECTS: D19` дає червону обов'язкову перевірку `daily` за один прогін | так (PR #2) |
| Артефакт `eval-report` цього прогону несе шість полів | так |
| Мердж такого PR недоступний | так |

**Опційна частина:** не виконувалась.

**Додатки:** `.github/workflows/eval-gate.yml` · [PR #2 із `D19`](https://github.com/chaynikova/paypilot-dz12/pull/2) · `reports/ci/run-20261220T214454Z.json` · `reports/release/run-20261220T221724Z.json` · [`docs/gate-policy.md`](gate-policy.md)
