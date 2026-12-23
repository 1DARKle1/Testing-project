# Проект по тестированию ПО: кейс «Steam»

**Дисциплина:** Поддержка и тестирование программных модулей  
**Студент:** Груздев Николай Максимович  
**Группа:** 25-2 (Колледж Top Academy)  
**Объект тестирования:** интернет-магазин Steam (`https://store.steampowered.com/`)  
**Инструменты:** Chrome DevTools, Google Lighthouse, Microsoft Excel, Microsoft Word

## О проекте

В репозитории собраны учебные материалы, практические работы и лабораторная работа №1 по тестированию и аудиту интернет-магазина Steam (выбор сайта и пользовательские сценарии, QA- и UX-чек-листы, отчет по производительности в Chrome DevTools и Lighthouse, список багов, нестандартные UX-тесты, итоговое заключение, презентация и речь для защиты).

## Структура проекта

```text
Testing-project/
├── README.md                         # Описание репозитория, данные студента и структура проекта
├── Homework/                         # Выполненные домашние работы и материалы лабораторной №1
│   ├── Steam_UX_Performance.docx     # UX-чек-лист из 20 проверок и отчет по производительности
│   ├── Steam_Bug_UX_Conclusion.docx  # Список багов, три UX-теста и итоговое заключение
│   ├── Steam_Lab1.xlsx               # Полный отчет лабораторной работы №1 по восьми листам
│   ├── Steam_Lab1_Presentation.pptx  # Презентация для защиты лабораторной работы №1
│   └── Steam_Lab1_Speech.docx        # Текст речи для защиты лабораторной работы №1
├── Lesson/                           # Методические материалы и задание лабораторной работы
│   ├── 4_5.pdf                       # Задания 4-5: UX Checklist и Performance Report
│   ├── 6_7.pdf                       # Задания 6-8: Bug/Issues List, UX Test и Final Conclusion
│   └── Лабораторная работа 1.pdf     # Задание лабораторной работы №1: QA + UX + Performance
└── Screenshots/                      # Скриншоты аудита производительности Steam и их описание
    ├── README.md                     # Подробное описание каждого скриншота
    ├── devtools_network.png          # Вкладка Network: запросы, объем данных и время загрузки
    ├── devtools_ttfb.png             # Вкладка Timing: TTFB основного документа
    ├── devtools_performance.png      # Вкладка Performance: LCP, CLS, FCP и DCL
    ├── lighthouse_desktop.png        # Отчет Lighthouse в режиме Desktop
    └── lighthouse_mobile.png         # Отчет Lighthouse в режиме Mobile
```

## Скриншоты аудита производительности

Снимки вкладок Chrome DevTools и отчетов Lighthouse (Desktop и Mobile) с подробным разбором каждого кадра находятся в папке [Screenshots/](Screenshots/README.md).
