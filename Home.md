# Kavyanarthaki 0.0.1 Documentation
## 1 Introduction
The unique rhythmic structure of verse/poems in Malayalam are referred to as Malayalam meter or Vrutham. It is also referred to as Bhasha Vruthams, Maathra Vruthams, and Dravida Vrithams (the last two are only approximate references). Sanskrit meters have also been used in Malayalam language, but of late, they have not been very popular (When Sanskrit meters are used in Malayalam, they undergo a change, succumbing to the flexibility of Malayalam tradition). Also, meter-free poems (Muktha-Chandass) have gained an upperhand in current times. A padyam(verse) or kavitha(poem) can be ‘read’, ‘recited’ or ‘sung’. In each of these performances, a poem may exhibit specific rhythmic patterns. Poetic meter is intimately related to such rhythmic patterns. In Malayalam, the rhythmic pattern that manifests in the ‘recital’ or ‘singing’ of the poem, is reckoned as its meter (“Vritham”). Maveli, Tharangini, Nathonnatha, Annanada, Kakali, Keka, Omanakuttan etc are some of the famous Malayalam meters. To analyse meters of Malayalam poems, we need some basic computational analysis of verses. Kavyanarthaki package caters to some of such requirements and is an ongoing project at the University of Kerala India.
2 Installing Kavyanarthaki
Kavyanarthaki is available on PyPI (Python Package Index). Installing Kavyanarthaki is very easy with pip.

Windows users with python3 installed, can install kavyanarthaki using the following command entered in the command prompt or powershell.

`pip install kavyanarthaki`

Linux users with python3 installed, can install kavyanarthaki using the following command entered in terminal

`pip3 install kavyanarthaki`

Make sure you have required permission while installing packages in Linux.

In Google colab, one can use the following command to install kavyanarthaki for a session.

` !pip install kavyanarthaki`

Another way to install kavyanarthaki 0.0.1 iis to download the following file:

[Download Kavyanarthaki-0.0.1](https://github.com/dcbfoss/vritham/releases/download/PyPI/kavyanarthaki-0.0.1-py3-none-any.whl)

Open a terminal and cd to the directory where you downloaded the above file. Then use the following command to install kavyanarthaki 0.0.1

`pip3 install kavyanarthaki-0.0.1-py3-none-any.whl`

That’s all you are now ready to go

## 2. Quick Start
### 2.1 Importing Kavyanarthaki

Importing kavyanarthaki is very easy.

`import kavyanarthaki`

That’s enough.

You can also consider storing the import into simple variable

_`import kavyanarthaki as kn`_

### 2.2 Extract syllables from Malayalam text
If you want to extract syllables from malayalam text, you can use following command:

_`import kavyanarthaki as kn`_<br>
_`syllables = kn.syllables(‘മലയാളം’)`_<br>
_`print(syllables)`_<br>

### 2.3 Laghu-Guru from Malayalam text
If you want to identify guru and laghu from malayalam text, you can use following command:

_`import kavyanarthaki as kn`_<br>
_`gl = kn.gl(‘മലയാളം’)`_<br>
_`print(gl)`_<br>
