# HSHT — вики

**HSHT** — открытый кастомный тип документа `.hsht`: бинарный контейнер с быстрым префиксом (header + preview, 96 байт) и текстовым телом на KDL 2.0, идентичность на UUIDv7, навигация по направленному мультиграфу связей между документами. Тип существует сам по себе: его читают и используют без всякого плагина; плагины, CLI и MCP — потребители движка, а не его хозяева.

## Как читать

- **Новичок:** [Что такое HSHT](01-overview-what-is-hsht) → [Быстрый старт](09-guides-quickstart) → [Глоссарий](glossary).
- **Разработчик движка:** [Формат контейнера](02-format-container) → [Методология](03-methodology-blake3-and-fingerprints) → [Граф и CSR](04-engine-graph-model-and-csr) → [Конформность и тесты](08-conformance-fixtures-and-validation).
- **Автор плагина / интегратор:** [Resolver и федерация](05-resolution-resolver-and-federation) → [CLI](07-interfaces-cli-reference) → [MCP-инструменты](07-interfaces-mcp-tools) → [Rust API](07-interfaces-rust-api) → [Как писать профиль](09-guides-lossless-editing-and-profiles).

## Содержание

### 01 — Обзор
- [Что такое HSHT](01-overview-what-is-hsht)
- [Принципы](01-overview-principles)
- [Карта слоёв (крейты)](01-overview-layered-map)

### 02 — Формат файла
- [Контейнер: header, preview, body, ошибки и лимиты](02-format-container)
- [KDL Core-схема, отношения, адресация, расширения](02-format-kdl-core-schema)
- [Версии и совместимость](02-format-versioning-compatibility)

### 03 — Методология и криптография
- [BLAKE3 и фингерпринты: маршрутизация ≠ идентичность](03-methodology-blake3-and-fingerprints)
- [CRC32C и UUIDv7](03-methodology-crc32c-and-uuidv7)
- [Модель целостности: что ловит CRC, что ловит BLAKE3, что не ловит ни то ни другое](03-methodology-integrity-model)

### 04 — Графовый движок
- [Модель графа и CSR-снапшот](04-engine-graph-model-and-csr)
- [Delta, компакция, traversal, гарантии порядка](04-engine-delta-traversal-ordering)
- [Ленивая индексация (стадии A–D)](04-engine-lazy-indexing)

### 05 — Разрешение и федерация
- [Resolver и федерация: маунты, конфликты, CAS](05-resolution-resolver-and-federation)

### 06 — Индексация
- [Персистентный кэш и реконсиляция](06-indexing-persistent-cache-and-reconciliation)

### 07 — Интерфейсы
- [CLI: справочник команд](07-interfaces-cli-reference)
- [MCP: инструменты для агентов](07-interfaces-mcp-tools)
- [Rust API: тур по публичным интерфейсам](07-interfaces-rust-api)

### 08 — Конформность, тесты, производительность
- [Фикстуры и чек-лист валидации](08-conformance-fixtures-and-validation)
- [Синтетические тесты](08-conformance-synthetic-tests)
- [Измеренная производительность](08-conformance-performance-results)

### 09 — Практические руководства
- [Быстрый старт и сквозной пример](09-guides-quickstart)
- [Lossless-редактирование и написание профиля](09-guides-lossless-editing-and-profiles)

### 10 — Развитие
- [Отложенное и политика версий](10-roadmap-deferred-and-versioning)

### Справочное
- [Глоссарий](glossary)
- [Как устроена эта вики](meta-how-wiki-is-organized)

## Вики vs спецификация

В репозитории два 문서ных слоя:

- [`spec/`](https://github.com/hi4c0ck/hsht/blob/main/spec/) — **нормативная замороженная спецификация** (HSHT-CORE, HSHT-CONTAINER, HSHT-RELATIONSHIPS, HSHT-ADDRESSING, HSHT-RESOLVER, HSHT-FEDERATION, HSHT-COMPATIBILITY) + [`schemas/core/`](..-schemas-core-HSHT-CORE-SCHEMA). Это контракт формата: поля, смещения, правила валидации. Меняется только с версией формата.
- **`wiki/` (этот раздел)** — живые объяснения: зачем так устроено, как этим пользоваться, что измерено, что отложено. Вики может расти и переписываться без бампа формата.

**Правило приоритетов при расхождении:** спецификация и код — истина; вики обязана следовать им. Если обнаружил расхождение «вики против кода» — это баг вики, чини вики (и заодно проверь, не баг ли это спецификации).

## Добавить страницу

См. [Как устроена эта вики](meta-how-wiki-is-organized): нумерация разделов, именование файлов, чек-лист новой страницы.
