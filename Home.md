# Обзор 

>Это небольшая вики по организации игр по D&D 5e с использованием Roll20 как основного VTT (Virtual TableTop)
***
Ближайшие планы

[ ] Макросы

[ ] Скрипты

[ ] Использование листов персонажа для организации рабочего пространства
***
https://github.com/kcaf/d20-boilerplate

# Макросы и скрипты для мастера (5eShaped)

# Макросы и скрипты для игрока (5eShaped)

# Макросы и скрипты для мастера (Roll20 5e OGL)

# Макросы и скрипты для игрока (Roll20 5e OGL)

## 5eOGL Roll20 Character Sheet
-[Character Sheet Info on Roll20 Wiki](https://wiki.roll20.net/5th_Edition_OGL_by_Roll20)

-[Roll Templates which are used in 5eOGL Roll20 Character Sheet](https://wiki.roll20.net/D%26D_5e_OGL_Roll_Templates)

## 5eShaped Character Sheet
[Documentation & Wiki](https://bitbucket.org/mlenser/5eshaped/wiki/Home)

Conditional Statements (Math Only) Using the multiplicative properties of 0(absorption) and 1(identity) you can write conditional statements for integer values(and to some extent floating point values too)
An example of this is the formula "if x greater than or equal to A, then T; else F," where T and F are some values.
If x or A are dice rolls, surround them with [[]] inside these formulas.
This can be written as a macro with
<pre>
[[{{x,something-less-than-A}>A}*(T-F) + F]]
</pre>
Example 1:
<pre>
[[{{3,0}>2}*(4) + 3]]
</pre>
Example 2:
<pre>
[[{{[[1d4]],0}>2}*(4) + 3]]
</pre>
The above examples will multiply (4) with however many times the statement '{X}>2' was true and add +3 to the result. 
For example 1 that is true 1 time, since 3 > 2, but 0 < 2. This will result in 1*4+3 = 7.
For example 2 that is true 0-1 time, depending on the result of the 1d4. This will result in either 0*4+3=3 or 1*4+3=7. 

Similarly, "x greater than A, then T; else F" is written
<pre>
[[{{x,something-less-than-A}>[[A+1]]}*(T-F) + F]]
</pre>
(Assuming A is an integer)<br>
Alternatively, you can multiply one minus the (x==A) check below with the (x>=A) check above, like so:
<pre>
[[({{x,something-less-than-A}>A})*(1-{0,floor(1-abs(x-A))}dl1)*(T-F)+F]]
</pre>
"x equals A" is simpler.
<pre>
[[({0,floor(1-abs(x-A))}dl1)*(T-F) +F]]
</pre>

Now for some identities: "x less than A" is the inverse of "x greater than or equal to A," so the conditional can be written as "x greater than or equal to A, then F; else T" using the formulas above. Similarly with "x less than or equal to A" and "x greater than A," as well as with "x not equal to A" and "x equal to A."

мульти язычность: все на одной странице
копии скриптов хранить / давать ссылки на оригиналы
***
