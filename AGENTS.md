# AGENTS.md — lsChanges

Общие правила, операционные правила, флоу-триггер и palace-контракт — в глобальном
слое (репо bjdanko5/agent-rule → ~/.pi/agent/AGENTS.md). Здесь — только специфика
проекта. Не дублировать общее.

## Проект (lsChanges)
- Go-инструмент (модуль `bjdanko5/lsChanges`, net/http + html/template;
  `testLsChanges.go`, конфигурация `options/`) + PHP-версия (`lsChanges.php` —
  SOAP к веб-сервису ЛК zkh_lk1 на 192.168.10.128).
- systemd-сервис `lsChanges.service`: бинарник `sudo go build -o lsChanges`,
  деплой в `/opt/lsChanges/` (`lsChangesServiceRun.bash`).
- Деплой/рестарт: `lsChangesServiceRun.bash`, `deploy2p-ivc.bash` — только по явной команде.
- Git: `github.com/bjdanko5/lsChanges`, ветка `main`; коммитить только свои файлы
  (в worktree есть чужая WIP — не трогать).

### Память — параметры проекта
- wing: `lsChanges` (создаётся первой записью); комнаты: diary, general.
