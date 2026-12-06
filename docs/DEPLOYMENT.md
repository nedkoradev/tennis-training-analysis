# Публикуване и версии

## CURRENT

GitHub repository: `nedkoradev/tennis-training-analysis`, default branch `main`. Хостингът е GitHub Pages с домейн [mytennisdiary.eu](https://mytennisdiary.eu/), описан в [CNAME](../CNAME). Статичните файлове се публикуват без bundler/build script. Няма committed workflow в .github/workflows; предишният автономен Pages deployment е документиран в [AGENTS.md](../AGENTS.md). Проверявайте текущите Pages настройки и Actions за конкретния commit, не предполагайте, че конфигурацията е непроменена. Firebase Auth/Firestore са отделна инфраструктура, не се deploy-ват автоматично с HTML.

## Релийз процес

1. Синхронизирайте main и създайте branch. Определете scope и разрешение по AGENTS.
2. При runtime релийз изберете версия (patch за fix, minor за съвместима функция, major за breaking change с план за миграция). Текущите версии са дневник 1.5.4 (matches.html), Garmin 1.0.3 (garmin.html), shell cache mytennisdiary-shell-v11 (sw.js). Версиите са независими; при промяна на кеширан runtime ресурс обновете cache identifier. Проверете manifest/landing и реално показваната версия.
3. Документирайте промяната в CHANGELOG и засегнатите документи. Docs-only промяна остава в Unreleased и не променя продуктова версия или runtime cache.
4. Изпълнете [TESTING.md](TESTING.md). PR към main с обхват, тестове, версия (или unchanged), рискове и rollback вариант.
5. Слейте само след успешни приложими/задължителни проверки, липса на конфликти и разрешение. Не заобикаляйте защитите. Запишете merge SHA.
6. Проверете Actions (Pages build/deployment) за този SHA до success. Ако няма нов run или е пропуснат, отчетете реалния статус, без да наричате това успешен deployment. При failure диагностицирайте; не пускайте Firebase rules deploy.
7. Smoke test на публичните /, /matches.html, /garmin.html, /sw.js и /manifest.webmanifest: HTTP/зареждане, основни връзки, версии, shell cache, без лични записи. За runtime release проверете и update от стар PWA; след docs-only достатъчна е проверка, че публичната версия не се е променила. При липса на browser или мрежа отчетете точно границата на проверката.

Service worker при install презарежда shell ресурсите с cache:'reload', активира се със skipWaiting и изчиства другите кешове при activate. Не изчиствайте site data, за да решите проблем с cache — това може да изтрие локални HR, backups и pending записи. Опитайте нормално презареждане и състояние на service worker първо.

## Възстановяване на предишна версия

- Идентифицирайте последния работещ merge commit и промяната, причинила регресията. Проверете съвместимостта на данните и незаписани чернови.
- От актуалния main направете rollback branch и git revert на конкретния commit (при merge commit: git revert -m 1 MERGE_SHA след проверка на parent). При нужда задайте **нов**, неизползван shell cache id, за да не сервирате стари кеширани assets. Не връщайте историята чрез force push.
- Изпълнете същите тестове, PR и Pages verification; актуализирайте CHANGELOG и опишете каква runtime версия е възстановена. Не променяйте Firestore данни, Rules, Auth, домейн или план като част от rollback без отделно одобрение.
- При data incident първо спрете рисковите записи и запазете наличните локални архиви; оценете данните и recovery отделно. Rollback на HTML не възстановява база данни.

## TARGET

CI за PR с Node и browser тестове, проследима матрица release SHA/версия/cache, отделни test credentials и проверим release gate. Няма автоматичен database migration/deploy pipeline в текущия код.
