# Кортежи в Python: Полный Конспект с Примерами

## Введение

Кортеж (tuple) — это неизменяемая (immutable) коллекция упорядоченных элементов, аналог списка, но с жёсткой фиксацией содержимого. Кортежи используют для передачи данных без риска случайной модификации и как ключи в словарях и множествах.

> **Помните:** кортеж — это не просто список в круглых скобках! Он означает **неизменяемость**, что критически важно при работе с данными, которые не должны меняться (координаты точки, настройки приложения и т.д.).

---

## 1. Что такое кортеж?

**Ключевые характеристики:**
- **Неизменяемый (immutable)** — содержимое нельзя изменить после создания
- **Упорядоченный (ordered)** — элементы имеют последовательность и индекс
- **Индексируемый (indexable)** — доступ к элементам по номеру
- **Разрешает дубликаты** — как списки
- **Хешируемые ключи** — можно использовать как ключи в словарях (если все элементы кортежа хешируемы)

### Почему неизменяемость важна?
```python
# Изменяемый список — данные могут быть изменены случайно!
mutable_data = [1, 2, 3]
def process_list(data):
    data.append(4)                    # ОШИБКА: изменяет оригинал!
    print(data)                       # [1, 2, 3, 4]

process_list(mutable_data)            # Оригинальный список изменён!
print(mutable_data)                   # [1, 2, 3, 4] — непредсказуемо!

# Неизменяемый кортеж — данные защищены от изменений!
immutable_data = (1, 2, 3)
def process_tuple(data):
    try:
        data.append(4)                # Ошибка: tuple не поддерживает append!
    except AttributeError:
        print("Кортеж неизменяем!")

process_tuple(immutable_data)         # Кортеж неизменяем!
print(immutable_data)                 # (1, 2, 3) — оригинал сохранён!
```

---

## 2. Создание кортежей

### Способ 1: Литерал (круглые скобки + запятая!)
```python
# Пустой кортеж
empty_tuple = ()                      # Только скобки без элементов!

# Одноэлементный кортеж — ОБЯЗАТЕЛЬНА ЗАПЯТАЯ!
single_item = (1,)                    # ✅ Работает!
wrong_single = (1)                    # ❌ Это число 1, а не кортеж!

print(type((1,)))                     # <class 'tuple'>
print(type(1))                        # <class 'int'> — только число!

# Многосимвольные кортежи
chars_tuple = ('a', 'b', 'c')
numbers_tuple = (1, 2, 3)

# Вложенные кортежи (как матрица!)
matrix_tuple = ((1, 2, 3), (4, 5, 6))
print(matrix_tuple[0])                # (1, 2, 3) — первый вложенный кортеж
```

### Способ 2: Конструктор `tuple()`
```python
# Из существующего списка (копирование!)
list_data = [1, 2, 3]
tuple_from_list = tuple(list_data)    # Копия списка как кортежа!
print(tuple_from_list)                # (1, 2, 3)
print(type(tuple_from_list))          # <class 'tuple'>

# Из строки (каждый символ — отдельный элемент!)
chars_from_str = tuple("Python")
print(chars_from_str)                 # ('P', 'y', 't', 'h', 'o', 'n')

# От итерабельного объекта
set_to_tuple = tuple({3, 1, 2})       # (1, 2, 3) — порядок может отличаться!
print(type(set_to_tuple))             # <class 'tuple'>

# Из списка кортежей — не работает напрямую!
try:
    bad_tuple = tuple([("a", 1), ("b", 2)])  # TypeError!
except TypeError as e:
    print(e)                          # the first item must be callable or a sequence iterable!

# Правильно: используйте list comprehension или map!
pairs = [("a", 1), ("b", 2)]
tuple_of_pairs = tuple(pairs)         # Работает, так как список итерируем!
print(tuple_of_pairs)                 # (('a', 1), ('b', 2)) — кортеж кортежей!

# Конструктор из range (преобразование в кортеж!)
range_to_tuple = tuple(range(5))      # (0, 1, 2, 3, 4)
print(range_to_tuple)                 # (0, 1, 2, 3, 4)
```

### Способ 3: Умножение кортежа (как в списках!)
```python
# Создаём пустой кортеж, заполненный нулями или другими значениями!
zeros_tuple = (0,) * 5                # (0, 0, 0, 0, 0) — все независимы!
ones_tuple = (1,) * 3                 # (1, 1, 1)

# НЕПРАВИЛЬНО: как с вложенными списками!
bad_nested = ((1,),) * 3               # (((1,),), ((1,),), ((1,),)) — ссылки на ОДЕН объект!
print(bad_nested[0] is bad_nested[1])   # True — все элементы ССЫЛКИ на один кортеж!

# ПРАВИЛЬНО: создавайте новые кортежи каждый раз (невозможно как с list comprehension!)
good_nested = tuple([tuple([i, i+1]) for i in range(3)])  # ((0, 1), (1, 2), (2, 3))
print(good_nested)                     # ((0, 1), (1, 2), (2, 3))

# Умножение работает для всех кортежей!
letters = ("a", "b") * 3               # ('a', 'b', 'a', 'b', 'a', 'b')
print(letters)                         # ('a', 'b', 'a', 'b', 'a', 'b')
```

---

## 3. Доступ к элементам кортежа

### Индексация (как в списках!)
```python
coordinates = (10, 20, 30)             # Координаты (x, y, z)

# Обычный доступ по индексу (начинается с 0)
first_coord = coordinates[0]           # 10 — первый элемент
second_coord = coordinates[1]          # 20 — второй
third_coord = coordinates[2]           # 30 — третий

print(first_coord, second_coord, third_coord)  # 10 20 30

# Отрицательные индексы (как в списках!)
last_coord = coordinates[-1]           # 30 — последний элемент
second_last = coordinates[-2]          # 20 — предпоследний
print(last_coord)                      # 30

# Вложенные кортежи — доступ по цепочке!
matrix_tuple = ((1, 2), (3, 4))
first_row = matrix_tuple[0]            # (1, 2) — первый вложенный кортеж
first_elem = matrix_tuple[0][0]        # 1 — первый элемент первого кортежа
print(first_elem)                      # 1
```

### Срезы кортежей
```python
numbers = (1, 2, 3, 4, 5)

# Срез работает как в списках!
start_to_end = numbers[0:3]            # (1, 2, 3) — без конца включительно!
from_start = numbers[:3]               # (1, 2, 3)
to_end = numbers[2:]                   # (3, 4, 5)

# Срез с шагом!
every_other = numbers[::2]              # (1, 3, 5) — чётные индексы
reverse_tuple = numbers[::-1]          # (5, 4, 3, 2, 1) — разворот!

print(reverse_tuple)                   # (5, 4, 3, 2, 1)

# Важно: срез создаёт НОВЫЙ кортеж, не изменяет оригинал!
original = numbers
new_slice = numbers[1:4]               # (2, 3, 4) — новый кортеж!
print(original)                        # (1, 2, 3, 4, 5) — оригинал НЕ изменён!

# Кортежи неизменяемы, так что срез безопасен!
```

---

## 4. Изменение элементов — НЕВОЗМОЖНО!

### Попытка изменить элемент вызывает ошибку
```python
data = (10, 20, 30)

try:
    data[0] = 100                      # Ошибка! Кортеж неизменяем!
except TypeError as e:
    print(e)                           # 'tuple' object does not support item assignment

# То же самое с append, insert, remove и другими методами списков!
try:
    data.append(40)                    # AttributeError!
except AttributeError as e:
    print(e)                           # 'tuple' object has no attribute 'append'
```

### Но можно создать НОВЫЙ кортеж — это нормально!
```python
# Создание нового кортежа через конкатенацию (оператор +)!
original = (1, 2, 3)
new_tuple = original + (4, 5)          # (1, 2, 3, 4, 5) — новый кортеж!

print(original)                        # (1, 2, 3) — оригинал не изменён!
print(new_tuple)                       # (1, 2, 3, 4, 5)

# Создание нового кортежа через срезы!
first_half = original[:2]              # (1, 2)
second_half = original[2:]             # (3,)
combined = first_half + second_half    # (1, 2, 3) — тот же результат!

# Замена элемента — создать новый кортеж с нужным значением!
replace_element = (4,) + original[1:]  # (4, 20, 30)
print(replace_element)                 # (4, 20, 30)

# Вложенные кортежи — тоже неизменяемы!
nested_tuple = ((1, 2), (3, 4))
try:
    nested_tuple[0][0] = 99             # TypeError!
except TypeError as e:
    print(e)                           # 'tuple' object does not support item assignment

# Чтобы изменить вложенный кортеж — создай новый вложенный кортеж!
new_nested = ((99, 2), (3, 4))         # Новый кортеж вместо старого!
print(new_nested[0][0])                # 99
```

---

## 5. Удаление элементов — через распаковку в новый кортеж

### `del` работает с кортежами!
```python
# del удаляет переменную, а не элементы кортежа!
my_tuple = (1, 2, 3)
print(my_tuple)                        # (1, 2, 3)

del my_tuple                           # Удаляем саму переменную my_tuple!
# print(my_tuple)                      # NameError: name 'my_tuple' is not defined

# Невозможно удалить конкретный элемент из кортежа! Кортеж неизменяем!
try:
    del my_tuple[0]                     # Ошибка ещё до удаления!
except Exception as e:
    print(f"Ошибка: {e}")
```

### Создание нового кортежа без элементов (как удаление!)
```python
original = (1, 2, 3, 4, 5)

# Удаляем элемент по индексу — создаём новый кортеж!
without_first = original[1:]           # (2, 3, 4, 5)
print(without_first)                   # (2, 3, 4, 5)

# Удаляем последний элемент!
without_last = original[:-1]           # (1, 2, 3, 4)
print(without_last)                    # (1, 2, 3, 4)

# Создаём пустой кортеж (аналог clear)!
empty_from_del = ()                    # Просто создайте новый!
```

---

## 6. Кортежи — ключи в словарях и множествах

### Почему кортежи идеальны для ключей?
```python
# Списки НЕ могут быть ключами — они изменяемы (не хешируемы)!
try:
    dict_with_list = {[1, 2]: "значение"}  # TypeError: unhashable type: 'list'
except TypeError as e:
    print(e)                             # unhashable type: 'list'

# Кортежи МОГУТ быть ключами — они неизменяемы (хешируемы)!
dict_with_tuple = {(1, 2): "координаты"}
print(dict_with_tuple[(1, 2)])          # "координаты"

# Множества требуют хешируемых элементов! кортежи подходят!
unique_points = {(1, 2), (3, 4), (5, 6)}
print(len(unique_points))               # 3

# Если в кортеже есть неизменяемые элементы — всё ок!
tuple_with_tuple_key = ((1, 2), (3, 4))
dict_from_tuples = {tuple_with_tuple_key: "вложенный ключ"}
print(dict_from_tuples[tuple_with_tuple_key])  # "вложенный ключ"

# Но если кортеж содержит список — НЕ будет работать!
bad_key = ([1, 2],)                     # Список внутри кортежа!
try:
    bad_dict = {bad_key: "value"}       # TypeError!
except TypeError as e:
    print(e)                            # unhashable type: 'list'

# frozenset — тоже хешируем, можно как ключ!
frozenset_key = frozenset([1, 2, 3])
dict_frozen = {frozenset_key: "set value"}
print(dict_frozen[frozenset_key])       # "set value"
```

---

## 7. Кортежи vs Списки — ключевые отличия

### Таблица сравнения списков и кортежей

| Характеристика | Список (list) | Кортеж (tuple) |
|----------------|---------------|----------------|
| **Изменяемость** | ✅ Изменяемый | ❌ Неизменяемый |
| **Создание** | `[]` или `[1, 2, 3]` | `()` или `(1, 2, 3)` |
| **Доступ к элементам** | ✅ Индексация | ✅ Индексация |
| **Срезы** | ✅ Работают | ✅ Работают (создают новый кортеж) |
| **Методы** | Многие (append, extend, sort...) | Нет методов (только конкатенация и распаковка) |
| **Память** | Больше памяти | Меньше памяти (оптимизирован) |
| **Ключи в словарях** | ❌ Нельзя | ✅ Можно! |
| **Хешируемость** | ❌ Нет | ✅ Да (если все элементы хешируемы) |
| **Производительность** | Медленнее при модификации | Быстрее при чтении |

### Когда что использовать?
```python
# СЛОВОК: когда использовать список (list) — ИЗМЕНЯЕМЫЕ данные!
shopping_list = []                    # Список покупок будет меняться!
for item in ["яблоко", "молочное"]:
    shopping_list.append(item)        # Добавляем элементы!

print(shopping_list)                  # ['яблоко', 'молочное']
shopping_list.sort()                  # Сортируем!
print(shopping_list)                  # ['молочное', 'яблоко'] — изменено!

# КОРТЕЖ: когда использовать кортеж (tuple) — НЕИЗМЕНЯЕМЫЕ данные!
coordinates = (37.7749, -122.4194)    # Координаты Сан-Франциско не меняются!
rgb_color = (255, 0, 0)               # RGB цвет — фиксированный!

# НЕЛЬЗЯ изменить координаты (если нужно — создайте новый кортеж!)
try:
    coordinates[0] = 37.8              # TypeError!
except TypeError as e:
    print(f"Безопасно: {e}")           # Безопасно: 'tuple' object does not support item assignment

# Кортежи — это сигнал для разработчика: "данные не должны меняться!"!
dimensions = (10, 20)                 # Размер окна программы!
```

---

## 8. Распаковка кортежей (unpacking)

### Основная операция с кортежами!
```python
# Распаковка — разделение кортежа на отдельные переменные!
x, y, z = (10, 20, 30)                # Три переменные из одного кортежа!
print(x, y, z)                        # 10 20 30

# Распаковка вложенных кортежей — работает с любым уровнем вложенности!
matrix = ((1, 2), (3, 4))
row1, row2 = matrix                   # row1=(1,2), row2=(3,4)
a, b = row1                           # a=1, b=2
c, d = row2                           # c=3, d=4

print(a, b, c, d)                     # 1 2 3 4

# Распаковка с именованными переменными!
point_x, point_y = (5, 10)            # Чётко обозначаем намерение!
print(point_x, point_y)               # 5 10

# Вложенная распаковка — для структур данных!
user_info = ("Иван", (28, "Москва"))
name, (age, city) = user_info         # name="Иван", age=28, city="Москва"!
print(name, age, city)                # Иван 28 Москва

# Распаковка с `*` (расширение) — для перебора!
numbers = (1, 2, 3, 4, 5)
first, *middle, last = numbers        # first=1, middle=[2,3,4], last=5!
print(first, middle, last)            # 1 [2, 3, 4] 5
print(type(middle))                   # <class 'list'> — распаковывается в список!

# Распаковка с `*` для первого элемента!
first_two, *rest = numbers            # first_two=[1,2], rest=[3,4,5]!
print(first_two, rest)                # [1, 2] [3, 4, 5]

# Расширение кортежа — не создаёт новый список, а распаковывает в существующий!
a = 10
b = 20
c, a, b = (c,) + (a, b)              # Хитрый приём для циклической перестановки!
```

---

## 9. Условная распаковка — для безопасной работы

### Распаковка с `try-except`
```python
# Безопасная распаковка с проверкой количества элементов!
data = (1, 2, 3)

try:
    x, y = data                        # Работает!
    print(f"x={x}, y={y}")             # x=1, y=2
except ValueError as e:                # Ошибка если не хватает/лишних элементов!
    print(f"Ошибка распаковки: {e}")

# Если элементов может быть разное количество — используйте `*`!
unknown = (1,) or (1, 2)              # Или (1,) или (1, 2)!
if len(unknown) == 1:
    only_element, = unknown            # Оператор `,=` для распаковки одного элемента!
    print(f"Единственный элемент: {only_element}")  # Единственный элемент: 1

# Распаковка с остатком в кортеже (если элементов больше)!
def safe_unpack(data):
    if len(data) < 2:
        return None, data              # Возвращаем None и всё как есть!
    first, *rest = data                # Распаковываем!
    return first, rest                 # Или возвращаем первую пару

result1 = safe_unpack((1, 2, 3))      # (1, [2, 3])!
print(result1)                        # (1, [2, 3])
```

---

## 10. Полевые кортежи — named tuples для читаемости кода

### Создание NamedTuple из `types` (Python 3.x)
```python
from types import SimpleNamespace
from collections import namedtuple

# Создаём тип данных с полями!
Point = namedtuple('Point', ['x', 'y'])           # Функция namedtuple()!

# Создание экземпляра типа!
p1 = Point(10, 20)                                # Point(x=10, y=20)!
print(p1.x)                                       # 10 — доступ через атрибуты!
print(p1[0])                                     # 10 — как в обычном кортеже!

# Преобразование из обычного кортежа!
coords = (100, 200)
p2 = Point._make(coords)                          # Point(x=100, y=200)!
print(p2.x, p2.y)                                 # 100 200

# NamedTuple — это класс! Можно наследовать и добавлять методы!
Color = namedtuple('Color', ['r', 'g', 'b'])       # RGB цвет!
rgb = Color(255, 0, 0)                             # Красный цвет!
print(rgb.r + rgb.g + rgb.b)                       # 255

# Доступ по индексу и по имени работает!
matrix_rows = [Point(i, i+1) for i in range(3)]    # [(0,1), (1,2), (2,3)]
for row in matrix_rows:
    print(f"Столбец {row[0]}: y={row.y}")          # Столбец 0: y=1

# Преобразование в обычный кортеж!
back_to_tuple = tuple(p for p in matrix_rows)      # ((0,1), (1,2), (2,3))!
print(back_to_tuple[0])                            # Point(x=0, y=1)!
```

### Альтернатива: `SimpleNamespace` — как классы с полями
```python
from types import SimpleNamespace

# Создаём объект-подобный кортеж (но не кортеж!)
config = SimpleNamespace(
    host="localhost",
    port=8080,
    debug=True
)

print(config.host)                    # localhost — доступ как атрибут!
print(type(config))                   # <class 'types.SimpleNamespace'>

# Это НЕ кортеж! Просто объект с именованными полями!
print(isinstance(config, tuple))      # False — не кортеж!
config.host = "127.0.0.1"             # Можно менять атрибуты!
```

---

## 11. Конкатенация и операции с кортежами

### Оператор `+` — объединение (создаёт новый кортеж!)
```python
# Объединяет два кортежа в один новый!
list1 = (1, 2)
list2 = (3, 4)
combined = list1 + list2              # (1, 2, 3, 4)!

print(list1)                          # (1, 2) — оригиналы НЕ изменились!
print(list2)                          # (3, 4)
print(combined)                       # (1, 2, 3, 4)

# Конкатенация с другими итерируемыми (списки, строки)!
tuple_from_list = (1, 2) + [3, 4]      # (1, 2, 3, 4)! — новый кортеж!
print(type(tuple_from_list))          # <class 'tuple'>

# Строчный литерал как строка!
chars_tuple = tuple("ABC") + (1,)       # ('A', 'B', 'C', 1)!
print(chars_tuple)                    # ('A', 'B', 'C', 1)

# Вложенные кортежи — конкатенация работает!
matrix_rows = ((1, 2), (3, 4)) + ((5, 6), (7, 8))
print(matrix_rows)                    # ((1, 2), (3, 4), (5, 6), (7, 8))
```

### Оператор `*` — умножение кортежа
```python
# Умножает кортеж на целое число!
zeros = (0,) * 5                       # (0, 0, 0, 0, 0)!
ones = (1, 2) * 3                      # (1, 2, 1, 2, 1, 2)!

print(zeros)                          # (0, 0, 0, 0, 0)!
print(ones)                           # (1, 2, 1, 2, 1, 2)!

# Вложенные кортежи — тоже работают!
nested = ((1, 2), (3, 4)) * 2          # (((1, 2), (3, 4)), ((1, 2), (3, 4)))!
print(nested)                         # Вложенные кортежи копируются!

# НЕПРАВИЛЬНО с `*` для списков (создаёт ссылки на ОДЕН объект)!
bad_list = [1] * 3                     # [1, 1, 1] — все элементы ССЫЛКИ на одно число!
bad_tuple = (1,) * 3                   # (1, 1, 1) — тоже работает, так как int неизменяем!

# Важно: умножение создаёт НОВЫЙ кортеж!
original = (1, 2)
doubled = original * 2                 # (1, 2, 1, 2)!
print(original)                        # (1, 2) — оригинал НЕ изменён!
```

---

## 12. Методы кортежей — нет их, только функции!

### Нет методов append, insert, pop и т.д.!
```python
data = (1, 2, 3)

# Ни одного метода для изменения кортежа!
print(hasattr(data, 'append'))         # False!
print([m for m in dir(data) if not m.startswith('_')])
# ['count', 'index'] — только эти два метода!

# count() — считает вхождения значения!
numbers = (1, 2, 2, 3, 2)
twos_count = numbers.count(2)          # 3
print(twos_count)                      # 3

# index() — находит индекс первого вхождения!
position = numbers.index(2)            # 1
print(position)                        # 1

# Если значения нет — выбросит ValueError!
try:
    pos = numbers.index(99)            # ValueError!
except ValueError as e:
    print(e)                           # 99 is not in tuple!

# count() и index() — единственные методы кортежа в Python!
```

---

## 13. Итерация по кортежам

### Циклы for с распаковкой
```python
coordinates = (10, 20, 30)

# Перебор через enumerate (как со списками)!
for i, coord in enumerate(coordinates):
    print(f"Координата {i}: {coord}")   # Координата 0: 10\nКоордината 1: 20\n...!

# Перебор нескольких кортежей одновременно!
points = [(1, 2), (3, 4), (5, 6)]
for x, y in points:                    # Распаковка в цикле!
    print(f"Точка ({x}, {y})")         # Точка (1, 2)\nТочка (3, 4)\n...

# Две переменные одновременно!
a, b = 0
for i, j in [(1, 2), (3, 4)]:          # Распаковка в цикле!
    a += i
    b += j
print(a, b)                            # 4 6 — суммирование координат!

# Замени переменную во время цикла — работает!
for val in coordinates:
    print(val * 2)                     # 20\n40\n60

# Перебор вложенных кортежей — вложенные циклы!
matrix = ((1, 2), (3, 4))
for row in matrix:                     # Для каждой строки!
    for col in row:                    # Для каждого столбца!
        print(col)                     # 1\n2\n3\n4

# zip() — одновременный перебор нескольких кортежей по элементам!
x_coords = (10, 20, 30)
y_coords = (5, 15, 25)
for x, y in zip(x_coords, y_coords):   # Пары координат!
    print(f"({x}, {y})")               # (10, 5)\n(20, 15)\n(30, 25)!
```

---

## 14. Практические примеры кортежей

### Пример 1: Геометрические объекты (неизменяемые данные!)
```python
# Точка в координатах (неизменяема — нельзя случайно сдвинуть точку!)
class Point(tuple):
    """Неизменяемая точка на плоскости"""
    def __new__(cls, x, y):
        return super().__new__(cls, (x, y))

point1 = Point(10, 20)                 # (10, 20)!
print(point1[0])                       # 10 — координата X!
print(point1[1])                       # 20 — координата Y!
print(type(point1))                    # <class '__main__.Point'>

# Расстояние до начала координат!
import math
distance = math.sqrt(point1[0]**2 + point1[1]**2)
print(f"Расстояние: {distance:.2f}")   # Расстояние: 22.36!
```

### Пример 2: Ключи в словаре — безопасный поиск по координатам!
```python
# Координаты как ключи (неизменяемы — идеальны!)
points_dict = {
    (0, 0): "origin",
    (1, 2): "point1",
    (3, 4): "point2"
}

# Поиск точки по координатам!
target_point = (3, 4)
if target_point in points_dict:        # Быстрый поиск!
    label = points_dict[target_point]
    print(f"Точка {target_point}: {label}")  # Точка (3, 4): point2

# Множество точек — только хешируемые элементы!
unique_points = {(0, 0), (1, 1), (2, 2)}
print(len(unique_points))              # 3!

# Проверка на дубликаты!
points_list = [(1, 2), (3, 4), (1, 2), (5, 6)]
unique_from_set = set(points_list)     # {(1, 2), (3, 4), (5, 6)} — один (1, 2)!
print(len(unique_from_set))            # 3!

# Преобразование из списка кортежей в словарь с индексами!
coordinates_list = [(0, 0), (10, 10), (20, 20)]
indexed_points = {i: coords for i, coords in enumerate(coordinates_list)}
print(indexed_points)                  # {0: (0, 0), 1: (10, 10), 2: (20, 20)}!
```

### Пример 3: Конкатенация кортежей — как в SQL-запросах!
```python
# Объединение нескольких кортежей в один (как UNION в SQL)!
table_data = [
    ("Иван", "Москва"),                # Строка 1
    ("Анна", "Санкт-Петербург"),        # Строка 2
    ("Борис", "Казань")                 # Строка 3
]

# Преобразование в кортеж!
all_data = tuple(table_data)           # (("Иван", "Москва"), ("Анна", "СПб"), ...)

# Добавление новой записи!
new_record = ("Елена", "Новосибирск")
with_new = all_data + (new_record,)    # Новый кортеж с записью!
print(len(with_new))                   # 4!

# Удаление записи — создать новый кортеж без нужной строки!
without_first = all_data[1:]           # Без первого элемента!
print(without_first)                   # ((Анна, СПб), ...)!

# Поиск записи по имени!
for name, city in with_new:            # Распаковка в цикле!
    if name == "Иван":
        print(f"Найдено: {name} — {city}")  # Найдено: Иван — Москва!
```

---

## 15. Часто задаваемые вопросы и ошибки

### Вопрос 1: Что если нужно изменить кортеж?
```python
# Ответ: создайте новый кортеж!
data = (1, 2, 3)

# Способ 1: замена элемента!
new_first = (4,) + data[1:]            # (4, 2, 3)!
print(new_first)                       # (4, 2, 3)!

# Способ 2: добавление элемента в конец!
with_appended = data + (4,)            # (1, 2, 3, 4)!
print(with_appended)                   # (1, 2, 3, 4)!

# Способ 3: удаление элемента по индексу!
without_element = data[0] + data[2:]   # (2, 3)!
print(without_element)                 # (2, 3)!

# Способ 4: сортировка кортежа — создайте новый отсортированный кортеж!
unsorted = (3, 1, 4, 1, 5)
sorted_tuple = tuple(sorted(unsorted))      # (1, 1, 3, 4, 5)!
print(sorted_tuple)                         # Отсортировано!

# Способ 5: разворот кортежа — через срез[::-1]!
reversed_data = data[::-1]               # (3, 2, 1)!
print(reversed_data)                     # Развернуто!
```

### Вопрос 2: Кортеж создаёт ссылку или копию?
```python
# Список создаёт ссылки на ОДИН объект при умножении!
list_copy = [1] * 3                      # [1, 1, 1] — все элементы ССЫЛКИ!

# Кортеж тоже создаёт ссылки (но int неизменяем, так что это не видно)!
tuple_copy = (1,) * 3                    # (1, 1, 1) — тоже ссылки на один объект!
print(tuple_copy[0] is tuple_copy[1])    # True — все элементы ССЫЛКИ!

# Но если заменить элемент (создать новый кортеж) — это новая ссылка!
new_first = (2,) + tuple_copy[1:]        # (2, 1, 1) — НОВЫЙ кортеж!
print(new_first is tuple_copy)            # False — разные объекты!

# Важно: все элементы кортежа — ссылки на ОДНИ и те же объекты!
nested_tuple = ((1,),) * 3               # (((1,),), ((1,),), ((1,),)) — ссылки!
print(nested_tuple[0] is nested_tuple[1]) # True!
```

### Вопрос 3: Как проверить, что переменная — кортеж?
```python
data = (1, 2, 3)
list_data = [1, 2, 3]

# Проверка типа через `type()` и `isinstance()`!
print(type(data) == tuple)               # True!
print(isinstance(data, tuple))           # True!

# Вложенный тип — тоже работает!
nested_tuple = ((1, 2), (3, 4))
print(isinstance(nested_tuple, tuple))   # True!
print(isinstance(nested_tuple[0], tuple))# True!

# Проверка вложенности через `tuple` + рекурсию!
def is_nested_tuple(obj, depth=0, max_depth=5):
    """Проверка на кортеж любого уровня вложенности"""
    if not isinstance(obj, (tuple, list)):  # tuple или list
        return False
    if depth >= max_depth:                  # Максимум 5 уровней!
        return True
    return all(isinstance(item, (tuple, list)) for item in obj)

print(is_nested_tuple(nested_tuple))      # True!
print(is_nested_tuple([1, "a", (3, 4)]))  # False — есть строка!
```

---

## Заключение

Кортежи в Python — это мощнейший инструмент для работы с неизменяемыми данными. Основные моменты для запоминания:

1. ✅ **Неизменяемость** — главная особенность кортежей (защищает данные!)
2. ✅ **Хешируемость** — можно использовать как ключи в словарях и множествах!
3. ✅ **Распаковка** — `x, y = coords` — самый удобный способ работы!
4. ✅ **Конкатенация через +** — создаёт новый кортеж, не меняя оригинал!
5. ✅ **NamedTuple для читаемости** — используйте вместо обычных кортежей с индексами!
6. ✅ **Нет методов** — только count(), index() и распаковка!
7. ✅ **Экономия памяти** — кортежи занимают меньше памяти, чем списки (оптимизированы)!

Используйте кортежи, когда данные не должны меняться (координаты, настройки, ключи), а списки — когда данные динамические и часто изменяются!
