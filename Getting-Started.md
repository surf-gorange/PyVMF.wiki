Install by using either pip: `pip install pyvmf`

or by adding `PyVMF.py` to your project directory.

---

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