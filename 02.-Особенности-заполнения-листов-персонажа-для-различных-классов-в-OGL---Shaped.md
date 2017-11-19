# Общее описание основных проблем возникающих при заполнении листов персонажа Roll20 OGL и Shaped

## Общие нюансы

### Особенности макросов roll20 для D&D 5e Fighting Style

* Greater Weapon Fighting имеет синтаксис ```2d6ro<2``` или ```1d10ro<2``` ```1d12ro<2``` 
* Урон от кантрипа : ```[[ceil((@{level} + 2) / 6)]]``` 
* Размер куба барда: ```[[1d[[ 6 + 2*(floor((@{bard_level}) / 5)) ]] ]]``` 
* Booming Blade: on hit: ```[[ceil((@{level} - 4) / 6)]] second: [[ceil((@{level} + 2) / 6)]]``` 
* Green-Flame Blade: first damage: ```[[ceil((@{level} - 4) / 6)]] second: [[ceil((@{level} - 4) / 6)]] PLUS Spellcasting ability modifier```
* Divine Smite паладина лучше всего указывать как заклинание, тогда в обоих листах персонажей (OGL, Shaped) будет корректно учитываться использование заклинания Базовая запись урона выглядит так: ```1d10+2``` Если мы хотим добавить примечание, то текст примечания следует заключить в квадратные скобки. ```1d8+2[Strength mod]+2[Dueling]```

### Feats

Healer - ```[[?{HD to use}+1d4+6]]``` or ```[[(?{What type of HD to use|d2, ?{Number of HD to use?}d2|d4, ?{Number of HD to use?}d4|d6, ?{Number of HD to use?}d6|d8, ?{Number of HD to use?}d8|d10, ?{Number of HD to use?}d10|d12, ?{Number of HD to use?}d12|d20, ?{Number of HD to use?}d20})+(1d6+4)]]```
## Barbarian

## Bard

## Cleric

## Fighter

## Druid

## Monk

## Paladin

## Ranger

## Rogue

## Sorcerer

## Warlock

## Wizard