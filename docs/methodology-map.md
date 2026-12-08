# Відповідність методичці ЛР3

Джерело методики — наданий користувачем `LR3_Mini_Issue_Tracker_Testing_Debugging_Security.docx`. Приклад у ній написано для Python Issue Tracker. Для Luden використано ASP.NET Core, React, Firebase REST і критерії з [Input Pack](https://github.com/NureTatkovOleksandr/luden-ai-labs/blob/cddfd05cd24a28cbe2b7c1c8c4da36993327e580/luden-ux-ui/01_requirements/01_Input_Pack_v0.1.md).

| Вимога методики | Артефакт Luden | Стан |
|---|---|---|
| База R0 і початкові T0 | [`lab03-r0-reconstructed`](https://github.com/NureTatkovOleksandr/luden-ai-labs/tree/lab03-r0-reconstructed), [T0](https://github.com/NureTatkovOleksandr/luden-ai-labs/blob/cddfd05cd24a28cbe2b7c1c8c4da36993327e580/tests/lr3/api-t0.test.mjs) | R0/T0 реконструйовані: у вихідному репозиторії не було `lab02-implemented`. |
| Первинний T_AI до редагування | [Позначена реконструкція](https://github.com/NureTatkovOleksandr/luden-ai-labs/blob/cddfd05cd24a28cbe2b7c1c8c4da36993327e580/reports/lr3/t-ai-draft.txt) | Вимогу часу фіксації не виконано; не видається за первинний файл. |
| Заморожений T1 | [`lab03-t1`](https://github.com/NureTatkovOleksandr/luden-ai-labs/tree/lab03-t1) | 33 API-кейси до мутацій; пізніше додано 34-й кейс Антона. |
| Три незалежні дефекти | [Патчі й логи](https://github.com/NureTatkovOleksandr/luden-ai-labs/tree/cddfd05cd24a28cbe2b7c1c8c4da36993327e580/reports/lr3), [матриця](lab-03.md#матриця-контрольованих-дефектів) | T0: 0/3, T1: 3/3. |
| Fail → fix → pass для M1/M3 | [Звіт](lab-03.md#матриця-контрольованих-дефектів) | Повний T1 пройшов двічі після кожного локального виправлення. |
| Skill v1 із ЛР2 для M1 | [AI-журнал](ai-log.md) | Не застосовано: Skill і тег ЛР2 відсутні; версію не вигадували. |
| Аналізатор і покриття | [Звіт](lab-03.md#вимірювання-на-r0), [Cobertura й аудит](https://github.com/NureTatkovOleksandr/luden-ai-labs/tree/cddfd05cd24a28cbe2b7c1c8c4da36993327e580/reports/lr3) | .NET coverage для власних збірок; npm/NuGet audit і ESLint; Python Bandit непридатний. |
| Ручні сценарії й внесок учасника | [Протокол](manual-protocol.md), [скриншоти](manual-evidence.md), [тест-кейси](test-cases.md) | Антон додав UI-докази й UAH-негативний тест; частина платіжного сценарію лишається відкритою. |
| Фінальна інтеграційна версія | [Гілка `lab03-verified`](https://github.com/NureTatkovOleksandr/luden-ai-labs/tree/lab03-verified) | Код і документація опубліковані. Тег `lab03-verified` створено до пізнішого коміту Антона; його доповнення є в гілці. |

Стисла статистика замороженого експерименту: 5/5 T0; 33/33 T1; 17,35% → 24,41% рядків backend; 14,93% → 25,97% гілок. Ці числа не включають 34-й тест і не означають повне покриття продукту.
