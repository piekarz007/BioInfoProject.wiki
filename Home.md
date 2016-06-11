#**Module for [PDB](http://www.rcsb.org/) and [RNACentral](http://rnacentral.org/)**

***
Module offers 6 ways to search PDB and 4 to RNACentral

***

#Simple search PDB
Input: 4 character name of pdb structure,
Output: Basic information about molecule

```python 
def information(id, path_url='http://www.rcsb.org/pdb/rest/describeMol?structureId='):
    url = path_url + id
    request = urllib.request.Request(url)
    temp = urllib.request.urlopen(request)
    result = temp.read()
    assert result
    out = xmltodict.parse(result, process_namespaces=True)
    return out

def show_information(id):
    out = information(id, path_url='http://www.rcsb.org/pdb/rest/describeMol?structureId=')
    out = json.dumps(out, indent=4)
    return out
```
***

#Simple search RNACentral
Input: RNACentral ID,
Output: Information about structure

```python 
def information_RNACentral(id):
    path_url = 'http://rnacentral.org/api/v1/rna/'
    url = path_url + id
    try:
        request = urllib.request.Request(url)
        temp = urllib.request.urlopen(request)
        result = temp.read()
        result = result.decode('unicode_escape')
        assert result
        result = json.loads(result)
        result = json.dumps(result, indent=4)
        return result
    except:
        print('Invalid Input')

```


#**Requirements**
* python 3.*
* use this imports
```python 
import xmltodict
from bs4 import BeautifulSoup
import urllib.request
import json
import hashlib
```

***

#**Documentation**
Documentation is available at
***
#**Licence**
Software is distributed under the MIT Licence.




