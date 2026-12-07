# Hands-on: AWS Step Functions — проверка регистрации на мероприятие

**Вариант:** A, индивидуальная работа  
**Сервис:** AWS Step Functions (Standard Workflows)  
**Регион:** `eu-central-1` (Europe / Frankfurt)  

## Цель

Создать собственный процесс проверки регистрации в Step Functions без постоянно работающего EC2: возраст должен быть числом не меньше 18, свободные места — положительным числом. Проверить разные ветви и обработку отсутствующих данных.

## Перед началом

- AWS-аккаунт и доступ к AWS Console с разрешениями на создание Step Functions state machine и IAM execution role.
- Проверить регион **Frankfurt (eu-central-1)**.
- Ознакомиться с [тарифами Step Functions](https://aws.amazon.com/step-functions/pricing/). При использовании Standard Workflows учитываются переходы состояний; Free Tier предусматривает 4 000 переходов в месяц (общий лимит аккаунта).
- Никаких постоянных ключей доступа в коде и GitHub не используется.

## Шаг 1. Создание машины состояний

1. Открыть **AWS Console → Step Functions → State machines → Create state machine**.
2. Выбрать **Create from blank**.
3. Установить имя **`ind-event-registration`**, тип **Standard**, нажать **Continue**.
4. В **Workflow Studio → Design** выбрать язык **JSONPath**.
5. Перейти во вкладку **Code**. Выделить весь образец и заменить его содержимым файла [`workflow.asl.json`](workflow.asl.json). Полный JSON также приведён ниже.
6. Проверить, что справа отображается граф без ошибок.

![Схема workflow](screenshots/07_workflow_fixed.png)

Текст определения приведён в файле [`workflow.asl.json`](workflow.asl.json); его нужно полностью вставить в редактор **Code**.

## Шаг 2. Роль IAM и создание

1. Перейти во вкладку **Config**.
2. Выбрать создание новой IAM execution role автоматически через консоль.
3. Нажать **Create**, подтвердить **Confirm** при запросе создания роли.
4. Проверить сообщение `State machine successfully created`.

![Автоматическое создание роли](screenshots/02_role_confirmation.png)

**Безопасность:** роль используется сервисом Step Functions. В этой версии workflow нет `Task`-состояний, которые обращаются к другим AWS API, поэтому доступ к Lambda/S3/RDS не требуется. В автоматически созданной роли могут появиться разрешения на X-Ray. В нашем процессе трассировка выключена, и эти разрешения для проверки условий не используются. Не публиковать ARN с идентификатором аккаунта в отчёте.

## Шаг 3. Положительный сценарий

1. Открыть созданную **State machine → Start execution** или **Execute**.
2. В **Input** вставить:

```json
{"age":22,"availableSeats":5}
```

3. Нажать **Start execution**.
4. Убедиться, что статус **Succeeded**, последняя ветка — `Approved`.

![Успех](screenshots/04_success.png)

## Шаг 4. Несовершеннолетний

Нажать **New execution**, ввести:

```json
{"age":16,"availableSeats":5}
```

Ожидается **Failed: Underage**, состояние `RejectedUnderage`. Это преднамеренный результат проверки бизнес-правила.

![Младше 18 лет](screenshots/05_underage.png)

## Шаг 5. Проверка некорректного JSON-объекта

Нажать **New execution**, ввести:

```json
{"availableSeats":5}
```

Ожидается **Failed: InvalidInput**, состояние `InvalidInput`, потому что поле `age` отсутствует. В первой версии этой лабораторной не было узла `CheckAgePresent`, и тот же сценарий завершался `States.Runtime`. После добавления `IsPresent` ошибка стала контролируемой.

![Изначальная ошибка без IsPresent](screenshots/06_initial_runtime_error.png)

![Исправленный результат](screenshots/08_invalid_input.png)

**Как повторить первоначальную ошибку:** в отдельной учебной копии процесса установить `StartAt` в `CheckAge`, запустить без `age`, затем вернуть `StartAt` в `CheckAgePresent`. Основную работающую машину для этого менять не требуется.

## Шаг 6. Отсутствуют свободные места

Нажать **New execution**, ввести:

```json
{"age":22,"availableSeats":0}
```

Ожидается **Failed: NoSeats** в состоянии `RejectedNoSeats`.

![Нет свободных мест](screenshots/10_no_seats.png)

## Шаг 7. Теги

Открыть **State machine → Tags → Manage tags / Add tag** и добавить:

| Key | Value |
|---|---|
| `Lab` | `individual` |

Сохранить. Ресурс должен иметь имя с префиксом `ind-`.

![Тег сохранён](screenshots/09_tag_saved.png)

## Проверка результата

| Тест | Ожидаемый результат |
|---|---|
| Возраст 22, мест 5 | `Succeeded` → `Approved` |
| Возраст 16, мест 5 | `Failed` → `Underage` |
| Нет `age` | `Failed` → `InvalidInput` |
| Возраст 22, мест 0 | `Failed` → `NoSeats` |

Проверки визуально показывают условные ветви Step Functions. Процесс проверяет входные значения, но не записывает регистрацию и не резервирует места.

## Шаг 8. Расчёт стоимости в AWS Pricing Calculator

1. Открыть **AWS Billing and Cost Management → Pricing Calculator → Saved estimates → Create workload estimate**.
2. Назвать оценку `Step-Functions`, выбрать `Before discounts`.
3. Нажать **Add service**, выбрать **Region → EU (Frankfurt)**, сервис **AmazonStates (AWS Step Functions)**, группу `Individual-Step-Functions`.
4. В шаблоне **Step Functions - Standard Workflows** указать **7 State transitions per workflow** и **100 Workflow requests per month**.
5. Сохранить расчёт и проверить итог **700 StateTransitions, Estimated cost: $0.02 USD** (до применения Free Tier).
6. Сделать скриншот. Фактическая стоимость может составить $0.00 при доступном месячном лимите 4 000 бесплатных переходов, если он ещё не израсходован.

![Фактический результат AWS Pricing Calculator, личные идентификаторы скрыты](screenshots/11_pricing_calculator.png)

## Удаление ресурсов после защиты

1. Открыть **AWS Console → Step Functions → State machines**.
2. Выбрать только **`ind-event-registration`** → **Actions → Delete** и подтвердить.
3. Открыть **IAM → Roles**, найти автоматически созданную роль, имя которой начинается с `StepFunctions-ind-event-registration-role-`. Удалить **только эту** роль, если она не используется больше нигде; возможно, понадобится сначала удалить привязанные политики.
4. При наличии дополнительных лог-групп или следов, созданных именно для этого workflow, проверить их отдельно. В этой практике CloudWatch Logs не включались.
5. В **Resource Groups → Tag Editor** проверить ресурсы с тегом `Lab = individual` только своей работы. Не удалять ресурсы других лабораторных.
6. На следующий день открыть **Billing and Cost Management → Bills**, проверить фактические списания; отчёт о расходах может появиться с задержкой.

## Источники

- [AWS Step Functions — создание state machine](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-statemachines.html)
- [AWS Step Functions — Choice state](https://docs.aws.amazon.com/step-functions/latest/dg/state-choice.html)
- [AWS Step Functions — Service quotas](https://docs.aws.amazon.com/step-functions/latest/dg/service-quotas.html)
- [AWS Step Functions — Pricing](https://aws.amazon.com/step-functions/pricing/)

**Ограничение проверки:** поле `age` проверяется на наличие и тип. Поле `availableSeats` проверяется на тип, но отдельная проверка его наличия не настроена; для обработки отсутствующего поля необходимо добавить `IsPresent` перед `CheckSeats`.
