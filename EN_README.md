# PYNAMES - name generation library

The main purpose of the library - to generate names of the characters in the games. For example, elven, dwarven, Korean, Mongolian, in general - any.

The library is easily extensible, if you need extra functionality (or additional transcriptions), please contact me (or just post an issue), or implement and do pull-request.

## Example of use
```python
from pynames.generators import GENDER,  LANGUAGE
```

All generators are divided by language (or races), so that all generators of elven names are in the module pynames.elven
```python
from pynames.elven import DnDNamesGenerator
elven_generator = DnDNamesGenerator()
```
number of different names (male and female) and for each sex separately
```python
In [4]: elven_generator.get_names_number() 
Out[4]: 1952949936

In [5]: elven_generator.get_names_number(GENDER.MALE) 
Out[5]: 976474968

In [6]: elven_generator.get_names_number(GENDER.FEMALE)
Out[6]: 976474968
```

Fast random name generation
```python
In [7]: elven_generator.get_name_simple() 
Out[7]: u'Elineer'

In [8]: elven_generator.get_name_simple(GENDER.MALE) 
Out[8]: u'Caslithdar'

In [9]: elven_generator.get_name_simple(GENDER.MALE, LANGUAGE.EN) # English transcription
Out[9]: u'Mararon'

In [10]: print elven_generator.get_name_simple(GENDER.MALE, LANGUAGE.RU)  # Russian transcription
Ттомусиэл
```

Instead of text, you can get the object name with details.

For cyrillic transcriptions, exist forms for all cases and times.

```python
In [11]: name = elven_generator.get_name()

In [12]: name.translations  # all translations
Out[12]: 
{u'm': {u'en': u"rae'Gileleel",
  u'ru': [u"\u0440\u0430\u044d'\u0413\u0438\u043b\u044c\u0435\u043b\u044d\u0435\u043b\u044c",
   u"\u0440\u0430\u044d'\u0413\u0438\u043b\u044c\u0435\u043b\u044d\u0435\u043b\u044f",
   u"\u0440\u0430\u044d'\u0413\u0438\u043b\u044c\u0435\u043b\u044d\u0435\u043b\u044e",
   u"\u0440\u0430\u044d'\u0413\u0438\u043b\u044c\u0435\u043b\u044d\u0435\u043b\u044f",
   u"\u0440\u0430\u044d'\u0413\u0438\u043b\u044c\u0435\u043b\u044d\u0435\u043b\u0435\u043c",
   u"\u0440\u0430\u044d'\u0413\u0438\u043b\u044c\u0435\u043b\u044d\u0435\u043b\u0435",
   u"\u0440\u0430\u044d'\u0413\u0438\u043b\u044c\u0435\u043b\u044d\u0435\u043b\u0438",
   u"\u0440\u0430\u044d'\u0413\u0438\u043b\u044c\u0435\u043b\u044d\u0435\u043b\u0435\u0439",
   u"\u0440\u0430\u044d'\u0413\u0438\u043b\u044c\u0435\u043b\u044d\u0435\u043b\u044f\u043c",
   u"\u0440\u0430\u044d'\u0413\u0438\u043b\u044c\u0435\u043b\u044d\u0435\u043b\u0435\u0439",
   u"\u0440\u0430\u044d'\u0413\u0438\u043b\u044c\u0435\u043b\u044d\u0435\u043b\u044f\u043c\u0438",
   u"\u0440\u0430\u044d'\u0413\u0438\u043b\u044c\u0435\u043b\u044d\u0435\u043b\u044f\u0445"]}}

In [13]: name.genders
Out[13]: frozenset({u'm'}) # all genders
```

At this moment, two algorithms for name generation are implemented:

* selection from the list - mainly for real races (for example, the Russian pagan names)
* a table generation - making the names from the parts

Existing generators:

* pynames.elven.DnDNamesGenerator
* pynames.elven.WarhammerNamesGenerator
* pynames.goblin.GobberFullnameGenerator
* pynames.goblin.GoblinGenerator
* pynames.iron_kingdoms.CaspianMidlunderSuleseFullnameGenerator
* pynames.iron_kingdoms.DwarfFullnameGenerator
* pynames.iron_kingdoms.GobberFullnameGenerator == pynames.goblin.GobberFullnameGenerator
* pynames.iron_kingdoms.IossanNyssFullnameGenerator
* pynames.iron_kingdoms.KhadoranFullnameGenerator
* pynames.iron_kingdoms.OgrunFullnameGenerator
* pynames.iron_kingdoms.RynFullnameGenerator
* pynames.iron_kingdoms.ThurianMorridaneFullnameGenerator
* pynames.iron_kingdoms.TordoranFullnameGenerator
* pynames.iron_kingdoms.TrollkinFullnameGenerator
* pynames.korean.KoreanNamesGenerator
* pynames.mongolian.MongolianNamesGenerator
* pynames.orc.OrcNamesGenerator
* pynames.russian.PaganNamesGenerator
* pynames.scandinavian.ScandinavianNamesGenerator
