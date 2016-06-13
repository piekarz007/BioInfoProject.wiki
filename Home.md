#**Module for [PDBe](http://www.ebi.ac.uk/pdbe/node/1) and [RNACentral](http://rnacentral.org/)**

***
#**Usage**
Module offers 17 ways for search PDB and 13 for RNACentral

***
#**PDBe module description**
In this module i use simple request API. Every function is in detail described in PDBe_module.py file.   
Output of each function is a OrderedDictionary. User can decide if want to save the file or show on console.
If input is incorrect then the output is 'Invalid Input' or 'Not Found'.   
**For example:**   
**get_summary_info**(2asc, 'false','true'):   
**2asc** - 4-character PDBe id code.   
**'false'** - 'true' if you want to save output to file, 'false'(default) not saving output   
**'true'** - 'true' if you want to show output in console, 'false'(default) not showing output   

**Output:**
```python 
{
  "2asc": [
    {
      "processing_site": "PDBJ",
      "deposition_site": "RCSB",
      "release_date": "20060905",
      "title": "Scorpion toxin LQH-alpha-IT",
      "related_structures": [],
      "experimental_method": [
        "X-ray diffraction"
      ],
      "deposition_date": "20050823",
      "entry_authors": [
        "Kahn, R.",
        "Karbat, I.",
        "Gurevitz, M.",
        "Frolow, F."
      ],
      "assemblies": [
        {
          "form": "homo",
          "preferred": true,
          "assembly_id": "1",
          "name": "monomer"
        }
      ],
      "split_entry": [],
      "experimental_method_class": [
        "x-ray"
      ],
      "revision_date": "20090224",
      "number_of_entities": {
        "dna": 0,
        "polypeptide": 1,
        "rna": 0,
        "dna/rna": 0,
        "other": 0,
        "sugar": 0,
        "water": 1,
        "ligand": 8
      }
    }
  ]
}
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




