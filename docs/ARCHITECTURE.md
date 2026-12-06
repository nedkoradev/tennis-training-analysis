# Архитектура — My Tennis Diary

CURRENT: дневник v1.5.4 / Garmin v1.0.3. Източник: кодът в main; настройките в Firebase Console и GitHub Pages не са част от repository.

## Компоненти

```mermaid
flowchart TD
    P[GitHub Pages] --> L[Публична начална страница]
    P --> D[Дневник]
    P --> G[Garmin FIT анализатор]
    D --> A[Firebase Auth / Google]
    D --> F[Cloud Firestore]
    D --> C[LocalStorage по UID]
    G --> H[Локална история]
    S[PWA service worker] --> P
```

| Файл | Технология и роля |
|---|---|
| [index.html](../index.html) | Публичен английски landing, връзка към дневника и инструкции за PWA; Inter/системен шрифт |
| [matches.html](../matches.html) | HTML/CSS/vanilla JS; Firebase ES module, DOM рендериране, резултати, филтри, синхронизация, JSON импорти, SVG HR, превод |
| [garmin.html](../garmin.html) | Локален JS FIT parser (ArrayBuffer/DataView), Canvas, тренировъчни показатели и история |
| [manifest.webmanifest](../manifest.webmanifest), [sw.js](../sw.js) | Web manifest, service worker, app shell и offline fallback |
| [CNAME](../CNAME), [app-icon.svg](../app-icon.svg), [assets](../assets/) | Custom домейн и статични ресурси |
| [tests/diary.test.cjs](../tests/diary.test.cjs) | Node test runner, VM и симулирани DOM/Firebase/storage |

Няма bundler, package.json, собствен API сървър или server-side приложение. Firebase Web SDK **11.10.0** се зарежда от gstatic CDN; проект ID `tennis-training-analysis`. Auth използва GoogleAuthProvider, signInWithPopup и onAuthStateChanged. Firestore се достъпва от браузъра директно. Няма Firebase CLI конфигурация или rules в repository. Планът Spark е посочен в UI; cloud FIT upload е недостъпен.

## Поток на данните

1. При смяна на auth състоянието session token се увеличава, предишният snapshot listener/timer се отменя, личните изгледи и временните данни се изчистват.
2. За влезлия UID се зареждат локална чернова, кеш и HR серии, после onSnapshot с metadata. Редакция е допустима след първо валидно сървърно състояние; кеширани/непотвърдени snapshot-и не се приемат като потвърдение.
3. save() записва локална чернова преди облачна операция. След ~500 ms sync() сравнява стабилен JSON подпис на remote/base/attempt/desired чрез runTransaction. Транзакцията записва документа с merge. При нов локален запис по време на sync се продължава с новата чернова.
4. При различна remote версия без разпознат опит черновата остава локално; конфликтният панел предлага retry, експорт и изричен избор на облачното копие. Няма автоматично обединяване на отделни мачове. При избор на remote се изпълнява локално резервно копие и експорт.
5. Само онлайн потвърждение от сървър/транзакция показва зелена отметка; при pending, offline и конфликт тя не трябва да остане видима.

Моделът и форматите са в [DATA-MODEL.md](DATA-MODEL.md). UID namespace е клиентска логика, не заместител на server-side проверка — [SECURITY-PRIVACY.md](SECURITY-PRIVACY.md).

## Garmin и PWA

FIT анализаторът чете първия подходящ избран файл, получава session/record/lap стойности, извежда графики и локална история. Няма автоматична връзка от FIT анализатора към мача; обединен JSON добавя Garmin metadata, отделен HR JSON предоставя серии за графика. Часовата зона на импортираните активности не е потвърдена; зоните в FIT анализа са ориентировъчни, не медицински.

Service worker кешира шест shell URL-а в `mytennisdiary-shell-v11`; install използва cache reload, activate чисти старите кешове, navigation е network-first с fallback към кеширана страница или дневник. Shell ресурсите са network-first. Cross-origin ресурси (Firebase SDK, шрифтове) не са част от shell; пълен offline старт/автентикация не е гарантиран. Manifest стартира `/matches.html`, scope `/`, standalone.

## TARGET / ограничения

Един документ за целия дневник е просто решение за beta, но размерът на Firestore документа и конкурентните записи ограничават мащабирането. Измерете с тестови данни преди промяна. Разделяне на collections, обработка на миграции, backend и платено object storage са бъдещи архитектурни решения с отделно одобрение; не са част от тази архитектура.
