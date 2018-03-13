# Шаг 1. Базово необходимые макросы, скрипты, листы персонажей.

## Служебные "персонажи"
Для облегчения доступа к вспомогательным утилитарным макросом используются "служебные" персонажи без заполненных данных, которым в разделе **Abilities** создаются различные макросы, для доступа к которым потом используется один макрос ​​​​​​​​​

### PCUtils

Для игроков таковым "служебным" персонажем служит PCUtils, а доступ к его "abilities" игроки получают используя макрос 🛠️Player Tools - PC Utilities

[PCUtils  в Adventurers League Character Vault - Shaped](https://app.roll20.net/campaigns/journal/2818699/character/-L-N09rkZyBwx3cbcfhS)

![pcu](https://raw.githubusercontent.com/palikhov/palant_roll20_setup/master/img-pcutils-abilities-01.png)

### GMUtils
Для мастера таковым "служебным" персонажем служит GMUtils, а доступ к его "abilities" он получает используя макрос 🛠️- GM Utilities 

[DM Utils  в Adventurers League Character Vault - Shaped](https://app.roll20.net/campaigns/journal/2818699/character/-L-td7tzyMO7rep7rQGJ)


### FTUtils

Дополнительный служебный персонаж, содержащий в себе информацию о классах и фитах

[FTUtils в Adventurers League Character Vault - Shaped](https://app.roll20.net/campaigns/journal/2818699/character/-L11qJaMoQRQWcLXVF4b)

## Базовые API scripts

При настройке кампании (минимально) добавляются следующие скрипты.

* Shaped Script ([подробнее](https://github.com/palikhov/palant_roll20_setup/wiki/02.-API-Scripts#shaped-script) )
* Shaped Script Data
* Group Initiative ([подробнее](https://github.com/palikhov/palant_roll20_setup/wiki/02.-API-Scripts#groupinitiative) )
* Group Check ([подробнее](https://github.com/palikhov/palant_roll20_setup/wiki/02.-API-Scripts#groupcheck) )
* TokenMod ([подробнее](https://github.com/palikhov/palant_roll20_setup/wiki/02.-API-Scripts#tokenmod) )
* TokenNameNumber ([подробнее](https://github.com/palikhov/palant_roll20_setup/wiki/02.-API-Scripts#tokennamenumber) )
* TokenStatus ([подробнее](https://github.com/palikhov/palant_roll20_setup/wiki/02.-API-Scripts#tokenstatus) )
* Easy Experience ([подробнее](https://github.com/palikhov/palant_roll20_setup/wiki/02.-API-Scripts#easyexperience) )
* Welcome Package ([подробнее](https://github.com/palikhov/palant_roll20_setup/wiki/02.-API-Scripts#welcome-package) )
* It's a Trap! ([подробнее](https://github.com/palikhov/palant_roll20_setup/wiki/02.-API-Scripts#its-a-trap) )
* It's a Trap! - D&D 5e generic 

![shaped-scripts](https://raw.githubusercontent.com/palikhov/palant_roll20_setup/master/img-shaped-config-scripts-01.png)

## Первоначальные настройки

После добавления необходимых скриптов производим их настройку под необходимую нам систему показателей, макросов и т.п.

### Настройки игры

Устанавливаем общие настройки кампании

![game-settings](https://raw.githubusercontent.com/palikhov/palant_roll20_setup/master/img-game-settings-01.png)

и указываем обязательно группу 
![group-al](https://raw.githubusercontent.com/palikhov/palant_roll20_setup/master/img-organised-play-group-01.png)

### token bar and display settings

Назначаем исходя из принятой логики цвета барам токенов 

![token-bars-colors](https://raw.githubusercontent.com/palikhov/palant_roll20_setup/master/img-game-settings-token-bar-01.png)

### shaped

Для самого листа вызвав меню !shaped задаются следующие параметры

Настройки зрения

![Shaped-config-01](https://raw.githubusercontent.com/palikhov/palant_roll20_setup/master/img-shaped-config-01.png)

Настройки токен баров

![Shaped-config-02](https://raw.githubusercontent.com/palikhov/palant_roll20_setup/master/img-shaped-config-02.png)

Настройки новых персонажей

![Shaped-config-03](https://raw.githubusercontent.com/palikhov/palant_roll20_setup/master/img-shaped-config-03.png)

Настройки улучшений листа персонажа

![Shaped-config-04](https://raw.githubusercontent.com/palikhov/palant_roll20_setup/master/img-shaped-config-04.png)


### group-init

Для групповой инициативы используем  заранее подготовленный [макрос](https://github.com/palikhov/palant_roll20_setup/wiki/01.--Макросы#%D0%B1%D1%8B%D1%81%D1%82%D1%80%D0%B0%D1%8F-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-group-init-shaped)


### group-check

Для макроса групповой проверки характеристик (спас-бросков) используем следующие настройки



### easy experience

Для макроса подсчета опыта устанавливаем значения переменных используя комманду ```!xp config```

![easy-xp](https://raw.githubusercontent.com/palikhov/palant_roll20_setup/master/img-easy-expirience-config-01.png)

### Пользовательский скрипт 5etoolsR20 

для пользовательского скрипта 5etoolsR20, который запускается из браузера (для FF используется дополнение Tampermonkey) дополнительно установим следующие настройки, чтобы не было конфликтов

![5etoolsr20](https://raw.githubusercontent.com/palikhov/palant_roll20_setup/master/img-5etools-script-config.png)



# Шаг 2. 

## Базовые дополнительные токены

### Токены динамического освещения и маркеров

![gm-tokens-01](https://raw.githubusercontent.com/palikhov/palant_roll20_setup/master/img-roll20-dm-tokens-01.png)

### Токены заклинаний

![gm-tokens-02]()

### Токены шаблонов

![gm-tokens-03]()

### Токены источников света

## Базовые монстры и заметки

### Листы фамильяров, верховых животных, призванных существ и возможных констрактов.

#### Familiars

* базовые
* чернокнижника

#### Mounts

* draft horse
* riding horse
* warhorse
* camel
* hippogrif
* pegasus
* griffon


#### Summons

#### Constructs

* animated armor
* homunculus
* shield guardian
* flesh golem
* clay golem
* iron golem

### Базовые заметки - Кодекс Поведения, таблицы с  ценами, AL Spellcasting Services, и т.д.

[Информация про сеттинг](https://github.com/palikhov/palant_roll20_setup/wiki/04.-Пошаговое-руководство-для-игроков-(Shaped)#forgotten-realms-lore)

[Правила Adventurers League](https://github.com/palikhov/palant_roll20_setup/wiki/04.-Пошаговое-руководство-для-игроков-(Shaped)#%D0%9F%D1%80%D0%B0%D0%B2%D0%B8%D0%BB%D0%B0-dd5e-adventurers-league-%D0%B2-%D0%B7%D0%B0%D0%BC%D0%B5%D1%82%D0%BA%D0%B0%D1%85)

[Правила и таблицы с ценами](https://github.com/palikhov/palant_roll20_setup/wiki/04.-Пошаговое-руководство-для-игроков-(Shaped)#general-rules)

[Чистые заметки для игроков](

### Заметки с информацией о кампании

![info-handouts](https://raw.githubusercontent.com/palikhov/palant_roll20_setup/master/img-decks-01.png)

* DM & Campaign Info
* Import and Export Characters

# Шаг 3. Настройка макросов

## Макросы для использования игроками



## Макросы для использования мастером

### 📌Shaped Base Menu

### 🎲gm

Текст на панели макросов:🎲gm 

Описание: Универсальный макрос, позволяющий ДМ-у быстро совершить нужный бросок

### ☠ (It's A Trap! Trap Creation Wizard)

Текст на панели макросов:☠

Описание: Запускает базовое меню скрипта It's A Trap

### ⚔️grp-att

Текст на панели макросов: ⚔️A 

Описание: Выделенные токены будут совершать проверку d20 как обычно/с преимуществом/ с помехой с указанным бонусом атаки. Удобно для массовых сражений.

### ⚔️grp-chck

Текст на панели макросов: ⚔️C 

Описание: Массовая проверка навыка/характеристики/спас-броска для всех выделенных токенов персонажей.

### ⚔️grp-init

Текст на панели макросов: ⚔️I 

Описание: Массовый бросок инициативы и добавление всех выделенных токенов трекер с одновременным открытием трекера.

### ✍🏻Easy-Exp-Macros-SH

### ➕calc

Текст на панели макросов: ➕ 

Описание: Калькулятор для быстрых подсчетов

### ➕Calc-Travel-Time

Текст на панели макросов:➕TT 

Описание: Рассчитывает длительность путешествия исходя из местности, способа путешествия и расстояния.

### 🎲d20

Текст на панели макросов:🎲d20 

Описание: Быстрый бросок d20

### 💢Conditions-Token

Текст на панели макросов:💢

Описание: Устанавливает токену маркер соответствующий данному состоянию.

### 📄desc

Текст на панели макросов:📝desc 

Описание: Открывает окно для ввода сообщения, которое будет отправлено в чат как "описание"

### 📄img

Текст на панели макросов:📄 

Описание: Позволяет быстро вывести в чат изображение не в виде гипер-ссылки, а в виде небольшого превью

### 📄link

Текст на панели макросов:📝link 

Описание: Выводит в чат гиперссылку.

### WildMagicSurge

### speak-AS-CHARACTER

# Прочие настройки

## Настройка скрипта 5eToolsR20

![5etoolsR20](https://raw.githubusercontent.com/palikhov/palant_roll20_setup/master/img-5etools-script-config.png)

## Настройка внешнего вида 

![dm-macrobar](https://raw.githubusercontent.com/palikhov/palant_roll20_setup/master/img-dm-macrobar.png)

## ✴️ DM Utilities


