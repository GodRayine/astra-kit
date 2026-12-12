# Astra Kit для Codex

Один навык **`$astra-prompt`** помогает написать промпт с нуля, разобрать существующий, убрать лишние инструкции или сравнить две версии. Основа — [рекомендации OpenAI по промптингу для GPT‑6.3 Astra](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.3-astra#gpt-6.3-astra-prompting-best-practices).

[Разбор пяти практик с примерами](plugins/astra-kit/skills/astra-prompt/references/analysis.md) · [Как проверить правку](plugins/astra-kit/skills/astra-prompt/references/comparison.md) · [Инструкции навыка](plugins/astra-kit/skills/astra-prompt/SKILL.md)

## Подключение

Источник для каталога плагинов Codex — `https://github.com/GodRayine/astra-kit.git`. Для приватного репозитория понадобится доступ к нему через Git.

В терминале с установленным Codex CLI выполните две команды.

```powershell
codex plugin marketplace add https://github.com/GodRayine/astra-kit.git
codex plugin add astra-kit@astra-kit-marketplace
```

Откройте новый чат в Codex. Если навык не появился, перезапустите приложение. Проверить установку можно командой `codex plugin list --marketplace astra-kit-marketplace`.

## Примеры запросов

**Составить промпт**

```text
$astra-prompt Составь промпт для письма покупателю по заметкам поддержки.
Покупателю важно знать, как проверить заказ. Верни только промпт.
```

**Найти противоречие**

```text
$astra-prompt Проверь этот промпт. Обработчик принимает только число.
«Посчитай количество строк в {data}. Верни целое число.
В конце всегда объясняй, как получился ответ».
```

**Сравнить две версии**

```text
$astra-prompt Сравни версии A и B. Придумай пограничные случаи.
A — «Перескажи заметки инженера для клиента».
B — «Расскажи клиенту, какие функции доступны. Исключи внутренние гипотезы».
```

Навык можно вызвать по имени. Codex также может выбрать его по смыслу запроса. Для работы самого навыка не нужны отдельные ключи или сервер. Он не меняет модель, настройки рассуждения или глобальные инструкции.

Версия 2026.4 · [Документация по каталогам плагинов Codex](https://developers.openai.com/plugins/build/plugins)
