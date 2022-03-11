## 2. Quick Start
### 2.1 Importing Kavyanarthaki

Once installed, kavyanarthaki can be imported with import command.

`import kavyanarthaki`

You can also consider naming the import for easy referring.

_`import kavyanarthaki as kn`_

### 2.2 Extract syllables (letters) from Malayalam text
If you want to extract syllables (letters) from Malayalam text, you can use following command:

_`import kavyanarthaki as kn`_<br>
_`s = kn.syllables(‘മധുരം മലയാളം’)`_<br>
_`print(s)`_<br>

### 2.3 Identifying Laghu-Guru in Malayalam text
If you want to identify guru and laghu in Malayalam text, you can use following command:

_`import kavyanarthaki as kn`_<br>
_`gl = kn.gl(‘മധുരം മലയാളം’)`_<br>
_`print(gl)`_<br>