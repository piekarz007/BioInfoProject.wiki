#**Module for [PDB](http://www.rcsb.org/) and [RNACentral](http://rnacentral.org/)**

***
Module offers 6 ways to search PDB and 4 to RNACentral

***

#Simple search pdb
Input: 4 character name of pdb structure,
Output: Basic information about molecule

`def information(id, path_url='http://www.rcsb.org/pdb/rest/describeMol?structureId='):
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
    return out`

