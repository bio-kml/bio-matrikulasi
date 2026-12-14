---
description: "Haemoglobin, CO₂ transport, the oxygen dissociation curve and Bohr effect, chemoreceptors and stomata."
icon: heart-pulse
color: red
title: "Chapter 7: Gaseous Exchange"
outline: [2, 3]
highlighter: true
---

# Chapter 7: Gaseous Exchange

Revision notes. Tick off each learning outcome once you can answer it without looking.

<Badge type="red" text="7.1 Gaseous exchange in mammals" /> <Badge type="purple" text="7.2 Chemoreceptors" /> <Badge type="green" text="7.3 Gaseous exchange in plants" />

::: tip Accepted wording: releasing oxygen
When haemoglobin gives up its oxygen, any of these is accepted:
- **Oxyhaemoglobin dissociates to release oxygen**
- **Oxyhaemoglobin unloads oxygen**
- **Haemoglobin releases oxygen**
:::

<Topic color="red">

## 7.1 Gaseous Exchange and Control in Mammals

<Checklist title="Learning outcomes">

- (a) Describe the structure of haemoglobin and its characteristics as respiratory pigments. <Badge text="C2" />
- (b) Describe three ways of carbon dioxide transport from respiring tissues to lungs. <Badge text="C2" />
- (c) Analyse the oxygen dissociation curve of haemoglobin. <Badge text="C4" />
- (d) Compare the oxygen dissociation curve of haemoglobin and myoglobin. <Badge text="C3" />
- (e) Analyse the effect of the changes in partial pressure of carbon dioxide towards the oxygen dissociation curve (Bohr effect). <Badge text="C4" />

</Checklist>

<PriorKnowledge :items="[
  { term: 'Protein structure', note: 'A <b>quaternary structure</b> is made of more than one polypeptide chain. A <b>conjugated protein</b> has a non-protein part attached (in haemoglobin, the <b>haem</b> group).' },
  { term: 'Partial pressure and diffusion', note: 'The <b>partial pressure</b> of a gas (e.g. P<sub>O₂</sub>, in mm Hg) is a measure of how much of it there is. Gases diffuse from <b>high</b> to <b>low</b> partial pressure.' },
  { term: 'Respiration makes CO₂ (Chapter 5)', note: 'Respiring cells use O₂ and produce <b>CO₂</b>. Very active tissue (e.g. exercising muscle) uses more O₂ and makes more CO₂.' },
  { term: 'pH and H⁺', note: 'More <b>H⁺</b> means a <b>lower pH</b> (more acidic). A <b>buffer</b> takes up H⁺ to stop the pH changing.' },
  { term: 'Enzymes and shape (Chapter 4)', note: 'A protein\'s <b>shape</b> decides what it binds. <b>Carbonic anhydrase</b> is an enzyme that speeds up CO₂ + H₂O ⇌ H₂CO₃.' }
]" />

### Structure of haemoglobin

<div class="fig-row">
<Figure src="/images/ch7/haemoglobin.jpg" caption="Haemoglobin: 2 α chains and 2 β chains, each with a haem group containing iron." />
</div>

- Haemoglobin is a **conjugated protein**: it consists of **globin** and **haem**.
- It has **4 polypeptide chains**: **2 α-chains and 2 β-chains**, forming a **quaternary structure**.
- Each haemoglobin molecule contains **4 haem groups**. A haem group is a **porphyrin ring** with an **iron atom** attached.
- One haemoglobin (Hb) can carry **4 O₂ molecules**: each iron atom binds with one O₂.
- Hb can also bind small amounts of **CO₂** at the same time, at its **amino groups**.
- Hb helps to **buffer** the blood, preventing harmful changes in blood pH.

<HaemoglobinDiagram />

### Characteristics of haemoglobin as a respiratory pigment

<Steps>

1. **High affinity for O₂ when P<sub>O₂</sub> is high** (as in the lungs): O₂ binds with haemoglobin, forming **oxyhaemoglobin**.
2. **Easily releases O₂ when P<sub>O₂</sub> is low** (as in respiring tissue): **oxyhaemoglobin dissociates to release oxygen** to the cells.
3. **Cooperative binding:** when one O₂ binds to one subunit, the remaining subunits change shape slightly, **increasing** their affinity for O₂. When one O₂ is released, the other subunits change shape slightly, **reducing** their affinity for O₂.
4. One haemoglobin binds **loosely and reversibly** with **4 molecules of O₂**, forming oxyhaemoglobin.

</Steps>

$$
\mathrm{\underset{haemoglobin}{Hb} + \underset{oxygen}{4O_2} \longrightarrow \underset{oxyhaemoglobin}{HbO_2}}
$$

<StickyNote>

Each red blood cell carries roughly **270 million** haemoglobin molecules, so one cell can carry about a billion O₂ molecules.

</StickyNote>

### Three ways CO₂ is transported

| Way | About | Form |
|---|---|---|
| Dissolved in blood plasma | **10%** | dissolved CO₂ |
| Bound to the **amino group** of haemoglobin | **30%** | **carbaminohaemoglobin** |
| As **bicarbonate ions** / hydrogen carbonate ions | **70%** | **HCO₃⁻** in plasma |

<CO2TransportDiagram />

$$
\mathrm{CO_2 + H_2O \xrightarrow{\text{carbonic anhydrase}} H_2CO_3 \longrightarrow HCO_3^- + H^+}
$$

<Tabs>
<Tab label="At respiring tissue">

<Steps>

1. CO₂ from body tissues **diffuses into the interstitial fluid**, then into the **red blood cells**; some CO₂ stays **dissolved in the plasma**.
2. In the red blood cell, CO₂ **binds to the amino group of haemoglobin**, forming **carbaminohaemoglobin**.
3. CO₂ reacts with H₂O, forming **carbonic acid (H₂CO₃)**, catalysed by **carbonic anhydrase**. H₂CO₃ dissociates into **HCO₃⁻** and **H⁺**.
4. **H⁺ binds with haemoglobin**, forming **haemoglobinic acid (HHb)**, preventing a decrease in blood pH (preventing the Bohr shift). Haemoglobin acts as a **buffer**.
5. **HCO₃⁻ diffuses into the plasma** and is carried in the bloodstream to the lungs.
6. **Cl⁻ diffuses into** the red blood cell to maintain the electrochemical charge balance: the **chloride shift**.

</Steps>

</Tab>
<Tab label="At the lungs">

<Steps>

1. A **reverse process** occurs. **HCO₃⁻ diffuses back** from the plasma into the red blood cell, causing **Cl⁻ to move out**.
2. HCO₃⁻ combines with **H⁺ (released from haemoglobin)**, forming **H₂CO₃**.
3. H₂CO₃ dissociates into **CO₂ and H₂O**, catalysed by **carbonic anhydrase**.
4. CO₂ is also **unloaded from haemoglobin** and diffuses into the blood plasma.
5. CO₂ in the plasma diffuses into the **interstitial fluid**, then into the **alveolar space**, and is **expelled during exhalation**.

</Steps>

</Tab>
</Tabs>

::: tip Quick reminder: why the chloride shift?
HCO₃⁻ (negative) leaves the red blood cell, so **Cl⁻ (also negative) moves in** to keep the charges balanced. At the lungs it runs the other way.
:::

<StickyNote>

**Carbonic anhydrase** is one of the fastest enzymes known: one molecule can convert around a **million CO₂ molecules per second**.

</StickyNote>

### Oxygen dissociation curve of haemoglobin

<Definition term="Oxygen dissociation curve of haemoglobin">shows the relationship between the percentage of oxygen saturation of haemoglobin and the partial pressure of oxygen (P<sub>O₂</sub>).</Definition>

<OxygenCurveDiagram />

- The curve is **sigmoid (S-shaped)** because of the **cooperativity** of haemoglobin in binding with oxygen. It describes the changing affinity of haemoglobin for O₂ as P<sub>O₂</sub> increases.
- At **very high P<sub>O₂</sub>** (lungs), haemoglobin has a **high affinity** for O₂ and is very saturated, up to **98%**. The higher the P<sub>O₂</sub>, the higher the % saturation. Other O₂ dissolves in the plasma.
- At **low P<sub>O₂</sub>** (respiring tissues), haemoglobin has a **lower affinity** for O₂, so **oxyhaemoglobin dissociates to release oxygen**: as P<sub>O₂</sub> decreases, the % saturation decreases.
- When one O₂ is released, the shape of haemoglobin adjusts so the **other three O₂ are released more easily**. Because of this subunit cooperativity, a **slight drop in P<sub>O₂</sub>** causes a **relatively large increase in O₂ unloaded**: this is the **steepest part** of the curve.

<Flow :steps="['Low PO₂ at respiring tissue', 'Haemoglobin has a lower affinity for O₂', 'One O₂ is released; the other subunits change shape', 'The other three O₂ are released more easily', 'Oxyhaemoglobin dissociates to release oxygen to the cells']" />

#### How much O₂ is unloaded?

<StatGrid>
  <StatCard value="28%" label="unloaded at rest" note="98% − 70%" />
  <StatCard value="80%" label="unloaded during exercise" note="98% − 18%" />
</StatGrid>

::: tip Quick reminder: what "O₂ unloaded" means
O₂ unloaded is the amount of O₂ released from oxyhaemoglobin. Take the saturation at the **lungs (98%)** and subtract the saturation at the **tissues**.
:::

<NumberChallenge question="Haemoglobin is 98% saturated at the lungs and 70% saturated at tissues at rest. What percentage of O₂ is unloaded to the tissues at rest?" :answer="28" unit="%" hint="O₂ unloaded = saturation at the lungs − saturation at the tissues." working="98% − 70% = 28%" />

### Haemoglobin vs myoglobin

- **Myoglobin** is a red pigment that **stores oxygen in muscle tissue**.
- Myoglobin has a **much higher affinity** for O₂ than haemoglobin, so its curve is **to the left** of the Hb curve.
- Myoglobin only releases its O₂ when P<sub>O₂</sub> in the blood becomes **very low**.

**Similarities:** both curves show increasing saturation with O₂ when P<sub>O₂</sub> is high, and increasing dissociation of O₂ when P<sub>O₂</sub> is low.

| Differences | Myoglobin | Haemoglobin |
|---|---|---|
| Shape of curve | **hyperbolic** | **sigmoidal** |
| Cooperative binding | does not show cooperative binding | shows cooperative binding |
| O₂ per molecule | 1 O₂ with 1 myoglobin | 4 O₂ with 1 haemoglobin |
| Affinity for O₂ | higher | high (less than myoglobin) |
| Releases O₂ when P<sub>O₂</sub> is | **very low** (oxymyoglobin dissociates) | **low** (oxyhaemoglobin dissociates) |

<StickyNote>

Diving mammals such as whales and seals pack their muscles with so much **myoglobin** that the meat looks almost black. It lets them store extra O₂ for long dives.

</StickyNote>

### The Bohr effect

<Flow :steps="['Very active tissue: high rate of cellular respiration', 'Partial pressure of CO₂ increases', 'CO₂ reacts with water to form carbonic acid', 'Carbonic acid dissociates into HCO₃⁻ and H⁺', 'More H⁺ lowers the blood pH', 'Affinity of haemoglobin for O₂ decreases', 'Oxyhaemoglobin dissociates to release more O₂ to the active tissue']" />

- The partial pressure of CO₂ and the pH affect the binding and release of O₂ by haemoglobin.
- The oxygen dissociation curve **shifts to the right** because of the drop in pH. This is the **Bohr effect / Bohr shift**.
- Pick **Bohr effect** on the curve above and slide P<sub>O₂</sub> to compare pH 7.4 and pH 7.2.

::: warning Right, not left
Higher CO₂ → lower pH → **lower** affinity → curve shifts to the **right**. A curve further left (like myoglobin) means a **higher** affinity.
:::

<StickyNote>

The Bohr effect is named after **Christian Bohr**, who described it in 1904. His son was Niels Bohr, the famous physicist of the Bohr model of the atom.

</StickyNote>

### Quick check

<Quiz question="How many O₂ molecules can one haemoglobin molecule carry?" :options="['1', '2', '4', '8']" :answer="2" explain="Hb has 4 haem groups; each iron atom binds one O₂, so one Hb carries 4 O₂." />

<Quiz question="Most CO₂ (about 70%) is transported from respiring tissues to the lungs as" :options="['dissolved CO₂ in plasma', 'carbaminohaemoglobin', 'bicarbonate ions (HCO₃⁻)', 'oxyhaemoglobin']" :answer="2" explain="About 70% is carried as HCO₃⁻ in the plasma; about 30% as carbaminohaemoglobin and about 10% dissolved in plasma." />

<Quiz question="What is the chloride shift?" :options="['Cl⁻ binds to haemoglobin to release O₂', 'Cl⁻ diffuses into the red blood cell as HCO₃⁻ diffuses out, to keep the charges balanced', 'Cl⁻ is pumped out of the lungs', 'Cl⁻ reacts with CO₂ to form carbonic acid']" :answer="1" explain="As HCO₃⁻ leaves the red blood cell, Cl⁻ diffuses in to maintain the electrochemical balance." />

<Quiz question="Why is the oxygen dissociation curve of haemoglobin sigmoid?" :options="['Haemoglobin binds only one O₂', 'Cooperative binding of O₂ by the haemoglobin subunits', 'Carbonic anhydrase speeds up binding', 'Myoglobin competes for O₂']" :answer="1" explain="When one O₂ binds, the other subunits change shape and their affinity increases, giving the S-shape." />

<Quiz question="Compared with haemoglobin, the myoglobin curve is" :options="['sigmoid and to the right', 'hyperbolic and to the left', 'sigmoid and to the left', 'hyperbolic and to the right']" :answer="1" explain="Myoglobin binds 1 O₂ with no cooperative binding (hyperbolic) and has a higher affinity (to the left)." />

<Quiz question="During vigorous exercise, the oxygen dissociation curve shifts to the right because" :options="['pH rises in the muscles', 'more CO₂ lowers the blood pH, decreasing the affinity of haemoglobin for O₂', 'haemoglobin gains more haem groups', 'myoglobin releases its O₂']" :answer="1" explain="More CO₂ forms carbonic acid, releasing H⁺; the lower pH decreases Hb's affinity, so oxyhaemoglobin dissociates to release more O₂ (Bohr effect)." />

<NumberChallenge question="During exercise, haemoglobin at the tissues is 18% saturated (98% at the lungs). What percentage of O₂ is unloaded?" :answer="80" unit="%" hint="Lungs minus tissues." working="98% − 18% = 80%" />

</Topic>
<Topic color="purple">

## 7.2 Roles of Chemoreceptors in Controlling Breathing

<Checklist title="Learning outcomes">

- (a) State the types of chemoreceptor. <Badge text="C1" />
- (b) Explain the role of chemoreceptors in controlling the rate of normal breathing. <Badge text="C3" />

</Checklist>

<PriorKnowledge :items="[
  { term: 'CO₂ makes blood acidic (7.1)', note: 'CO₂ + H₂O → H₂CO₃ → HCO₃⁻ + H⁺. More CO₂ means more H⁺, so the <b>pH drops</b>.' },
  { term: 'Neurons and impulses', note: 'A <b>sensory neuron</b> detects a stimulus and sends <b>impulses</b> to the central nervous system (CNS: brain and spinal cord), which sends impulses to effectors such as muscles.' },
  { term: 'Breathing in', note: 'When the <b>diaphragm</b> and <b>external intercostal muscles</b> contract, the thoracic cavity gets bigger, its pressure falls below atmospheric pressure, and air flows in.' }
]" />

<Definition term="Chemoreceptor">a sensory receptor that responds to a chemical stimulus, such as a solute or an odorant (Solomon, 10th ed.).</Definition>

### Types of chemoreceptor

<Figure src="/images/ch7/chemoreceptors.jpg" caption="Inputs to the respiratory centres in the medulla and pons, including the central and peripheral chemoreceptors." />

<Tabs>
<Tab label="Central chemoreceptor">

- A sensory neuron located **within the CNS**, in the **medulla oblongata**.
- Detects changes in **pH in the cerebrospinal fluid** due to high CO₂ concentration in the blood.

</Tab>
<Tab label="Peripheral chemoreceptor">

- A sensory neuron located **outside the CNS**:
  - **carotid bodies**, in the walls of the carotid arteries
  - **aortic bodies**, in the walls of the aorta
- Detects changes in **pH in the blood** due to high CO₂ concentration.

</Tab>
</Tabs>

### Controlling the rate of normal breathing

<Figure src="/images/ch7/breathing-nerves.jpg" caption="The respiratory centres in the medulla send impulses down the phrenic nerve to the diaphragm and the intercostal nerves to the external intercostal muscles." />

<Flow :steps="['Decrease in pH (high CO₂)', 'Central and peripheral chemoreceptors stimulated', 'Impulses sent to the inspiratory centre in the medulla oblongata', 'Impulses to the diaphragm (phrenic nerves) and external intercostal muscles (thoracic nerves)', 'Muscles contract; thoracic cavity expands; pressure falls below atmospheric', 'Inspiration: lungs expand; breathing rate increases']" />

<Steps>

1. A **decrease in pH** stimulates the **central and peripheral chemoreceptors** to send impulses to the **inspiratory centre in the medulla oblongata**.
2. The inspiratory centre sends impulses to the **diaphragm** (via the **phrenic nerves**) and the **external intercostal muscles** (through the **thoracic nerves**).
3. The diaphragm and external intercostal muscles **contract**. The thoracic cavity **expands**, so its pressure is **lower than atmospheric pressure**.
4. **Inspiration (inhalation)** occurs and the lungs expand, **increasing the breathing rate**.
5. After several seconds, the neurons in the medulla oblongata become **inactive**. No impulses are sent to the diaphragm and external intercostal muscles, so they **relax** and **exhalation** occurs.

</Steps>

<StickyNote>

The urge to breathe when you hold your breath comes mainly from **CO₂ building up** (and the pH dropping), not from running out of oxygen.

</StickyNote>

### Quick check

<Quiz question="Where are the central chemoreceptors located?" :options="['Carotid bodies', 'Aortic bodies', 'Medulla oblongata', 'Diaphragm']" :answer="2" explain="Central chemoreceptors are in the CNS, in the medulla oblongata; carotid and aortic bodies are peripheral chemoreceptors." />

<Quiz question="What do the central chemoreceptors detect?" :options="['Changes in pH of the cerebrospinal fluid due to high CO₂ in the blood', 'Stretch of the lungs', 'Changes in blood pressure', 'Low glucose levels']" :answer="0" explain="Central chemoreceptors detect pH changes in the cerebrospinal fluid caused by high blood CO₂." />

<Quiz question="Which nerve carries impulses from the inspiratory centre to the diaphragm?" :options="['Thoracic nerve', 'Phrenic nerve', 'Vagus nerve', 'Optic nerve']" :answer="1" explain="The diaphragm is stimulated via the phrenic nerves; the external intercostal muscles via the thoracic nerves." />

<Quiz question="What happens when the neurons in the medulla oblongata become inactive?" :options="['The diaphragm contracts more strongly', 'The diaphragm and external intercostal muscles relax and exhalation occurs', 'The breathing rate increases', 'The chemoreceptors stop working']" :answer="1" explain="No impulses reach the muscles, so they relax and exhalation occurs." />

</Topic>
<Topic color="green">

## 7.3 Gaseous Exchange and Control in Plants

<Checklist title="Learning outcomes">

- (a) Describe the regulation of stomatal opening and closing based on potassium ion accumulation. <Badge text="C2" />

</Checklist>

<PriorKnowledge :items="[
  { term: 'Osmosis and water potential', note: 'Water moves by <b>osmosis</b> from a region of <b>higher</b> water potential to <b>lower</b> water potential. Adding solutes (e.g. K⁺) <b>lowers</b> water potential.' },
  { term: 'Hypertonic and hypotonic', note: 'A <b>hypertonic</b> cell has more solutes than its surroundings, so water moves in. A <b>hypotonic</b> cell has fewer, so water moves out.' },
  { term: 'Turgid vs flaccid', note: 'A plant cell full of water is <b>turgid</b>; one that has lost water is <b>flaccid</b>.' },
  { term: 'Proton pumps (Chapter 5 and 6)', note: 'A proton pump uses energy to move <b>H⁺</b> across a membrane, building a gradient, like the H⁺ gradient used in chemiosmosis.' },
  { term: 'Why stomata matter (Chapter 6)', note: 'Stomata let <b>CO₂ in</b> for photosynthesis but also let <b>water vapour out</b> (transpiration).' }
]" />

### Structure of a guard cell

<Figure src="/images/ch7/guard-cell.jpg" caption="A pair of guard cells around a stoma, with radially oriented cellulose microfibrils, nucleus, vacuole and chloroplasts." />

- **Thicker inner wall** and **thinner outer wall**; the guard cell **has chloroplasts**.
- The thin outer walls expand easily, so the guard cells **bow outward** when they are **turgid**.
- **Function:** regulate the **opening and closing** of the stoma.

### Opening and closing of stomata

<StomataDiagram />

<Tabs>
<Tab label="Opening (day)">

<Steps>

1. During the **daytime**, **blue light activates the proton pump**.
2. **H⁺ is pumped out** of the guard cell, creating an **electrochemical gradient** across the plasma membrane of the guard cell.
3. **K⁺ diffuses into the guard cell** through specific membrane channels, so the K⁺ concentration in the guard cells **increases**.
4. The guard cells become **hypertonic**, which **reduces their water potential**.
5. Water from the subsidiary cells **diffuses into the guard cells by osmosis**.
6. The guard cells become **more turgid**, causing the **stomata to open**.

</Steps>

</Tab>
<Tab label="Closing (night)">

<Steps>

1. During the **night time**, the **proton pump is inactivated**.
2. **K⁺ diffuses out** of the guard cells into the subsidiary cells.
3. The guard cells become **hypotonic** and their **water potential increases**.
4. Water **diffuses out of the guard cells by osmosis** into the subsidiary cells.
5. The guard cells become **less turgid (flaccid)**, causing the **stomata to close**.

</Steps>

</Tab>
</Tabs>

<Flow :steps="['Blue light: proton pump on, H⁺ out', 'K⁺ in, guard cell water potential falls', 'Water in by osmosis', 'Guard cells turgid, bow outward', 'Stoma opens']" />

::: tip Remember the order: H → K → W
**H**⁺ out, then **K**⁺ in, then **W**ater in (opening). At night it reverses: K⁺ out, then water out.
:::

<StickyNote>

**Stoma** comes from the Greek word for **mouth**: a pair of guard cells really does look like a pair of lips.

</StickyNote>

### Quick check

<Quiz question="What activates the proton pump in guard cells during the day?" :options="['Red light', 'Blue light', 'High CO₂', 'Darkness']" :answer="1" explain="During daytime, blue light activates the proton pump, which pumps H⁺ out of the guard cell." />

<Quiz question="Why does water enter the guard cells when the stoma opens?" :options="['K⁺ moves in, lowering the water potential of the guard cells', 'K⁺ moves out, raising the water potential', 'H⁺ moves in by osmosis', 'The proton pump pumps water in']" :answer="0" explain="K⁺ accumulation makes the guard cells hypertonic with a lower water potential, so water enters by osmosis." />

<Quiz question="Why do turgid guard cells bow outward?" :options="['Their inner walls are thinner', 'Their outer walls are thinner and expand easily', 'They lose chloroplasts', 'K⁺ makes the walls dissolve']" :answer="1" explain="The thin outer walls expand more easily than the thick inner walls, so the cells bow outward and the stoma opens." />

</Topic>
<Topic color="red">

## Quick revision: key terms

Click a card to flip it; use the arrows to move on.

<Flashcards :cards="[
  { front: 'Structure of haemoglobin', back: 'Conjugated protein (globin + haem); 2 α + 2 β chains (quaternary); 4 haem groups, each a porphyrin ring with iron; carries 4 O₂.' },
  { front: 'Cooperative binding', back: 'One O₂ binding makes the other subunits change shape and increase their affinity; one O₂ released reduces their affinity.' },
  { front: '3 ways of CO₂ transport', back: 'About 10% dissolved in plasma; about 30% as carbaminohaemoglobin; about 70% as HCO₃⁻.' },
  { front: 'Carbonic anhydrase', back: 'Catalyses CO₂ + H₂O → H₂CO₃ in red blood cells (and the reverse at the lungs).' },
  { front: 'Chloride shift', back: 'Cl⁻ diffuses into the red blood cell as HCO₃⁻ diffuses out, keeping the charges balanced.' },
  { front: 'Haemoglobinic acid (HHb)', back: 'Formed when H⁺ binds to haemoglobin; Hb acts as a buffer, preventing a drop in blood pH.' },
  { front: 'Shape of the Hb curve', back: 'Sigmoid, due to cooperative binding. Myoglobin: hyperbolic, to the left (higher affinity).' },
  { front: 'O₂ unloaded at rest vs exercise', back: 'Rest: 98% − 70% = 28%. Exercise: 98% − 18% = 80%.' },
  { front: 'Bohr effect', back: 'More CO₂ → lower pH → lower Hb affinity for O₂ → curve shifts right → more O₂ released to active tissue.' },
  { front: 'Central vs peripheral chemoreceptors', back: 'Central: medulla oblongata, pH of cerebrospinal fluid. Peripheral: carotid and aortic bodies, pH of blood.' },
  { front: 'Stomata opening', back: 'Blue light → proton pump → H⁺ out → K⁺ in → water potential falls → water in by osmosis → turgid → open.' },
  { front: 'Stomata closing', back: 'Night → pump off → K⁺ out → water potential rises → water out by osmosis → flaccid → closed.' }
]" />

</Topic>
