## Безопасная настройка OpenCode

### Чек-лист
- Создан `~/.config/opencode/opencode.json` c с "permissions": [{ "action": "*", "resource": "*", "effect": "ask" }] первым правилом.
- read на .env, *.pem, */.ssh/*, персональные каталоги ключей — deny.
- external_directory закрыт, доверенные каталоги перечислены явно.
- Shell — allowlist из 3-5 безопасных команд, деструктивные (rm, sudo, git push --force, reset --hard) в deny.
- policies.tool.use дублирует критичные запреты, чтобы «Allow always» их не снял.
- MCP/skills/plugins ограничены, ключи только через {env:...} или {file:...}.
- Проверено, что проектные конфиги в ваших репозиториях не расширяют права молча.
  
Настройки агентов, инструментов и разрешений живут в opencode.json / opencode.jsonc (JSONC — с комментариями). Выберите уровень:

| Уровень	     | Путь  	                                         | Назначение |
| ------------ | ------------------------------------------------| ---------- |
| Проект	     | ./opencode.jsonc или ./.opencode/opencode.jsonc | правила для конкретного репозитория, уезжают в git |
| Пользователь | ~/.config/opencode/opencode.jsonc ($XDG_CONFIG_HOME)	| ваши личные правила для всех проектов | 
| Система      | /etc/opencode/ (Linux), /Library/Application Support/opencode (macOS) | машинные политики для всех пользователей |
| MDM	         | ai.opencode.managed (macOS)	                   | самый высокий приоритет, переопределить нельзя|

Приоритет: системный и managed конфиг перекрывает глобальный, глобальный перекрывает проектный. Проектный файл может ослабить ваши личные правила — это главный риск при работе в чужих репозиториях.

Для терминальных настроек (темы, клавиши) есть отдельный ~/.config/opencode/cli.json — разрешений там нет, не путайте.
Минимум для старта:
{
  "$schema": "https://opencode.ai/config.json"
}
$schema даёт автодополнение и проверку полей в редакторе.

### Разрешения

Разрешения — упорядоченный список правил. Каждое правило: action (что), resource (над чем), effect (allow | deny | ask).
```
{
  "permissions": [
    { "action": "shell", "resource": "git status *", "effect": "allow" }
  ]
}
```

Ключевые свойства:
- Побеждает последнее совпавшее правило. Широкое правило ставится первым, исключения — после него.
- Если ничего не совпало — ask.
- Базовая политика любого агента разрешает всё, кроме read для *.env и *.env.* (там ask, а *.env.example разрешён). То есть «по умолчанию безопасно» — это неправда, безопасность надо дописывать руками.
- Шаблоны — whole-value: * (любые символы, включая /), ? (один символ). Шаблон, заканчивающийся на  *, совпадает и с командой без аргументов.
- Несколько ресурсов в одной операции (например, патч по многим файлам): любой deny запрещает всё, иначе любой ask спрашивает.
- Ответ «Allow always» сохраняет постоянное проектное правило allow. Оно не перебивает настроенный deny, но живёт долго — периодически чистите такие сохранённые шаблоны.

##### Готовый безопасный конфиг
```json
{
  "$schema": "https://opencode.ai/config.json",

  "permissions": [
    // 1. По умолчанию всё спрашивать
    { "action": "*", "resource": "*", "effect": "ask" },

    // 2. Чтение и поиск по проекту — без вопросов
    { "action": "read",  "resource": "*", "effect": "allow" },
    { "action": "glob",  "resource": "*", "effect": "allow" },
    { "action": "grep",  "resource": "*", "effect": "allow" },

    // 3. Секреты и ключи — всегда запрет
    { "action": "read", "resource": "*.env",        "effect": "deny" },
    { "action": "read", "resource": "*.env.*",      "effect": "deny" },
    { "action": "read", "resource": "*.pem",        "effect": "deny" },
    { "action": "read", "resource": "*id_rsa*",     "effect": "deny" },
    { "action": "read", "resource": "*/.ssh/*",     "effect": "deny" },
    { "action": "read", "resource": "*.aws/*",      "effect": "deny" },
    { "action": "read", "resource": "*secrets/*",   "effect": "deny" },

    // 4. Запись — только внутри проекта, и спрашивать
    { "action": "edit", "resource": "*", "effect": "ask" },
    { "action": "edit", "resource": ".git/*", "effect": "deny" },

    // 5. Шелл: узкий allowlist вместо чёрного списка
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "git status *",  "effect": "allow" },
    { "action": "shell", "resource": "git diff *",    "effect": "allow" },
    { "action": "shell", "resource": "git log *",     "effect": "allow" },
    { "action": "shell", "resource": "ls *",          "effect": "allow" },
    { "action": "shell", "resource": "cat *",         "effect": "ask" },
    { "action": "shell", "resource": "rm *",          "effect": "deny" },
    { "action": "shell", "resource": "sudo *",        "effect": "deny" },
    { "action": "shell", "resource": "git push *",    "effect": "deny" },
    { "action": "shell", "resource": "git reset --hard *", "effect": "deny" },
    { "action": "shell", "resource": "curl *",        "effect": "ask" },
    { "action": "shell", "resource": "wget *",        "effect": "ask" },

    // 6. Внешние каталоги: по умолчанию запрещаем выход за проект
    { "action": "external_directory", "resource": "*", "effect": "deny" },
    { "action": "external_directory", "resource": "~/reference/*", "effect": "allow" },
    { "action": "read", "resource": "~/reference/*", "effect": "allow" },
    { "action": "edit", "resource": "~/reference/*", "effect": "deny" },

    // 7. Сеть — спрашивать
    { "action": "webfetch",   "resource": "*", "effect": "ask" },
    { "action": "websearch",  "resource": "*", "effect": "ask" }
  ],

  // Жёсткие запреты: не спрашивают, не перебиваются «Allow always»
  "policies": [
    { "action": "tool.use", "resource": "shell:git push *",  "effect": "deny" },
    { "action": "tool.use", "resource": "shell:sudo *",      "effect": "deny" },
    { "action": "tool.use", "resource": "read:*/.ssh/*",     "effect": "deny" },
    { "action": "tool.use", "resource": "edit:*.env",        "effect": "deny" },
    { "action": "mcp.use",  "resource": "*",                 "effect": "deny" },
    { "action": "mcp.use",  "resource": "github",            "effect": "allow" },
    { "action": "plugin.use", "resource": "*",               "effect": "allow" }
  ]
}
```

Порядок внутри массива важен: external_directory: * deny идёт раньше разрешения конкретной папки.

##### Ключевые поверхность риска и что с ними делать
Shell. Самый опасный инструмент: он выполняется с правами вашего пользователя — файловая система, сеть, процессы. Вывод путей из текста команды — best effort, поэтому «умные» чёрные списки обманываются (eval, странный синтаксис, склейки). Правильная стратегия — узкий allowlist (git status, ls, grep) плюс ask на всё остальное. Если хоть одно shell-правило с deny применимо, а команду нельзя разобрать сканером, она просто падает с ошибкой — это ожидаемое поведение, а не баг.
external_directory. По умолчанию внешние пути не спрашиваются вообще. Для агента «внешний» — это всё вне текущего проекта и worktree. Ставьте ask или deny и разрешайте конкретные доверенные каталоги. Это же правило проверяется перед read/edit/write/patch и для рабочего каталога shell.
Секреты. Держите ключи не в конфиге, а в переменных окружения или отдельных файлах:
```
{
  "providers": {
    "anthropic": {
      "settings": { "apiKey": "{env:ANTHROPIC_API_KEY}" }
    }
  }
}
```

Поддерживается и {file:~/.secrets/openai-key}. Не вписывайте токены в opencode.jsonc — он попадает в git и в бэкапы. Плюс запретите read на .env и ключи (см. конфиг выше): один .env в контексте модели — это уже утечка наружу.
MCP-серверы. Каждый сторонний сервер — это чужие инструменты с доступом к вашим данным. Правило по умолчанию mcp.use: * deny и точечные allow — самый предсказуемый вариант. Для аутентификации используйте OAuth (/mcps), а не ключи в заголовках; если заголовок неизбежен — {env:MCP_API_KEY}.
Skills и плагины. Плагин исполняет код в вашем процессе, skill подсовывает агенту инструкции. Ограничивайте через skill.use / plugin.use, если работаете в недоверенном репозитории.
Сабагенты. action: "subagent" с ресурсом-идентификатором агента. Общий ask на * покрывает и запуск сабагентов; отдельные правила задавайте в agents.<id>.permissions (они добавляются после глобальных, а не заменяют их).
Code Mode. action: "execute" — запрет убирает Code Mode и показывает инструменты напрямую; вложенные инструменты всё равно проверяются своими правилами.

### Гигиена вокруг
- Чужие репозитории. Проектный opencode.jsonc может ослабить ваши правила. Перед запуском в незнакомом проекте просмотрите его конфиг, а по-настоящему жёсткие ограничения держите в системном каталоге или через MDM — их проектный файл не перебьёт.
- update. В глобальном конфиге: "update": "notify" (по умолчанию) или "auto", если доверяете каналу обновлений; "disable" — если нужна воспроизводимость. Проектные значения игнорируются.
- Снапшоты. "snapshots": true даёт откат правок агента — дешёвая страховка от неудачного рефакторинга.
- Приватность логов. Логи лежат в ~/.local/share/opencode/log/opencode.log; перед тем как делиться ими, вырезайте ключи, заголовки и содержимое файлов.
- Конфиг применяется на лету — перезапускать OpenCode после правок не нужно. Если что-то не подхватилось, /reload. Перезапускайте только фоновый сервис, и только если он завис (opencode service restart).

