---
linkTitle: "Занятие 24. Шаблоны и исключения"
title: "Занятие 24. Шаблоны и исключения"
date: 2026-11-30T12:00:00+03:00
publishDate: 2026-11-30T00:00:00+03:00
description: "штамповка кода, концепты против ошибок на 304 строки, раскрутка стека и цена throw."
weight: 240
draft: false
---

Последняя языковая лекция семестра — легализация двух механизмов, которыми мы пользовались с первого дня: буква `T` в угловых скобках (`vector<int>`, `sort`, `variant<Ts...>`) и исключения, которые уже ловили (`bad_variant_access`, `at()`). Сегодня оба крупным планом: как компилятор **пишет код за нас** — и что происходит, когда ошибка **летит через стек**. Все выводы и замеры реальные: Apple M5 Pro, Apple clang 21, `clang++ -std=c++20 -O2 -Wall`, время — медиана 11 прогонов.

## Функции-шаблоны: штамп и штамповщик

```cpp
template <typename T>
T myMax(T a, T b) { return a < b ? b : a; }

myMax(2, 7);       // T выведен: int
myMax(1.5, 0.5);   // T выведен: double
```

```
$ clang++ -O0 -c tmpl24.cpp
$ nm tmpl24.o | c++filt | grep myMax
...T double myMax<double>(double, double)
...T int myMax<int>(int, int)
```

Шаблон сам по себе — **не код, а рецепт**. Код появляется при *инстанцировании*: по одной настоящей функции на каждый использованный T — `nm` (занятия 1 и 11) показывает обе. Смотреть надо при `-O0`: с `-O2` оба вызова встроены (inline), и символов `myMax` в объектнике нет вовсе. T выводится из аргументов по правилам, почти совпадающим с auto (занятие 11); расходятся они на списке в фигурных скобках: `auto x = {1, 2}` даёт `initializer_list<int>`, а шаблонный `T` из `{1, 2}` не выводится.

![Шаблон-рецепт порождает две функции — для int и для double; два .o с одинаковой weak-копией myMax для int линкер склеивает в одну](stamping.svg)

Отсюда же ответ на вопрос «почему шаблоны живут в заголовках»: `myMax<int>` штампуется в том .cpp, где его вызвали, и там нужно тело шаблона, а не только объявление. Если вынести тело в отдельный `mymax.cpp`, каждый файл скомпилируется, но линковка упадёт: `Undefined symbols: "int myMax<int>(int, int)"` — в `mymax.cpp` никто не просил штамповать `int`, а в `main.cpp` нечем. Если два .cpp зовут `myMax(int)`, каждый получит свою копию — `nm -m` помечает её как `weak external`, и линкер молча оставляет одну, без ошибки «duplicate symbol».

Почему именно ошибка линковки, разберём по шагам на трёх файлах: объявление `template <typename T> T myMin(T, T);` в `m.h`, тело в `m.cpp`, вызов `myMin(1, 2)` в `main.cpp`. Компилятор обрабатывает каждый .cpp отдельно и про соседние файлы ничего не знает (занятие 1). `main.cpp` видит только объявление: штамповать не из чего, поэтому он оставляет ссылку на `myMin<int>` и надеется, что функцию найдёт линкер. `m.cpp` видит тело, но ни одного вызова, а рецепт без заказа не штампуется. `nm` показывает это прямо:

```
$ nm m.o | c++filt | grep myMin        # пусто
$ nm main.o | c++filt | grep myMin
                 U int myMin<int>(int, int)    # U — «нужна, но определена не здесь»
```

Каждый файл по отдельности скомпилировался, и ошибка всплывает только при сборке: линкер ищет `myMin<int>` во всех .o и не находит.

Обычное лечение — тело в заголовок: тогда `main.cpp` сам штампует нужную версию, а `m.cpp` шаблону не нужен вовсе. Так устроен весь STL: `<vector>` и `<algorithm>` — заголовки, файлов vector.cpp и algorithm.cpp не существует. Отдельный .cpp остаётся для обычных, не шаблонных функций: тело такой функции в заголовке, включённом в два .cpp, даст при линковке `duplicate symbol 'sq(int)'` — две равноправные копии, и линкер не знает, какую оставить. Шаблонам это не грозит: их копии помечены weak (схема выше). Обычную функцию тоже можно держать в заголовке, но только с пометкой `inline`. Второй способ — явная инстанциация в конце `m.cpp`: строка `template int myMin<int>(int, int);` заставляет отштамповать версию для int, и сборка проходит. Но работают только перечисленные так типы: `myMin(1.5, 2.5)` снова упадёт на линковке. Этот приём используют, когда список типов заранее известен и хочется спрятать тело или ускорить сборку.

Тонкости вывода:

```cpp
myMax(1, 2.5);           // ошибка: T = int или double? Компилятор не выбирает за вас
myMax<double>(1, 2.5);   // явно: ок
myMax(1.0, 2.5);         // или привести аргумент: T = double

template <typename T>
int counter() { static int n = 0; return ++n; }
counter<int>(); counter<int>(); counter<double>(); counter<char>();
// печать: 1 2 1 1 — у КАЖДОЙ инстанциации своя static-переменная!
```

Сообщение компилятора на первой строке точно называет причину:

```
error: no matching function for call to 'myMax'
note: candidate template ignored: deduced conflicting types for parameter 'T' ('int' vs. 'double')
```

При выводе T неявные преобразования не делаются — в этом шаблоны строже обычной функции `double myMax(double, double)`, которая приняла бы `1` молча. Лечится тремя способами: задать T явно, привести аргумент или завести два параметра `template <typename A, typename B>` (тогда придётся решать, какой тип возвращать).

Каждая инстанциация — отдельная функция со своей static (занятие 11, смысл № 1 — теперь помноженный на число типов). Цена штамповки: каждый T добавляет код в бинарник — «bloat» реален.

### Особый T: специализация и if constexpr

Иногда для одного типа общий рецепт не годится. Два инструмента:

```cpp
template <typename T>
const char* name() { return "что-то"; }
template <>                                  // полная специализация для int
const char* name<int>() { return "int"; }

template <typename T>
std::string describe(const T& x) {
    if constexpr (std::is_integral_v<T>)
        return "целое " + std::to_string(x);
    else if constexpr (std::is_floating_point_v<T>)
        return "дробное " + std::to_string(x);
    else
        return "строка " + std::string(x);
}
// name<int>(), name<double>()                 → int что-то
// describe(42), describe(2.5), describe("hi") → целое 42 | дробное 2.500000 | строка hi
```

**Специализация** (`template <>` + конкретный тип) говорит: «для этого T штампуй вот так». Классика STL — `std::hash<T>`, который специализируют для своих типов. **`if constexpr`** (C++17) ветвится на этапе компиляции: в инстанциацию попадает только выбранная ветка. Поэтому `std::string(x)` для `int` не ломает сборку — в `describe<int>` этой ветки просто нет. С обычным `if` все три инстанциации не компилируются (у литерала `"hi"` T = `char[3]`, и `std::to_string` для него нет). Для функций обычно хватает `if constexpr` или перегрузки; специализацию чаще применяют к классам.

## Классы-шаблоны: DynArray дорастает до DynArray&lt;T&gt;

```cpp
template <typename T>        // «class T» — полный синоним:
class DynArray {             // typename просто моложе и точнее
public:
    void push_back(const T& x);
    T& operator[](size_t i) { return data_[i]; }
    // ... правило пяти из занятий 7 и 22 ...
private:
    T* data_ = nullptr;
    size_t size_ = 0, cap_ = 0;
};

DynArray<int> a;             // штамп для int
DynArray<std::string> b;     // штамп для string
```

Класс из занятий 7 → 16 → 22 делает финальный шаг: тип элемента становится параметром — это и есть `vector`, мы честно дошли до него сами. Методы инстанцируются **лениво**: не вызвали — не отштамповано. Если в DynArray есть метод `max()` с `a < b` внутри, `DynArray<Point>` всё равно компилируется — ошибка появится только при первом вызове `max()`. Весь STL занятий 16–17 — одна большая штамповочная фабрика.

### typename перед зависимым именем

В шапке шаблона `class T` и `typename T` — полные синонимы. Но у `typename` есть второй, отдельный смысл, и там `class` не подходит:

```cpp
template <typename C>
void printFirst(const C& c) {
    typename C::value_type x = c[0];   // «C::value_type — это тип»
    std::cout << x;
}
```

Тело шаблона компилятор разбирает один раз, ещё не зная C. Имя `C::value_type` **зависит от параметра шаблона**, и что за ним стоит, решает конкретный C:

```cpp
struct A { using value_type = int; };          // тип
struct B { static const int value_type = 5; }; // число

template <typename C>
void g() {
    C::value_type * p;   // A: объявить указатель p? B: умножить 5 на p?
}
```

Строку нужно разобрать сразу, поэтому в языке есть правило: зависимое имя считается **значением**, пока не сказано иначе. Слово `typename` и говорит «это тип». Без него clang не компилирует `printFirst`:

```
error: missing 'typename' prior to dependent type name 'C::value_type'
    C::value_type x = c[0];
    ^~~~~~~~~~~~~
    typename
```

`class C::value_type` тоже не годится: `class X` требует настоящий класс, а `value_type` у вектора — псевдоним (clang: «cannot be referenced with the 'class' specifier»). C++20 разрешил опускать `typename` там, где возможен только тип: `using Elem = C::value_type;`, тип результата функции. В объявлении переменной внутри тела он нужен по-прежнему; проще всего обойтись `auto x = c[0];`.

### Шаблон как параметр шаблона

Параметр шаблона бывает трёх видов: **тип** (`typename T`), **значение** (`size_t N`, как в `std::array<int, 5>`) и **шаблон**. В последнем случае передаётся не готовый тип, а сам рецепт, и угловые скобки подставляет уже принимающий шаблон:

```cpp
template <typename T,
          template <typename> class Container = std::vector>
class Stack {
    Container<T> data_;          // <T> подставляет сам Stack
public:
    void push(const T& x) { data_.push_back(x); }
    T top() const { return data_.back(); }
};

Stack<int> s1;                   // Container = vector → vector<int>
Stack<int, std::deque> s2;       // передаём шаблон deque, без <…>
```

`std::vector` без угловых скобок — не тип, а шаблон; тип — это `std::vector<int>`. Поэтому шаблон нельзя отдать в обычный параметр `typename C`: clang ответит «use of class template 'std::vector' requires template arguments». Запись `template <typename> class Container` читается так: «Container — шаблон с одним параметром-типом». Внутреннее `typename` относится к параметру Container, внешнее `class` — к самому Container. У `vector` и `deque` параметров на самом деле два (второй — аллокатор), но у второго есть значение по умолчанию, и с C++17 такое совпадение разрешено.

До C++17 грамматика требовала здесь именно `class` — единственное место, где `class` и `typename` не были синонимами. С C++17 можно писать `template <typename> typename Container`; clang в режиме C++14 на это предупредит: «template template parameter using 'typename' is a C++17 extension».

На практике параметры-шаблоны встречаются редко. `std::stack` и `std::priority_queue` (занятие 25) берут контейнер обычным типом: `std::stack<int, std::vector<int>>`. Это проще, хотя T и приходится писать дважды.

### Цена дженериков: ошибка из глубины

```cpp
struct Point { double x, y; };
std::vector<Point> v(3);
std::sort(v.begin(), v.end());   // Point не умеет operator<
```

```
$ clang++ -std=c++20 -c noconc.cpp 2>&1 | wc -l
     304
# первая ошибка — из недр:
.../__algorithm/comp.h:42:18: error: invalid operands to binary expression ('const Point' and 'const Point')
...
fatal error: too many errors emitted, stopping now [-ferror-limit=]
20 errors generated.
```

Шаблон проверяется **в точке подстановки**: sort честно штампуется для Point и падает глубоко внутри, где впервые встретилось `a < b`. Итог — 304 строки про внутренности libc++, и это ещё обрезано: clang останавливается на 20 ошибках (с `-ferror-limit=0` — 546 строк и 39 ошибок). Ваша строка в простыне есть, но только в примечаниях вида `noconc.cpp:6:10: note: in instantiation of function template specialization 'std::sort<…>' requested here`, утонувших среди путей libc++.

## Концепты C++20: 304 строки против 34

```cpp
#include <concepts>

template <std::totally_ordered T>    // контракт!
T myMax(T a, T b) { return a < b ? b : a; }

myMax(Point{}, Point{});             // ошибка — но какая:
```

```
$ clang++ -std=c++20 -c conc.cpp     # 19 строк, 1 ошибка:
conc.cpp:5:14: error: no matching function for call to 'myMax'
conc.cpp:4:3: note: candidate template ignored: constraints not satisfied [with T = Point]
conc.cpp:3:11: note: because 'Point' does not satisfy 'totally_ordered'
.../totally_ordered.h:41:27: note: because 'Point' does not satisfy 'equality_comparable'
...
```

**Концепт** — именованное требование к типу; ставится на место `typename` и проверяется **до** штамповки. Ошибка указывает на вызов и называет нарушенный контракт по имени. Заметьте последнюю строку: `totally_ordered` требует ещё и `==`, так что Point, научившись одному `<`, контракт всё равно не пройдёт.

Честное сравнение «до/после» — на одной и той же задаче. Сортировка `std::ranges::sort(v)` из C++20 ограничена концептом `sortable`; для того же `vector<Point>` она даёт **34 строки и одну ошибку** — против 304 строк и 20 ошибок у `std::sort`. А вот мелкий myMax и без концепта падает быстро (7 строк): выигрыш концептов растёт с глубиной шаблона. Как мерили: `clang++ -std=c++20 -Wall -c файл.cpp 2>&1 | wc -l`, Apple clang 21, libc++ из Xcode SDK; на другой версии компилятора и библиотеки числа будут другими, соотношение — того же порядка.

Стандартная библиотека концептов готова: `totally_ordered`, `integral`, `copyable`, `invocable`, `sortable`…

Свой контракт — через requires-выражение:

```cpp
template <typename T>
concept HasArea = requires(const T& t) {
    { t.area() } -> std::convertible_to<double>;
};

template <HasArea T>
double totalArea(const std::vector<T>& v);

struct Circle { double r; double area() const { return 3.14159 * r * r; } };
static_assert(HasArea<Circle>);     // концепт — обычное булево выражение
static_assert(!HasArea<Point>);
totalArea(points);                  // ошибка:
```

```
error: no matching function for call to 'totalArea'
note: candidate template ignored: constraints not satisfied [with T = Point]
note: because 'Point' does not satisfy 'HasArea'
note: because 't.area()' would be invalid: no member named 'area' in 'Point'
```

Всего 13 строк — и последняя говорит, какого именно требования не хватило.

Читается как интерфейс, но проверяется **статически** — без vtable и наследования. К дихотомии занятия 20 (закрытый variant против открытого наследования) концепты добавляют третий путь: открытый набор типов со статической проверкой. Это продолжение главной линии курса «расскажи компилятору больше»: enum class (11) → variant (20) → концепты.

> [!tip] Правило курса
> Публичная шаблонная функция — с концептом; «голый typename» оставляем внутренним помощникам.

## Исключения: ошибки, которые летают

```cpp
double parse(const std::string& s) {
    if (s.empty()) throw std::invalid_argument("пусто");
    // ...
}

try {
    double x = parse(input);
    use(x);                        // при throw — пропущено
} catch (const std::invalid_argument& e) {
    std::cerr << e.what();         // ловим по const&
} catch (const std::exception& e) {
    // более общий тип — ПОСЛЕ частных
}
```

`throw` прерывает функцию и летит вверх по стеку вызовов (занятие 5), пока не встретит подходящий catch. Ловим по `const&` — без копий и срезки; порядок catch-блоков — от частного к общему. Стандартная иерархия растёт из `std::exception`: `out_of_range` (из `at()`) и `invalid_argument` — наследники `logic_error`, `overflow_error` — `runtime_error`, а знакомый `bad_variant_access` — **прямой** наследник `exception`, как и `bad_alloc`; `bad_any_cast` происходит от `bad_cast`.

![Иерархия std::exception и поиск обработчика: для invalid_argument сработает первый подходящий catch сверху вниз](catch-hierarchy.svg)

Обработчик подходит, если брошенный тип — тот же или наследник типа в catch. Блоки проверяются **по порядку**, и срабатывает первый подходящий, а не «самый точный». Поставьте `catch (const std::exception&)` первым — он перехватит и `invalid_argument`, а следующий блок станет мёртвым кодом; clang об этом предупреждает: `exception of type 'const std::invalid_argument &' will be caught by earlier handler [-Wexceptions]`.

### Раскрутка стека: RAII сдаёт главный экзамен

```cpp
struct Guard {   // печатает «+ имя» при создании и «~ имя» в деструкторе
    ...
};
void inner() { Guard c("c"); throw std::runtime_error("авария!"); }
void outer() { Guard b("b"); inner(); Guard never("never"); }
int main()   { Guard a("a"); try { outer(); } catch (...) { ... } }
```

```
+ a   + b   + c
~ c   ~ b              # раскрутка: деструкторы в обратном порядке
поймано: авария!       # («never» так и не создался)
~ a
```

![Три кадра стека inner, outer, main; деструкторы c и b вызываются до входа в catch, never не создан, a живёт до конца main](unwinding.svg)

Пока исключение летит, **каждый пролетаемый кадр стека аккуратно убирается**: локальные объекты умирают в обратном порядке, деструкторы вызваны, ресурсы освобождены. Это финальный экзамен RAII: занятие 11 показало утечку на раннем return — исключения делают ручной `delete` окончательно безнадёжным, а RAII-владельцев (`vector`, `string`, `unique_ptr` из занятия 14) — обязательными. Сырой указатель в пролетаемом кадре — гарантированная утечка; RAII-объект — гарантированная уборка.

Если бросает **конструктор**, объект считается несозданным: его деструктор не вызовется, но уже построенные поля и базовые части будут разрушены. Поэтому ресурсы держат в RAII-полях — тогда они приберутся сами.

### Гарантии безопасности исключений

Что остаётся от объекта, если операция бросила на полпути? Принято различать три уровня обещаний:

![Три гарантии: nothrow — не бросает; strong — всё или ничего (copy-and-swap, результат 7 7 7); basic — инварианты целы, но 1 7 7](guarantees.svg)

- **nothrow** — операция не бросает вовсе: деструкторы, `swap`, move-операции с `noexcept`. На них строятся две другие гарантии.
- **strong** — «всё или ничего»: при исключении состояние такое же, как до вызова. Так устроен `vector::push_back`.
- **basic** — инварианты целы и утечек нет, но объект мог измениться наполовину. Минимум, который должна давать любая операция.

Strong-гарантию дешевле всего получить приёмом **copy-and-swap**: всё опасное делается на копии, а с оригиналом меняемся только в конце, небросающим swap:

```cpp
struct Box {
    std::vector<Item> v;
    void assignBasic(const std::vector<Item>& src) {     // basic
        for (size_t i = 0; i < src.size(); ++i) v[i] = src[i];
    }
    void assignStrong(const std::vector<Item>& src) {    // strong
        std::vector<Item> tmp(src);   // может бросить — v не тронут
        v.swap(tmp);                  // noexcept
    }
};
// v = {7, 7, 7}, src = {1, 2, 3}, копирование элемента 2 бросает:
// basic : 1 7 7      ← объект изменился наполовину
// strong: 7 7 7      ← как было
```

Весь приём держится на последней строке. `v.swap(tmp)` помечен `noexcept`, то есть обещает не бросать, и это обещание честное: у вектора swap лишь обменивает три внутренних поля — указатель на данные, размер и ёмкость, — ничего не выделяя и не копируя (проверка: `static_assert(noexcept(v.swap(tmp)))` компилируется). Если бы swap мог бросить, исключение на последнем шаге оставило бы объект наполовину изменённым, и «всё или ничего» не получилось бы. Отсюда и подпись на схеме «без noexcept-swap нет strong»: свой класс с copy-and-swap обязан иметь swap, который не бросает.

Цена strong-гарантии — лишняя копия (память и время), поэтому её дают там, где она дешева или жизненно нужна.

### Типичные ошибки

**catch по значению — срезка.** `catch (std::exception e)` копирует исключение в базовый тип и отрезает наследника (срезка из занятия 7):

```cpp
struct MyError : std::runtime_error {
    using std::runtime_error::runtime_error;
    const char* what() const noexcept override { return "MyError: подробности"; }
};
try { f(); } catch (std::exception e)        { puts(e.what()); }  // std::exception
try { f(); } catch (const std::exception& e) { puts(e.what()); }  // MyError: подробности
```

Та же срезка при пробросе: `catch (const std::exception& e) { throw e; }` бросает **копию типа `std::exception`**, а `throw;` без аргумента пробрасывает исходный объект, и снаружи его по-прежнему ловит `catch (const MyError&)`.

**`catch (...)` без `throw;`** глотает всё подряд — от `bad_alloc` до логической ошибки в вашем же коде, и программа продолжает работать с испорченным состоянием. Допустимая форма — прибрать и пробросить: `catch (...) { cleanup(); throw; }`.

**throw из деструктора.** Деструкторы неявно `noexcept`, поэтому исключение из него не долетит ни до какого catch:

```cpp
struct Bad { ~Bad() { throw std::runtime_error("из деструктора"); } };
try { Bad b; } catch (const std::exception& e) { /* сюда не попадём */ }
```

```
warning: '~Bad' has a non-throwing exception specification but can still throw [-Wexceptions]
libc++abi: terminating due to uncaught exception of type std::runtime_error: из деструктора
```

Код выхода 134 (`SIGABRT`). Так же заканчивается любой throw из функции с `noexcept`.

**Конструктор бросил — деструктора не будет.** Объект считается созданным, только когда конструктор дошёл до конца. Если он бросил на середине, деструктор объекта не вызывается:

```cpp
struct Throws { Throws() { throw std::runtime_error("t"); } };
struct Two {
    int* a; Throws t;                  // поля создаются в порядке объявления
    Two() : a(new int[100]), t() {}    // a уже выделен, t бросает
    ~Two() { delete[] a; }             // не вызовется — a утёк
};
try { Two x; } catch (...) {}
```

Зато уже готовые **поля** при этом разрушаются. Поэтому лечение то же, что везде на этом занятии: RAII-поле вместо сырого указателя. С `std::unique_ptr<int[]> a` (или `std::vector<int> a`) память освобождается и без деструктора `Two` — это проверено запуском: деструктор поля печатает сообщение до того, как исключение поймано.

Тело шаблона в .cpp — тоже частая ошибка, но она про шаблоны, её разбор — в разделе о штамповке выше.

### Цена: бесплатно, пока не летит

```
# 10^6 вызовов, clang++ -std=c++20 -O2, функции noinline, медиана 11 прогонов (отдельные процессы)
happy path (ошибок нет):    throw-версия  1.6 мс    | код ошибки 0.7 мс
error path (10^6 ошибок):   throw+catch   12 384 мс | код ошибки 0.9 мс
                            throw 42      11 891 мс   (бросаем int вместо runtime_error)
```

![Логарифмическая шкала: без ошибок 1.6 и 0.7 мс; 10^6 ошибок — 12 384 мс через throw против 0.9 мс через код ошибки](exception-cost.svg)

Современная модель — «zero-cost»: пока исключение не брошено, накладных почти нет — обе версии укладываются примерно в наносекунду на вызов. Но сам полёт дорог: ~12.4 микросекунды на бросок (объект-исключение в куче, обход таблиц раскрутки, поиск обработчика) — примерно в 13 000 раз дороже возврата кода. Число сильно зависит от платформы и глубины стека; порядок — микросекунды против наносекунд.

> [!tip] Правило курса
> Исключения — для **исключительного**: сломанный инвариант, невозможность продолжать. Ожидаемые ошибки данных — `Result`-variant из занятия 20. И замыкание занятия 22: исключение, вылетевшее из `noexcept`-функции, — мгновенный `std::terminate`; потому move-операции и обещают не бросать.

## Проверьте себя

1. **Что напечатает?**

   ```cpp
   template <typename T>
   int tick() { static int n = 0; return ++n; }
   std::cout << tick<int>() << tick<long>() << tick<int>() << tick<const int>();
   ```

   {{% expand title="Ответ" %}}**1121.** int, long и const int — три разные инстанциации, у каждой своя static: tick&lt;int&gt; даёт 1, затем tick&lt;long&gt; — 1, снова tick&lt;int&gt; — уже 2, tick&lt;const int&gt; — 1. (Строго говоря, порядок вычисления операндов цепочки &lt;&lt; до C++17 не был фиксирован — с C++17 слева направо, поэтому ответ детерминирован.){{% /expand %}}

2. **Напишите концепт Printable** (тип умеет `os << x`) и добейтесь короткой ошибки.

   {{% expand title="Ответ" %}}

```cpp
template <typename T>
concept Printable = requires(std::ostream& os, const T& x) {
    { os << x } -> std::same_as<std::ostream&>;
};

template <Printable T>
void printAll(const std::vector<T>& v) { for (auto& x : v) std::cout << x << ' '; }
```

Для типа без `operator<<` ошибка — 13 строк с «'Point' does not satisfy 'Printable'» и указанием на вызов; без концепта тот же printAll даёт 160 строк из глубин iostream (перебор всех перегрузок `operator<<`).{{% /expand %}}

3. **Порядок деструкторов.** `f()` создаёт Guard a, Guard b, бросает, дальше Guard c. Что напечатается? А если throw случится в конструкторе b?

   {{% expand title="Ответ" %}}+a, +b, ~b, ~a, «поймано» — обратный порядок создания, c не рождался. Если бросает конструктор b (после своей печати): сам b считается несозданным — его деструктор **не** вызовется, раскрутка уберёт только a: +a, +b, ~a, «поймано» (проверено запуском). Отсюда правило: конструктор, бросивший исключение, обязан сам прибрать то, что успел захватить, — ещё один довод хранить ресурсы в RAII-полях.{{% /expand %}}

## Домашнее задание (сдача через Git)

1. **DynArray&lt;T&gt;:** обобщите свой класс из занятий 7/22 шаблоном; проверьте на int, std::string и BigInt — включая правило пяти с move.
2. **Концепт-апгрейд:** добавьте концепты трём своим шаблонным функциям; приложите тексты ошибок до/после — с числом строк.
3. **Раскрутка своими глазами:** Guard-класс + три уровня вложенности; письменный прогноз вывода, затем запуск; вариант с исключением из конструктора.
4. **Замер цены:** воспроизведите таблицу happy/error path; найдите долю ошибок, при которой обе версии сравниваются по времени.
5. \* **Концепт Sortable** (итераторы + сравнимость) и таблица «кто проходит» для пяти контейнеров занятия 17.

Следующее занятие — **двоичная куча**: добавление и удаление минимума, построение за O(n), heapsort (та самая страховка introsort из занятия 21) и очередь с приоритетами. Финальный семинар перед РК2.
