# voffsets_api_wrapper

cool wrapper for https://voffsets[.]pages[.]dev/ because voffsets doesnt really wanna give me the raw offsets directly (or i just cant find them and this is the easy way [?])

api:
https://yub-x.xo.je/api/voffsets_api_wrapper

endpoints:

```php
'dumper'           => 'offsets.hpp',
'fflags'           => 'FFlags.hpp',
'external'         => 'ClassOffsets.hpp',
'new_offsets'      => 'New_Offsets.hpp',
'luac_functions'   => 'LuaAllFunctions_ASM.hpp',
'raknet'           => 'RakNetOffsets.hpp',
'vm_structs'       => 'VMStructs.hpp',
'vm_values'        => 'VMValues.hpp',
'external_fake'    => 'External.hpp',
'internal_globals' => 'InternalGlobals.hpp',
```

example:

```
https://yub-x.xo.je/api/voffsets_api_wrapper/?yoooooo=fflags
```

another example:

```
https://yub-x.xo.je/api/voffsets_api_wrapper/?yoooooo=new_offsets
```
^^ deafults to new_offsets

- this doesnt use browser automation so its kinda fast

~ https://yub-x.xo.je
