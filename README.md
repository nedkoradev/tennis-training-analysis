# My Tennis Diary

Личен тенис дневник и Garmin анализатор за браузър и телефон (PWA). Публичен сайт: [mytennisdiary.eu](https://mytennisdiary.eu/). Дневник: [v1.5.4](https://mytennisdiary.eu/matches.html); FIT анализатор: v1.0.3. Проектът е в beta.

## Възможности

- Мачове, противници, сетове, решаващ тайбрек, прекратени по време мачове и бележки.
- Начало с четири показателя и последните осем мача, пълна история, календар и филтри.
- Google вход и персонален дневник във Firestore; локални чернови и възстановяване при конфликт.
- Garmin тренировки и месечна статистика, импорт на обединен JSON и локални HR серии.
- Самостоятелен локален FIT анализатор, включително пулс, продължителност, калории и налични Training Effect/Exercise Load.
- JSON архив на дневника, интерфейс BG/EN в дневника (EN по подразбиране), инсталиране на съвместими PWA устройства.

FIT файловете не се качват в облака от текущото приложение. Суровите HR серии и историята на самостоятелния анализатор не са част от облачния дневник.

## Стартиране за разработка

Няма npm зависимости, компилация или backend за локално стартиране. Необходими са Git, съвременен браузър, Python 3 за примерния HTTP сървър и Node.js за тестовете (проверено с v24).

```sh
git clone https://github.com/nedkoradev/tennis-training-analysis.git
cd tennis-training-analysis
python3 -m http.server 8080 --bind 127.0.0.1
```

Отворете `http://localhost:8080/`, `/matches.html` или `/garmin.html`. Стартирайте от корена на repository, не през `file://`: manifest и service worker използват абсолютни пътища. Firebase SDK се зарежда от CDN; Google входът изисква мрежа и разрешен домейн в Firebase. Локалният код сочи към съществуващия Firebase проект, а не към emulator. Не използвайте реални записи за тестове; за auth/Firestore интеграция ползвайте изрично разрешени тестови акаунти/среда.

```sh
node --test
git diff --check
```

## Документация

| Документ | Отговорност |
|---|---|
| [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) | Цели, текущо състояние и приоритети |
| [AGENTS.md](AGENTS.md) | Правила за разработка, документация и merge |
| [CHANGELOG.md](CHANGELOG.md) | История на версиите |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | Компоненти, зависимости и синхронизация |
| [DATA-MODEL.md](docs/DATA-MODEL.md) | Формати, връзки и съхранение |
| [SECURITY-PRIVACY.md](docs/SECURITY-PRIVACY.md) | Достъп, рискове и лични данни |
| [TESTING.md](docs/TESTING.md) | Проверки и критерии за приемане |
| [DEPLOYMENT.md](docs/DEPLOYMENT.md) | Публикуване, версии и rollback |
| [UI-DESIGN-SYSTEM.md](docs/UI-DESIGN-SYSTEM.md) | Визуални стандарти |
| [UX-SPECIFICATION.md](docs/UX-SPECIFICATION.md) | Потребителски потоци |
| [UI-COMPONENTS.md](docs/UI-COMPONENTS.md) | Компоненти и състояния |

Документите разграничават CURRENT (реализация), TARGET (бъдещ стандарт) и MIGRATION (път до него). Няма независимо потвърждение за пълно WCAG съответствие, продукционните Firebase Rules или iOS входа.
