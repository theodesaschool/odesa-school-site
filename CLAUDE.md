# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## О проекте

Статический двуязычный (EN/UA) сайт «Odesa Fine Art» (до 28.11.2026 — «The Odesa School») — частная коллекция одесской живописи 1930–1980-х. Без npm и фреймворков: HTML + CSS + чистый JS, плюс Python-скрипты в `tools/` и тесты в `tests/`.

Название сайта задаётся **только** в `tools/seo.config.json` (`site_name`); `build_seo.py` подставляет его в шапку, подвал, заголовки, мета-теги и `js/data.js` (`SITE_NAME`). «Odesa Art School» в биографиях художников — это настоящее училище, его не заменять. «Odesa School» в текстах — название художественного направления, тоже оставлять; старое название сайта «The Odesa School» в шапке/заголовках ловит `check_site.py`.

## Запуск локально

```bash
python3 serve.py
# http://localhost:8400
```

Открывать HTML двойным кликом (`file://`) нельзя: данные грузятся через `fetch`, и без сервера страница покажет баннер об ошибке (`showFetchErrorBanner` в `js/main.js`). После правок JSON проверять консоль и вкладку Network на 404 и «Could not load …».

## Архитектура

- Каждая страница подключает по порядку `js/data.js` → `js/main.js` → свой встроенный `<script>`.
- `js/data.js` — только общие переводы интерфейса `I18N_COMMON` (`en`/`ua`). Тексты, нужные одной странице, лежат в её `window.PAGE_I18N`.
- `js/main.js` — общие функции: `loadAll()` загружает `artists.json` и `paintings.json` в глобальные `ARTISTS`/`PAINTINGS`; `getArtist`, `getPaintingById`, `getPaintingsByArtist`; шаблоны `paintingCardHtml` / `paintingThumbHtml`; переключение языка.
- Язык: элементы с `data-i18n="ключ"` заменяются через `innerHTML` из словаря; выбор хранится в `localStorage("lang")`. `initLangSwitch(onChange)` перерисовывает динамический контент через колбэк — новые страницы должны рендерить данные внутри этого колбэка.
- Страницы деталей: `painting/<painting.id>.html` и `artist/<artist.id>.html`. Их **генерирует** `python3 tools/build_seo.py` из шаблонов `painting.html` / `artist.html` (шаблоны сами закрыты от индексации через `noindex`; ID берётся из `window.PAINTING_ID` / `window.ARTIST_ID`, запасной вариант — `?id=` / `?artist=`). Не править сгенерированные файлы вручную.
- **Два языка = два адреса.** Английские страницы в корне, украинские — в папке `ua/` (`ua/index.html`, `ua/catalog.html`, `ua/painting/<id>.html`, `ua/artist/<id>.html`). Всю папку `ua/` **генерирует** `build_seo.py` из английских страниц: украинский текст записывается в HTML заранее (из `I18N_COMMON` в `js/data.js` и `window.PAGE_I18N` страницы — их читает `tools/js_i18n.py`), ссылки переписываются на `ua/…`, в `<head>` — `hreflang` (en / uk / x-default). Не править `ua/` вручную; новые ключи переводов добавлять в оба языка словаря.
- Язык страницы задаёт `window.PAGE_LANG` (пишет скрипт в блок seo). Кнопки EN/UA переходят на ту же страницу на другом языке (`langCounterpart` в `js/main.js`) и запоминают выбор; если выбор сохранён, страница сразу открывает версию на этом языке. На `ua/` страницах `js/main.js` сам переписывает ссылки, созданные скриптами, на `ua/…` (`localizeLinks`). Шаблоны `painting.html`/`artist.html` и `404.html` — без `PAGE_LANG`, там язык переключается на месте, как раньше.
- `about.html` дополнительно грузит `places.json` (места Одессы ↔ картины через `paintingIds`).
- `contact.html` и `how-to-buy.html` — только текст и переводы, без данных.
- Шапка и подвал общие: образцы в `tools/partials/header.html` и `footer.html` (`{site_name}` — место для названия). `build_seo.py` вставляет их во все 8 страниц между метками `<!-- header:start -->…<!-- header:end -->` и `<!-- footer:start -->…<!-- footer:end -->`. Меню и подвал правятся только в `tools/partials/`, затем запускается скрипт. Активный пункт меню определяется по `<body data-page>` ↔ `data-nav`.
- Подзаголовок (`tagline`), `site_title`, `footer_text` — в общем словаре `I18N_COMMON` (`js/data.js`).
- Кнопка «Enquire» открывает письмо на почту галереи (`GALLERY_EMAIL` в `js/main.js`, `CONTACT_EMAIL` в `tools/build_seo.py`).
- Цены показываются на карточках и страницах картин (решение владельца, 28.11.2026): EN `$6,000`, UA `6 000 $`. Формат задан в двух местах и должен совпадать: `priceLabel()` в `js/main.js` и `format_price()` в `tools/build_seo.py`. У проданных картин цена не показывается. Если у картины нет `price` — пишется «On request» / «За запитом».

## Данные

Новая картина или художник добавляются правкой JSON — HTML/JS менять не нужно, **но после правки JSON обязательно запустить `python3 tools/build_seo.py`**: он создаёт страницы `painting/<id>.html` / `artist/<id>.html`, `sitemap.xml`, `robots.txt` и мета-теги. Без этого ссылки на новую картину дадут 404.

Связи: `painting.artistId` → `artist.id`; `places.json → paintingIds[]` → `painting.id`. ID — латинский slug `<фамилия>-<название>`, он же имя папки с фото.

### Запись в `paintings.json`

```json
{
  "id": "lomykin-winter-morning",
  "artistId": "lomykin",
  "title": { "en": "Winter Morning", "ua": "Зимовий ранок" },
  "year": 1969,
  "yearNote": { "en": "circa 1960s", "ua": "орієнтовно 1960-і" },
  "medium": { "en": "Oil on board", "ua": "Картон, олія" },
  "size": "50 × 80 cm (19.7 × 31.5 in)",
  "status": "available",
  "price": 6000,
  "description": { "en": "", "ua": "" },
  "photos": {
    "front": "images/paintings/lomykin-winter-morning/front.jpg",
    "framed": "images/paintings/lomykin-winter-morning/framed.jpg",
    "back": "images/paintings/lomykin-winter-morning/back.jpg",
    "documents": null,
    "signature": null
  },
  "hue": ["#8fb3c9", "#dbe6df", "#c9a86b"],
  "signature": { "en": "", "ua": "" },
  "inscription": { "en": "", "ua": "" },
  "condition": { "en": "", "ua": "" },
  "provenance": [{ "en": "...", "ua": "..." }],
  "documents": [{ "en": "...", "ua": "..." }],
  "details": [{ "src": "images/paintings/<id>/detail-1.jpg", "caption": { "en": "...", "ua": "..." } }]
}
```

- Все текстовые поля — объекты `{ en, ua }`; `size` — строка, общая для обоих языков.
- `yearNote` необязателен; если есть, показывается вместо `year` (`year` может быть `null`).
- `status`: `available` | `sold` | `reserved` (подписи — `status_*` в `I18N_COMMON`).
- `price` — цена в долларах США, целое число без знака валюты и пробелов (`6000`). Источник цен — каталог владельца «Catalogue Eng\UA с ценами» (`~/Documents`, вне репозитория). Цену пишут только в это поле, не в `description` и другие тексты (`check_site.py` это проверяет).
- `photos.*` — путь или `null`. Галерея на `painting.html` показывает их в порядке front → framed → back → documents → signature, пропуская `null`. Указанный путь обязан существовать.
- `added` — необязательная дата добавления картины в коллекцию, `"ГГГГ-ММ-ДД"` (ставится после `price`). 60 дней с этой даты картина считается **новым поступлением** (`isNewArrival` / `NEW_ARRIVAL_DAYS` в `js/main.js`): метка «New» / «Новинка» на карточке, миниатюре и странице картины, блок «New Arrivals» на главной (скрыт, если новых нет), галочка «Лише нові надходження» в каталоге и ссылка `catalog.html?new=1`. Новые стоят первыми в каталоге и у художника. Проданные новыми не считаются. Новой картине при добавлении ставить сегодняшнюю дату.
- `hue` — 3 цвета для градиента-заглушки, пока фото не загрузилось или отсутствует.
- `provenance`, `documents`, `details` — массивы, могут быть пустыми; пустые блоки на странице не выводятся.

Фото: `images/paintings/<id>/{front,framed,back}.jpg`. Новые `documents.jpg` не добавлять без явного разрешения пользователя (см. «Приватные данные»).

### Обработка новых фото

Перед добавлением в `images/` каждое новое фото:

1. Оригинал сохранить в `~/Desktop/my-site-materials/originals-images/` с тем же относительным путём (`originals-images/images/paintings/<id>/front.jpg`) и сверить копию побайтно (`cmp`). Только после этого менять файл в `images/`.
2. Если длинная сторона больше 2400 px — уменьшить до 2400 px, пропорции не менять. Меньшие фото не увеличивать.
3. Сохранить JPEG с качеством около 85 через Pillow (`quality=85, optimize=True, progressive=True`), сохранив `icc_profile` и `exif`. Не через `sips`: на этих фото он даёт файл больше оригинала.
4. Имя файла не менять. Если результат не меньше оригинала — оставить оригинал.

## SEO

- Адрес сайта лежит в `tools/seo.config.json` (`site_url`): `https://odesafineart.com`. При смене домена — поправить здесь и перезапустить скрипт.
- Скрипт также вставляет блок `<!-- seo:start --> … <!-- seo:end -->` в `<head>` статических страниц (description, Open Graph, canonical, favicon). Текст описаний задан в `tools/build_seo.py` (`STATIC_PAGES`); не править блок руками.
- Сгенерированные страницы используют `<base href="/">`, поэтому сайт должен лежать в корне домена (не в подпапке вроде `user.github.io/repo/`).
- Описание картины для поисковиков берётся из `description.en`; если пусто — собирается из названия, техники, размера и цены (у проданных — «sold»). В карточке VisualArtwork есть `offers` (Offer: цена, USD, наличие) — у проданных его нет.
- Хостинг — **GitHub Pages** (репозиторий `theodesaschool/odesa-school-site`, ветка `main`, папка `/root`). Домен `odesafineart.com` (куплен в Cloudflare 28.11.2026) подключён через файл `CNAME` в корне репозитория + DNS-записи в Cloudflare (4 A-записи на IP GitHub Pages для `@`, CNAME `www` → `theodesaschool.github.io`, обе без прокси — «DNS only»).
- **Старый домен `theodesaschool.com`** оставлен ради старых ссылок: в Cloudflare его записи проксированы (оранжевое облако), и правило Redirect Rules отправляет любой адрес `theodesaschool.com/…` и `www.…` на `https://odesafineart.com/…` (301, путь сохраняется). Домен продлевать минимум год после переезда. Instagram переименован в `@odesafineart` (1.12.2026; ссылка — `INSTAGRAM` в `tools/build_seo.py`, подвал — `tools/partials/footer.html`, плюс тексты `about.html` и `contact.html`). Linktree пока остался `linktr.ee/theodesaschool`.
- **Google Search Console** подключён (ресурсы «префикс URL» `https://odesafineart.com/` и старый `https://theodesaschool.com/`, аккаунт владельца, подтверждение файлом `googlef278bc5e8486cbe6.html` в корне). Этот файл **не удалять и не переименовывать** — иначе Google снимет подтверждение. Карта сайта `sitemap.xml` отправлена там же.
- Публикация = обычный git push в `main`: GitHub Pages сам пересобирает и выкладывает сайт за одну-две минуты. Перед пушем: `python3 tools/build_seo.py` → `python3 tools/check_site.py` (только читает файлы: цена у каждой картины и на её странице, пропавшие фото, старые названия, лишние страницы) → тесты.
- **Счётчик посещений — Umami Cloud** (бесплатный тариф Hobby, аккаунт владельца, подключён 29.11.2026). Код вставляет `build_seo.py` в блок seo каждой страницы (константа `ANALYTICS`; `data-domains="odesafineart.com"` — localhost и тесты не считаются). Без cookies, баннер не нужен. Видит метки `utm_*` в ссылках — ими помечаются ссылки в постах (например `?utm_source=facebook&utm_medium=social&utm_campaign=fb-la`). Cloudflare Web Analytics не подходит: метки не показывает. В тестах скрипт подменяется пустым (`stub_analytics` в `tests/conftest.py`).
- Скрипт также пишет `llms.txt` — краткую справку о сайте для ИИ-ассистентов (художники, картины с ценами, ссылки), разметку schema.org (WebSite/Organization на главной, CollectionPage + ItemList в каталоге и списке художников, VisualArtwork с размерами, Person, BreadcrumbList) и `sitemap.xml` с обеими языковыми версиями и фото.
- На каталоге и списке художников скрипт вставляет блок `<!-- seo-static:start -->…<!-- seo-static:end -->` — список со ссылками для роботов без JavaScript (у посетителей он скрыт).
- Сгенерированные файлы (`painting/`, `artist/`, `ua/`, `sitemap.xml`, `robots.txt`, `llms.txt`) коммитятся в git, это часть статического сайта.

## Тесты

Подробно — `tests/README.md`. Окружение Python с Playwright лежит в `.venv/` (не в git).

```bash
.venv/bin/pytest tests -q                    # ~2–3 минуты: все страницы, меню, языки, каталог, каждая картина и художник, телефон, цены, название, доступность
.venv/bin/python tests/visual.py baseline    # снимки «до» изменений
.venv/bin/python tests/visual.py compare     # снимки «после» и отличия в tests/screenshots/diff/
```

После любых изменений вёрстки, скриптов или JSON — прогнать тесты.

## Приватные данные и рабочие материалы

- **Репозиторий будет публичным.** Всё, что попадает в git, считать опубликованным — включая историю коммитов.
- **Новые фото документов (`documents.jpg`) не добавлять без явного разрешения пользователя.** По умолчанию `photos.documents` — `null`. На опубликованном документе не должно быть имён частных лиц (владельцев, покупателей, адресатов), людей и цен. Сейчас на сайте 8 разрешённых сертификатов (экспертиза Одесского худ. музея и сертификаты галереи NT-Art).
- **Цены картин публикуются** только через поле `price` в `paintings.json` (см. «Данные»). Сами файлы каталога с ценами (`.pages`/PDF) в репозиторий не кладутся.
- **Инвойсы, цены клиентов (за сколько и кому продано) и приватные документы не публикуются и не добавляются в репозиторий** — ни как файлы, ни как текст.
- В `details` — только фрагменты самой картины, без документов и людей.
- Рабочие материалы (исходные фото `Back/`, `Картины без рамы/`, папка документов, PDF/.pages-каталоги, бэкапы JSON/JS) лежат вне репозитория в `~/Desktop/my-site-materials/`. Новые исходники класть туда, а в `images/` — только обработанные файлы для сайта.
- `.gitignore` дополнительно отсекает `*.pdf`, `*.pages`, `*копия*`, `*.backup*`, `.DS_Store`, `.claude/`.

## Git

- **Git и публикацию Claude делает сам, сразу после готовой правки сайта**, не спрашивая отдельно и не прося пользователя запускать команды или нажимать кнопки на GitHub.
- Порядок: `python3 tools/build_seo.py` → `python3 tools/check_site.py` → `.venv/bin/pytest tests -q` → `git commit` → `git push origin main` → дождаться обновления odesafineart.com (обычно ~1 минута) и проверить живой сайт. `git commit` и `git push` запускать отдельными командами.
- Если проверки или тесты падают — не публиковать, сначала исправить.
- Правила из «Приватные данные» действуют и здесь: перед коммитом убедиться, что в изменения не попали инвойсы, цены клиентов, приватные документы и имена частных лиц (цены картин в поле `price` — можно).
- Удалённый репозиторий: `https://github.com/theodesaschool/odesa-school-site` (публичный). `git push` в `main` = публикация сайта (см. SEO).
