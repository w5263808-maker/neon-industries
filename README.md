# NEON INDUSTRIES

Сайт Minecraft-сервера **NEON INDUSTRIES**.
Minecraft 1.21.1, NeoForge, Chromeware (Create по желанию), modded survival.

## Ссылки

- **Сайт:** https://w5263808-maker.github.io/neon-industries/
- **Новогодний режим:** https://w5263808-maker.github.io/neon-industries/new-year.html
- **Зеркало (Cloudflare Pages):** https://neon-industries.pages.dev
- **Новогодний режим на зеркале:** https://neon-industries.pages.dev/new-year.html
- **Короткая ссылка на сайт:** https://clck.ru/3XbJdf
- **Короткая ссылка на новогодний режим:** https://clck.ru/3XbJdi
- **Сборка модов (релиз v1.0):** https://github.com/w5263808-maker/neon-industries/releases/tag/v1.0
- **Лаунчер (бета):** https://github.com/w5263808-maker/neon-industries/releases/tag/launcher-beta
- **Discord:** https://discord.gg/xafEGEjS8u

## Структура

- `index.html` — основной сайт (вкладки «Главное», «Моды», «Правила», 4 темы оформления)
- `new-year.html` — праздничный режим (гирлянда, снег, золотые маркеры)
- `launcher.html` — страница выбора лаунчера: Windows (`NeonLauncher-Setup.exe`), Linux, macOS Intel, macOS Apple Silicon (бета), SHA-256 и ссылки на проверку VirusTotal, предупреждение о ложных срабатываниях
- `mods.zip` — локальный архив сборки; в git не коммитится (см. `.gitignore`), в релиз выкладывается как `NEON_INDUSTRIES_3.3.zip`

## Как обновить сайт

1. Отредактируй HTML-файлы локально.
2. `git add -A && git commit -m "описание" && git push`
3. GitHub Pages пересоберёт сайт за ~минуту.
4. Зеркало на Cloudflare Pages обнови вручную: `mkdir -p /tmp/cf-pages && cp index.html new-year.html launcher.html /tmp/cf-pages/ && npx wrangler pages deploy /tmp/cf-pages --project-name neon-industries --branch main`

## Как выложить новую сборку

1. Создай новый релиз (вкладка Releases → «Draft a new release») и прикрепи `NEON_INDUSTRIES_3.3.zip`.
2. Обнови ссылку в кнопке «Скачать сборку» на обеих страницах (или поменяй цель у существующей ссылки).
3. Обнови описание релиза на GitHub: новость об обновлении (что добавлено, обновлено, убрано). Это основное место для новостей сборки.