# Updating PIP Module (Requires Access)
Running the following commands, with a correct setup.py file present will update the module.
```
pythons setup.py sdist bdist_wheel      
twine upload dist/*     
```