# Тихий набросок

Сервис, который подсказывает идеи для рисования. Работает в браузере, без сервера и без регистрации.

## Запуск

Открой `index.html` в браузере. Сохранённые идеи хранятся в памяти браузера на этом устройстве.

## Публикация на GitHub Pages

1. Создай репозиторий на github.com, например `tihiy-nabrosok`, сделай его публичным.
2. В папке проекта выполни:

```
git init -b main
git add .
git commit -m "Тихий набросок: первая версия"
git remote add origin https://github.com/<твой-логин>/tihiy-nabrosok.git
git push -u origin main
```

3. В репозитории открой Settings → Pages, в поле Source выбери `Deploy from a branch`, ветка `main`, папка `/ (root)`, и нажми Save.
4. Через пару минут сайт будет доступен по адресу `https://<твой-логин>.github.io/tihiy-nabrosok/`.
