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
```

instead of text, you can get the object name with details
```python
In [10]: name = elven_generator.get_name()  

In [11]: name.translations
Out[11]: {u'f': {u'en': u"mil'Jashoreti"}} # all transcriptions

In [12]: name.genders
Out[12]: frozenset([u'f']) # all genders
```

At this moment, two algorithms for name generation are implemented:

* selection from the list - mainly for real races (for example, the Russian pagan names)
* a table generation - making the names from the parts

Existing generators:

* pynames.russian.PaganNamesGenerator
* pynames.korean.KoreanNamesGenerator
* pynames.mongolian.MongolianNamesGenerator
* pynames.scandinavian.ScandinavianNamesGenerator
* pynames.elven.WarhammerNamesGenerator
* pynames.elven.DnDNamesGenerator