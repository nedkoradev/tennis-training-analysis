# Модел на данните

CURRENT — източник: [matches.html](../matches.html), функции diaryData, cloudData, decodeMatch, save, sync, обработчиците на JSON импорт; [garmin.html](../garmin.html).

## Firestore

Един документ `users/{uid}/tennis/diary` за всеки Google Firebase UID. Не са отделни collections за мачове/играчи. Следните полета се записват от diaryData():

| Поле | Тип | Значение |
|---|---|---|
| players | array<object> | Противници с id (UUID string) и name (string) |
| matches | array<object> | Мачове, описани долу |
| garminActivities | array<object> | Несвързани Garmin активности; стар запис може да няма поле |
| updatedAt | string | ISO timestamp от клиента; не е server timestamp или самостоятелен lock |

### Мач

| Поле | Тип / формат |
|---|---|
| id | UUID string при нов мач, стабилен при редакция |
| playerId | string → players[].id |
| date | string YYYY-MM-DD |
| surface | string (Клей, Твърда, Трева, Изкуствена трева, Друга) |
| sets | в browser/JSON архив: array от [mine, theirs]; във Firestore: array от {mine, theirs} за съвместимост |
| matchTiebreak | null или array [mine, theirs] от две цели числа |
| timed | boolean — прекратен по време |
| notes | string |
| garmin | optional object с id (Garmin activity ID), date, duration_min, avg_hr, max_hr, calories; допълнителни импортирани полета могат да се запазят |

Пример (синтетичен Firestore запис, без реални UID):

```json
{
  "players": [{"id":"player-demo","name":"Demo opponent"}],
  "matches": [{
    "id":"match-demo","playerId":"player-demo","date":"2026-12-01",
    "surface":"Клей","sets":[{"mine":6,"theirs":4},{"mine":4,"theirs":6}],
    "matchTiebreak":[10,8],"timed":false,"notes":"",
    "garmin":{"id":"activity-demo","date":"2026-12-01","duration_min":65,"avg_hr":130,"max_hr":155,"calories":400}
  }],
  "garminActivities": [],
  "updatedAt":"2026-12-01T12:00:00.000Z"
}
```

Резултатът се извежда от outcome(), не се записва отделно. Завършени сетове са 6:0–4, 7:5, 7:6 или обратно. Тайбрекът изисква поне 10 точки и поне две разлика; брои се като спечелен сет. При равни спечелени сетове и timed — общите геймове решават; иначе равен резултат. Сета и тайбрекът са в диапазона 0–99 при формата. Успеваемостта е wins/(wins+losses), без равните. Противник с мачове не се изтрива; редакцията запазва Garmin полето. Валидацията на импорт не е пълна схема.

## Връзки и импорти

- players.id → matches.playerId (1:N).
- matches.id → matches[].id от merged JSON (свързва само съществуващи мачове, замества Garmin metadata, не резултатите).
- matches.garmin.id → HR activities map key. Несвързаните Garmin activities се добавят по уникален String(id) спрямо вече внесения списък. Няма глобална уникалност между linked и unlinked масиви или database foreign keys.
- Diary export JSON v2: `{version:2, players, matches, garminActivities, exported}`, sets като двойки, замества текущия дневник при restore след потвърждение. Входът проверява основни полета, не гарантира пълна референтна цялост.
- Merged Garmin JSON: `{matches:[{id,garmin:{id,...}}],unlinked_tennis_activities:[{id,...}]}`.
- HR JSON v1: `{version:1,activities:{"activity-demo":[[0,110],[15,115]]}}` — секунди от началото, bpm. UI обозначава 15 s без изглаждане; импортът проверява обвивката, не всички проби. HR не влиза в diary export.

## LocalStorage (same origin)

| Ключ | Данни |
|---|---|
| tta_matches_v1_{uid}, tta_players_v1_{uid}, tta_garmin_v1_{uid} | Кеширани масиви |
| tennis_diary_pending_v1_{uid} | Чернова {id,base,attempt?,data}; base/attempt са подписи на облачен запис; може да преживее изход |
| tennis_diary_pending_v1_{uid}_backup_{draftId} | Резервно локално копие при приемане на cloud |
| tennis_hr_series_v1_{uid} | HR map по activity id |
| tennis_legacy_checked_{uid} | Маркер за проверка на стария общ кеш |
| tta_matches_v1, tta_players_v1, tennis_hr_series_v1 | Legacy неограничени по UID ключове; възстановяване само чрез съответния поток и потвърждение |
| tennis_match_edit_enabled, tennis_language | Общи browser preferences, не по UID |
| tennisHistory | Самостоятелен FIT анализатор: до 50 summary записа {key,date,duration,avgHr,maxHr,calories}, общи за браузъра |

Кешът не е сигурно хранилище; суров FIT се чете в паметта, а анализаторът пази обобщение, не сурови байтове. Виж [SECURITY-PRIVACY.md](SECURITY-PRIVACY.md).

## Съвместимост и бъдещо развитие

Запазвайте UID пътя, IDs, двата set формата (decodeMatch), optional Garmin/legacy полета и JSON версиите. Преди одобрена миграция: sample fixtures от различни версии, тестове за round-trip, dry run, резервни копия, обратно съвместим read path, измерване на document size и план за rollback. Никога не мигрирайте реални данни за тест.
