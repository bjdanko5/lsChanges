# AGENTS.md — lsChanges

**ПЕРВОЕ ДЕЙСТВИЕ В СЕССИИ:** выполни блок `Warm-start` ниже, прежде чем отвечать
на любой запрос.

## Общие правила — зеркало (источник истины: palace `agent/rules`)

Общие правила (стиль, tool priority, UTF-8, codemode, анти-цикл) загружаются из
palace через warm-start. Fallback при недоступности palace: отвечать кратко, на
русском; поиск кода → asgrep первым, типы/диагностика → LSP; явный
`encoding='utf-8'`; первая строка codemode — `// @options`, независимые вызовы
батчить (`Promise.allSettled`); коммитить только свои файлы.

## Warm-start (молча, один codemode-блок)
```javascript
// @options: {"max_output_tokens": 600}
const settled = await Promise.allSettled([
  tools.mcp__mempalace__palace_query({
    command: 'FIND "agent rules style tool priority encoding" IN agent/rules LIMIT 5'
  }),
  tools.mcp__mempalace__palace_query({
    command: 'KG agent'
  })
]);
const [rulesR, kgR] = settled;
if (rulesR.status === 'rejected' && kgR.status === 'rejected') {
  return {
    warmStart: 'FAILED',
    note: 'palace недоступен (217/ssh/MCP) — действуй по fallback-разделам этого AGENTS.md («Память», правила проекта); после починки palace повтори warm-start',
    errors: [String(rulesR.reason).slice(0, 150), String(kgR.reason).slice(0, 150)]
  };
}
const parse = r => (r?.content?.[0]?.text ? JSON.parse(r.content[0].text) : {});
const hits = rulesR.status === 'fulfilled' ? (parse(rulesR.value).results ?? []) : [];
const facts = kgR.status === 'fulfilled' ? (parse(kgR.value).facts ?? []) : [];
return {
  warmStart: (rulesR.status === 'fulfilled' && kgR.status === 'fulfilled') ? 'OK' : 'PARTIAL',
  rules: hits.map(h => h.text),
  facts: facts.map(f => `${f.predicate} -> ${f.object}`)
};
```

## Проект (lsChanges)

- Go-инструмент (модуль `bjdanko5/lsChanges`, net/http + html/template;
  `testLsChanges.go`, конфигурация `options/`) + PHP-версия (`lsChanges.php` —
  SOAP к веб-сервису ЛК zkh_lk1 на 192.168.10.128).
- systemd-сервис `lsChanges.service`: бинарник `sudo go build -o lsChanges`,
  деплой в `/opt/lsChanges/` (`lsChangesServiceRun.bash`).
- Деплой/рестарт: `lsChangesServiceRun.bash`, `deploy2p-ivc.bash` —
  только по явной команде.
- Git: репозиторий `github.com/bjdanko5/lsChanges`, ветка `main`;
  коммитить только свои файлы (в worktree есть чужая WIP — не трогать).

### Флоу агентов
По триггеру «Дальше флоу» / «Старт флоу» / «Флоу <N>» — прочитать
`docs/agent_flows.md` и следовать ему (Флоу 0 планирование / Флоу 1 исполнение).
Без триггера документ не читать.

### Память — MemPalace MCP (light-режим, сервер 192.168.10.217)

- wing: `lsChanges` (создаётся первой записью); `agent_name: "pi"`; комнаты: diary, general.
- Запросы: `palace_query({ command: 'FIND "<запрос>" IN lsChanges LIMIT 5' })`,
  `KG <сущность>`, `diary_read`.
- Запись: `palace_exec({ action: 'diary_write', agent_name: 'pi', topic: '<латиница>',
  entry: '<текст>' })`; граф — `kg_add` идемпотентен (subject/predicate/object
  ≤128 символов). НЕ `diary_search`.
- Итоги сессий — в дневник (room `diary`).