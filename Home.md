# HSHT Wiki

HSHT — кастомный тип документа `.hsht`: бинарный контейнер (header 64B + preview 32B) с телом KDL 2.0, идентичность на UUIDv7, BLAKE3-фингерпринты, навигация по направленному мультиграфу, федерация независимых источников.

> Полная вики живёт в репозитории, в папке [`wiki/`](https://github.com/hi4c0ck/hsht/tree/main/wiki) — этот раздел на GitHub Wiki является её входной страницей и оглавлением. Нормативная спецификация: [`spec/`](https://github.com/hi4c0ck/hsht/tree/main/spec).

## Оглавление (всё — страницы репозитории)

- [Домашняя страница вики](https://github.com/hi4c0ck/hsht/blob/main/wiki/index.md)
- [Глоссарий](https://github.com/hi4c0ck/hsht/blob/main/wiki/glossary.md)

### 01 — Обзор
- [Что такое HSHT](https://github.com/hi4c0ck/hsht/blob/main/wiki/01-overview/what-is-hsht.md)
- [Принципы](https://github.com/hi4c0ck/hsht/blob/main/wiki/01-overview/principles.md)
- [Карта слоёв (крейты)](https://github.com/hi4c0ck/hsht/blob/main/wiki/01-overview/layered-map.md)

### 02 — Формат файла
- [Контейнер: header, preview, body](https://github.com/hi4c0ck/hsht/blob/main/wiki/02-format/container.md)
- [KDL Core-схема, отношения, адресация](https://github.com/hi4c0ck/hsht/blob/main/wiki/02-format/kdl-core-schema.md)
- [Версии и совместимость](https://github.com/hi4c0ck/hsht/blob/main/wiki/02-format/versioning-compatibility.md)

### 03 — Методология (BLAKE3, CRC32C, UUIDv7)
- [BLAKE3 и фингерпринты](https://github.com/hi4c0ck/hsht/blob/main/wiki/03-methodology/blake3-and-fingerprints.md)
- [CRC32C и UUIDv7](https://github.com/hi4c0ck/hsht/blob/main/wiki/03-methodology/crc32c-and-uuidv7.md)
- [Модель целостности](https://github.com/hi4c0ck/hsht/blob/main/wiki/03-methodology/integrity-model.md)

### 04 — Графовый движок
- [Модель графа и CSR](https://github.com/hi4c0ck/hsht/blob/main/wiki/04-engine/graph-model-and-csr.md)
- [Delta, traversal, порядок](https://github.com/hi4c0ck/hsht/blob/main/wiki/04-engine/delta-traversal-ordering.md)
- [Ленивая индексация A–D](https://github.com/hi4c0ck/hsht/blob/main/wiki/04-engine/lazy-indexing.md)

### 05–06 — Разрешение и индексация
- [Resolver и федерация](https://github.com/hi4c0ck/hsht/blob/main/wiki/05-resolution/resolver-and-federation.md)
- [Персистентный кэш и реконсиляция](https://github.com/hi4c0ck/hsht/blob/main/wiki/06-indexing/persistent-cache-and-reconciliation.md)

### 07 — Интерфейсы
- [CLI: справочник](https://github.com/hi4c0ck/hsht/blob/main/wiki/07-interfaces/cli-reference.md)
- [MCP-инструменты](https://github.com/hi4c0ck/hsht/blob/main/wiki/07-interfaces/mcp-tools.md)
- [Rust API](https://github.com/hi4c0ck/hsht/blob/main/wiki/07-interfaces/rust-api.md)

### 08 — Конформность и производительность
- [Фикстуры и валидация](https://github.com/hi4c0ck/hsht/blob/main/wiki/08-conformance/fixtures-and-validation.md)
- [Синтетические тесты](https://github.com/hi4c0ck/hsht/blob/main/wiki/08-conformance/synthetic-tests.md)
- [Измеренная производительность](https://github.com/hi4c0ck/hsht/blob/main/wiki/08-conformance/performance-results.md)

### 09–10 — Практика и развитие
- [Быстрый старт](https://github.com/hi4c0ck/hsht/blob/main/wiki/09-guides/quickstart.md)
- [Lossless-редактирование и профили](https://github.com/hi4c0ck/hsht/blob/main/wiki/09-guides/lossless-editing-and-profiles.md)
- [Отложенное и политика версий](https://github.com/hi4c0ck/hsht/blob/main/wiki/10-roadmap/deferred-and-versioning.md)

Побитовая раскладка заголовка и preview — прямо на главной странице репозитория (раздел «Binary format») и в [wiki/02-format/container](https://github.com/hi4c0ck/hsht/blob/main/wiki/02-format/container.md).
