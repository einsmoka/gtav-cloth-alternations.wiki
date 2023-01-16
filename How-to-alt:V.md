## resource.toml

No specific changes needed.

## stream.toml

Add those lines to your `meta: {` section.

So it kinda should look like this:

```
meta: {
  stream/mp_m_freemode_01_mp_m_NAME.meta: SHOP_PED_APPAREL_META_FILE
  stream/mp_f_freemode_01_mp_m_NAME.meta: SHOP_PED_APPAREL_META_FILE 
  stream/pedalternatevariations.meta: ALTERNATE_VARIATIONS_FILE
  stream/first_person_alternates.meta: PED_FIRST_PERSON_ALTERNATE_DATA
  stream/first_person.meta: PED_FIRST_PERSON_ASSET_DATA
}
```


## Stream folder

Add the .meta files here.