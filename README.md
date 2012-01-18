# PYNAMES - библиотека для генерации имён 

(see English description below)

Основное назначение библиотеки - генерация имён персонажей в играх. Например, эльфийски, дварфских, корейских, монгольских, в общем - любых.

Библиотека легко расширяема, если Вам нужен дополнительный функционал (или дополнительные языки), свяжитесь со мной (или просто запостите issue), а лучше реализуейте и сделайте pull-запрос.

## Пример использования
```python
In [1]: from pynames.generators import GENDER,  LANGUAGE

# Все генераторы разбиты по языкам (или по рассам), так, 
# что все генераторы эльфийских имён находятся в модуле pynames.elven
In [2]: from pynames.elven import DnDNamesGenerator

In [3]: elven_generator = DnDNamesGenerator()

In [4]: elven_generator.get_names_number() #количество различных имён (мужских и женских)
Out[4]: 1952949936

In [5]: elven_generator.get_names_number(GENDER.MALE) # соотвественно, количество только мужских имён
Out[5]: 976474968

In [6]: elven_generator.get_names_number(GENDER.FEMALE)
Out[6]: 976474968

In [7]: elven_generator.get_name_simple() # метод, позволяющий быстро получить просто случайное имя
Out[7]: u'Elineer'

In [8]: elven_generator.get_name_simple(GENDER.MALE) # -/- мужское имя
Out[8]: u'Caslithdar'

In [9]: elven_generator.get_name_simple(GENDER.MALE, LANGUAGE.EN) # -/- мужское имя в английской транскрипции
Out[9]: u'Mararon'

In [10]: name = elven_generator.get_name() # вместо текста можно получить объект имени с подробной информацией

In [11]: name.translations
Out[11]: {u'f': {u'en': u"mil'Jashoreti"}} # все транскрипции

In [12]: name.genders
Out[12]: frozenset([u'f']) # какой пол может пользоавться (мужской, женский или ещё какой :-) )
```

На текущий момент реализовано два алгоритма генерации имён:

* выбор из списка - в основном для реальных народов (например, русские языческие имена)
* табличная генерация - составление имён из частей

Сущестующие генераторы:

* pynames.russian.PaganNamesGenerator
* pynames.korean.KoreanNamesGenerator
* pynames.mongolian.MongolianNamesGenerator
* pynames.scandinavian.ScandinavianNamesGenerator
* pynames.elven.WarhammerNamesGenerator
* pynames.elven.DnDNamesGenerator