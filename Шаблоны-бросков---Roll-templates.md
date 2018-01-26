# **ОГЛАВЛЕНИЕ**

* [Использование шаблонов бросков](https://github.com/palikhov/palant_roll20_setup/wiki/12.-Roll-templates---Шаблоны-бросков#%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%BE%D0%B2-%D0%B1%D1%80%D0%BE%D1%81%D0%BA%D0%BE%D0%B2)
* [Где я могу использовать шаблоны бросков?](https://github.com/palikhov/palant_roll20_setup/wiki/12.-Roll-templates---Шаблоны-бросков#%D0%93%D0%B4%D0%B5-%D1%8F-%D0%BC%D0%BE%D0%B3%D1%83-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D1%8C-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D1%8B-%D0%B1%D1%80%D0%BE%D1%81%D0%BA%D0%BE%D0%B2)
* [Встроенные шаблоны бросков](https://github.com/palikhov/palant_roll20_setup/wiki/12.-Roll-templates---Шаблоны-бросков#%D0%92%D1%81%D1%82%D1%80%D0%BE%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D1%8B-%D0%B1%D1%80%D0%BE%D1%81%D0%BA%D0%BE%D0%B2)

[Полезные ссылки](https://github.com/palikhov/palant_roll20_setup/wiki/12.-Roll-templates---Шаблоны-бросков#%D0%9F%D0%BE%D0%BB%D0%B5%D0%B7%D0%BD%D1%8B%D0%B5-%D1%81%D1%81%D1%8B%D0%BB%D0%BA%D0%B8)

***

Шаблоны бросков (Roll Templates) это специальная часть системы листов персонажей (Character Sheets system) которая обеспечивает дополнительную разметку и возможности стилизации для результатов бросков. 

## Использование шаблонов бросков

If you're using a Character Sheet, there's a really good chance you'll use a Roll Template just by clicking the roll button on the sheet, or by calling a sheet roll in a macro or ability. You don't have to do anything extra to do this, it's already set up for you in advance by the sheet author.

If you're interested in using Roll Templates in your own custom macros or creating your own custom templates, read on further.

Using a roll template is very easy. Just include a special flag in your chat message which tells Roll20 that you want to use a Roll Template, and then provide all of the data that you want to include. Here's an example that uses the "default" template (which all games have access to, regardless of the game system or character sheet you are using):

```
&{template:default} {{name=Test Attack}} {{attack=[[1d20]]}} {{damage=[[2d6]]}}
```
![Roll template default example](https://raw.githubusercontent.com/palikhov/palant_roll20_setup/master/img/img-Roll_template_default_example-01.JPG)



The &{template:<template_name>} is the part that tells the system to use a Roll Template, and specifies the name of the template you want to use. Then you just provide all the data for the template in the format {{<propertyname>= <value>}}. The "propertyname" that you should use depends on the template -- the Character Sheet documentation should let you know what's available, and we've provided documentation on all of the built-in templates below. "Value" can be either text or an inline roll, including macros, abilities, etc. Note that if you use a macro or ability, it must be an inline roll, not a "/roll" command.

Here's an example that uses a "%{Character|attack}" ability:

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