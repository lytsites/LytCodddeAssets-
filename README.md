# inVision U Candidate Analyzer

Рабочий прототип для комиссии inVision U.

Система читает папку с подпапками кандидатов, анализирует анкету, эссе и интервью и возвращает структурированный результат для комиссии:
- рекомендацию по кандидату;
- потенциал и качество подтверждений;
- подтверждённые сигналы;
- риски и спорные точки;
- вопросы для живого интервью.

## Состав проекта

- [batch_candidate_analyzer.py](C:/Users/HACKER/Desktop/Decentrathon/workspace/prototype/batch_candidate_analyzer.py)  
  Основной анализатор и CLI.
- [web_app.py](C:/Users/HACKER/Desktop/Decentrathon/workspace/prototype/web_app.py)  
  Локальный веб-интерфейс для комиссии.
- [frontend](C:/Users/HACKER/Desktop/Decentrathon/workspace/prototype/frontend)  
  HTML, CSS и JS интерфейса.
- [TARGET_CANDIDATE_PROFILE.json](C:/Users/HACKER/Desktop/Decentrathon/workspace/prototype/TARGET_CANDIDATE_PROFILE.json)  
  Эталонный профиль кандидата.
- [sample_candidates](C:/Users/HACKER/Desktop/Decentrathon/workspace/prototype/sample_candidates)  
  Пример структуры входных данных.
- [ARCHITECTURE.md](C:/Users/HACKER/Desktop/Decentrathon/workspace/prototype/ARCHITECTURE.md)  
  Краткая техническая схема решения.

## Формат входных данных

```text
sample_candidates/
  candidat_01/
    profile.txt
    essay.txt
    interview.txt
```

Поддерживаются файлы:
- `.txt`
- `.md`
- `.json`

Дополнительно:
- профиль может быть обычным текстом или структурой вида `Ключ: значение`;
- интервью можно передавать в формате `Вопрос:` / `Ответ:`;
- если часть файлов отсутствует, прототип не падает, а снижает уверенность и помечает пробелы в данных.

## Результат по кандидату

Прототип возвращает:
- рекомендацию;
- потенциал `0-100`;
- соответствие эталону;
- качество подтверждений;
- риск ИИ-помощи;
- флаги для комиссии;
- краткую записку;
- список того, что уже подтверждено и что нужно проверить на интервью.

## Запуск

Установить зависимости:

```bash
pip install requests python-dotenv
```

Запуск локального интерфейса:

```bash
python web_app.py
```

Открыть:

```text
http://127.0.0.1:8000
```

Запуск анализа из CLI:

```bash
python batch_candidate_analyzer.py sample_candidates --pretty
```

Запуск без LLM:

```bash
python batch_candidate_analyzer.py sample_candidates --pretty --disable-llm
```

## Ограничения

- это инструмент поддержки комиссии, а не автономный решатель;
- итоговое решение всегда принимает человек;
- риск ИИ-помощи не должен использоваться как автоматический отказ;
- при неполных материалах качество вывода снижается;
- локальный baseline нужен как fallback, а не как финальная production-модель.

## Быстрая проверка

```bash
python -m unittest test_batch_candidate_analyzer.py
python -m py_compile batch_candidate_analyzer.py web_app.py
```
