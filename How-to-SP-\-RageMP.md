# WIP

## content.xml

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


## dlc.rpf

Add the .meta files in the following folders.

first_person.meta => dlc.rpf\common\data\effects\peds\
first_person_alternates.meta => dlc.rpf\common\data\effects\peds\
pedalternatevariations.meta => dlc.rpf\common\data\

The Folder structure should then look like this:

```
dlc.rpf\
├─ common\
│  ├─ data\
│  │  ├─ pedalternatevariations.meta
│  │  │  
│  │  ├─ effects\
│  │  │  ├─ peds\
│  │  │  │  ├─ first_person.meta
│  │  │  │  ├─ first_person_alternates.meta
├─ x64\
│  ├─ models\
│  │  ├─ cdimages\
│  │  │  ├─ NAME_male.rpf\
│  │  │  │  ├─ mp_m_freemode_01_mp_m_NAME\
│  │  │  │  │  ├─ jbib_000_u.ydd
│  │  │  │  │  ├─ jbib_diff_000_a_uni.ytd
│  │  │  │  ├─ mp_m_freemode_01_mp_m_NAME.ymt
│  │  │  ├─ NAME_female.rpf\
│  │  │  │  ├─ mp_f_freemode_01_mp_m_NAME\
│  │  │  │  │  ├─ jbib_000_u.ydd
│  │  │  │  │  ├─ jbib_diff_000_a_uni.ytd
│  │  │  │  ├─ mp_f_freemode_01_mp_m_NAME.ymt
├─ content.xml
├─ setup2.xml
```
