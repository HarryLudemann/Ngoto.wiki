# Updating PIP Module (Requires PIP Access)
Running the following commands, with a correct setup.py file present will update the module.
```
pythons setup.py sdist bdist_wheel      
twine upload dist/*     
```

# Update Rich Module
1. Download the 'rich' folder from [rich's](https://github.com/Textualize/rich) website.
2. Replace the 'rich' folder inside ngoto/core/util with the new downloaded 'rich' folder.
3. Replace all 'from rich' text with 'from ngoto.core.util.rich' to fix imports. (This is safe todo with replace text tool across project.)