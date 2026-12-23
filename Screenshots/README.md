# Скриншоты тестирования и аудита Steam

В этой папке собраны скриншоты замеров главной страницы интернет-магазина Steam (`https://store.steampowered.com/`), снятые в Chrome DevTools и Google Lighthouse. Каждый кадр соответствует рисунку из отчета `Homework/Steam_UX_Performance.docx` и показывает конкретную вкладку или режим проверки без входа в аккаунт.

## Список скриншотов и подробное описание

### 1. `devtools_network.png` - Вкладка Network в Chrome DevTools
На скриншоте открыта главная страница `store.steampowered.com` и вкладка Network в Chrome DevTools (рисунок 1 отчета). Включены опции Disable cache и No throttling, чтобы зафиксировать обычную загрузку без кэша.
В нижней строке видно 166 запросов, 15,4 МБ передано по сети и 17,5 МБ ресурсов. DOMContentLoaded наступил за 1,48 с, Load Event за 2,47 с, Finish за 2,69 с. На странице слева видны баннеры распродажи и окно согласия на cookie.

![Вкладка Network в Chrome DevTools при загрузке главной страницы Steam](devtools_network.png)

### 2. `devtools_ttfb.png` - Вкладка Timing (TTFB) основного документа
Здесь открыта вкладка Timing для основного документа `store.steampowered.com` (рисунок 2 отчета). Статус ответа 200 OK, документ занимает 190 КБ.
По шкале Timing ожидание ответа сервера (Waiting for server response, то есть TTFB) составило 390,44 мс, общее время ответа 427,05 мс. Это укладывается в ориентир «хорошо до 0,8 с» из теоретической части отчета.

![Вкладка Timing с TTFB основного документа Steam](devtools_ttfb.png)

### 3. `devtools_performance.png` - Вкладка Performance (LCP, CLS, FCP, DCL)
На скриншоте вкладка Performance после записи загрузки главной страницы (рисунок 3 отчета). В левой панели указаны LCP 1,22 с, CLS 0,57 и INP «-»: без клика пользователя задержка первого ввода не измеряется.
CLS 0,57 в узком окне DevTools связан с подгрузкой баннера распродажи; в Lighthouse Desktop тот же показатель равен 0,005. По таймлайну отчета FCP появляется около 1,10 с, сразу перед LCP, а DOMContentLoaded отмечен на 1,48 с. Слева виден баннер зимней распродажи Steam и нижнее окно cookie.

![Вкладка Performance с метриками LCP, CLS, FCP и DCL](devtools_performance.png)

### 4. `lighthouse_desktop.png` - Отчет Lighthouse в режиме Desktop
Это отчет Lighthouse для `https://store.steampowered.com/` в режиме Desktop (рисунок 4 отчета). Общие оценки: Performance 57, Accessibility 79, Best Practices 96, SEO 85.
В блоке показателей: FCP 3,8 с, LCP 6,0 с, TBT 60 мс, CLS 0,005, Speed Index 4,8 с. По таблице отчета TTI на Desktop составил 11,1 с. Lighthouse считает метрики с симуляцией более медленной сети, поэтому цифры хуже, чем во вкладках DevTools. Справа показан широкий снимок десктопной главной страницы.

![Отчет Google Lighthouse для Steam в режиме Desktop](lighthouse_desktop.png)

### 5. `lighthouse_mobile.png` - Отчет Lighthouse в режиме Mobile
Это отчет Lighthouse той же главной страницы в режиме Mobile (рисунок 5 отчета). Общие оценки: Performance 44, Accessibility 81, Best Practices 100, SEO 85.
В блоке показателей: FCP 6,3 с, LCP 18,7 с, TBT 460 мс, CLS 0,002, Speed Index 13,5 с. По таблице отчета TTI на Mobile достиг 48,1 с. Справа показан узкий снимок мобильной версии главной страницы. Основной контент на телефоне появляется заметно позже, чем на компьютере: LCP 18,7 с при ориентире «хорошо до 2,5 с».

![Отчет Google Lighthouse для Steam в режиме Mobile](lighthouse_mobile.png)
