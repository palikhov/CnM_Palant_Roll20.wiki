# Заметки и Журнал

Заметки - Handouts

Журнал - Journal

Bio

Info

Attribute

Ability


Description 


GM Notes

## Journal Command Buttons
В пределах полей **БИО** и **ИНФО**, а также в **Мастерских замечаниях** или даже в **Описании** и **Заметках** м мастерских заметках Игрок (а значит и Вы) может создавать так называемые  **Journal Command Buttons** - специальные гиперссылки, которые будут выводить результат выполнения макроса в чат Ролл20. макросы в текстовый чат  после нажатия special hyperlinks that can output macros to the Text Chat when clicked.and GM Notes text fields of a Character, or the Description & Notes and GM Notes text fields of a Handout, you can create Journal Command Buttons; special hyperlinks that can output macros to the Text Chat when clicked.


Как создать Journal Command Button в одном из упомянутых выше текстовых полей
1. Вставить ссылку используя кнопку "ссылка" в редакторской панели инструментов. Insert a link using the link button on the redactor toolbar.
2. В самом начале поля  "URL" окна ссылок ввести ```!&#13;``` 
3. Добавить в макрос код после ```!&#13;```
4. Установить заголовок !&#13;!&#13;Journal Command Button!&#13;!&#13; с использованием **Text** field.
5. Нажать кнопку "Вставить" и "Сохранить изменения".
6.  you have created a Journal Command Button!

>Note: открывая ссылку использования встроенный opening the Link Window converts HTML Entities; it's necessary to restore the !&#13; (and any other HTML entities) before saving changes to a Journal Command Button via the Link Window.

Another way to create Journal Command Buttons is to copy and paste an API Command Button or Ability Command Button from the Text Chat into one of the aforementioned text fields.

>Note: Journal Command Buttons will not work if you have the Use Window Popouts for Characters option enabled.

## Ссылки между Записями Журнала

Вы также можете связывать с помощью гиперссылок Записи в Журнале внутри игры. Просто поставьте единичную ```[``` перед именем Персонажа или названием Заметки (к примеру: “[Mr. Bearington] is most-known for his long, flowing hair”), и когда после вашего сохранения записи Roll20 автоматически создаст нажимаемую кнопку которая будет открывать данную Запись в Журнале.


You can easily link your journal entries together inside the game.
Just put single brackets around the name of a character or handout (for example: “[Mr. Bearington] is most-known for his long, flowing hair”), and when you save the entry we’ll automatically create a clickable link that will open that other journal entry.

It works both inside and outside the app, and it’s smart enough to obey player permissions as well (so a player can’t open a handout they don’t have access to, even if they see a link to that handout).
You can use the links in character bios, GM notes (both for characters and tokens), and handout notes fields. Use links to tie entries together, or even create a “table of contents” page for your game to quickly access your most-used journal items.
