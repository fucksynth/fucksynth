# как это применить

Всё лежит в этой папке. Ниже — что куда кладётся и что придётся сделать руками в вебе.

```
github-profile/
  README.md                      -> fucksynth/fucksynth:README.md
  .github/FUNDING.yml            -> fucksynth/fucksynth:.github/FUNDING.yml
  .github/workflows/metrics.yml  -> fucksynth/fucksynth:.github/workflows/metrics.yml
  SECURITY.md                    -> шаблон, копируется в каждый проект
  assets/social-preview.png      -> Settings -> Social preview (1280x640)
  assets/social-preview.svg      -> исходник, если захочешь править
```

## 1. README

Репозиторий `fucksynth/fucksynth` уже существует, просто замени в нём `README.md` на этот.
Всё, что было, сохранено: заголовок, skillicons и общий вид. Добавились ссылки, список проектов
с бейджами коммитов и блок со статистикой.

Если не нравится карточка статистики — удали секцию `### commits` целиком, бейджи в таблице
проектов останутся и продолжат работать.

## 2. FUNDING.yml

Кладётся в `.github/FUNDING.yml` профильного репо. Тогда кнопка Sponsor появится **только**
на этом репо. Чтобы она была на всех твоих репозиториях — создай отдельный репо `fucksynth/.github`
и положи файл туда.

Если GitHub Sponsors когда-нибудь одобрят — раскомментируй `github: [fucksynth]` в файле.

## 3. SECURITY.md

Это шаблон, а не файл для профиля. Скопируй его в корень `fuckgram`, `spaceten-web-desktop`,
`fuckgram-plugins` — там, где есть релизы и пользователи. Текст уже под твои проекты, поправь
сроки ответа, если пишешь быстрее.

## 4. Статистика коммитов

В README две вещи:

- **бейджи `commits` в таблице** — shields.io, живые данные GitHub API, ничего настраивать не надо;
- **карточка в `### commits`** — github-readme-stats, показывает звёзды и коммиты за год.
  Это чужой сервис: иногда он лежит или упирается в rate limit.

Если хочешь статистику, которая не зависит от чужих серверов — есть `metrics.yml`:
он раз в сутки генерирует `metrics.svg` прямо в твоём репо (графики по часам и дням недели
плюс календарь коммитов за год).

Порядок:

1. Settings -> Developer settings -> Personal access tokens -> Fine-grained token.
   Доступ: `fucksynth/fucksynth` — Contents: read and write; остальные репы — Contents: read.
   (Или classic token со скоупами `repo`, `read:user`.)
2. В `fucksynth/fucksynth`: Settings -> Secrets and variables -> Actions -> New repository secret,
   имя `METRICS_TOKEN`, значение — токен.
3. Actions -> `metrics` -> Run workflow.
4. Дождись коммита `metrics.svg`, открой его и реши, нравится ли.
5. Раскомментируй блок в конце README (там `<img src="metrics.svg">`) и, если хочешь,
   удали карточку выше.

Важно: `metrics.svg` появится только после первого прогона. Не пушь README с раскомментированным
блоком раньше — будет битая картинка.

В `metrics.yml` стоит `config_timezone: Europe/Moscow` — поменяй, если часовой пояс другой,
иначе «самые активные часы» будут врать.

## 5. Social preview

`assets/social-preview.png` — готовая картинка 1280x640. Settings -> Social preview ->
Upload an image. Это то, что видно в твитах, телеге и дискорде при вставке ссылки.

Для каждого крупного репо (`fuckgram`, `spaceten-web-desktop`) сделай то же самое,
только с их скриншотами из `docs/`.

## 6. Руками в вебе, без файлов

- **Bio**: Settings -> Public profile -> Bio. Например: `backend & desktop dev · pentest · rust / c++ / c#`.
- **Social links**: туда же, 4 слота — `fxck.cc`, `t.me/fucksynth`, `t.me/fucksynths`, donatepay.
- **Pins**: профиль -> Customize your pins -> добавить `fuckgram-plugins`, `spaceten-ios`,
  `lyric-studio` (сейчас занято 3 из 6).
- **Topics** в репо: `spaceten`, `telegram-client`, `rust`, `webview2`, `lua`, `plugins` —
  без них репо не находится поиском GitHub.
- **Archive**: `cleanmyram-deprecated` -> Settings -> Archive this repository. Плашка «Archived»
  выглядит лучше, чем `-deprecated` в названии.
- **Status**: на главной профиля «Set status» -> `working on fuckgram` со ссылкой на репо.

## 7. Проверка

- открой README в светлой и тёмной теме — иконки и карточка переключаются через `<picture>`;
- проверь, что бейджи не показывают `invalid` (бывает, если репо переименовать);
- прогони `metrics` вручную ещё раз после смены `config_timezone`.

## Что не вошло

Сознательно не стал добавлять: счётчик просмотров, snake-анимацию, top-languages, трофеи
и «spotify now playing». Они либо ломают твой минимализм, либо висят на чужих серверах.
Если что-то из этого всё же хочется — скажи, добавлю аккуратно.
