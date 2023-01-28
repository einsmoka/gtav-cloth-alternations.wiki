Some may know that some gta backpacks don't show with addon clothes.

## Why?

Some Backpacks (Duffelbag for example) have a empty base model. This causes to think, that the backpacks wont show. But this is wrong.
The Backpacks use Alternate models to avoid clipping and better fitting for various of clothing combinations. 
This is noticeable when looking at the files.
Like this:

Typically:
```
hand_000_u.ydd
hand_diff_000_a_uni.ytd
[...]
```



"Invisible":
```
hand_000_u.ydd
hand_000_u_1.ydd
...
hand_000_u_28.ydd
hand_diff_000_a_uni.ytd
[...]
```

When looking at the _x files it is visible, that the models slightly change from number to number. Sometimes more or less.
Some are for Naked, Hoodie, Jacket, with Armor, With Radio ... some models are only used for 1 specific Heist outfit.

So there is a fitting model for everyone for every purpose.

so...

## How to fix that?

### Method 1 : easy
`Replace`


Just replace the affected backpacks with one of its alternate models.

I recommend the alternations around ~16. Those models (most of the time) have a wider belt, so its a good universal model.

___

### Method 1 : advanced
`Setup meta file`

In the pedalternatevariations.meta you have to add each affected Backpack model. But each alternation ( _x value) on its own. 
And then add the < sourceAssets > to each alternation on which clothing you want it to show.
In the < sourceAssets > you have to add your custom clothing DlcName, which compontent and id (because it isn't limited to tops, you can use it from head, hair up to Props) 

Here is an universal template which i use:

_!Keep in mind to this template just contains the setup for just 1 add-on top. If you have 128 Tops you need to have the < sourceAssets > 128 times, from 0 to 127!_

```
        <Item>
            <name>mp_f_freemode_01</name>
            <switches>
                <Item>
                    <dlcNameHash>female_heist</dlcNameHash> <!-- Green Heist Duffelbag empty -->
                    <component value="5" />
                    <index value="0" />
                    <alt value="19" />
                    <sourceAssets>
                        <Item>
                            <dlcNameHash>mp_f_INSERTNAME</dlcNameHash>
                            <component value="11" />
                            <index value="0" />
                        </Item>
                    </sourceAssets>
                </Item>
                <Item>
                    <dlcNameHash>female_heist</dlcNameHash> <!-- Green Heist Duffelbag filled -->
                    <component value="5" />
                    <index value="1" />
                    <alt value="19" />
                    <sourceAssets>
                        <Item>
                            <dlcNameHash>mp_f_INSERTNAME</dlcNameHash>
                            <component value="11" />
                            <index value="0" />
                        </Item>
                    </sourceAssets>
                </Item>
                <Item>
                    <dlcNameHash>female_heist</dlcNameHash> <!-- Black Heist Duffelbag empty -->
                    <component value="5" />
                    <index value="4" />
                    <alt value="19" />
                    <sourceAssets>
                        <Item>
                            <dlcNameHash>mp_f_INSERTNAME</dlcNameHash>
                            <component value="11" />
                            <index value="0" />
                        </Item>
                    </sourceAssets>
                </Item>
                <Item>
                    <dlcNameHash>female_heist</dlcNameHash> <!-- Black Heist Duffelbag filled -->
                    <component value="5" />
                    <index value="5" />
                    <alt value="19" />
                    <sourceAssets>
                        <Item>
                            <dlcNameHash>mp_f_INSERTNAME</dlcNameHash>
                            <component value="11" />
                            <index value="0" />
                        </Item>
                    </sourceAssets>
                </Item>
                <Item>
                    <dlcNameHash>mp_f_heist3</dlcNameHash> <!-- Black colored Heist Duffelbag empty -->
                    <component value="5" />
                    <index value="0" />
                    <alt value="19" />
                    <sourceAssets>
                        <Item>
                            <dlcNameHash>mp_f_INSERTNAME</dlcNameHash>
                            <component value="11" />
                            <index value="0" />
                        </Item>
                    </sourceAssets>
                </Item>
                <Item>
                    <dlcNameHash>mp_f_heist3</dlcNameHash> <!-- Black colored Heist Duffelbag filled -->
                    <component value="5" />
                    <index value="1" />
                    <alt value="19" />
                    <sourceAssets>
                        <Item>
                            <dlcNameHash>mp_f_INSERTNAME</dlcNameHash>
                            <component value="11" />
                            <index value="0" />
                        </Item>
                    </sourceAssets>
                </Item>
                <Item>
                    <dlcNameHash>mp_f_heist4</dlcNameHash> <!-- Designer Heist Duffelbag empty -->
                    <component value="5" />
                    <index value="0" />
                    <alt value="19" />
                    <sourceAssets>
                        <Item>
                            <dlcNameHash>mp_f_INSERTNAME</dlcNameHash>
                            <component value="11" />
                            <index value="0" />
                        </Item>
                    </sourceAssets>
                </Item>
                <Item>
                    <dlcNameHash>mp_f_heist4</dlcNameHash> <!-- Designer Heist Duffelbag filled -->
                    <component value="5" />
                    <index value="1" />
                    <alt value="19" />
                    <sourceAssets>
                        <Item>
                            <dlcNameHash>mp_f_INSERTNAME</dlcNameHash>
                            <component value="11" />
                            <index value="0" />
                        </Item>
                    </sourceAssets>
                </Item>
[...]
```

```
        <Item>
            <name>mp_m_freemode_01</name>
            <switches>
                <Item>
                    <dlcNameHash>male_heist</dlcNameHash> <!-- Green Heist Duffelbag empty -->
                    <component value="5" />
                    <index value="0" />
                    <alt value="17" />
                    <sourceAssets>
                        <Item>
                            <dlcNameHash>mp_m_INSERTNAME</dlcNameHash>
                            <component value="11" />
                            <index value="0" />
                        </Item>
                    </sourceAssets>
                </Item>
                <Item>
                    <dlcNameHash>male_heist</dlcNameHash> <!-- Green Heist Duffelbag filled -->
                    <component value="5" />
                    <index value="1" />
                    <alt value="17" />
                    <sourceAssets>
                        <Item>
                            <dlcNameHash>mp_m_INSERTNAME</dlcNameHash>
                            <component value="11" />
                            <index value="0" />
                        </Item>
                    </sourceAssets>
                </Item>
                <Item>
                    <dlcNameHash>male_heist</dlcNameHash> <!-- Black Heist Duffelbag empty -->
                    <component value="5" />
                    <index value="4" />
                    <alt value="17" />
                    <sourceAssets>
                        <Item>
                            <dlcNameHash>mp_m_INSERTNAME</dlcNameHash>
                            <component value="11" />
                            <index value="0" />
                        </Item>
                    </sourceAssets>
                </Item>
                <Item>
                    <dlcNameHash>male_heist</dlcNameHash> <!-- Black Heist Duffelbag filled -->
                    <component value="5" />
                    <index value="5" />
                    <alt value="17" />
                    <sourceAssets>
                        <Item>
                            <dlcNameHash>mp_m_INSERTNAME</dlcNameHash>
                            <component value="11" />
                            <index value="0" />
                        </Item>
                    </sourceAssets>
                </Item>
                <Item>
                    <dlcNameHash>mp_m_heist3</dlcNameHash> <!-- Black colored Heist Duffelbag empty -->
                    <component value="5" />
                    <index value="0" />
                    <alt value="17" />
                    <sourceAssets>
                        <Item>
                            <dlcNameHash>mp_m_INSERTNAME</dlcNameHash>
                            <component value="11" />
                            <index value="0" />
                        </Item>
                    </sourceAssets>
                </Item>
                <Item>
                    <dlcNameHash>mp_m_heist3</dlcNameHash> <!-- Black colored Heist Duffelbag filled -->
                    <component value="5" />
                    <index value="1" />
                    <alt value="17" />
                    <sourceAssets>
                        <Item>
                            <dlcNameHash>mp_m_INSERTNAME</dlcNameHash>
                            <component value="11" />
                            <index value="0" />
                        </Item>
                    </sourceAssets>
                </Item>
                <Item>
                    <dlcNameHash>mp_m_heist4</dlcNameHash> <!-- Designer Heist Duffelbag empty -->
                    <component value="5" />
                    <index value="0" />
                    <alt value="17" />
                    <sourceAssets>
                        <Item>
                            <dlcNameHash>mp_m_INSERTNAME</dlcNameHash>
                            <component value="11" />
                            <index value="0" />
                        </Item>
                    </sourceAssets>
                </Item>
                <Item>
                    <dlcNameHash>mp_m_heist4</dlcNameHash> <!-- Designer Heist Duffelbag filled -->
                    <component value="5" />
                    <index value="1" />
                    <alt value="17" />
                    <sourceAssets>
                        <Item>
                            <dlcNameHash>mp_m_INSERTNAME</dlcNameHash>
                            <component value="11" />
                            <index value="0" />
                        </Item>
                    </sourceAssets>
                </Item>
[...]
```