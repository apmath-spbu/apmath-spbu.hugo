---
linkTitle: "Занятие 11. Создание оконных приложений с использованием фреймворка Qt (часть 2)"
title: "Занятие 11. Создание оконных приложений с использованием фреймворка Qt (часть 2)"
date: 2027-03-22T12:00:00+03:00
publishDate: 2027-03-22T00:00:00+03:00
description: "событие как объект с маршрутом доставки, переопределение обработчиков, accept/ignore и фокус; QTimer через ту же очередь с замером точности; QPainter внутри paintEvent, update против repaint; собственный виджет с собственным сигналом — и «Мячик» целиком."
weight: 110
draft: false
---

Занятие 8 научило собирать интерфейс из готовых кирпичей: дерево виджетов, layout-ы, `connect` чужих сигналов к нашим лямбдам. Сегодня делаем кирпичи сами: реагируем на мышь и клавиши внутри собственного виджета, запускаем работу по расписанию, рисуем своё и объявляем собственные сигналы. Все примеры собраны Qt 6 + CMake, скриншоты — живые (`QWidget::grab()` в offscreen-режиме), замеры — с этой машины.

## События

### Событие — объект, и у него есть маршрут

Каждое событие — объект класса-наследника `QEvent`: `QMouseEvent` (кнопка, позиция), `QKeyEvent` (клавиша, модификаторы), `QResizeEvent`, `QPaintEvent`, `QTimerEvent`, `QCloseEvent` и десятки других. Маршрут:

```text
ОС (клик) → очередь событий → QApplication::notify → widget->event(e)
          → специализированный виртуальный метод: mousePressEvent(e)
          → если e->ignore(): parent->event(e) — всплытие по дереву виджетов
```

Цикл (занятие 8) достаёт событие из очереди и отдаёт адресату; метод `event()` виджета разбирает тип и зовёт **специализированный виртуальный метод** — `mousePressEvent`, `keyPressEvent`, `paintEvent`. Виртуальный — значит, мы переопределяем его в своём классе-наследнике: таблица виртуальных функций из занятия 7 первого семестра здесь — рабочий инструмент. Непринятое событие **мыши или клавиатуры** всплывает к родителю, как пузырёк в DOM у веб-разработчиков; события рисования, изменения размера, таймера и фокуса не всплывают никогда.

### Свой виджет: переопределяем обработчик

```cpp
class Canvas : public QWidget {
    std::vector<QPoint> pts_;                   // модель: точки
protected:
    void mousePressEvent(QMouseEvent* e) override {
        if (e->button() == Qt::LeftButton)
            pts_.push_back(e->pos());           // координаты виджета
        else pts_.clear();                      // любая другая кнопка — очистить
        update();                               // «перерисуй меня»
    }
    void paintEvent(QPaintEvent*) override {
        QPainter p(this);
        p.setRenderHint(QPainter::Antialiasing);
        p.fillRect(rect(), QColor(14, 21, 36));
        p.setPen(QPen(QColor(79, 195, 247), 2));
        for (size_t i = 1; i < pts_.size(); i++) p.drawLine(pts_[i - 1], pts_[i]);
        p.setBrush(QColor(255, 183, 77)); p.setPen(Qt::NoPen);
        for (QPoint q : pts_) p.drawEllipse(q, 5, 5);
    }
};
```

![Холст: пять кликов соединены ломаной](qt-canvas.png?width=16em)

Скриншот получен отправкой пяти настоящих `QMouseEvent` через `QApplication::sendEvent` — тот же путь, что у клика мышью. Два метода — и виджет живой: обработчик **меняет модель** и просит перерисовку, `paintEvent` **читает модель** и рисует. Никогда наоборот. `e->pos()` — `QPoint` в координатах виджета: (0, 0) — его левый верхний угол, где бы он ни лежал в окне; `e->position()` — то же самое в `QPointF` (обе формы актуальны в Qt 6). Обработчики `protected`: их зовёт Qt, а не пользователи класса.

### Кому достаётся событие — и как от него отказаться

| событие | получает |
|---|---|
| мышь | виджет под курсором (пока кнопка зажата — тот, в котором нажали) |
| клавиатура | виджет **с фокусом** — и только если он фокус принимает |
| таймер | объект, который его запустил |
| paint / resize | каждый видимый виджет, которого это касается |

```cpp
BallBox::BallBox(QWidget* parent) : QWidget(parent) {
    setFocusPolicy(Qt::StrongFocus);     // иначе клавиши не придут вовсе
}
void BallBox::keyPressEvent(QKeyEvent* e) {
    if (e->key() == Qt::Key_Space) { paused_ = !paused_; update(); }
    else e->ignore();                    // не моё — пусть идёт родителю
}
```

- Переопределённый обработчик по умолчанию **принимает** событие: дальше оно не идёт. `e->ignore()` отпускает его вверх — к родителю, затем к окну.
- Классика: «Escape закрывает окно» обрабатываем в окне, а дочерние виджеты честно `ignore`-ят всё, что не их. Забудете `ignore` в дочернем виджете с фокусом — окно никогда не узнает о клавише.
- `QWidget` по умолчанию клавиатуру **не принимает** (`Qt::NoFocus`). Первые полчаса любой лаборатории уходят именно на это.
- Не хотите обрабатывать — зовите базовую реализацию `QWidget::keyPressEvent(e)`: она сделает `ignore` сама.

## Таймеры

### QTimer: событие по расписанию через ту же очередь

```cpp
class AnalogClock : public QWidget {
public:
    AnalogClock() {
        auto* t = new QTimer(this);                      // родитель — часы
        connect(t, &QTimer::timeout, this, qOverload<>(&QWidget::update));
        t->start(1000);                                  // раз в секунду
    }
    // paintEvent рисует стрелки по QTime::currentTime() — ниже
};

QTimer::singleShot(3000, &window, &QWidget::close);      // одноразовый
```

`timeout` — обычный сигнал: подключаем слот, лямбду, метод. Таймер кладёт `QTimerEvent` в **ту же очередь**, из которой приходят клики. Точность — не наносекундная (300 тиков по 10 мс, offscreen-режим):

| тип таймера | интервал | среднее | σ | min / max |
|---|---|---|---|---|
| CoarseTimer (по умолчанию) | 10 мс | 10.05 | 1.23 | 7.1 / 19.7 |
| PreciseTimer | 10 мс | 10.01 | 1.08 | 7.5 / 13.3 |
| CoarseTimer | 110 мс | **108.4** | **4.94** | 101.4 / 118.7 |
| PreciseTimer | 110 мс | 110.00 | 1.84 | 105.9 / 114.1 |
| PreciseTimer | 1 мс | 1.27 | 0.25 | 1.0 / 6.6 |

Coarse допускает ±5% ради экономии батареи: при 10 мс это меньше миллисекунды и в замере не видно, при 110 мс — уже видно (среднее уехало на полтора процента, разброс втрое шире). Precise держит миллисекунду, но меньше одной миллисекунды даже он не умеет — цикл не успевает обернуться.

### Таймер — не поток

Тот же PreciseTimer с интервалом 10 мс, но слот делает `QThread::msleep(30)`: тики приходят раз в **33.19 мс** (σ 1.4). Пока слот работает, событийный цикл стоит; таймер не может «вклиниться» — он лишь положит событие в очередь, и оно дождётся очереди. Пропущенные тики Qt **схлопывает**: вернувшись в цикл, вы получите один `timeout`, а не три — иначе отставший таймер лавиной догонял бы время.

Следствие для анимации: физику нельзя считать по числу тиков — «60 раз в секунду» лишь просьба. Честная анимация измеряет реальное $dt$ по `QElapsedTimer` и двигает тело на $v \cdot dt$ (это ★★ домашнего задания). Долгую работу — дробить на куски по тику («обработай следующую тысячу строк») либо уносить в поток: `QThread` и `QtConcurrent` существуют, но сигналы между потоками и гонки (семестр 1, занятие 16) — отдельный разговор. Правило дня: слот возвращается быстро.

## Рисование

### QPainter — только внутри paintEvent

```cpp
void AnalogClock::paintEvent(QPaintEvent*) {
    QPainter p(this);
    p.setRenderHint(QPainter::Antialiasing);
    int side = qMin(width(), height());
    p.translate(width() / 2, height() / 2);          // центр — в (0, 0)
    p.scale(side / 200.0, side / 200.0);             // 200 «своих» пикселей
    p.setPen(Qt::NoPen); p.setBrush(QColor(14, 21, 36));
    p.drawEllipse(QPointF(0, 0), 96, 96);
    p.setPen(QPen(QColor(79, 195, 247), 2));
    for (int i = 0; i < 12; i++) { p.drawLine(0, -88, 0, -78); p.rotate(30); }
    QTime now = QTime::currentTime();
    auto hand = [&](double angle, int len, int w, QColor c) {
        p.save(); p.rotate(angle);                   // стрелку рисуем «вверх»
        p.setPen(QPen(c, w, Qt::SolidLine, Qt::RoundCap));
        p.drawLine(0, 8, 0, -len); p.restore();      // и поворачиваем мир
    };
    hand(30.0 * (now.hour() % 12) + now.minute() / 2.0, 50, 6, Qt::white);
    hand(6.0 * now.minute() + now.second() / 10.0,      74, 4, Qt::white);
    hand(6.0 * now.second(),                            84, 2, QColor(255, 56, 133));
}
```

![Аналоговые часы, нарисованные QPainter](qt-clock.png?width=12em)

- `QPainter p(this)` живёт ровно внутри `paintEvent`: Qt готовит ему буфер, после выхода выводит на экран. Снаружи — предупреждения «QWidget::paintEngine: Should no longer be called», «QPainter::begin: Paint device returned engine == 0», затем «Painter not active» на каждый вызов — и пустота на экране.
- Система координат — инструмент: `translate` сдвигает начало, `rotate` поворачивает, `scale` масштабирует. Стрелку рисуем всегда «вверх» — и поворачиваем мир.
- `save`/`restore` — стек трансформаций: откатили поворот часовой стрелки, рисуем минутную.
- `QPen` — контур, `QBrush` — заливка; примитивы — `drawLine`, `drawRect`, `drawEllipse`, `drawText`, `drawPolyline`, `drawPath`.

### update() — просьба, repaint() — приказ

Виджет, считающий свои `paintEvent` (offscreen-режим): тысяча вызовов `update()` дали **один** `paintEvent`; тысяча `repaint()` — **тысячу**. `update()` лишь ставит флаг «грязный» и просит у цикла одну перерисовку: сколько ни зови, `paintEvent` случится один раз, когда цикл до неё дойдёт. `repaint()` рисует немедленно и синхронно — тысяча кадров, которых никто не увидит.

> [!tip] Правила рисования
> 1. Рисуем только в `paintEvent`. 2. Изменили модель — зовём `update()`, а не рисуем сами. 3. `repaint()` — почти никогда. 4. `paintEvent` не меняет модель и не делает долгой работы: он может быть вызван в любой момент и сколько угодно раз.

Та же экономика, что у «ленивых» структур курса: отложить и объединить дешевле, чем сделать сразу и много раз.

## Собственный виджет с собственным сигналом

```cpp
// ball.h
class BallBox : public QWidget {
    Q_OBJECT                                   // без него сигнал не слинкуется
public:
    explicit BallBox(QWidget* parent = nullptr);
signals:
    void bounced(int count);                   // тело напишет MOC
protected:
    void paintEvent(QPaintEvent*) override;
    void mousePressEvent(QMouseEvent* e) override;
    void keyPressEvent(QKeyEvent* e) override;
    void resizeEvent(QResizeEvent*) override;
private:
    void step();                               // один тик таймера
    QTimer  timer_;
    QPointF pos_{60, 60}, vel_{3, 2};
    double  r_ = 14;
    int     bounces_ = 0;
    bool    paused_ = false;
};
```

`signals:` — секция объявлений без тел: реализацию (рассылку по подключённым слотам) генерирует MOC из занятия 8, а `emit bounced(n)` — обычный вызов этой функции. Класс с `Q_OBJECT` держим в **заголовке**; объявить его в `.cpp` тоже можно, но тогда в конце файла нужен `#include "file.moc"` — AUTOMOC остановит сборку и сам напомнит об этом.

Забыли `Q_OBJECT` — MOC класс не видит, и линкер говорит честно:

```text
Undefined symbols for architecture arm64:
  "Blinker::blinked()", referenced from:
clang++: error: linker command failed with exit code 1
```

Сигнал объявлен, но никем не определён. Вторая знаменитая ошибка — «undefined … vtable for …» — когда `Q_OBJECT` есть, а MOC не запускался вовсе: собрали ручным `clang++` или CMake без AUTOMOC. Лекарство: `qt_standard_project_setup`.

### «Мячик»: тик, отражение, сигнал, рисование

```cpp
// ball.cpp
#include "ball.h"
#include <QPainter>
#include <QMouseEvent>
#include <QKeyEvent>
#include <cmath>        // std::hypot
#include <algorithm>    // std::clamp

BallBox::BallBox(QWidget* parent) : QWidget(parent) {
    setFocusPolicy(Qt::StrongFocus);           // иначе клавиши не придут
    connect(&timer_, &QTimer::timeout, this, &BallBox::step);
    timer_.start(16);                          // ~60 кадров в секунду
}
void BallBox::step() {
    if (paused_) return;
    pos_ += vel_;
    bool hit = false;
    if (pos_.x() < r_ || pos_.x() > width()  - r_) { vel_.setX(-vel_.x()); hit = true; }
    if (pos_.y() < r_ || pos_.y() > height() - r_) { vel_.setY(-vel_.y()); hit = true; }
    if (hit) emit bounced(++bounces_);
    update();                                  // попросить перерисовку
}
void BallBox::paintEvent(QPaintEvent*) {
    QPainter p(this);
    p.setRenderHint(QPainter::Antialiasing);
    p.fillRect(rect(), QColor(14, 21, 36));
    p.setPen(Qt::NoPen);
    p.setBrush(paused_ ? QColor(140, 150, 170) : QColor(79, 195, 247));
    p.drawEllipse(pos_, r_, r_);
    p.setPen(QColor(200, 210, 230));
    p.drawText(rect().adjusted(8, 4, -8, -4), Qt::AlignTop | Qt::AlignLeft,
               paused_ ? "пауза — пробел" : "клик: рывок · пробел: пауза");
}
void BallBox::mousePressEvent(QMouseEvent* e) {
    QPointF dir = e->position() - pos_;        // рывок к точке клика
    double len = std::hypot(dir.x(), dir.y());
    if (len > 1) vel_ = dir / len * 5;
}
void BallBox::keyPressEvent(QKeyEvent* e) {
    if (e->key() == Qt::Key_Space) { paused_ = !paused_; update(); }
    else e->ignore();                          // остальное — родителю
}
void BallBox::resizeEvent(QResizeEvent*) {     // мяч не должен застрять в стене
    pos_.setX(std::clamp(pos_.x(), r_, width() - r_));
    pos_.setY(std::clamp(pos_.y(), r_, height() - r_));
}
```

```cpp
// main.cpp
int main(int argc, char** argv) {
    QApplication app(argc, argv);
    QWidget window;
    window.setWindowTitle("Мячик");
    auto* box   = new BallBox;
    auto* label = new QLabel("отскоков: 0");
    QObject::connect(box, &BallBox::bounced, [label](int n) {
        label->setText(QString("отскоков: %1").arg(n));
    });
    auto* col = new QVBoxLayout(&window);
    col->addWidget(box, 1);                    // коэффициент растяжения
    col->addWidget(label);
    window.resize(320, 240);
    window.show();
    return app.exec();
}
```

![Мячик после двух отскоков](qt-ball.png?width=16em)

Четыре типа событий, таймер, painter и свой сигнал — в шестидесяти строках. Наш сигнал подключается **точно так же**, как `clicked` у кнопки: снаружи разницы нет, в этом и смысл. `BallBox` ничего не знает о надписи: виджеты связаны проводом в `main`, а не ссылками друг на друга, — заменить `QLabel` на звук или таблицу рекордов значит переписать один `connect`.

## Архитектура: модель отдельно, виджет тонкий

```cpp
// game.h — ни одного #include <Q...>
struct Ball { double x, y, vx, vy; };
class Game {
public:
    void step(double dt, double w, double h);
    bool bounced() const;                      // был ли удар на последнем шаге
    const Ball& ball() const;
    int  score() const;
};
// тест без Qt — обычный main(): Game g; g.step(1, 100, 100); assert(...);

// view.cpp — только перевод
void View::step() {
    game_.step(dt(), width(), height());
    if (game_.bounced()) emit bounced(game_.score());
    update();
}
```

**Модель** (состояние и правила) не знает о Qt: её можно собрать консольной программой и покрыть тестом. **Вид** лишь переводит события в вызовы модели, а состояние — в рисование. То же разделение требовалось в ДЗ занятия 8; теперь оно спасает от главной беды оконных программ — логики, размазанной по `paintEvent` и обработчикам.

Три запрета: логика в `paintEvent`; долгие циклы в слотах; `new` виджета без родителя и без layout — утечка. Сигналы — провода между частями: модель → вид → надписи, и никаких обратных ссылок «надпись знает про мячик».

## Задачи практикума

**A. Escape закрывает.** Окно с `BallBox` внутри. Сделайте, чтобы Escape закрывал окно, а пробел по-прежнему ставил паузу. Где обрабатывать Escape — в `BallBox` или в окне? Что будет, если в `BallBox` забыть `e->ignore()`?

{{% notice style="tip" title="Разбор A" expanded="false" %}}
В окне: переопределяем `keyPressEvent` у класса окна (или ставим `QShortcut(QKeySequence::Cancel)`). `BallBox` с фокусом получает клавишу первым; его `keyPressEvent` оставляет Escape через `ignore()`, и событие всплывает к окну. Без `ignore` клавиша «съедается» в `BallBox`, и окно никогда о ней не узнает.
{{% /notice %}}

**B. Цифровые часы.** `QLabel` + `QTimer`: раз в секунду показывать `QTime::currentTime().toString("hh:mm:ss")`. Что, если интервал 1000 мс, а секунда началась 900 мс назад? Как не терять секунды?

{{% notice style="tip" title="Разбор B" expanded="false" %}}
Таймер в 1000 мс дрейфует относительно границ секунд, и при фазе 900 мс часы «перепрыгивают» через секунду. Лекарство: таймер чаще (например, 200 мс) и обновление надписи только когда строка времени изменилась — обновлений по-прежнему одно в секунду, но ни одна секунда не пропадает.
{{% /notice %}}

**C. Перетаскивание.** В `Canvas` добавьте перетаскивание точек: нажали рядом с точкой — она «схвачена», `mouseMoveEvent` двигает её, отпускание освобождает. Нужен ли `setMouseTracking(true)`?

{{% notice style="tip" title="Разбор C" expanded="false" %}}
Не нужен: пока кнопка зажата, `mouseMoveEvent` приходит и без tracking. Tracking включают для движения без нажатых кнопок (подсветка при наведении). В `mousePressEvent` ищем ближайшую точку в радиусе ~8 px и запоминаем индекс; в `mouseMoveEvent` переставляем её и зовём `update()`; в `mouseReleaseEvent` сбрасываем индекс.
{{% /notice %}}

## Домашнее задание: приложение с событиями (сдача через Git)

- **На выбор:** «Пинг-понг» — ракетка клавишами или мышью, мяч по таймеру, счёт и рестарт; или «Рисовалка» — кисть, цвет, ластик, очистка, сохранение в PNG через `QImage::save`.
- **Обязательно:** не меньше трёх типов событий (мышь, клавиатура, таймер); рисование на `QPainter`; собственный виджет с собственным сигналом, подключённым к чему-то снаружи; интерфейс на layout-ах.
- **Архитектура:** модель без Qt и консольный тест модели; вид — тонкий перевод. Разделение — половина оценки, как в ДЗ занятия 8.
- **★** Сохранение и загрузка состояния: `QFile` + `QJsonDocument` — после перезапуска игра или рисунок продолжаются.
- **★★** Физика по реальному времени: `QElapsedTimer`, движение на $v \cdot dt$ — одинаковая скорость при любом интервале таймера (замер из раздела про таймеры — ваш аргумент).

Критерии: история коммитов по шагам; `CMakeLists.txt`, собирающийся одной командой; модель отделена и покрыта тестом; слоты короткие, рисование только в `paintEvent`; скриншот — в README. Дедлайн — две недели; защищаете код, который можете объяснить построчно.

## Что дальше

Занятие 12 — **криптография**: схемы с закрытым ключом и одноразовый блокнот, блочные шифры, схемы с открытым ключом, RSA и протокол на его основе. Там стреляют все кирпичи занятий 7, 9 и 10: `powmod`, расширенный Евклид, тест Миллера–Рабина.
