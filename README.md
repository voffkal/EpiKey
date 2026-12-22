<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-light.png">
    <img src="assets/logo.png" width="140" alt="EpiKey">
  </picture>
</p>

<h1 align="center">EpiKey</h1>

<h3 align="center">Нейросеть исправляет раскладку быстрее, чем вы моргнёте.</h3>

<p align="center">
  Забудьте о переключении раскладки. EpiKey понимает, пишете вы по-русски или по-английски,
  и исправляет слово ещё до того, как вы его заметите.
</p>

<p align="center">
  <a href="../../releases/latest"><b>Скачать для Mac&nbsp;→</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://t.me/EpiKeyMacOS">Telegram</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://t.me/epikeyforusers_bot">Ключ</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://t.me/EpiKeyChat">Чат</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#english">English</a>
</p>

<br>

<p align="center"><img src="assets/stats-ru.svg" width="900" alt="99,8 % слов не в той раскладке исправляются сами · 0 ложных исправлений на 14 800 словах · 0,1 мс на решение · 0 разрешений · 100 % текста и буфера обмена остаются на Mac · установщик меньше 500 КБ"></p>

<br>

## `ghbdtn` → привет

<p align="center"><img src="assets/demo-ru.gif" width="686" alt="Набор без переключения раскладки: «Выложил в Instagram новые Reels» — русские и английские слова исправляются сами"></p>

Вы начали фразу, а на экране абракадабра. Знакомо? С EpiKey этого больше не будет.
Печатайте как привыкли — на русском, на английском, вперемешку. Слово, набранное не в той раскладке,
превращается в правильное прямо на лету. Без выделения и горячих клавиш.

Никаких окон, иконок в Dock и отдельной программы, которую надо держать запущенной. EpiKey живёт там же,
где ваши раскладки, — в меню ввода macOS. Поставили и забыли.

## Нейросеть, которая читает контекст

Внутри — собственная нейронная сеть, обученная на 30 млн слов из книг, сайтов, кода и фильмов.
Она смотрит не на отдельные буквы, а на всю фразу: понимает, что `cpu` — это процессор, а не «сзг»,
что `macOS` пишется латиницей даже посреди русского текста, а «ок» — это «ок».
И всё это — прямо на вашем Mac.

## Знает, когда не вмешиваться

Лучшее исправление — то, которого не было. Если EpiKey не уверен, он не трогает слово.
Термины, имена, бренды, код и команды остаются ровно такими, какими вы их набрали.

- **В терминале** команды и флаги всегда латиницей — `git`, `ls -la`, `make -j`.
- **В коде** `camelCase` и `snake_case` не превращаются в кашу.
- **Ваши слова** — запомните одним жестом, и EpiKey больше их не тронет.
- **Ваши программы** — выключите исправление там, где оно не нужно, прямо из меню.

## Вся клавиатура — под рукой

| | |
|---|---|
| **Правый ⌘** | Переключить EN / RU. Одним касанием. |
| **Правый ⌥** | Перевернуть последнее слово в другую раскладку — и обратно. |
| **Левый + правый ⌥** | Запомнить слово, чтобы его больше не исправляли. |
| **Подсказка у курсора** | Метка EN или RU прямо у курсора — не нужно искать флажок в строке меню. |

## Нейросеть, которой не нужна видеокарта

Обычная ИИ-модель занимает гигабайты памяти и нагружает видеокарту. Нейросеть EpiKey атомарная:
26 тысяч параметров вместо миллиардов, и она умеет одно — угадывать раскладку слова. Поэтому ей хватает
меньше 0,2 МБ и процессора, а Mac продолжает работать так, будто её нет.

EpiKey написан на Swift и работает с macOS напрямую, без посредников и перехвата клавиатуры. Поэтому переписывать его на Rust ради скорости не понадобилось. Замеры на рабочем Mac:

| | |
|---|---|
| **19 МБ** памяти | меньше одной вкладки браузера |
| **0** видеокарты | только процессор, и то на доли миллисекунды |
| **0 %** процессора в простое | батарея его не замечает |
| **0,09 мс** на нажатие | в 90 раз быстрее одного кадра на экране 120 Гц |
| **35 мс** на запуск нейросети | готова раньше, чем вы начнёте печатать |
| **< 1 МБ** на диске | вместе с нейросетью |
| **1 КБ** в сеть раз в три дня | только проверка ключа, ни буквы текста |

## Приватность. Без компромиссов.

Метод ввода видит то, что вы печатаете, поэтому EpiKey построен так, чтобы ему можно было доверять.
Пароли он не видит вовсе: в поле пароля macOS включает защищённый ввод, и EpiKey пропускает клавиши, не читая их.

- **Ваш текст и буфер обмена не уходят никуда.** EpiKey не читает буфер обмена вообще, а набранный текст
  разбирает только на Mac. Нейросеть работает без интернета. В сеть ходит только проверка ключа доступа:
  раз в несколько дней EpiKey отправляет строку ключа, ID Mac, ID версии нейросети и случайный ключ этой
  установки, больше ничего. Запрос идёт через сеть Tailscale: она видит IP-адрес и время запроса, сервер EpiKey
  IP не записывает. Нет интернета — нейросеть работает до 7 дней с последней проверки.
- **Бот выдачи ключей** в Telegram хранит номер ключа, ваш ID Telegram, ID Mac и даты ключа — без имени и
  переписки. Ник (без ника — ID Telegram) записан в самом ключе: его показывает меню EpiKey. Записи удаляются сами
  через 30 дней после срока ключа, а командой /forget — сразу, если ключ уже истёк. Отозванный ключ хранится, пока
  отзыв не снят.
- **Без разрешений.** Ни «Универсального доступа», ни «Мониторинга ввода». EpiKey — настоящий метод ввода macOS,
  такой же, как встроенные раскладки.
- **Без следов.** Набранный текст не уходит с Mac и не записывается. В терминале EpiKey читает историю команд
  zsh (`~/.zsh_history`), чтобы не исправлять ваши команды: берёт из неё только названия вроде `git push` и никуда
  их не отправляет.
- **Проверен Apple.** Подписан и нотаризован: macOS сама убеждается, что программу никто не подменил.

## Установка за минуту

1. Скачайте **EpiKey** со страницы [Releases](../../releases/latest) и откройте установщик.
2. **Системные настройки → Клавиатура → Источники ввода → «+»** → выберите **EpiKey**.

   <p align="center"><img src="assets/install-input-source.png" width="560" alt="Источники ввода: «+» → Русский → EpiKey → Добавить"></p>

3. Получите бесплатный ключ — [как](#бесплатно-по-ключу). Печатайте.

> [!WARNING]
> Если EpiKey не появился в списке — выйдите из учётной записи и войдите снова. Нужен Mac на Apple Silicon.

## Бесплатно. По ключу.

**EpiKey бесплатен.** Нейросеть включается персональным ключом. Пока EpiKey в раннем доступе, ключ тоже
бесплатный: он действует 7 дней, потом вы получаете новый. Об изменениях условий расскажем в Telegram.

1. В меню ввода EpiKey выберите **«Получить ключ в Telegram…»** — откроется бот [@epikeyforusers_bot](https://t.me/epikeyforusers_bot).
2. Нажмите **«Старт»** — ключ придёт сразу.
3. **«Ввести ключ…»** → вставьте строку → сохраните.

Ключ привязан к вашему Mac и на другом не работает. Позже появится недорогой ключ на версию нейросети: купили
один раз — и эта версия ваша без продлений. Без ключа EpiKey по-прежнему переключает раскладку и переворачивает
слово по правому ⌥. Условия — в [LICENSE.txt](LICENSE.txt).

<br>

---

<a id="english"></a>

<h2 align="center">A neural network that fixes your layout faster than you can blink.</h2>

<p align="center">
  Stop switching keyboard layouts. EpiKey knows which language you are typing in<br>
  and fixes the word before you even notice. English and Russian, on your Mac.
</p>

<p align="center"><img src="assets/stats-en.svg" width="900" alt="99.8% of wrong-layout words fixed · 0 false corrections in 14,800 words · 0.1 ms per decision · 0 permissions · 100% of your text and clipboard stay on your Mac · installer under 500 KB"></p>

- **Fixes as you type.** `ghbdtn` becomes «привет», `Ерфтлы` becomes “Thanks”. No selecting, no hotkeys.
- **A neural network that reads context.** Trained on millions of phrases, running entirely on your Mac.
- **Knows when to stay out.** Terms, names, code and terminal commands stay exactly as typed.
- **Right ⌘** switches EN / RU. **Right ⌥** flips the last word. A hint at the caret shows the language.
- **No windows, no Dock icon, no extra app.** EpiKey lives in the macOS input menu, next to your layouts.
- **No GPU, no gigabytes.** An atomic neural network: 26 thousand parameters instead of billions, trained on
  30 million words, under 0.2 MB. Written in Swift, talking to macOS directly. 19 MB of memory, 0% CPU when idle, 0.09 ms per keystroke.
- **Private by design.** Your typing and clipboard never leave the Mac (EpiKey never reads the clipboard): the neural
  network works offline. Every few days EpiKey checks its access key, sending the key, the Mac ID, the model version ID
  and a random install key over the Tailscale network, which sees the IP address and time of the request. Offline, the
  neural network keeps working for up to 7 days after the last check. In the terminal EpiKey reads your zsh history
  (`~/.zsh_history`) to leave commands like `git push` alone; it keeps only the command names and never sends them.
  The key bot in Telegram stores the key number, your Telegram ID, the Mac ID and the key dates — no name, no chat
  history; your username (or Telegram ID) is written into the key itself and shown in the EpiKey menu. Records are
  deleted 30 days after the key expires, or at once with /forget once the key has expired.
  Passwords are never seen. No Accessibility or Input Monitoring permissions — a genuine macOS input method.
  Signed and notarized by Apple.

**Free in early access.** The neural network is unlocked with a personal key bound to your Mac: choose
“Получить ключ в Telegram…” (Get a key in Telegram) in the EpiKey input menu and press Start in the bot
[@epikeyforusers_bot](https://t.me/epikeyforusers_bot); the key comes back at once. A free key lasts 7 days, then you get a new one. An inexpensive key for a model version, with no renewals, is coming later.
[Download for Mac →](../../releases/latest)

<p align="center"><sub>© 2026 Vladimir Kim</sub></p>
