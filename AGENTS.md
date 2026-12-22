# AGENTS.md — Сайт для юриста з цінами й записом на консультацію

Завдання DevGuide: https://devguide.com.ua/practice/lawyer-consultation-landing · starter v1.0.0 · категорія: website

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- prices: Шість послуг і всі ціни відповідають матеріалам.
- workflow: Чотири кроки роботи показані послідовно.
- form-validation: Навчальна форма перевіряє ім’я й телефон; не вимагає деталей справи.
- honest-copy: Немає вигаданих перемог, кваліфікацій або обіцянок виграшу.
- safe-contact: Контакт і адреса навчальні, жодні персональні дані не відправляються без дозволу.
- responsive: На 375px поля читабельні, кнопки доступні, немає overflow.

Паспорт: `task.slug` = `lawyer-consultation-landing`, `task.version` = `1.0.0`.
