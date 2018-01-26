# **ОГЛАВЛЕНИЕ**

* [Использование шаблонов бросков](https://github.com/palikhov/palant_roll20_setup/wiki/12.-Roll-templates---Шаблоны-бросков#%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%BE%D0%B2-%D0%B1%D1%80%D0%BE%D1%81%D0%BA%D0%BE%D0%B2)
* [Где я могу использовать шаблоны бросков?](https://github.com/palikhov/palant_roll20_setup/wiki/12.-Roll-templates---Шаблоны-бросков#%D0%93%D0%B4%D0%B5-%D1%8F-%D0%BC%D0%BE%D0%B3%D1%83-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D1%8C-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D1%8B-%D0%B1%D1%80%D0%BE%D1%81%D0%BA%D0%BE%D0%B2)
* [Встроенные шаблоны бросков](https://github.com/palikhov/palant_roll20_setup/wiki/12.-Roll-templates---Шаблоны-бросков#%D0%92%D1%81%D1%82%D1%80%D0%BE%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D1%8B-%D0%B1%D1%80%D0%BE%D1%81%D0%BA%D0%BE%D0%B2)

[Полезные ссылки](https://github.com/palikhov/palant_roll20_setup/wiki/12.-Roll-templates---Шаблоны-бросков#%D0%9F%D0%BE%D0%BB%D0%B5%D0%B7%D0%BD%D1%8B%D0%B5-%D1%81%D1%81%D1%8B%D0%BB%D0%BA%D0%B8)

***

Шаблоны бросков (Roll Templates) это специальная часть системы листов персонажей (Character Sheets system) которая обеспечивает дополнительную разметку и возможности стилизации для результатов бросков. 

## Использование шаблонов бросков

Если вы используете лист персонажа, скорее всего он уже использует свой шаблон бросков, который будет виден после нажатия кнопки бросков на листе или вызове макроса или способности. Вам не нужно ничего дополнительно с этим делать - это уже установлено для вас автором листа персонажа.

Если же вы заинтересованы в использовании Шаблона бросков для собственных макросов или создании собственного шаблона читайте далее.

Использование шаблона бросков абсолютно не сложно. Просто включите специальный параметр в вашем сообщении в чате который скажет Roll20 что вы хотите использовать шаблон бросков и потом предоставьте всю информацию которую вы хотите использовать. Ниже приведен пример, который использует шаблон бросков по умолчанию ("default") (к которому имеют доступ все игры вне зависимости от выбранного листа персонажа).:

```
&{template:default} {{name=Test Attack}} {{attack=[[1d20]]}} {{damage=[[2d6]]}}
```
![Roll template default example](https://raw.githubusercontent.com/palikhov/palant_roll20_setup/master/img/img-Roll_template_default_example-01.JPG)



Часть **&{template:<template_name>}** это часть которая указывает системе использовать шаблон бросков и определяет имя шаблона бросков для использования. После этого вы предоставляете все необходимые данные для шаблона в формате **{{<propertyname>= <value>}}**. Имя свойства "propertyname" которое вы определяете в шаблоне скорее всего определено в документации листа персонажа и ниже предоставлена информация о встроенных шаблонах. "Value"  может быть или константой, значением или вычисляемым броском, включая макросы, способности и т.п. Заметьте, что если вы используете вызов макроса, то необходимо использовать вычисляемый бросок а не  формат  "/roll".

Ниже приведен пример который использует способность "%{Character|attack}":

```
&{template:default} {{name=Test With Ability}} {{attack= %{Character_Name|attack} }} {{damage= #damagemacro }}
```

## Где я могу использовать шаблоны бросков?

You can use a Roll Template in general messages (without a command like "/desc" or "/emote") and whispers. You can't use roll templates with the "/roll" command; instead, Roll Templates are meant to be used with inline rolls. As long as they use inline rolls, you can use Roll Templates with macros, Character Abilities, and sheet authors can use them inside of their Roll Buttons on sheets.


## Встроенные шаблоны бросков

The following roll templates are built-in to Roll20 and can be used in any game.

**Default**

To use the default template, use "&{template:default}".
Property 	Expected Value
name 	The name of the roll, shown in the header of the roll listing

The default template is special, and will list out whatever argument you give it in a table. So for example, you could do the following:

```
&{template:default} {{name=Test Attack}} {{attack=[[1d20]]}} {{note= This is some note content}} {{Saving Throw= vs Will}}
```

![Roll template default example2](https://raw.githubusercontent.com/palikhov/palant_roll20_setup/master/img/img-Roll_template_default_example-02.JPG)


***

# Полезные ссылки

[5e OGL Roll20 Templates]()

[5e Shaped Templates]()

[Roll templates on Roll20 wiki](https://wiki.roll20.net/Roll_Templates)