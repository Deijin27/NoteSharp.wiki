# Rock Fact File Example

You can use templates to separate visuals from content, then reuse the same visuals for many different sets of data. This example will cover how to create a fact file template, here for rocks, and reuse it for data on multiple different rocks types.

First create a fact file template, setting the defaults to data on Magnesite so you can see how it looks while designing just by clicking the preview button.

```
# <di name "Magnesite"> - <di "chemical formula" "MgCO<sub>3</sub>">

*Chemical Group: <di "chemical group" "Carbonate"/>*

<di description> Magnesite is a simple magnesium carbonate. It occurrs as a secondary replacement 
vein mineral in ultramafic rocks altered by fluids; it also sometimes forms significant bodies of 
magnesite-rich rock by metasomatic replacement of original sedimentary dolomite and limestone adjacent
to intrusive igneous rocks. Crystalline forms are rare and in its normal massive white form it closely 
resembles the rock chalk, but is somewhat harder than calcite.</di>

<img src="<di "image source" "magnesite.png" />"/>

| Characteristic | Value |
| -------------- | ----- |
| Crystal System | <di "crystal system" "Hexagonal" /> |
| Colour         | <di color "White, greyish or brownish; chalky" /> |
| Where          | <di where "Hydrothermal" /> |
| Abundance      | <di abundance "Restricted" /> |
| Form           | <di form "Usually massive, fibrous or granular; rare crystals similar to dolomite" /> |
| Cleavage       | <di cleavage "Perfect" /> |
| Hardness       | <di hardness "3.5-4.5" /> |
| SG             | <di SG "3" /> |
| Lustre         | <di lustre "Fibrous earthy; crystals vitreous"/> |
| Transparency   | <di transparency "Transparent to opaque" /> |
| Tests          | <di tests "Flat conchoidal fracture. Dissolves slowly in dilute HCl. White streak"/> |
| Lookalikes     | <di lookalikes "Chalk" /> |
```

Then create a dataset with keys matching that template.

This dataset will look like this:

```
<di name>Magnesite</di>

<di "chemical formula">MgCO<sub>3</sub></di>

<di "chemical group">Carbonate</di>

<di description> Magnesite is a simple magnesium carbonate. It occurrs as a secondary replacement vein 
mineral in ultramafic rocks altered by fluids; it also sometimes forms significant bodies of magnesite-rich 
rock by metasomatic replacement of original sedimentary dolomite and limestone adjacent to intrusive igneous 
rocks. Crystalline forms are rare and in its normal massive white form it closely resembles the rock chalk, 
but is somewhat harder than calcite.</di>

<di "image source">magnesite.png</di>

<di "crystal system">Hexagonal</di>

<di color>White, greyish or brownish; chalky</di>

<di where >Hydrothermal</di>

<di abundance>Restricted</di>

<di form>Usually massive, fibrous or granular; rare crystals similar to dolomite</di>

<di cleavage>Perfect</di>

<di hardness>3.5-4.5</di>

<di SG>3</di>

<di lustre>Fibrous earthy; crystals vitreous</di>

<di transparency>Transparent to opaque</di>

<di tests>Flat conchoidal fracture. Dissolves slowly in dilute HCl. White streak</di>

<di lookalikes>Chalk</di>

```

Now that's your file for magnesite. You can make a new dataset file for Malachite. Just paste that into a new file and go through editing the values.

```
<di name>Malachite</di>

<di "chemical formula"
>Cu<sub>2</sub>CO<sub>3</sub>(OH)<sub>2</sub><
/di>

<di "chemical group">Carbonate</di>

<di description>The attractive green colours of malachite are distinctive, and it is often polished as an ornament. 
It is perhaps the best known copper carbonate mineral. Its bright green colours have been used as a pigment. 
The colour banding represents successive growth from hydrothermal fluids, in veins and in the oxidised zeone of 
copper deposits. It often occurs with azurite, chrysocolla, chalcocite and other secondary copper minerals.</di>

<di "image source">malachite.png</di>

<di "crystal system">Monoclinic</di>

<di color>Bright green, often banded</di>

<di where >Hydrothermal</di>

<di abundance>Common</di>

<di form>Usually massive, encrusting, stalactitic with smooth botryoidal surface; internally fibrous, compact or earthy.</di>

<di cleavage>Perfect</di>

<di hardness>3.5-4</di>

<di SG>3.9</di>

<di lustre>Silky to earthy</di>

<di transparency>Translucent (crystals) to opaque</di>

<di tests>Flat conchoidal fracture. Green streak</di>

<di lookalikes>Chrysocolla</di>

```

Now if your file system looked like this

```
Root Folder > Rock Facts > Template
                         > Datasets > Magnesite
                                    > Malachite
                         > Fact Files > Magnesite
                                      > Malachite

```

Now to use the template you can go into the Fact Files folder, and set the content of the magnesite file to:

```
<ti "../Template" "../Datasets/Magnesite" />
```

Click preview and you should see the rendered magnesite.

Same for malachite

```
<ti "../Template" "../Datasets/Malachite" />
```

Now, if you want to edit how if looks, you can edit the template and it will change for all of them. 