# PRODUCTION PACKAGE
## Документальный инженерный фильм: «Строительство водопровода»
### Заказчик: ООО «ЭКСТРА-ЭЛИТ»

---

> **Формат:** документальный инженерный фильм · **Хронометраж:** 2:30–4:00
> **Референс-качество:** Netflix Documentary · Vinci / Bechtel / Strabag / Газпром / Росатом corporate film
> **Технические стандарты:** 8K · HDR10 · Cinematic · Anamorphic · Natural Lighting · Drone Cinematography
> **Жанр визуала:** дорогой инженерный документальный фильм. Без мультяшности. Максимальный фотореализм.

---

## 0. КОНЦЕПЦИЯ ФИЛЬМА

Фильм показывает **полный технологический цикл строительства линейного объекта — наружного водопровода** — от геодезической разбивки трассы до сдачи объекта в эксплуатацию. Зритель проходит весь путь строительства так, как это происходит в реальности: строго по СП 399.1325800, СП 129.13330 (Наружные сети водоснабжения) и с соблюдением техники безопасности (СНиП 12-03/12-04).

**Драматургия** построена как «путь трубы в землю»: от чистого листа (нетронутый грунт) → к работающей инженерной артерии города. Каждая сцена — самостоятельный технологический этап, но общая монтажная линия непрерывна.

**Визуальный герой** — бригада ООО «ЭКСТРА-ЭЛИТ»: рабочие в единой брендированной спецодежде, современная техника, идеально организованная и чистая площадка.

---

## 1. ЕДИНЫЙ ВИЗУАЛЬНЫЙ СТИЛЬ (Style Bible)

| Параметр | Значение |
|---|---|
| **Цветовая палитра** | Тёплый графит + сталь + фирменный акцент (глубокий синий / оранжевый бренда ЭКСТРА-ЭЛИТ), охра грунта, светлый бетон |
| **Color grading** | Кинематографический teal-and-orange с приглушённой насыщенностью, «инженерный» контраст, HDR-highlights на металле |
| **Оптика** | Anamorphic 2.39:1, овальное боке, горизонтальные блики, лёгкая дисторсия по краям |
| **Освещение** | Только natural / motivated light: рассвет, «золотой час», мягкий облачный диффуз, вечерние рабочие прожекторы |
| **Движение камеры** | Плавные gimbal-проезды, drone FPV и cinematic-облёты, slider, редкие статичные «инженерные» кадры на штативе |
| **Фактура** | Реальная пыль, пар от сварки, капли воды, блеск стали, следы протектора — фотореализм, никакой пластиковости |
| **Спецодежда** | Единая брендированная униформа ООО «ЭКСТРА-ЭЛИТ»: каски, сигнальные жилеты класса 3, логотип на спине и груди |
| **Титры** | Минималистичный sans-serif, тонкие линии, инженерные подписи этапов и параметров |

**Общий негативный промт (применять ко всем сценам):**
```
cartoon, 3d render, cgi, illustration, anime, video game, plastic look, oversaturated,
low resolution, blurry, distorted faces, extra fingers, deformed hands, warped machinery,
floating objects, unrealistic physics, fake dust, toy vehicles, messy site, workers without
PPE, workers without helmets, no safety vests, unsafe trench, collapsed trench, exposed rebar
hazards, watermark, text artifacts, logo distortion, jpeg artifacts, motion blur smear,
flickering, uncanny faces, mannequin skin, over-smooth skin, HDR halo, oversharpened
```

**Единые параметры генерации Veo 3 (базовый пресет):**
```
model: veo-3
resolution: 8K (mastered), delivery 4K HDR
aspect_ratio: 2.39:1 (anamorphic) / fallback 16:9
frame_rate: 24 fps
duration: 8 s per shot
hdr: true (HDR10 / PQ)
motion: cinematic
camera_stability: high (gimbal / drone)
lens: anamorphic, shallow depth of field
lighting: natural, motivated
audio: native ambient (Veo 3 sound generation ON)
style_strength: photoreal / documentary
seed: fixed per scene (для консистентности бригады и техники)
```

---

## 2. МОНТАЖНАЯ СТРУКТУРА (Shot List)

| # | Сцена | Этап технологии | Хроно |
|---|---|---|---|
| 01 | Пролог. Рассвет над трассой | Открытие фильма | 0:00–0:15 |
| 02 | Геодезия и разбивка трассы | Подготовительные работы | 0:15–0:35 |
| 03 | Подготовка площадки и ограждение | Организация стройплощадки | 0:35–0:50 |
| 04 | Разработка траншеи экскаватором | Земляные работы | 0:50–1:10 |
| 05 | Крепление стенок и водопонижение | Безопасность траншеи | 1:10–1:25 |
| 06 | Устройство песчаного основания | Подготовка ложа | 1:25–1:40 |
| 07 | Укладка трубопровода | Монтаж труб | 1:40–2:00 |
| 08 | Стыковая сварка ПЭ / монтаж соединений | Соединение труб | 2:00–2:20 |
| 09 | Монтаж колодцев и запорной арматуры | Узлы сети | 2:20–2:35 |
| 10 | Гидравлические испытания | Контроль качества | 2:35–2:50 |
| 11 | Обратная засыпка и уплотнение | Земляные работы | 2:50–3:05 |
| 12 | Промывка, дезинфекция, восстановление благоустройства | Финиш | 3:05–3:25 |
| 13 | Финал. Облёт и сдача объекта | Кульминация | 3:25–4:00 |

---
---

# СЦЕНАРНЫЕ КАРТЫ СЦЕН

---

## СЦЕНА 01 — ПРОЛОГ. РАССВЕТ НАД ТРАССОЙ

**Описание сцены.** Первые лучи солнца над будущей трассой водопровода. Тихое поле / городская окраина, размеченная колышками и сигнальной лентой линия будущей траншеи уходит к горизонту. Утренний туман, роса. На дальнем плане — техника ЭКСТРА-ЭЛИТ, готовая к работе. Атмосфера «начала большого дела».

**Работа камеры.** Дрон стартует низко от земли у первого разбивочного колышка и по мере подъёма раскрывает всю линию трассы (reveal shot), плавный набор высоты, лёгкий forward-push. Anamorphic, солнце в контровом свете, блик по линзе.

**Движение людей.** Минимально: два инженера в брендированной спецодежде стоят у теодолита, силуэты на фоне рассвета, спокойные жесты, разговор.

**Движение техники.** Статично на дальнем плане — колонна техники (экскаватор, самосвал, автокран) с включёнными ходовыми огнями; лёгкий пар выхлопа на холодном воздухе.

**Освещение.** Золотой час, низкое солнце, контровой свет, тёплые лучи сквозь туман, длинные тени.

**Звук.** Утренние птицы, тихий ветер, далёкий низкочастотный гул прогревающегося двигателя, нарастающий кинематографический дрон-эмбиент.

**Атмосфера.** Торжественная, чистая, «инаугурационная». Спокойствие перед началом работы.

**Промт Veo 3:**
```
Cinematic documentary aerial shot at golden hour sunrise over a marked-out utility
construction route on a city outskirt. Thin morning mist and dew on the ground.
A line of survey stakes and orange marking tape stretches to the horizon defining the
future water pipeline trench. Two engineers in matching branded hi-vis workwear and white
hard hats stand beside a theodolite in silhouette. In the far background a neat column of
modern construction machinery (excavator, dump truck, mobile crane) with running lights on,
faint exhaust vapor in cold air. Drone starts low near a survey stake and rises to reveal
the entire route. Anamorphic 2.39:1, warm backlight, lens flare, volumetric god rays,
photoreal, 8K, HDR, shallow depth of field, natural lighting, Netflix documentary look.
```

**Негативный промт:** `см. общий` + `no harsh midday sun, no crowds, no clutter, no urban traffic, no birds flock artifacts`

**Параметры генерации:** базовый пресет · `duration: 10s` · `time_of_day: sunrise golden hour` · `camera: drone ascending reveal` · `seed: 1001`

---

## СЦЕНА 02 — ГЕОДЕЗИЯ И РАЗБИВКА ТРАССЫ

**Описание сцены.** Геодезист работает с электронным тахеометром на штативе, помощник держит веху-отражатель вдоль оси трассы. Инженер ПТО сверяется с исполнительной схемой на планшете. Забиваются разбивочные колышки, натягивается шнур оси трубопровода. Точность, инженерная концентрация.

**Работа камеры.** Slider-проезд мимо тахеометра с фокусом с прибора на лицо геодезиста (rack focus). Затем кадр через оптику прибора (POV сетка-визир). Крупный план рук на планшете с чертежом.

**Движение людей.** Геодезист наводит прибор, помощник переставляет веху и поднимает руку сигналом, инженер отмечает точку и забивает колышок киянкой.

**Движение техники.** Отсутствует — этап ручной точной работы. На заднем плане статично ждёт техника.

**Освещение.** Мягкое утреннее, солнце сбоку, чёткие блики на металле прибора, естественные тени.

**Звук.** Электронный «бип» тахеометра, стук киянки по колышку, шелест разворачиваемого чертежа, короткие рабочие реплики, лёгкий ветер.

**Атмосфера.** Точная, интеллектуальная, «инженерная хирургия местности».

**Промт Veo 3:**
```
Cinematic documentary close-up sequence of professional land surveying for a water pipeline.
A surveyor in branded ORANGE-and-navy hi-vis uniform and hard hat operates a modern electronic
total station on a tripod. An assistant holds a prism survey pole along the route axis. A site
engineer checks a tablet with technical drawings. Workers hammer wooden survey stakes and pull
a taut string line marking the pipe axis. Slider dolly move past the total station with rack
focus from the instrument to the surveyor's concentrated face. Anamorphic lens, morning side
light, metallic reflections, shallow depth of field, photoreal skin texture, 8K HDR,
natural lighting, high-end engineering documentary, clean organized site.
```

**Негативный промт:** `см. общий` + `no messy tools on ground, no wrong instrument, no toy tripod, no CGI overlays`

**Параметры генерации:** базовый пресет · `camera: slider dolly + rack focus` · `lens: 50mm anamorphic` · `seed: 1002`

---

## СЦЕНА 03 — ПОДГОТОВКА ПЛОЩАДКИ И ОГРАЖДЕНИЕ

**Описание сцены.** Организация строительной площадки по всем правилам: устанавливается сигнальное ограждение, информационный щит объекта с логотипом ООО «ЭКСТРА-ЭЛИТ», дорожные знаки, направляющие конусы. Проводится вводный инструктаж по ТБ — бригадир перед строем рабочих. Идеальный порядок.

**Работа камеры.** Плавный gimbal-облёт вокруг бригадира, проводящего инструктаж (360° arc). Затем проезд вдоль сигнального ограждения к информационному щиту с наездом на логотип.

**Движение людей.** Бригада стоит полукругом, слушает инструктаж, кивает; двое рабочих устанавливают секции ограждения и конусы; расписываются в журнале инструктажа.

**Движение техники.** Медленно въезжает и паркуется бытовка/вагончик на прицепе, аккуратно маневрирует малый погрузчик.

**Освещение.** Ровный дневной свет, лёгкая облачность-диффузор, мягкие тени, чистые цвета сигнальных жилетов.

**Звук.** Голос бригадира (неразборчиво, деловой тон), стук устанавливаемых секций ограждения, реверсивный «бип» погрузчика, городской фон.

**Атмосфера.** Дисциплина, порядок, культура безопасности, корпоративный профессионализм.

**Промт Veo 3:**
```
Cinematic documentary shot of a professional construction site setup. Workers in identical
branded hi-vis uniforms and hard hats install safety barriers, traffic cones and road signs
around the work zone. A large project information board with the company logo stands at the
entrance. A foreman gives a safety briefing to a semicircle of attentive workers; a worker
signs the safety log. A small loader maneuvers precisely; a site cabin trailer is being parked.
Smooth gimbal 360-degree arc around the foreman, then a dolly move along the barrier line
pushing in on the info board. Overcast soft daylight, clean organized site, photoreal,
anamorphic, 8K HDR, natural lighting, corporate engineering documentary, perfect order,
strict safety compliance.
```

**Негативный промт:** `см. общий` + `no chaos, no litter, no missing PPE, no unsafe behavior, no distorted logo text`

**Параметры генерации:** базовый пресет · `camera: gimbal 360 arc + push-in` · `seed: 1003`

---

## СЦЕНА 04 — РАЗРАБОТКА ТРАНШЕИ ЭКСКАВАТОРОМ

**Описание сцены.** Ключевой земляной этап. Современный гусеничный экскаватор точно и мощно разрабатывает траншею по размеченной оси. Ковш снимает грунт слоями, отсыпает в отвал / грузит в самосвал. Геодезист контролирует глубину и уклон рейкой. Стенки траншеи ровные, дно выведено под проектную отметку.

**Работа камеры.** Динамичный низкий кадр от дна траншеи вверх на ковш (worm's eye). Затем дрон-облёт сбоку, следующий за движением стрелы. Замедленная съёмка ссыпающегося грунта. Крупный план кабины и оператора.

**Движение людей.** Оператор экскаватора работает рычагами; геодезист с рейкой в стороне (вне опасной зоны) показывает отметку; сигнальщик регулирует подъезд самосвала.

**Движение техники.** Экскаватор — плавные точные движения стрелы и ковша; самосвал подаётся задним ходом под погрузку; отваливается земля в кузов.

**Освещение.** Дневное солнце, пыль в контровом свете, блеск гидравлики и мокрого грунта, объёмные пылевые лучи.

**Звук.** Мощный ровный гул дизеля, гидравлика, шорох и глухие удары ссыпающегося грунта в кузов, реверсивный сигнал самосвала.

**Атмосфера.** Мощь, точность, контролируемая сила современной техники.

**Промт Veo 3:**
```
Cinematic documentary shot of a modern tracked hydraulic excavator digging a deep utility
trench along a marked axis for a water pipeline. The bucket removes soil in clean layers and
loads it into a dump truck. Trench walls are straight, the bottom graded to design level. A
surveyor with a leveling staff checks depth from a safe distance; a signalman guides the dump
truck reversing in. Low worm's-eye angle from the trench bottom looking up at the powerful
bucket, then a side drone move tracking the boom, slow-motion falling soil. Workers in branded
hi-vis uniforms and hard hats. Backlit dust, volumetric light rays, glistening hydraulics and
wet soil, photoreal, anamorphic, 8K HDR, natural daylight, high-end engineering documentary,
clean controlled site, strict safety zones.
```

**Негативный промт:** `см. общий` + `no people inside bucket path, no collapsing trench, no cartoon dust, no floating soil, no unsafe proximity to machine`

**Параметры генерации:** базовый пресет · `camera: worm's eye + drone side track + slow-mo insert` · `motion: dynamic` · `seed: 1004`

---

## СЦЕНА 05 — КРЕПЛЕНИЕ СТЕНОК ТРАНШЕИ И ВОДОПОНИЖЕНИЕ

**Описание сцены.** Обеспечение безопасности глубокой траншеи: монтаж инвентарных металлических щитов крепления / шпунтового ограждения враспор. Работает система водопонижения — иглофильтры / насос откачивает грунтовые воды, вода уходит по шлангу в отстойник. Рабочие спускаются в закреплённую траншею по инвентарной лестнице.

**Работа камеры.** Медленный вертикальный tilt сверху вниз вдоль закреплённой стенки траншеи, показывая распорки. Крупный план работающего насоса и струи откачиваемой воды. Кадр из траншеи вверх на инженера у кромки.

**Движение людей.** Рабочие устанавливают распорные щиты, проверяют надёжность; один спускается по лестнице; инженер контролирует уровень воды.

**Движение техники.** Мини-экскаватор подаёт секции крепления; ритмично пульсирует мотопомпа.

**Освещение.** Дневное, влажный блеск мокрых стенок траншеи, отражения в откачиваемой воде, прохладная тень внутри траншеи против тёплого верха.

**Звук.** Ровный такт мотопомпы, журчание откачиваемой воды, металлический лязг устанавливаемых щитов, эхо голосов в траншее.

**Атмосфера.** Инженерная надёжность, забота о безопасности, «невидимая» но важная работа.

**Промт Veo 3:**
```
Cinematic documentary shot of trench safety works for a deep water pipeline excavation.
Workers in branded hi-vis uniforms install steel trench shoring boxes and struts against the
walls. A wellpoint dewatering system and a pump extract groundwater, water flowing through a
hose to a settling tank. A worker climbs down an inventory ladder into the shored trench; an
engineer monitors the water level at the edge. Slow vertical tilt down along the shored wall
revealing the struts, close-up of the working pump and water jet. Wet glistening trench walls,
cool shadow inside vs warm top light, photoreal, anamorphic, 8K HDR, natural lighting,
engineering documentary, strict safety compliance, clean site.
```

**Негативный промт:** `см. общий` + `no unshored deep trench, no worker without harness near edge, no muddy chaos, no flooding`

**Параметры генерации:** базовый пресет · `camera: vertical tilt + macro pump insert` · `seed: 1005`

---

## СЦЕНА 06 — УСТРОЙСТВО ПЕСЧАНОГО ОСНОВАНИЯ

**Описание сцены.** На дно траншеи отсыпается и разравнивается песчаная подготовка (постель) под трубопровод. Рабочие лопатами и виброплитой формируют ровное основание с проектным уклоном, контролируют толщину слоя. Аккуратная, «ювелирная» подготовка ложа трубы.

**Работа камеры.** Низкий трекинг вдоль дна траншеи по свежевыровненному песку. Крупный план виброплиты и разравнивающих рук. Кадр с уровнем/рейкой, проверяющей ровность.

**Движение людей.** Двое рабочих разравнивают песок лопатами и правѝлом, третий ведёт виброплиту, геодезист проверяет отметку.

**Движение техники.** Мини-погрузчик / экскаватор порционно подаёт песок в траншею; вибрирует виброплита.

**Освещение.** Дневное, боковой свет подчёркивает фактуру песка и рельеф основания.

**Звук.** Ритмичный гул виброплиты, шорох песка, скрежет лопат, короткие команды.

**Атмосфера.** Аккуратность, внимание к деталям, подготовка «идеального ложа».

**Промт Veo 3:**
```
Cinematic documentary shot of preparing a sand bedding layer at the bottom of a shored utility
trench for a water pipeline. Workers in branded hi-vis uniforms level sand with shovels and a
screed board, one operates a plate compactor, a surveyor checks the grade with a leveling staff.
A mini loader delivers sand into the trench in portions. Low tracking shot along the trench floor
over the freshly leveled sand, close-up of the vibrating plate compactor and leveling hands.
Side light emphasizing sand texture, photoreal, anamorphic, 8K HDR, natural daylight,
engineering documentary, precise clean work, strict safety.
```

**Негативный промт:** `см. общий` + `no uneven mud, no debris in trench, no missing PPE`

**Параметры генерации:** базовый пресет · `camera: low tracking + macro insert` · `seed: 1006`

---

## СЦЕНА 07 — УКЛАДКА ТРУБОПРОВОДА

**Описание сцены.** Кульминация монтажа. Автокран / экскаватор-трубоукладчик мягкими стропами опускает плеть полиэтиленовой (ПЭ100) или чугунной трубы большого диаметра в подготовленную траншею. Рабочие в траншее принимают и центрируют трубу, укладывают на песчаную постель, стыкуют. Синхронная, отточенная командная работа.

**Работа камеры.** Эпичный drone-кадр сверху: труба «плывёт» по воздуху вниз в траншею. Затем gimbal внутри траншеи, следующий за опусканием трубы к рукам рабочих. Крупный план стыковки раструба.

**Движение людей.** Стропальщик подаёт сигналы крановщику; двое рабочих направляют и центрируют трубу руками; укладывают в проектное положение.

**Движение техники.** Кран плавно опускает трубу на текстильных стропах; лёгкое покачивание плети; экскаватор придерживает второй конец.

**Освещение.** Золотой час, тёплый свет по глянцу трубы, длинные тени, блик по стропам.

**Звук.** Ровный гул крана, натяжение строп, сигналы стропальщика свистком, глухой контакт трубы с песком, командные реплики.

**Атмосфера.** Слаженность, масштаб, «рождение артерии».

**Промт Veo 3:**
```
Cinematic documentary hero shot of lowering a large-diameter pipe (high-density polyethylene /
ductile iron) into a prepared shored trench for a water main. A mobile crane on soft textile
slings gently lowers the pipe string as workers in branded hi-vis uniforms in the trench guide
and center it onto the sand bedding and align the joint. A rigger gives hand signals to the
crane operator. Epic top-down drone shot of the pipe floating down into the trench, then a gimbal
move inside the trench following the pipe to the workers' hands, close-up of the socket joint.
Golden hour warm light on the glossy pipe, long shadows, photoreal, anamorphic, 8K HDR, natural
lighting, high-end engineering documentary, synchronized teamwork, strict rigging safety.
```

**Негативный промт:** `см. общий` + `no worker under suspended load, no snapped sling, no swinging pipe hitting people, no CGI pipe`

**Параметры генерации:** базовый пресет · `camera: top-down drone + in-trench gimbal follow` · `motion: cinematic slow` · `seed: 1007`

---

## СЦЕНА 08 — СТЫКОВАЯ СВАРКА ПЭ / МОНТАЖ СОЕДИНЕНИЙ

**Описание сцены.** Соединение труб. Для ПЭ — стыковая сварка нагревательным элементом (butt fusion) сварочной машиной: торцевание, нагрев, осадка, формирование грата-валика. Оператор задаёт параметры на пульте машины. Крупные детали процесса. (Альтернатива — раструбное соединение чугуна с резиновым уплотнением.) Технологическая точность.

**Работа камеры.** Макро-крупные планы: цифровой пульт сварочной машины, зеркало нагревателя, стык труб под давлением, формирующийся сварной валик. Медленный slider вдоль сварочного аппарата.

**Движение людей.** Сварщик-оператор устанавливает трубы в центратор, задаёт программу, контролирует процесс; помощник фиксирует протокол сварки (паспорт стыка).

**Движение техники.** Работает гидравлическая сварочная машина ПЭ; торцеватель снимает стружку; нагревательное зеркало.

**Освещение.** Смешанное: дневной свет + технологическое свечение нагревательного элемента, тёплые рефлексы на трубе, лёгкий пар/дымка от нагрева.

**Звук.** Гул гидравлики центратора, жужжание торцевателя, тихое шипение нагрева, «бип» подтверждения программы на пульте.

**Атмосфера.** High-tech инженерия, чистота технологического процесса, контроль качества.

**Промт Veo 3:**
```
Cinematic documentary macro sequence of HDPE pipe butt-fusion welding for a water pipeline.
A welding technician in branded hi-vis uniform clamps two pipe ends in a hydraulic fusion
machine, faces the ends with a planer, applies the heating plate, and forms a fusion bead
under pressure; he sets parameters on the machine's digital control panel while an assistant
logs the joint protocol. Extreme close-ups of the control panel, the heating mirror, the pipe
joint under pressure, the forming weld bead. Slow slider along the welding machine. Mixed
lighting: daylight plus warm glow of the heating element, faint vapor, reflections on the pipe.
Photoreal, anamorphic, 8K HDR, natural lighting, high-tech engineering documentary, precise
clean process.
```

**Негативный промт:** `см. общий` + `no open flame, no sparks like arc welding, no burnt pipe, no smoke haze overload, no distorted control panel text`

**Параметры генерации:** базовый пресет · `camera: macro + slow slider` · `lens: 100mm macro anamorphic` · `seed: 1008`

---

## СЦЕНА 09 — МОНТАЖ КОЛОДЦЕВ И ЗАПОРНОЙ АРМАТУРЫ

**Описание сцены.** Устройство водопроводного колодца: кран устанавливает сборные железобетонные кольца колодца на основание, монтируется чугунная запорная арматура — задвижки, фланцевые соединения, пожарный гидрант. Рабочие затягивают фланцы динамометрическим ключом. Узел сети собран аккуратно и герметично.

**Работа камеры.** Кран-кадр опускания ЖБ-кольца сверху вниз в котлован. Крупный план монтажа фланца и затяжки болтов ключом. Средний план собранного узла с задвижкой.

**Движение людей.** Стропальщик направляет ЖБ-кольцо; двое рабочих центрируют и стыкуют кольца; монтажник затягивает фланцевые болты крест-накрест.

**Движение техники.** Автокран опускает кольца и арматуру; лёгкое вращение груза на стропах при наводке.

**Освещение.** Дневное, чёткие блики на чугунной арматуре и болтах, тень внутри колодца.

**Звук.** Гул крана, металлический контакт колец, храповик/трещотка ключа, реплики стропальщика.

**Атмосфера.** Основательность, точность сборки, «сердце сети».

**Промт Veo 3:**
```
Cinematic documentary shot of installing a water utility manhole and valve assembly. A mobile
crane lowers precast reinforced-concrete manhole rings onto a base while workers in branded
hi-vis uniforms center and join them; technicians install cast-iron gate valves, flange
connections and a fire hydrant, tightening flange bolts crosswise with a torque wrench. Crane
shot lowering the concrete ring down into the pit, close-up of the flange assembly and bolt
tightening, mid shot of the finished valve node. Daylight, crisp reflections on cast-iron
fittings and bolts, shadow inside the manhole. Photoreal, anamorphic, 8K HDR, natural lighting,
engineering documentary, precise clean assembly, strict rigging safety.
```

**Негативный промт:** `см. общий` + `no worker hands between rings, no dropped ring, no rusty broken fittings, no water leak`

**Параметры генерации:** базовый пресет · `camera: crane down + macro bolt insert` · `seed: 1009`

---

## СЦЕНА 10 — ГИДРАВЛИЧЕСКИЕ ИСПЫТАНИЯ

**Описание сцены.** Проверка качества и герметичности. Смонтированный участок трубопровода заполняется водой, опрессовщик создаёт испытательное давление. Инженер контролирует манометр на опрессовочном узле — стрелка держится на заданной отметке. Проверка стыков и колодцев — сухо, утечек нет. Кульминация контроля качества.

**Работа камеры.** Экстремальный макро-крупный план стрелки манометра, замирающей на давлении. Затем проезд вдоль трубы к сосредоточенному лицу инженера, кивающего «есть давление». Кадр проверки сухого стыка рукой.

**Движение людей.** Инженер ОТК следит за манометром с секундомером; рабочий работает ручным/электрическим опрессовщиком; второй обходит и проверяет стыки.

**Движение техники.** Работает опрессовочный насос; лёгкая пульсация шланга под давлением.

**Освещение.** Дневное, точечный блик на стекле манометра, отражение в капле воды, чистые металлические рефлексы.

**Звук.** Мерный такт опрессовочного насоса, тонкое шипение, тишина ожидания, тиканье секундомера, выдох облегчения инженера.

**Атмосфера.** Напряжённое ожидание → уверенность и удовлетворение. Момент истины.

**Промт Veo 3:**
```
Cinematic documentary shot of hydraulic pressure testing of a completed water pipeline section.
The pipe is filled with water and a test pump builds test pressure; a QA engineer in branded
hi-vis uniform watches the pressure gauge with a stopwatch as the needle holds steady at the
target mark; a worker operates the pressure test pump; another walks the line checking that
joints and manholes stay dry. Extreme macro close-up of the gauge needle holding pressure,
then a dolly along the pipe to the engineer's focused face nodding, close-up of a hand checking
a dry joint. Daylight, pinpoint highlight on the gauge glass, water droplet reflection.
Photoreal, anamorphic, 8K HDR, natural lighting, engineering documentary, tense moment of truth,
clean site.
```

**Негативный промт:** `см. общий` + `no bursting pipe, no water spray leak, no cracked gauge, no distorted gauge numbers`

**Параметры генерации:** базовый пресет · `camera: extreme macro gauge + dolly to face` · `seed: 1010`

---

## СЦЕНА 11 — ОБРАТНАЯ ЗАСЫПКА И УПЛОТНЕНИЕ

**Описание сцены.** После успешных испытаний — обратная засыпка траншеи. Сначала защитный слой песка над трубой вручную, затем послойная засыпка грунтом с уплотнением виброкатком / трамбовкой. Демонтируется крепление траншеи по мере засыпки. Труба скрывается в земле — работа уходит «под землю».

**Работа камеры.** Timelapse-подобный ускоренный кадр послойной засыпки. Дрон сверху: траншея-линия постепенно «затягивается» грунтом. Крупный план виброкатка/трамбовки, уплотняющей слой.

**Движение людей.** Рабочие лопатами делают защитную обсыпку трубы, ведут трамбовку; оператор — виброкаток; сигнальщик управляет подачей грунта.

**Движение техники.** Экскаватор порционно засыпает грунт; виброкаток/грунтовая трамбовка уплотняет; самосвал подвозит грунт.

**Освещение.** Дневное, ближе к вечеру, тёплый свет, пыль от уплотнения в контровом свете.

**Звук.** Ритмичные удары трамбовки, ровный гул виброкатка, шорох ссыпающегося грунта, гул экскаватора.

**Атмосфера.** Завершение основного цикла, «труба обрела дом», спокойное удовлетворение.

**Промт Veo 3:**
```
Cinematic documentary shot of backfilling and compacting a water pipeline trench after
successful testing. Workers in branded hi-vis uniforms hand-place a protective sand layer over
the pipe, then an excavator backfills soil in layers while a vibratory roller and a compactor
tamp each layer; the trench shoring is removed as backfilling proceeds. Accelerated time-lapse
feel of layered backfill, top-down drone shot of the trench line gradually closing with soil,
close-up of the vibratory compactor tamping a layer. Late afternoon warm light, backlit
compaction dust, photoreal, anamorphic, 8K HDR, natural lighting, engineering documentary,
clean organized site, strict safety.
```

**Негативный промт:** `см. общий` + `no exposed pipe damage, no rocks dumped directly on pipe, no worker under excavator arm`

**Параметры генерации:** базовый пресет · `camera: drone top-down + compactor macro` · `motion: slight timelapse` · `seed: 1011`

---

## СЦЕНА 12 — ПРОМЫВКА, ДЕЗИНФЕКЦИЯ И ВОССТАНОВЛЕНИЕ БЛАГОУСТРОЙСТВА

**Описание сцены.** Финальные технологические операции: промывка и дезинфекция трубопровода (сброс воды через выпуск), отбор пробы воды в лабораторную колбу. Параллельно — восстановление благоустройства: укладка асфальта / плитки, планировка, посев газона. Место стройки превращается обратно в аккуратную улицу.

**Работа камеры.** Крупный план чистой струи промывочной воды и наполнения пробирки. Плавный проезд по восстановленному асфальту с укладчиком. Match-cut: разрытая траншея → идеально восстановленное покрытие.

**Движение людей.** Лаборант набирает пробу воды в колбу и смотрит на просвет; дорожные рабочие ведут укладку асфальта и катка; рабочий раскатывает рулонный газон.

**Движение техники.** Асфальтоукладчик, дорожный каток, поливомоечная машина; струя промывки из выпуска.

**Освещение.** Чистый дневной / предвечерний свет, свежий асфальт блестит, прозрачность воды в колбе на просвет.

**Звук.** Плеск чистой воды, гул асфальтоукладчика и катка, шипение пара от горячего асфальта, городской фон оживающей улицы.

**Атмосфера.** Возрождение, чистота, «следов стройки не осталось», забота о городе.

**Промт Veo 3:**
```
Cinematic documentary shot of final water pipeline commissioning and site restoration. Workers
flush and disinfect the pipeline, clean water discharging from an outlet; a lab technician in
branded uniform fills a glass sample flask and inspects the clear water against the light. In
parallel, an asphalt paver and road roller restore the road surface, a worker lays rolled lawn
turf. Close-up of the clean water jet and the filling flask, smooth dolly over the freshly
restored asphalt behind the paver, match cut from open trench to perfectly restored surface.
Clean late-afternoon light, glossy fresh asphalt, transparent water in the flask. Photoreal,
anamorphic, 8K HDR, natural lighting, engineering documentary, clean revived street.
```

**Негативный промт:** `см. общий` + `no dirty water, no cracked new asphalt, no leftover debris, no distorted lab equipment`

**Параметры генерации:** базовый пресет · `camera: macro flask + dolly over asphalt + match cut` · `seed: 1012`

---

## СЦЕНА 13 — ФИНАЛ. ОБЛЁТ И СДАЧА ОБЪЕКТА

**Описание сцены.** Кульминация и финал. Широкий эпичный облёт готового участка: восстановленная улица, аккуратные колодцы, зелёный газон — никаких следов раскопок, только совершенство. Бригада ООО «ЭКСТРА-ЭЛИТ» стоит вместе, инженер жмёт руку заказчику, командное фото. Открывается вода — из крана / гидранта идёт чистая струя. Финальный титр с логотипом.

**Работа камеры.** Восходящий дрон-hero-shot от улицы вверх, раскрывающий масштаб выполненной трассы (обратная рифма к прологу). Замедленный кадр рукопожатия и командного плана. Финальный наезд на логотип ЭКСТРА-ЭЛИТ.

**Движение людей.** Бригада собирается вместе, снимает каски в знак завершения, рукопожатие инженера и заказчика, улыбки, командное фото.

**Движение техники.** Чистая техника выстроена в ряд, заглушены двигатели; символическое открытие задвижки / гидранта — чистая струя воды.

**Освещение.** Золотой час, тёплый закатный свет, длинные тени, блик на чистой струе воды, «геройский» контровой свет на бригаде.

**Звук.** Торжественная нарастающая музыкальная тема (оркестр + дрон), шум чистой воды, аплодисменты/поздравления бригады, финальная тишина под логотип.

**Атмосфера.** Триумф, гордость, завершённость, доверие. Кульминационный корпоративный посыл.

**Промт Veo 3:**
```
Cinematic documentary finale of a completed water pipeline project handover. Epic rising drone
hero shot from the restored street upward revealing the full length of the finished route — neat
manholes, green lawn, no trace of excavation, only perfection (visual rhyme to the opening).
The ОOO EXTRA-ELIT crew in matching branded hi-vis uniforms gather together, remove hard hats,
the lead engineer shakes hands with the client, a team photo, smiles. Clean machinery lined up
with engines off. A gate valve / hydrant is symbolically opened and clean water flows. Slow-motion
handshake and team shot, final push-in on the company logo. Golden hour sunset, warm backlight,
long shadows, highlight on the clean water jet, heroic rim light on the crew. Photoreal,
anamorphic, 8K HDR, natural lighting, triumphant high-end corporate engineering documentary.
```

**Негативный промт:** `см. общий` + `no leftover trench, no dirty water, no distorted logo, no fake smiles uncanny faces, no chaotic crowd`

**Параметры генерации:** базовый пресет · `duration: 12s` · `camera: rising drone hero + slow-mo handshake + logo push-in` · `time_of_day: golden hour sunset` · `seed: 1013`

---
---

## 3. ЗВУКОВОЙ ДИЗАЙН И МУЗЫКА

| Слой | Описание |
|---|---|
| **Музыкальная тема** | Кинематографический оркестр + сдержанный электронный пульс. Развитие: тихое интро (пролог) → нарастающий ритм рабочего процесса (сцены 4–9) → напряжение (испытания, сц.10) → триумфальная кульминация (финал). Темп 80–100 BPM. |
| **Ambient / SFX** | Нативный звук Veo 3 в каждой сцене + докладка реальных фактур: дизель техники, гидравлика, вода, металл, ветер. |
| **Голос за кадром (опц.)** | Спокойный уверенный мужской/женский диктор, короткие инженерные тезисы: этап, технология, стандарт качества. |
| **Динамика** | Использовать «паузы тишины» перед кульминацией (момент опрессовки) для драматургии. |

**Пример дикторского текста (VO), тайминг под сцены:**
> «Каждый метр водопровода начинается с точности… (сц.2) Технология, проверенная стандартом… (сц.7–8) Качество, подтверждённое давлением… (сц.10) ООО „ЭКСТРА-ЭЛИТ“ — инженерия, которой доверяют.» (сц.13)

---

## 4. ТЕХНИЧЕСКИЙ МАСТЕРИНГ (Delivery)

| Параметр | Значение |
|---|---|
| Мастер-разрешение | 8K (7680×3200 при 2.39:1) |
| Delivery | 4K UHD HDR10 + 1080p SDR (для соцсетей — 16:9 и 9:16 кропы) |
| Кодек мастер | ProRes 4444 / затем H.265 HDR10 |
| Битность / гамма | 10-bit, PQ (HDR10), Rec.2020 |
| Частота кадров | 24 fps (кино), опц. 60 fps для slow-mo вставок |
| Звук | 5.1 surround + stereo downmix, LUFS -14 (web) / -23 (broadcast) |
| Тайтлы | Нижняя треть: этап + инженерный параметр; финал — логотип ЭКСТРА-ЭЛИТ |

---

## 5. РЕКОМЕНДАЦИИ ПО ГЕНЕРАЦИИ И СБОРКЕ

1. **Консистентность бригады и техники.** Для каждой сцены фиксировать `seed`, а описание спецодежды (цвет, логотип, каски) держать идентичным во всех промтах. Опционально сгенерировать один «референс-кадр бригады» и подавать его как image-reference в поддерживающих режимах.
2. **Правило 8 секунд.** Veo 3 генерирует ~8 сек на клип — разбивать длинные сцены (04, 07, 13) на 2–3 склейки с общим seed и последовательными ракурсами.
3. **Монтаж.** Собирать по shot-list (раздел 2), использовать match-cut между сценой 11 (траншея) и 12 (восстановленный асфальт) как ключевую драматургическую склейку.
4. **Безопасность в кадре — обязательна.** Во всех промтах явно: каски, жилеты класса 3, отсутствие людей под грузом и в зоне ковша, закреплённая траншея. Это часть «дорогого» и достоверного вида.
5. **Grade.** После генерации — единый LUT (teal-orange, инженерный контраст) для сшивки клипов в один визуальный язык.
6. **Апскейл / стабилизация.** При необходимости финальный AI-апскейл до 8K и лёгкая temporal-стабилизация дрон-кадров.

---

*Production package подготовлен для генерации в Google Veo 3.*
*ООО «ЭКСТРА-ЭЛИТ» — строительство наружных инженерных сетей.*
