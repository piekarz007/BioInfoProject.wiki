#**Module for [PDBe](http://www.ebi.ac.uk/pdbe/node/1) and [RNACentral](http://rnacentral.org/)**

***
Module offers 17 ways for search PDB and 13 for RNACentral

***

#Simple search PDBe
Input: 4 character name of pdb structure,
Output: Basic information about molecule

```python 
def get_summary_info(id):
    """"
    This call provides a summary of properties of a PDB entry,
    such as the title of the entry, list of depositors,
    date of deposition, date of release, date of latest revision,
    experimental method, list of related entries in case split entries, etc.

    :param id:  String - 4-character PDB id code.
    :return:entry_authors, number_of_entities, title, processing_site, deposition_date, split_entry, revision_date,
    assemblies, experimental_method, related_structures, deposition_site, release_date, experimental_method_class
    """
    path_url = 'http://www.ebi.ac.uk/pdbe/api/pdb/entry/summary/'
    url = path_url + format(id)
    try:
        request = urllib.request.Request(url)
        temp = urllib.request.urlopen(request)
        result = temp.read()
        result = result.decode('unicode_escape')
        assert result
        result = json.loads(result)
        result = json.dumps(result, indent=4)
        root = tk.Tk()
        root.withdraw()
        file_path = filedialog.asksaveasfilename()
        if file_path:
        file = open(file_path + '.txt', 'w')
        file.write(result)
        file.close
        return result
    except urllib.error.HTTPError as err:
        if err.code == 404:
            print('ID not found')
        else:
            print('Invalid Input')
```
***

#Simple search RNACentral
Input: RNACentral ID,
Output: Information about structure

```python 
def information_RNACentral(id):
    """"
        This call provides a summary of properties of a RNACentral entry,
        such as the title of the entry, number of entities,
        date of deposition, revision date, release date,
        experimental method, list of related entries in case split entries, etc.

        :param id:  String - 4-character RNACentral id code.
        :return:publications, xrefs, length, rnacentral_id, url, sequence, md5
    """
    path_url = 'http://rnacentral.org/api/v1/rna/'
    url = path_url + format(id)
    try:
        request = urllib.request.Request(url)
        temp = urllib.request.urlopen(request)
        result = temp.read()
        result = result.decode('unicode_escape')
        assert result
        result = json.loads(result)
        result = json.dumps(result, indent=4)
        root = tk.Tk()
        root.withdraw()
        file_path = filedialog.asksaveasfilename()
        if file_path:
            file = open(file_path + '.txt', 'w')
            file.write(result)
            file.close
        return result
    except:
        print('Invalid Input')

```


#**Requirements**
* python 3.*
* use this imports
```python 
import hashlib
import requests
import urllib.request
import json
import tkinter as tk
from tkinter import filedialog
```

***

#**Documentation**
Docs in PDBe_module.py and RNACentral_module.py
***
#**Licence**
Software is distributed under the MIT Licence.




