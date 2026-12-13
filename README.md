# Filword Privacy — готовый репозиторий для GitHub Pages

Внутри — статический сайт без зависимостей:

- `index.html` — точка входа;
- `privacy.html` — политика конфиденциальности;
- `support.html` — поддержка и FAQ;
- `styles.css` — светлая/тёмная тема.

## Как опубликовать

```bash
cd PrivacySite
git init
git add .
git commit -m "docs: политика и поддержка Филвордии"
git branch -M main
git remote add origin https://github.com/<username>/filword-privacy.git
git push -u origin main
```

Workflow `.github/workflows/pages.yml` включит GitHub Pages
автоматически после первого пуша. Ручная настройка не нужна.

После публикации URL будут такими:

```text
https://<username>.github.io/filword-privacy/privacy.html
https://<username>.github.io/filword-privacy/support.html
```

Эти ссылки нужно подставить в App Store Connect и в
`Docs/AppStore/metadata-ru.md` вместо `example.com`.

Перед публикацией проверь, что email и дата актуальны. Если позже
появится Yandex Mobile Ads, обнови политику до включения рекламы.
