# importCIF

```python
importCIF(ciffile, mag_ion, Zaxis = None, Yaxis = None, LS_Coupling = None,
                crystalImage=False, NumIonNeighbors=1, ForceImaginary=False)
```

Create a point charge model from a .cif file.

## Parameters

* `cif_file`: cif file location
* `mag_ion`: which ion to treat as the central magnetic ion
* `Zaxis`: optional, list `[a, b, c]` defining the desired z axis for the point charge model (using unit cell axes). If `None`, the axis with the highest rotational symmetry is chosen.
* `Yaxis`: optional, list `[a, b, c]` defining the desired y axis (using unit cell axes). If `None`, a mirror plane with the normal orthogonal to `Zaxis` (if one exists) is chosen.
* `LS_Coupling`: optional, float, spin-orbit coupling of the magnetic ion. If None, PyCrystalField will compute in the J basis. If not None, PyCrystalField will compute in the LS basis.
* `crystalImage`: optional, boolean, whether to export a sketch of the ligand environment and the defined axes. Default: False.
* `NumIonNeighbors`: optional, int, number of nearest neighbor groups to include in the point charge model. If the first six nearest neighbors are all oxygen ions, these are considered as a group. If the next nearest neighbors are two Zn ions, these are considered as a group. etc. Default: 1.
* `ForceImaginary`: optional, boolean, force PyCrystalField to include the -m terms in the point charge model (can be useful for comparing two ion sites with different symmetry). Default: False.


## Returns

* `Lig`: a `Ligands` object used to make the point charge model. (For most purposes, this can be ignored.)
* `PCM`: a `CFLevels` object. 

## Examples:
```python
>>> import PyCrystalField as cef
>>> YTOLig, Yb = cef.importCIF('yto.cif','Yb1')
```

```python
>>> import PyCrystalField as cef
>>> YTOLig, Yb = cef.importCIF('yto.cif','Yb1', Zaxis = [1,1,0])
```