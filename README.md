# Сайт курса «Курс директоров ОСО» (GitHub Pages)

Опубликованный адрес: https://sn208824-maker.github.io/kurs-oso/

## Структура
- `index.html` — главная страница со списком дней курса
- `day01/index.html` — интерактивный конспект Дня 1 (видео, аудио, конспект, слайды, карточки, инфографика, тест, 3 игры)
- `day01/test.html`, `day01/cards.html`, `day01/game1_match.html`, `day01/game2_tf.html`, `day01/game3_sort.html` — отдельные интерактивы
- `day01/media/` — видео и аудио для встроенных плееров
- `day01/files/` — PDF, PNG, PPTX, DOCX для скачивания
- `.nojekyll` — отключает обработку Jekyll на GitHub Pages (не удалять)

Все страницы самодостаточные (CSS, JS и картинки встроены), внешних библиотек нет.

## Как добавить новый день
1. Положить готовую папку дня в `site/` с именем `dayNN` (`day02`, `day03`, …): `site/day02/index.html` и т. д.
   Все ссылки внутри дня должны быть относительными (`media/...`, `files/...`, `index.html`), без путей, начинающихся с `/`.
2. На главной странице `site/index.html` в блоке «Дни курса» добавить плитку:
   ```html
   <a class="tile" href="day02/index.html"><span class="ic">📗</span><b>День 2</b><span class="muted">Тема дня</span></a>
   ```
3. Опубликовать: `bash /workspace/kurs-oso/deploy.sh "Добавлен день 2"`
   Скрипт отправляет содержимое `site/` в репозиторий `sn208824-maker/kurs-oso` (ветка `main`);
   GitHub Pages пересобирает сайт за 1–2 минуты.
4. Проверить ссылки:
   - https://sn208824-maker.github.io/kurs-oso/
   - https://sn208824-maker.github.io/kurs-oso/day02/

Для публикации нужен токен GitHub в переменной окружения `GITHUB_TOKEN` (classic PAT, право `repo`).
