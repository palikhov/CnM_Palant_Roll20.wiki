# Введение


# Полезные формулы

### Формула для кантрипов (заговоров)

Кантрипы, урон которых увеличивается в зависимости от уровня персонажа

Использумая формула
`[[ceil((@{level} + 2) / 6)]]`


### Кость Bardic Inspiration
Удобная формула для определения кости Bardic Inspiration : 

`[[1d[[ 6 + 2*(floor((@{bard_level}) / 5)) ]] ]]`

# Варвар - Barbarian

Основное что необходимо учитывать у варвара так это увеличение урона и получение преимущества на проверки Силы в ярости, получение преимущества на инициативу с 7 уровня а также увеличение количества кубов оружия при определении критического урона 

## Урон в ярости - Rage Damage

Используя секцию **MODIFIERS** в листе персонажа, можно отмечать бонус к урону в ней
![rage_damage.png](https://bitbucket.org/repo/BrxKqk/images/1472082866-rage_damage.png)

>**ПРИМЕЧАНИЕ:** Поскольку этот урон будет добавляться ко всем оружиям ближнего боя, то атаки с использованием ловкости при определении бонуса на попадание также получат этот бонус к урону. Конечно, у варвара такое встречается не часто, но если Вы играете варваром который использует смесь различных оружий, то Вам, возможно, стоит рассмотреть и другие варианты, описанные ниже.

***Альтернативы:*** Если рассматривать другие способы учитывать урон в ярости, то одним из вариантов является создание для каждого из оружий отдельного макроса на атаку, который уже будет учитывать бонус от ярости в уроне или просто добавить напоминание в виде attacher (см.рис.).


![barb_rage_damage_attacher.png](https://bitbucket.org/repo/BrxKqk/images/3029375648-barb_rage_damage_attacher.png)


## Преимущество на проверки и спас-броски по Силе - Rage Advantage on Strength Checks and Saves

Для проверок характеристики не достаточно просто добавить модификатор, как мы это сделали для урона, поэтому чаще всего это просто запоминают, но это не всегда срабатывает :-)

**Метод  1:** Помнить и используя настройки листа персонажа переключаться на преимущество при проверках Силы или спас-бросках по Силе (плохой вариант).

**Метод   2:** Дополнить attacher напоминанием. Такой attacher будет выглядеть будет выглядеть приблизительно следующим образом

![barb_rage_checks_save_reminder.png](https://bitbucket.org/repo/BrxKqk/images/1396398710-barb_rage_checks_save_reminder.png)

А уже напоминание будет выглядеть так.
![barb_rage_advantage.png](https://bitbucket.org/repo/BrxKqk/images/3492093758-barb_rage_advantage.png)


# Cleric 

## Life Domain
Для клерика наиболее часто возникающим вопросом является настройка способностей клерика Жизни к лечению. Основные варианты настройки показаны ниже.

### Disciple of Life

Это свойство клерика Жизни позволяет добавлять при лечении дополнительно 2+уровень заклинания

Что касается бонуса +2 то это можно легко установить с использованием модификатора (modifier).

![cleric_disciple_of_life.png](https://bitbucket.org/repo/BrxKqk/images/2431706697-cleric_disciple_of_life.png)

Тогда на любом лечащем заклинании необходимо будет просто добавить уровень заклинания в бонусное поле и поставить "1" в поле для определения эффекта от ячейки (слота) более высокого уровня. К примеру, следующим образом

![cleric_disciple_cure_wounds.png](https://bitbucket.org/repo/BrxKqk/images/1780311234-cleric_disciple_cure_wounds.png)

Если же вы не хотите использовать и модификатор, то вы просто можете добавить уровень заклинания +2 в базовое поле лечения для каждого заклинания.

### Blessed Healer

Хотя эту способность легко использовать без подобной настройки, вы можете его настроить следующим образом чтобы всегда видеть вылеченное количество хит-поинтов в конечном тексте в Roll20. 

First setup the class feature like so

![blessed_healer_trait.png](https://bitbucket.org/repo/BrxKqk/images/1144260021-blessed_healer_trait.png)

Часть  `?{Spell Level}` является важной если мы хотим определять количество лечения корректно. После это получим ссылку на is макрос для этого свойства и она будет выглядеть приблизительно следующим образом. Смотрите [Referencing Repeating Field Macros](https://bitbucket.org/mlenser/5eshaped/wiki/Referencing%20Attributes,%20Macros,%20and%20Repeating%20Sections#markdown-header-referencing-repeating-field-macros) для подробностей. 
`%{NAME|repeating_classfeature_-kpamr7x24byolguahs9_roll}`

Тогда вы должны в настройках своего листа персонажа включить секцию freeform  и поставить вызов этого макроса с новой строки в секцию freeform  для лечащих заклинаний.

![cleric_blessed_healer_cure_wounds.png](https://bitbucket.org/repo/BrxKqk/images/4077912231-cleric_blessed_healer_cure_wounds.png)

Это означает что каждый раз когда вы будете использовать это заклинание Blessed Healer будет автоматически добавляться к общему количеству вылеченных хит-поинтов.

# Fighter 

## Battlemaster

The maneuvers of the battlemaster is a feature that commonly needs to be set up. Below is a method that should work with the companion script to auto decrease the number of uses as well.

### Кость Superiority

Удобная формула для определения кости Superiority в зависимости от уровня: 

`[[1d[[ 8 + 2*(floor((@{fighter_level}) / 9)) ]] ]]`

### Maneuvers 

**Шаг 1:**
Сначала установим это свойство (как и на рисунке ниже)

![Кость Superiority ](https://bitbucket.org/repo/BrxKqk/images/1989511835-fighter_dice.png)

>***Note:*** Если вы хотите быть готовым и к критическим попаданиям вы можете добавить вспомогательный урон как бонус к к любому другому урону во время критического попадания.

**Шаг 2:**

Добавляем в классовые свойства маневры как показано в примере.

![fighter_maneuver_1.png](https://bitbucket.org/repo/BrxKqk/images/3497741591-fighter_maneuver_1.png)
![fighter_maneuver_2.png](https://bitbucket.org/repo/BrxKqk/images/3403943960-fighter_maneuver_2.png)
![fighter_maneuver_3.png](https://bitbucket.org/repo/BrxKqk/images/816141349-fighter_maneuver_3.png)


**Шаг 3:** Устанавливаем кнопки для выозова макроса кости превосходвства который ссылается на все доступные маневры. Сначала получим ссылку на макросы для маневров get the a macro referencs for the maneuvers (See [Referencing Repeating Field Macros](https://bitbucket.org/mlenser/5eshaped/wiki/Referencing%20Attributes,%20Macros,%20and%20Repeating%20Sections#markdown-header-referencing-repeating-field-macros) on how to get these).

Используя следующий подход  `%{-KpAcmhct77IjozMe2FS|repeating_classfeature_-kpbfep7affesi4wnmzy_roll}`, `%{-KpAcmhct77IjozMe2FS|repeating_classfeature_-kpbfgmvsptfyyt7jtvz_roll}`, `%{-KpAcmhct77IjozMe2FS|repeating_classfeature_-kpbfkcw59avan-eauzx_roll}` мы потом сконвертируем их в **ability buttons** заменяя скобки `{}`  на `()` скобки и с помощью  `(` `~`bracket, removing the `%` and adding `[text]` in front of them. Converted they look like:

`[Trip Attack](~-KpAcmhct77IjozMe2FS|repeating_classfeature_-kpbfep7affesi4wnmzy_roll)`, 
`[Pushing Attack](~-KpAcmhct77IjozMe2FS|repeating_classfeature_-kpbfgmvsptfyyt7jtvz_roll)`, 
`[Commanders Strike](~-KpAcmhct77IjozMe2FS|repeating_classfeature_-kpbfkcw59avan-eauzx_roll)`

**Шаг 4:**
Добавьте эти **ability command buttons** в поле  `freetext` или `freeform`  свойства **Superiority**. Тем не менее , при заполнении `freeform` использовался стиль `{{text_big=}}` в шаблоне.

![fighter_dice_linked.png](https://bitbucket.org/repo/BrxKqk/images/3196918825-fighter_dice_linked.png)

**Примечание.** Каждая кнопка находится на новой строке, так что они тоже будут выводиться на овой строке. И это будет выглядеть следующим образом когда Вы будете использовать Макрос Кости Superiority 

![fighter_dice_output.png](https://bitbucket.org/repo/BrxKqk/images/2944721547-fighter_dice_output.png)

**Шаг 5:** 
И последнее, мы добавляем ссылку на Кость Superiority Dice к атакам. Предположительно лучше использовать метод подобный более быстрый. 
Используя этот же метод мы получили Using the same method we get `%{-KpAcmhct77IjozMe2FS|repeating_classfeature_-kpbeu4j6n3xrwn886x3_roll}`  и сконвертировали ее в кнопку `[Кости Superiority](~-KpAcmhct77IjozMe2FS|repeating_classfeature_-kpbeu4j6n3xrwn886x3_roll)`

Также вы можете добавить ее в секцми `freetext` или `freeform` для каждого оружия или использовать подход с аттачером.

![fighter_attacher.png](https://bitbucket.org/repo/BrxKqk/images/3027953400-fighter_attacher.png)



# Monk

## Stunning Strike
Often you want to reference the stunning strike ability on attacks after hitting level 5. Since the sheet adds the stunning strike ability already, we only need to reference the ability. See [Referencing Repeating Field Macros](https://bitbucket.org/mlenser/5eshaped/wiki/Referencing%20Attributes,%20Macros,%20and%20Repeating%20Sections#markdown-header-referencing-repeating-field-macros) for more on how.

First we get the ability macro reference which should look something like `%{-KpBU_gfHySx6uBOLOw-|repeating_classfeature_-kpbud4ixlcwtjrvz6a9_roll}` then we will covert it to a button. This should look like

`[Stunning Strike](~-KpBU_gfHySx6uBOLOw-|repeating_classfeature_-kpbud4ixlcwtjrvz6a9_roll)`

You can then apply this to the `freetext/content` or `freeform` fields of each attack or as an attacher as seen here.

![monk_stunning_strike.png](https://bitbucket.org/repo/BrxKqk/images/3422427473-monk_stunning_strike.png)


For an alternative setup, see the paladin's divine smite, the ranger's colossus slayer, or the rogue's sneak attack for variant setups.


# Паладин

## Divine Smite

Многие паладины часто используют слоты заклинаний для своей способности Божественная Кара, поэтому кнопка с быстрым доступом к ней из меню атак ускоряет процесс боя.

Many paladins commonly use spells slots on divine smite so having a button on attacks to quickly use the ability is a nice way to speed things up. 

Поскольку лист персонажа добавляет эту способность автоматически, нам надо просто установить связь между атаками, способностью и слотами заклинаний. Смотрите [Referencing Repeating Field Macros](https://bitbucket.org/mlenser/5eshaped/wiki/Referencing%20Attributes,%20Macros,%20and%20Repeating%20Sections#markdown-header-referencing-repeating-field-macros) чтобы понять как это делать.

Вы получите что-то, что будет выглядеть подобно `%{-KpBU_gfHySx6uBOLOw-|repeating_classfeature_-kpbvnzeyjw0gvzkq1zs_roll}`. После преобразования ее в макрос кнопки он будет выглядеть следующим образом `[Divine Smite](~-KpBU_gfHySx6uBOLOw-|repeating_classfeature_-kpbvnzeyjw0gvzkq1zs_roll)`

После этого вы можете вставить этот макрос или в секцию `freetext/content` или в секцию `freeform` или в  offense section или используя attacher. Ниже показана кнопка вызова этой способности в секции `content` оружия, для примера с attacher посмотрите способность монахов stunning strike выше.

![paladin_divine_smite.png](https://bitbucket.org/repo/BrxKqk/images/903306777-paladin_divine_smite.png)

Альтернативные подходы были реализованы при подготовке способностей монахов stunning strike, рейнджера colossus slayer, или смертоносной атаки авантюриста (rogue's sneak attacl) . 

# Ranger (Hunter)

## Colossus Slayer
A hunter ranger will be using one of their abilities such as colossus slayer fairly often in combat and as such, may want to reference them quicker to speed up play. There are a few ways to go about this and for the most part follow the same idea as the monk and paladin setups. However, since it is a subclass asbility you also need to add the trait in manually.

First set up the trait as seen here

![ranger_slayer.png](https://bitbucket.org/repo/BrxKqk/images/2687032329-ranger_slayer.png)

Then you need to get the macro reference for the ability, see [Referencing Repeating Field Macros](https://bitbucket.org/mlenser/5eshaped/wiki/Referencing%20Attributes,%20Macros,%20and%20Repeating%20Sections#markdown-header-referencing-repeating-field-macros) on how.

You should get something like this `%{-KpAcmhct77IjozMe2FS|repeating_classfeature_-kpbymv749hwixvfhxjk_roll}`. Then you can convert it to an ability command buttons which should look like

`[Colossus Slayer](~-KpAcmhct77IjozMe2FS|repeating_classfeature_-kpbymv749hwixvfhxjk_roll)`

You can then link this on the weapons in the offense section or as an attacher. The attacher method can be seen below.

![ranger_slayer_attacher.png](https://bitbucket.org/repo/BrxKqk/images/3526526826-ranger_slayer_attacher.png)

For an alternative setup, see the monks stunning strike, the paladin's divine smite, or the rogue's sneak attack for variant setups.



# Rogue

## Sneak Attack 
Every rogue wants to have their sneak attack go off on a hit. To speed things up we can set it to roll on any attack.

Поскольку лист персонажа добавляет эту характеристику класса автоматически, то нам остается просто на нее сослаться (см.
 [Referencing Repeating Field Macros](https://bitbucket.org/mlenser/5eshaped/wiki/Referencing%20Attributes,%20Macros,%20and%20Repeating%20Sections#markdown-header-referencing-repeating-field-macros)  ).

Мы получим что-то вроде `%{-KpAcmhct77IjozMe2FS|repeating_classfeature_-kpbzsmcxgwxdykaomof_roll}`. После этого используем полученное значение в макросе атаки оружием в секции offense - включим секцию `freeform` и вставим вызов макроса в нее с новой строки (!!! С НОВОЙ СТРОКИ - это важный нюанс).

![Rogue](https://bitbucket.org/repo/BrxKqk/images/1662495617-rogue_sneak_attack.png)

Then, when you make a weapon attack, the sneak attack will automatically rolls as well as seen here.

![rogue_sneak_attack_output.png](https://bitbucket.org/repo/BrxKqk/images/3504661272-rogue_sneak_attack_output.png)

For an alternative setup, see the monks stunning strike, the paladin's divine smite, or the ranger's colossus slayer for variant setups.


# Заклинания
Some spells like booming blade and green-flame blade need a slightly different setup to work like other spells. Here is a listing of ways to setup these special cases.

## Booming Blade
The booming blade cantrip is a bit different than normal cantrips for scaling so a slight change is needed. Since the number of dice on hit go from 0-3 instead of the standard 1-4, we need a small change to the cantrip formula.

**On hit Damage:**

`[[ceil((@{level} - 4) / 6)]]`

This formula will scale automatically as you level for the on hit damage of the cantrip. For the damage when the target moves, you can use the standard formula.

**Target moves Damage:**

`[[ceil((@{level} + 2) / 6)]]`

Then entered cantrip should look something like

![booming_blade.png](https://bitbucket.org/repo/BrxKqk/images/328726393-booming_blade.png)

**Note:** If you want to link the attacks/cantrip together, you can use an ability command button if the freeform of the offense section to reference the cantrip, or the freeform of the cantrip to reference the offense section. If you always use the cantrip with one attack however, it may be best to simply set up weapon attack and damage in the cantrip.

## Green-Flame Blade

The Green-Flame Blade cantrip is another special case cantrip where the damage scales differently as no dice are rolled until level 5 or higher. To get the scaling cantrip formula so you don't have the remember to adjust the damage on this cantrips as you level, we make a small change to the formula in this case.


**Основной урон при попадании:**

`[[ceil((@{level} - 4) / 6)]]`

**Урон вторичной цели:**

`[[ceil((@{level} - 4) / 6)]]` ПЛЮС `spellcasting mod`

Оформленный клинок зеленого пламени будет выглядеть приблизительно следующим образом (примечание: в данном случае использовалась Харизма как заклинательная характеристика, измените ее на то что будет необходимо Вам).

![green_flame_blade.png](https://bitbucket.org/repo/BrxKqk/images/891756291-green_flame_blade.png)

**Примечание:** Если вы хотите связать атаки и заговор (кантрип) вместе, то вы можете использовать ability command button  используя freeform для секции  offense для того чтобы установить ссылку на кантрип  или freeform для кантрипа чтобы сослаться на секцию offense. Если же вы планируете использовать кантрип вместе с одной атакой постоянно, возможно просто следует настроить оружейную атаку и урон с учетом кантрипа.