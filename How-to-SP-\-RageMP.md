# WIP

## content.xml

Add following lines in the < dataFiles >  &  < contentChangeSets > section.

So it kinda should look like this:


< dataFiles > - Section

```
[...]
  <dataFiles>
    <Item>
      <filename>dlc_NAME:/common/data/effects/peds/first_person.meta</filename>
      <fileType>PED_FIRST_PERSON_ASSET_DATA</fileType>
      <overlay value="false" />
      <disabled value="true" />
      <persistent value="false" />
    </Item>
    <Item>
      <filename>dlc_NAME:/common/data/effects/peds/first_person_alternates.meta</filename>
      <fileType>PED_FIRST_PERSON_ALTERNATE_DATA</fileType>
      <overlay value="false" />
      <disabled value="true" />
      <persistent value="false" />
    </Item>
    <Item>
      <filename>dlc_NAMECRC:/common/data/pedalternatevariations.meta</filename>
      <fileType>ALTERNATE_VARIATIONS_FILE</fileType>
      <overlay value="false" />
      <disabled value="true" />
      <persistent value="false" />
    </Item>
  </dataFiles>
```


< contentChangeSets >  - Section

```
[...]
      <filesToEnable>
        <Item>dlc_NAME:/common/data/effects/peds/first_person.meta</Item>
        <Item>dlc_NAME:/common/data/effects/peds/first_person_alternates.meta</Item>
        <Item>dlc_NAMECRC:/common/data/pedalternatevariations.meta</Item>
      </filesToEnable>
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
