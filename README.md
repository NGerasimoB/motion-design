# Motion Design

**Как задать ритм анимации, чтобы зритель заметил главное.**

Codex · LottieFiles · 1.0.0 · [English](README.en.md)

[Возможности](#features) · [Установка](#install) · [Команды](#commands) · [FAQ](#faq)

<a name="features"></a>

## Что делает Motion Design

Помогает выбрать длительность, траекторию и темп движения для интерфейса или видеосцены.

```text
$motion-design На экране одновременно появляются заголовок, график и итоговая цифра.
Предложи порядок и длительность появления. Пока без кода.
```

Результат: последовательность появления элементов, длительности и пояснение, на чём удерживать внимание.

## Зачем это нужно

Если график строится одновременно с появлением вывода, зритель может прочитать цифру и пропустить её причину. Можно сначала показать данные, затем выделить нужную точку и только потом вывести итог.

## Как это работает

1. Опиши действие и то, что зритель должен заметить.
2. Подбери характер движения, длительность и ускорение.
3. Распредели события во времени и проверь, не перекрывают ли они друг друга.

<a name="install"></a>

## Установка

```text
Установи в Codex из https://github.com/NGerasimoB/motion-design, ветка main.
Скопируй SKILL.md, director/, patterns/, reference/ и LICENSE из корня
в $CODEX_HOME/skills/motion-design/. Сохрани локальные правки.
Проверь доступность навыка без генерации видео.
```

<details>
<summary><strong>Требования</strong></summary>

Для разбора достаточно Codex. Для реализации нужен инструмент проекта: CSS, GSAP, Lottie, Remotion или другой движок.

</details>

<details>
<summary><strong>Ручная установка</strong></summary>

Распакуй [ZIP](https://github.com/NGerasimoB/motion-design/archive/refs/heads/main.zip). Перенеси содержимое корня в `~/.codex/skills/motion-design/`. Проверь, что рядом с `SKILL.md` есть `director/`, `patterns/` и `reference/`.

</details>

<details>
<summary><strong>Проверка, обновление и удаление</strong></summary>

В новом чате выбери `$motion-design` и попробуй первый запрос. Для обновления сохрани свои изменения и замени папку навыка. Для удаления убери только её.

</details>

<a name="commands"></a>

## Готовые команды

| Запрос | Результат |
|---|---|
| `$motion-design Почему меню резко исчезает?` | Разбор длительности и замедления |
| `$motion-design Разнеси появление пяти карточек` | Очерёдность и интервалы |

<a name="faq"></a>

## FAQ

<details>
<summary><strong>Это видеоредактор?</strong></summary>

Нет. За монтаж и экспорт отвечает, например, [Media Studio](https://github.com/NGerasimoB/media-studio).

</details>

<details>
<summary><strong>Нужен ли Lottie для CSS?</strong></summary>

Нет. Рекомендации по времени и движению можно применять в CSS.

</details>

<details>
<summary><strong>История изменений</strong></summary>

17.12.2026 · Публикация версии 1.0.0 от LottieFiles с двуязычным описанием.

</details>

<details>
<summary><strong>Техническая документация</strong></summary>

[SKILL.md](SKILL.md) · [Director](director/) · [Patterns](patterns/) · [Reference](reference/)

</details>

<details>
<summary><strong>Лицензия и источник</strong></summary>

[MIT](LICENSE) · © 2025 LottieFiles · [LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill/tree/d77a9fc8cb371cab1ba5420df5bfd232cd14c9bb/skills/motion-design)

</details>

---

Автор навыка: LottieFiles · [Каталог NGerasimoB](https://github.com/NGerasimoB)
