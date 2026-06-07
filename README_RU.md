# Лабораторные работы по MLSecOps

> Связное трёхчастное исследование жизненного цикла MLSecOps: обучение → атака → защита.

Три лабораторные образуют единый нарратив на одном датасете (Tiny ImageNet, классификация изображений):

1. **ЛР1** — Построение baseline ML-модели (фундамент)
2. **ЛР2** — Атака модели adversarial-примерами (FGSM, PGD, HopSkipJump)
3. **ЛР3** — Защита модели (Adversarial Training + Total Variation Minimization)

## Ключевые результаты

| Этап | Метод | Clean Accuracy | Robust Accuracy (PGD ε=0.03) |
|---|---|---|---|
| Baseline (ЛР1) | ResNet50, transfer learning | 86.8% | 7.7% |
| Анализ атак (ЛР2) | PGD-атака на baseline | — | падает до 8% |
| Защита (ЛР3) | Adversarial Training | 89.3% | 28.0% (+20.3 п.п.) |
| Защита (ЛР3) | TV Minimization (w=0.03) | 73.3% | 61.0% (+53.3 п.п.) |
| Защита (ЛР3) | **Комбинированный: AdvTrain + TV (w≈0.0027)** | **90.3%** | **91.0% (+83.3 п.п.)** |

Комбинированный метод защиты обеспечивает практически полную робастность при минимальной потере чистой точности.

## Структура репозитория

```
.
├── README.md                # английская версия
├── README_RU.md             # этот файл
├── LICENSE
├── lab1_baseline_model/
│   ├── README.md            # описание лабораторной
│   ├── report.pdf           # отчёт ЛР1
│   └── notebook.ipynb       # код в Jupyter
├── lab2_adversarial_attacks/
│   ├── README.md
│   ├── report.pdf
│   └── notebook.ipynb
└── lab3_adversarial_defense/
    ├── README.md
    ├── report.pdf
    └── notebook.ipynb
```

## ЛР1 — Baseline-модель

**Цель:** Сформировать базовое понимание полного цикла ML-модели — от данных до развёртывания, с акцентом на воспроизводимость и документацию как основу MLSecOps.

**Что сделано:**
- Использован Tiny ImageNet (уменьшенная версия) — классификация изображений по 200 классам
- Fine-tuning модели ResNet50 (предобучена на ImageNet), разморожен только последний слой
- Обучение 5 эпох в Google Colab (GPU T4)
- Достигнута **Accuracy 0.86**, превышение требования ТЗ (≥ 0.8)
- Модель сохранена для использования в последующих лабах

**Ключевой вывод:** Transfer learning из предобученной ResNet50 позволяет добиться высокой точности на малом датасете при минимальном времени обучения.

## ЛР2 — Adversarial-атаки (FGSM, PGD, HopSkipJump)

**Цель:** Сформировать понимание угроз безопасности ML-моделей. Получить практические навыки проведения white-box и black-box атак с использованием IBM ART, оценить уязвимость модели из ЛР1 и проанализировать эффективность базовых методов защиты.

**Что сделано:**
- **FGSM-атака** (white-box, одношаговая) — при ε=0.05 точность упала с 83% до 32.5%; при ε=0.3 — до 9.5%
- **PGD-атака** (white-box, итеративная, 40 итераций) — самая эффективная: точность упала до 8%, L2 = 2.42 (наименее заметна визуально)
- **HopSkipJump-атака** (black-box) — сравнимая эффективность без доступа к градиентам

**Вывод:** PGD — наиболее опасная white-box атака. HopSkipJump демонстрирует уязвимость модели даже без доступа к градиентам. FGSM — самая слабая и визуально заметная.

## ЛР3 — Защита: Adversarial Training + TV Minimization

**Цель:** Построить защиту от состязательных атак. Реализовать два механизма (Adversarial Training и Total Variation Minimization) и предложить комбинированный подход.

**Что сделано:**

### Метод 1 — Adversarial Training
- Состязательное обучение на PGD-примерах: ε=0.005, 10 итераций, 5 эпох
- Подвыборка 2000 изображений, валидация на 300
- Лучшая модель (эпоха 4): **clean acc 89.3%, robust acc 28.0%**
- Прирост робастности +20.3 п.п. относительно baseline (7.7%)

### Метод 2 — Total Variation Minimization (TV-фильтр)
- Предобработка входных данных (без переобучения модели)
- Оптимальный вес w=0.03 найден через grid search
- **Clean acc 73.3%, robust acc 61.0%** (+53.3 п.п. vs baseline)
- Выше робастность, но ценой чистой точности

### Метод 3 — **Комбинированный: Adversarial Training + TV-фильтр** (предложенный)
- Последовательное применение: TV-фильтр (слабый, w≈0.0027) на вход, затем adversarially-trained модель
- Тонкий grid search весов фильтра от 0.001 до 0.01
- **Clean acc 90.3%, robust acc 91.0%** — синергетический эффект
- **+83.3 п.п.** робастности vs baseline при минимальной потере чистой точности

**Практические рекомендации:**
- Если допустима небольшая потеря чистой точности: TV-фильтр (w≈0.03) — без переобучения
- Если критична чистая точность: комбинированный подход — максимальная робастность с минимальными потерями

## Воспроизводимость

Все эксперименты запускались в Google Colab (GPU T4). Ноутбуки:
- ЛР1: `https://colab.research.google.com/drive/1fH6yNHkGWa51JzWw3ZsXoS2sZi-OXQ9e?usp=sharing`
- ЛР2, часть 1: `https://github.com/samuraii-bit/mlsecops-lab2`
- ЛР2, часть 2: `https://colab.research.google.com/drive/1rJx7b5C-R7OLPCg6Vc2uFV_03RyTGro7?usp=sharing`
- ЛР3, часть 1: `https://colab.research.google.com/drive/1lLUFvizJv7hEnSCJSGN1Ji1j_h41ccDL?usp=sharing`
- ЛР3, часть 2: `https://colab.research.google.com/drive/1mNxhHW3ll26QKOmn0Kq6PTJTS059gqkh?usp=sharing`

Датасет: [Tiny ImageNet (Kaggle)](https://www.kaggle.com/datasets/akash2sharma/tiny-imagenet/data)

## Технологии

`Python` · `PyTorch` · `IBM Adversarial Robustness Toolbox (ART)` · `torchvision` · `numpy` · `matplotlib` · `Jupyter`

## Автор

**Timur Muzraev** — магистр НИУ ВШЭ (МИЭМ), программа «Информационная безопасность и технологии искусственного интеллекта».

- GitHub: [@samuraii-bit](https://github.com/samuraii-bit)
- Email: muzraevt@mail.ru
- Telegram: [@youmustdefend](https://t.me/youmustdefend)

## Лицензия

MIT — см. [LICENSE](LICENSE).
