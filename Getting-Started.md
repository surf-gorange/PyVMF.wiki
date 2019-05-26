# Installation

Install by using either pip: `pip install pyvmf`

or by adding `PyVMF.py` to your project directory.

---

# Examples

Once in python:

```python
import PyVMF

v = PyVMF.load_vmf("test.vmf")

v.visgroups.new_visgroup("abcd")

for solid in v.get_solids():
    if solid.has_texture("tools/toolsnodraw"):
        solid.move(0, 0, 64)
        v.add_to_visgroup("abcd", solid)
        
v.export("test2.vmf")
```

This snippet moves every solid that has the `nodraw` texture up 64 units and adds it to the `abcd` visgroup. It's then exported as `test2.vmf`

---

```python
import PyVMF
import math

v = PyVMF.load_vmf("test.vmf")

for solid in v.get_all_from_visgroup("exampleVisgroup"):
    for i in range(150):
        c = solid.copy()
        c.move(384, 0, 0)
        v.add_solids(c)

center = Vertex(0, 0, 0)

for i, solid in enumerate(v.get_solids()):
    solid.move(128, 0, math.cos(j*3))
    solid.rotate_y(center, j*3)
        
v.export("test2.vmf")
```
This snippet takes solids from the visgroup `exampleVisgroup`, makes 150 copies, then rotates them all around the center of the map in a circle.

# Important Note

Almost everything can be accessed as class variables, `v.versioninfo.mapversion` for example, but if the variable can't be found, even though it should exist, you can check the `dic` dictionary, which gathers all variables that haven't been coded in, this is especially important for Entities (because there are so many different ones), so to access it's variables, using `e` as example of an entity: `e.dic["target_name"]`


