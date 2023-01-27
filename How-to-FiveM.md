
## fxmanifest.lua

Add those lines to your `files {` section.

So it kinda should look like this:

```
files {
  'mp_m_freemode_01_mp_m_NAME.meta'
  'mp_f_freemode_01_mp_m_NAME.meta'
}

data_file 'SHOP_PED_APPAREL_META_FILE' 'mp_m_freemode_01_mp_m_NAME.meta'
data_file 'SHOP_PED_APPAREL_META_FILE' 'mp_f_freemode_01_mp_m_NAME.meta'
data_file 'PED_FIRST_PERSON_ASSET_DATA' 'first_person.meta'
data_file 'PED_FIRST_PERSON_ALTERNATE_DATA' 'first_person_alternates.meta'
data_file 'ALTERNATE_VARIATIONS_FILE' 'pedalternatevariations.meta'
```


## Ressource folder

Add the .meta files here.

The Folder structure should then look like this:

```
NAME/
├─ fxmanifest.lua
├─ mp_m_freemode_01_mp_m_NAME.meta
├─ mp_f_freemode_01_mp_f_NAME.meta
├─ first_person.meta
├─ first_person_alternates.meta
├─ pedalternatevariations.meta
│
├─ stream/
│  │  ├─ mp_m_freemode_01_mp_m_NAME/
│  │  │  ├─ jbib_000_u.ydd
│  │  │  ├─ jbib_diff_000_a_uni.ytd
│  │  ├─ mp_m_freemode_01_mp_m_NAME.ymt
│  │  ├─ mp_f_freemode_01_mp_f_NAME/
│  │  │  ├─ jbib_000_u.ydd
│  │  │  ├─ jbib_diff_000_a_uni.ytd
│  │  ├─ mp_f_freemode_01_mp_f_NAME.ymt

```
