# PortGuard — карта репозитория

Android-интерфейс, Rust-демон и шаблон системного модуля. Карта охватывает основные точки входа ветки `main`.

## Где искать по задаче

| Задача | С чего начать |
|---|---|
| Android-интерфейс | [MainActivity.kt](application/app/src/main/java/com/android/portguard/MainActivity.kt) → [app/](application/app) |
| Состояние и правила демона | [main.rs](rust/portguard/src/main.rs) → [daemon.rs](rust/portguard/src/daemon.rs) → [policy/](rust/portguard/src/policy) |
| Упаковка и состояние проекта | [module_template/](module_template) → [PORTGUARD_PROGRESS.md](PORTGUARD_PROGRESS.md) → [PORTGUARD_REVIEW.md](PORTGUARD_REVIEW.md) |

## Дерево ключевых файлов

- [application/app/](application/app)
  - [src/main/java/com/android/portguard/MainActivity.kt](application/app/src/main/java/com/android/portguard/MainActivity.kt)
- [module_template/](module_template)
- [PORTGUARD_PROGRESS.md](PORTGUARD_PROGRESS.md)
- [PORTGUARD_REVIEW.md](PORTGUARD_REVIEW.md)
- [README.md](README.md)
- [rust/portguard/src/](rust/portguard/src)
  - [daemon.rs](rust/portguard/src/daemon.rs)
  - [main.rs](rust/portguard/src/main.rs)
  - [policy/](rust/portguard/src/policy)

## Как продолжить работу

Чтобы посмотреть остальные отслеживаемые файлы выбранной части проекта, выполните из корня:

```sh
git ls-files -- application/app/src/main/java/com/android/portguard
```

Структура сверена с коммитом `de0b5c3cfe8e`. При продолжении в другой ревизии проверьте, какие пути добавились, исчезли или переехали:

```sh
git diff --name-status --diff-filter=ADR -M de0b5c3cfe8e HEAD
```

При переносе указанного файла или появлении нового основного модуля обновите его маршрут в этой карте вместе с изменением.
