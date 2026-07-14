# Настройка регистрации на Cloudflare Pages

1. Создайте базу D1 с названием `patriki-sk-users`.
2. Выполните в D1 консоли содержимое `schema.sql`.
3. Подключите базу к Pages-проекту:
   - Workers & Pages → проект → Settings → Functions → Bindings;
   - Add D1 database binding;
   - Variable name: `DB`;
   - выберите базу `patriki-sk-users`.
4. Перезапустите деплой.

Для Pages Functions проект нужно публиковать через GitHub-подключение или Wrangler, чтобы папка `functions` была развернута. Обычная загрузка только `index.html` регистрацию не запускает.

Первый зарегистрированный аккаунт автоматически получает роль `admin`. Следующие аккаунты получают `pending`. Чтобы выдать редактору доступ, выполните в D1:

```sql
UPDATE users SET role='editor' WHERE username='логин_пользователя';
```
