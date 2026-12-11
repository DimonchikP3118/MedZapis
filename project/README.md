# Проектирование информационной системы распределения времени на подготовку к экзаменам

| | |
|---|---|
| Студент | Лукошников Дмитрий Викторович |
| Группа / поток | К3342 / 1.2 |
| Задача | № 10 из списка проектных задач |
| Тип | Решатель с файловым интерфейсом |

Программа распределяет учебное время между двумя экзаменами с разными сроками. Метод Беллмана выбирает расписание на дни с дискретным шагом, а метод ломаных распределяет время в последний день, когда можно готовиться к обоим экзаменам. Сценарии сложности билетов позволяют сравнить план с наименьшими ожидаемыми потерями и план с наилучшим результатом в худшем сценарии.

## Как запустить решатель

В этом репозитории размещена проектная документация по ПРИС. Код приложения и материалы по методам оптимизации находятся в отдельном [репозитории MetOptim](https://github.com/DimonchikP3118/MetOptim/tree/main/project).

Для запуска скачайте проект MetOptim и выполните команды из папки `project` этого репозитория, Python 3.11 или новее:

```bash
python -m app.src.main app/data/example.json --criterion both --output app/results/example.json
python -m unittest discover -s app/tests -v
```

Для расчёта и тестов достаточно стандартной библиотеки Python. Установка библиотеки для повторного построения графиков описана в [README приложения](https://github.com/DimonchikP3118/MetOptim/blob/main/project/app/README.md).

## Оглавление материалов по методам оптимизации

1. [Анализ текстовой формулировки](https://github.com/DimonchikP3118/MetOptim/blob/main/project/docs/01_analysis.md)
2. [Математическая постановка](https://github.com/DimonchikP3118/MetOptim/blob/main/project/docs/02_formulation.md)
3. [Анализ постановки и схема решения](https://github.com/DimonchikP3118/MetOptim/blob/main/project/docs/03_solution_scheme.md)
4. [Алгоритм по ГОСТ 19.701-90](https://github.com/DimonchikP3118/MetOptim/blob/main/project/docs/04_algorithm.md)
5. [Реализация и формат данных](https://github.com/DimonchikP3118/MetOptim/blob/main/project/app/README.md)
6. [Пример решения](https://github.com/DimonchikP3118/MetOptim/blob/main/project/docs/05_example.md)
7. [Заключение](https://github.com/DimonchikP3118/MetOptim/blob/main/project/docs/06_conclusion.md)


## Проектная документация по ПРИС

- [Дизайн-документ](docs/design/design-document.md)
- [Диаграммы и макеты (draw.io)](docs/design/diagrams/All_diagrams.drawio)
- [Репозиторий курса «Методы оптимизации»](https://github.com/DimonchikP3118/MetOptim/tree/main/project)

Исходная программа и этапы проекта по методам оптимизации остаются в MetOptim. В репозитории ПРИС они не дублируются.

## История версий

| Версия | Изменение |
|---|---|
| 1.0 | Добавлена проектная документация по ПРИС: требования, архитектура, диаграммы и макеты, план тестирования и реализации. |
| 1.1 | Документация размещается отдельно от MetOptim; ссылки на исходные материалы обновлены. |
