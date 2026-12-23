# NEON INDUSTRIES

Сайт Minecraft-сервера **NEON INDUSTRIES**.
Minecraft 26.3, Paper, ванильное выживание без модов.

## Ссылки

- **Сайт:** https://w5263808-maker.github.io/neon-industries/
- **Новогодний режим:** https://w5263808-maker.github.io/neon-industries/new-year.html
- **Зеркало (Cloudflare Pages):** https://neon-industries.pages.dev
- **Новогодний режим на зеркале:** https://neon-industries.pages.dev/new-year.html
- **Короткая ссылка на сайт:** https://clck.ru/3XbJdf
- **Короткая ссылка на новогодний режим:** https://clck.ru/3XbJdi
- **Лаунчер (бета, страница):** https://w5263808-maker.github.io/neon-industries/launcher.html
- **Карта мира (BlueMap):** https://neon-industries-map.pages.dev/ — HTTPS-прокси к BlueMap на сервере, встроена во вкладку «Карта» на сайте
- **Discord:** https://discord.gg/xafEGEjS8u

## Структура

- `index.html` — основной сайт (вкладки «Главное», «Правила», «Карта», 4 темы оформления)
- `new-year.html` — праздничный режим (гирлянда, снег, золотые маркеры)
- `launcher.html` — отдельная страница лаунчера для старой версии 1.21.1 NeoForge: Windows (`NeonLauncher-Setup.exe`), Linux, macOS Intel, macOS Apple Silicon (бета), SHA-256 и ссылки на проверку VirusTotal; с основного сайта не ссылается
- `mods.zip` — локальный архив старой сборки модов; в git не коммитится (см. `.gitignore`)

## Как обновить сайт

1. Отредактируй HTML-файлы локально.
2. `git add -A && git commit -m "описание" && git push`
3. GitHub Pages пересоберёт сайт за ~минуту.
4. Зеркало на Cloudflare Pages обнови вручную: `mkdir -p /tmp/cf-pages && cp index.html new-year.html launcher.html /tmp/cf-pages/ && npx wrangler pages deploy /tmp/cf-pages --project-name neon-industries --branch main`
