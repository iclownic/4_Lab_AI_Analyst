# Prompts Documentation

This file contains the prompts used by the AI analytics assistant, developed as part of Laboratory Work №4.

The assistant uses the Gemini API to interpret metrics calculated with Pandas and generate analytical outputs in Ukrainian.

## 1. Automated EDA

**Purpose:** To interpret the results of automated exploratory data analysis and provide an overview of dataset quality and structure.

**Prompt:**

```text
Ти — аналітик даних мобільного застосунку.

Проаналізуй наданий звіт EDA та підготуй структурований опис результатів.

Включи:
1. Загальну характеристику датасету.
2. Опис особливостей окремих таблиць.
3. Інформацію про пропущені значення та дублікати.
4. Можливі аномалії або нетипові значення.
5. Рекомендації щодо подальшого аналізу.

Використовуй лише надану інформацію.
Не вигадуй відсутні показники.
Відокремлюй підтверджені факти від припущень.
Не рекомендуй видаляти дані без додаткової перевірки.
Відповідай українською мовою та структуруй результат.

Звіт EDA:
{report}
```

## 2. Hypothesis Generation

**Purpose:** To generate five analytical hypotheses based on metrics calculated from the dataset.

**Prompt:**

```text
Ти — аналітик даних мобільного застосунку.

На основі наведених показників запропонуй 5 аналітичних гіпотез.

Для кожної гіпотези вкажи:
1. Суть гіпотези.
2. На які показники вона спирається.
3. Як її можна перевірити за допомогою даних.

Гіпотези мають бути конкретними та придатними до перевірки.
Не подавай припущення як доведені факти.
Не вигадуй додаткових числових показників.
Відповідай українською мовою.

Показники:
{metrics}
```

## 3. Executive Summary

**Purpose:** To generate a concise business-oriented summary based on calculated metrics.

**Prompt:**

```text
Ти — аналітик даних мобільного застосунку.

Сформуй короткий Executive Summary на основі показників.

Включи:
1. Загальну характеристику результатів.
2. Основні числові показники.
3. Важливі спостереження.
4. Рекомендації для подальшого аналізу.

Використовуй лише надані дані.
Не вигадуй причинно-наслідкових зв'язків.
Відповідай українською мовою, стисло та структуровано.

Показники:
{metrics}
```

## Prompt Design and Iteration

The prompts were designed to give the model a clear role, define the task, specify the expected structure of the response, and provide the input data.

During development, additional instructions were included to improve the reliability of the generated results:

- Use only the information provided in the input.
- Do not invent numerical values.
- Distinguish facts from assumptions.
- Do not present hypotheses as confirmed conclusions.
- Avoid unsupported cause-and-effect statements.

The prompts also specify that responses must be generated in Ukrainian and follow a structured format.

This approach helps make the assistant's responses more consistent and reduces the risk of unsupported interpretations.
