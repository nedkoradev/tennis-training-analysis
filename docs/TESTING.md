# Тестване и критерии за приемане

## CURRENT — автоматизирани проверки

Изпълнете от корена, с Node.js 24 (няма npm install):

```sh
node --test
git diff --check
```

[tests/diary.test.cjs](../tests/diary.test.cjs) извлича JS от HTML и използва Node VM с mock DOM, Firebase, localStorage и network. Към v1.5.4 има 10 теста:

| Покритие | Проверки |
|---|---|
| Auth и async | Изход и смяна на UID, изчистване на detail/HR/import и стари async операции |
| Резултат и формат | Завършени сетове, решаващ тайбрек, Firestore serialization |
| Garmin | FIT extension case-insensitive, динамични години от данните |
| Sync recovery | Два устройства, stale draft след изход; offline snapshot; lost acknowledgement с по-нова чернова; slow sync и втори запис |
| Редакция | Стар формуляр се обезсилва при нов cloud snapshot |
| Начало | Осем последни мача, пълна история |
| Sync badge | Само онлайн потвърждение, изчистване при pending/conflict |

Това не са истински браузърни, security rules, Firebase emulator или production интеграционни тестове. Няма committed .github/workflows или npm test script. Проверете GitHub Actions и статусите на точния PR commit; не приемайте липса на проверка за успешен CI.

## Ръчни регресии (синтетични данни)

| Сценарий | Очаквано |
|---|---|
| Landing и PWA | Links, manifest, install на Android; iOS install/sign-in отделно (непотвърдени) |
| Home при 360/390/768/1440 px, BG/EN | Header, шест секции, Add match/Garmin, KPI и до осем срещи; видим фокус, контраст, няма хоризонтален скрол; при 360×640 основно действие в първия viewport |
| Мач | Добавяне/редакция, резултат 6:4, 4:6, TB 10:8; отказ при TB 10:9; timed непълен сет и равенство; бележки и запазен Garmin |
| Противник и история | Дублирано име, забранено изтриване при зависими мачове, потвърждение, keyboard detail, edit toggle |
| Статистика | Date picker, различни филтри, празен резултат, calendar, тренировки по година/месец |
| Garmin | Синтетичен .fit/.FIT, грешен файл, липсващи метрики, demo, local history; JSON import повторно, HR graph, повреден JSON |
| Архив | Export, отказ на restore, round-trip в тестов UID, проверка на отделно HR копие |
| Auth/sync | Два тестови UID и два browser profiles; logout, смяна, offline/online, конфликт, retry, archive/recovery, статус при sync |
| Поведение при обновяване | Чиста сесия и предходен PWA cache, версия, offline shell след онлайн зареждане |
| Достъпност | Keyboard, screen reader, 200% zoom и 320 px за засегнатите контроли; WCAG target в [дизайн системата](UI-DESIGN-SYSTEM.md) |

За реална Firebase интеграция е нужно разрешение за тестова среда/акаунти. Cross-UID Rules проверките са описани в [SECURITY-PRIVACY.md](SECURITY-PRIVACY.md). Не използвайте личния дневник за регресии.

## Gate за PR

- Всички налични автоматизирани тестове, приложими ръчни сценарии и git diff --check; без regression и conflict.
- Документация: проверете всички относителни линкове, заглавия, версии и твърдения спрямо кода. За docs-only PR потвърдете, че diff съдържа само Markdown; UI/runtime/PWA regression в браузър е неприложима, но deployment smoke без запис остава необходим, ако има deployment.
- Проверете задължителните GitHub checks, точния head SHA и mergeability; отчетете неприложимите/неизпълнените проверки и причината. Не заобикаляйте branch protections.
- След merge: [DEPLOYMENT.md](DEPLOYMENT.md). TARGET: отделен CI workflow и автоматизирани browser/emulator suites, при бъдещо одобрение.
