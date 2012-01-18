# PYNAMES - библиотека для генерации имён (see English description below)

Основное назначение библиотеки - генерация имён персонажей в играх. Например, эльфийски, дварфских, корейских, монгольских, в общем - любых.

Библиотека легко расширяема, если Вам нужен дополнительный функционал (или дополнительные языки), свяжитесь со мной (или просто запостите issue), а лучше реализуейте и сделайте pull-запрос.

## Пример использования

In [1]: from pynames.generators import GENDER,  LANGUAGE
In [2]: from pynames.elven import DnDNamesGenerator

In [3]: elven_generator = DnDNamesGenerator()

In [4]: elven_generator.get_names_number()
Out[4]: 1952949936

In [5]: elven_generator.get_names_number(GENDER.MALE)
Out[5]: 976474968

In [6]: elven_generator.get_names_number(GENDER.FEMALE)
Out[6]: 976474968

In [7]: elven_generator.get_name_simple()
Out[7]: u'Elineer'

In [8]: elven_generator.get_name_simple(GENDER.MALE)
Out[8]: u'Caslithdar'

In [9]: elven_generator.get_name_simple(GENDER.MALE, LANGUAGE.EN)
Out[9]: u'Mararon'

In [10]: name = elven_generator.get_name()

In [11]: name.translations
Out[11]: {u'f': {u'en': u"mil'Jashoreti"}}

In [12]: name.genders
Out[12]: frozenset([u'f'])

На текущий момент реализовано два алгоритма 