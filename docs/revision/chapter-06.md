---
description: "Light-dependent reactions, the Calvin cycle, photorespiration and C₄ / CAM carbon fixation."
icon: sun
color: green
title: "Chapter 6: Photosynthesis"
outline: [2, 3]
highlighter: true
---

# Chapter 6: Photosynthesis

Revision notes. Tick off each learning outcome once you can answer it without looking.

<Badge type="green" text="6.1 Overview" /> <Badge type="olive" text="6.2 Pigments" /> <Badge type="teal" text="6.3 Light-dependent reaction" /> <Badge type="blue" text="6.4 Calvin cycle" /> <Badge type="yellow" text="6.5 C₄ and CAM" />

::: tip Chapter 5 in reverse
Photosynthesis is a lot like respiration run backwards. Respiration **breaks down** glucose and releases energy; photosynthesis **builds** glucose using light energy. You will meet old friends from Chapter 5 here: an electron transport chain, **chemiosmosis**, **ATP synthase**, G3P and 1,3-bisphosphoglycerate.
:::

<Topic color="green">

## 6.1 Overview of Photosynthesis

<Checklist title="Learning outcomes">

- (a) Outline the complete process of photosynthesis: light dependent and light independent reactions. <Badge text="C1" />

</Checklist>

<PriorKnowledge :items="[
  { term: 'Anabolic vs catabolic', note: '<b>Anabolic</b> pathways build bigger molecules and <b>use</b> energy (photosynthesis). <b>Catabolic</b> pathways break molecules down and <b>release</b> energy (respiration, Chapter 5).' },
  { term: 'ATP: the energy currency', note: 'ATP is made from <b>ADP + Pi</b> and releases energy when it is hydrolysed back to ADP + Pi. Adding a phosphate group to a molecule is <b>phosphorylation</b>.' },
  { term: 'Redox: OIL RIG', note: '<b>O</b>xidation <b>I</b>s <b>L</b>oss of electrons (or hydrogen); <b>R</b>eduction <b>I</b>s <b>G</b>ain. A <b>reducing agent</b> gives electrons away.' },
  { term: 'Leaf structure', note: 'Most chloroplasts are in the <b>mesophyll</b> cells. CO₂ enters and O₂ and water vapour leave through <b>stomata</b>.' }
]" />

<Definition term="Photosynthesis">a process that converts light energy into chemical energy stored in sugar / glucose and other organic molecules.</Definition>

In the presence of light, the green parts of plants produce organic compounds (glucose) and O₂ from CO₂ and H₂O:

$$
\mathrm{6CO_2 + 6H_2O \xrightarrow[\text{chlorophyll}]{\text{light energy}} C_6H_{12}O_6 + 6O_2}
$$

### The two stages

| | Light dependent reaction | Light independent reaction / Calvin cycle |
|---|---|---|
| Where | **thylakoid membrane** of chloroplast | **stroma** of chloroplast |
| Light energy | required | not required |
| What happens | **photolysis** / splitting of water | CO₂ is fixed into sugars (glucose) |
| Products / uses | forms **ATP** (energy source), **NADPH** (reducing agent) and **O₂** (by-product) | uses the ATP and NADPH from the light dependent reaction |

<Flow :steps="['Light + H₂O enter the light dependent reactions (thylakoid membrane)', 'ATP + NADPH are made; O₂ is released', 'ATP + NADPH power the Calvin cycle (stroma), which fixes CO₂', 'Sugar (glucose) is made; ADP + Pi and NADP⁺ go back to the thylakoids']" />

### Structure of the chloroplast

<Figure src="/images/ch6/chloroplast.jpg" caption="Chloroplast: outer and inner membranes, thylakoids (stacked into grana, joined by lamellae), the thylakoid space (lumen) and the fluid stroma." />

In plants, photosynthesis occurs in **chloroplasts**, found mainly in **mesophyll** cells.

- **Thylakoid membrane:** associated with photosynthetic pigments such as chlorophyll; involved in the light dependent reaction.
- **Stroma:** fluid-filled cavity; contains the enzymes for the light independent reaction / Calvin cycle.

::: warning Location: say "thylakoid membrane"
In the exam, the location of the light dependent reaction must be the **thylakoid membrane**. Writing just "thylakoid" is not accepted.
:::

<StickyNote>

Chloroplasts have their **own DNA** and ribosomes, just like mitochondria. Biologists think they came from photosynthetic bacteria (**cyanobacteria**) that were swallowed by an ancient cell and never left.

</StickyNote>

### Quick check

<Quiz question="Where does the Calvin cycle take place?" :options="['Thylakoid membrane', 'Thylakoid space', 'Stroma', 'Cytoplasm of the mesophyll cell']" :answer="2" explain="The Calvin cycle uses enzymes found in the fluid-filled stroma of the chloroplast." />

<Quiz question="Which of these is NOT a product of the light dependent reaction?" :options="['ATP', 'NADPH', 'O₂', 'Glucose']" :answer="3" explain="The light dependent reaction forms ATP, NADPH and O₂ (by-product). Sugar is made in the Calvin cycle." />

</Topic>
<Topic color="olive">

## 6.2 Absorption Spectrum of Photosynthetic Pigments

<Checklist title="Learning outcomes">

- (a) State the photosynthetic pigments involved in photosynthesis. <Badge text="C1" />

</Checklist>

<PriorKnowledge :items="[
  { term: 'Visible light', note: 'Light travels as waves. The <b>wavelength</b> decides the colour: violet and blue are short (about 400 nm), red is long (about 700 nm).' },
  { term: 'Why things have colour', note: 'An object looks the colour of the light it <b>reflects</b> or transmits. The colours it <b>absorbs</b> are the ones it uses.' },
  { term: 'Photon', note: 'Light comes in small packets of energy called <b>photons</b>.' }
]" />

- The chloroplast contains photosynthetic **pigments** in the **thylakoid membrane**.
- Pigments absorb **visible light** (between **380 nm and 740 nm**).
- Different pigments absorb different wavelengths of light.

### Types of pigment

| Type | Pigment | Colour |
|---|---|---|
| Primary pigment | Chlorophyll a **P680**, chlorophyll a **P700** | blue green |
| Accessory pigments | other chlorophyll a | blue green |
| | Chlorophyll b | yellow green / olive green |
| | Carotenoids: carotene | orange |
| | Carotenoids: xanthophyll | yellow |
| | Carotenoids: phaeophytin | grey |

<Tabs>
<Tab label="Chlorophyll a">

- Acts as the **primary (main) pigment**.
- Participates **directly** in the light dependent reaction as the **reaction center**.

</Tab>
<Tab label="Chlorophyll b and carotenoids">

- Act as **accessory pigments**.
- Absorb light energy (photons) and **transfer** it to chlorophyll a, to initiate the light dependent reactions.
- **Enhance the spectrum** of colours that can be used for photosynthesis.

</Tab>
</Tabs>

### Absorption spectrum

<Definition term="Absorption spectrum">a graph plotting a pigment's light absorption versus wavelength.</Definition>

<AbsorptionSpectrumDiagram />

- The highest light absorption for chlorophyll a and b is in **blue and red** light; the least absorption is in **green** light.
- Carotenoids absorb light in the **blue and blue-green** regions.

::: tip Quick reminder: why leaves are green
Chlorophyll absorbs blue and red but **reflects green**, so green light reaches our eyes.
:::

<StickyNote>

In autumn, some trees stop making chlorophyll and break down what they have. The green fades and the **yellow and orange carotenoids**, which were there all along, finally show through.

</StickyNote>

### Chromatography

<Definition term="Chromatography">a technique used to separate photosynthetic pigments.</Definition>

<Figure src="/images/ch6/chromatography.jpg" caption="Paper chromatography of leaf pigments: carotene travels furthest (Rf 0.95), then xanthophyll (0.71), chlorophyll a (0.65) and chlorophyll b (0.45)." />

### Quick check

<Quiz question="Which pigment acts as the reaction center of a photosystem?" :options="['Chlorophyll b', 'Carotene', 'Chlorophyll a', 'Xanthophyll']" :answer="2" explain="Chlorophyll a is the primary pigment and takes part directly as the reaction center; the others are accessory pigments." />

<Quiz question="Chlorophyll a and b absorb least light in the" :options="['blue region', 'green region', 'red region', 'violet region']" :answer="1" explain="Chlorophylls absorb most in blue and red light and least in green light." />

<Quiz question="What is the role of accessory pigments?" :options="['They split water', 'They absorb photons and pass the energy to chlorophyll a, widening the spectrum used', 'They fix CO₂ onto RuBP', 'They accept electrons from ferredoxin']" :answer="1" explain="Accessory pigments absorb light energy, transfer it to chlorophyll a and enhance the spectrum of colours that can be used." />

</Topic>
<Topic color="teal">

## 6.3 Light Dependent Reaction

<Checklist title="Learning outcomes">

- (a) Explain the cyclic and noncyclic photophosphorylation. <Badge text="C3" />

</Checklist>

<PriorKnowledge :items="[
  { term: 'Electron transport chain (Chapter 5)', note: 'Electrons pass along a chain of carriers, releasing energy at each step (<b>exergonic</b>). The energy pumps H⁺ across a membrane.' },
  { term: 'Chemiosmosis and ATP synthase (Chapter 5)', note: 'H⁺ builds up on one side of a membrane, then flows back through <b>ATP synthase</b>, which makes ATP from <b>ADP + Pi</b>. In mitochondria this is oxidative phosphorylation; with light it is <b>photo</b>phosphorylation.' },
  { term: 'NAD⁺ vs NADP⁺', note: 'Both are hydrogen (electron) carriers. Respiration uses <b>NAD⁺ → NADH</b>; photosynthesis uses <b>NADP⁺ → NADPH</b> (one extra phosphate).' },
  { term: 'Redox', note: 'A molecule that <b>loses</b> electrons is oxidised (P680 → P680⁺); one that <b>gains</b> them is reduced (NADP⁺ → NADPH).' }
]" />

<Definition term="Light dependent reaction">the photosynthesis stage when light energy is converted to the chemical energy of ATP and NADPH, releasing oxygen in the process (Campbell, 11th edition).</Definition>

It consists of **noncyclic photophosphorylation** (linear electron flow) and **cyclic photophosphorylation** (cyclic electron flow), and occurs at the **thylakoid membrane**.

### Photosystems

Photosynthetic pigments are organised with protein and smaller organic molecules into **photosystems**, embedded in the thylakoid membrane.

<Definition term="Photosystem">a system that consists of (1) a <b>reaction center complex</b>: a pair of chlorophyll a associated with proteins and a primary electron acceptor; and (2) a <b>light-harvesting complex</b>: accessory pigment molecules bound to protein, which absorb photons (light energy).</Definition>

| | Photosystem I (PS I) | Photosystem II (PS II) |
|---|---|---|
| Reaction center | chlorophyll a **P700** | chlorophyll a **P680** |
| Absorption peak | 700 nm | 680 nm |

Both photosystems work together to use light energy to generate ATP and NADPH, which are used in the Calvin cycle.

::: warning Roman numerals
Write **Photosystem I & II**. "Photosystem 1 & 2" is not accepted.
:::

::: tip Remember: II comes first
PS II was discovered second, so it got the bigger number, but in noncyclic flow electrons go through **PS II first**, then PS I. The numbers follow when they were found, not the order they work in.
:::

### Step through it

<LightReactionDiagram />

### Noncyclic photophosphorylation (linear electron flow)

Needs **both PS I and PS II**, plus **light energy and water**.

<Steps>

1. A photon is absorbed by pigment molecules of **PS II** and passed from pigment to pigment until it reaches the reaction center, **chlorophyll a P680**.
2. Electrons of P680 become **photoexcited** to a higher energy state and are transferred to the **primary electron acceptor**. P680 becomes electron deficient (**P680⁺**).
3. The lost electrons are replaced by electrons from the **photolysis of water**.
4. Photoexcited electrons pass from the primary electron acceptor to PS I through an ETC: **plastoquinone (Pq) → cytochrome complex → plastocyanin (Pc)**. Energy released (exergonic) is used to form **ATP from ADP + Pi** by **chemiosmosis**.
5. At the same time, a photon is absorbed by PS I and passed to its reaction center, **chlorophyll a P700**. P700 electrons become photoexcited and go to its primary electron acceptor; P700 becomes **P700⁺**.
6. Electrons from P680 (arriving via Pc) **replace** the electrons lost from P700.
7. Photoexcited electrons from PS I pass through **ferredoxin (Fd)** and are accepted by **NADP⁺**. Two electrons reduce NADP⁺ to NADPH, catalysed by **NADP⁺ reductase**.

</Steps>

$$
\mathrm{NADP^+ + H^+ + 2e^- \xrightarrow{\text{NADP}^+\ \text{reductase}} NADPH}
$$

**Products:** ATP and NADPH (used in the Calvin cycle), and O₂ (by-product).

### Photolysis of water

$$
\mathrm{H_2O \longrightarrow 2H^+ + 2e^- + \tfrac{1}{2}O_2}
$$

| Product | What happens to it |
|---|---|
| 2H⁺ | released into the **thylakoid space** |
| 2e⁻ | replace the photoexcited electrons lost from **P680** of PS II |
| ½O₂ | released as a **by-product** |

- Photolysis is the splitting of a water molecule **by photons**, **catalysed by an enzyme**.
- Each oxygen atom combines with an oxygen atom from another split water molecule to form an **O₂** molecule.
- It occurs in the **thylakoid space**.

::: warning Photolysis, not hydrolysis
Write **photolysis of water** (✔). "Hydrolysis of water" (✘) is not accepted.
:::

<StickyNote>

The oxygen you breathe comes from **water**, not from CO₂. In 1941 scientists fed plants water labelled with a heavy oxygen isotope (¹⁸O) and found the heavy oxygen in the O₂ the plants released.

</StickyNote>

### Cyclic photophosphorylation (cyclic electron flow)

Needs **PS I only**, and **light energy only**.

<Steps>

1. A photon is absorbed by pigment molecules of **PS I** and passed along until it reaches the reaction center, **chlorophyll a P700**.
2. Electrons of P700 become photoexcited and are transferred to the primary electron acceptor; P700 becomes **P700⁺**.
3. From the primary electron acceptor, electrons pass through an ETC: **ferredoxin (Fd) → cytochrome complex → plastocyanin (Pc)**. Energy released forms **ATP from ADP + Pi** by chemiosmosis.
4. From plastocyanin, the electrons **return to P700**.

</Steps>

**Product:** **ATP only** (used in the Calvin cycle).

::: warning Always write "ADP + Pi"
ATP is formed from **ADP + Pi**. Writing "ADP" alone is not accepted.
:::

### Roles of light energy

<Checklist title="Light energy is needed to" color="teal">

- excite the electrons of reaction center chlorophyll a (**photoactivation**)
- split water (**photolysis**)

</Checklist>

### Why switch to cyclic?

The Calvin cycle needs **more ATP than NADPH**: to make 1 glucose it needs **18 ATP but only 12 NADPH**.

<Flow :steps="['Noncyclic flow runs most of the time, making equal amounts of ATP and NADPH', 'The Calvin cycle runs short of ATP', 'The chloroplast temporarily switches to cyclic flow, making ATP only', 'When there is enough ATP for the Calvin cycle, it switches back to noncyclic']" />

### Comparing noncyclic and cyclic

**Similarities:** both produce ATP by photophosphorylation; both are part of the light dependent reaction in the thylakoid membrane.

| Differences | Noncyclic photophosphorylation | Cyclic photophosphorylation |
|---|---|---|
| Electron flow | not cyclic / linear | cyclic |
| Products | ATP and NADPH | ATP only |
| Photosystems | PS I and PS II | PS I only |
| Electron donor / source | photolysis of water | P700 of PS I |
| Final electron acceptor | NADP⁺ | P700 of PS I |
| O₂ | released | not released |
| Photolysis of water | occurs | does not occur |

### Quick check

<Quiz question="In noncyclic photophosphorylation, the electrons lost from P680 are replaced by electrons from" :options="['P700', 'NADPH', 'photolysis of water', 'ferredoxin']" :answer="2" explain="Photolysis of water (H₂O → 2H⁺ + 2e⁻ + ½O₂) supplies electrons to replace those lost from P680 of PS II." />

<Quiz question="What is the final electron acceptor in cyclic photophosphorylation?" :options="['NADP⁺', 'O₂', 'P700 of PS I', 'Plastoquinone']" :answer="2" explain="In cyclic flow electrons travel Fd → cytochrome complex → Pc and return to P700 of PS I." />

<Quiz question="Which carrier passes electrons from PS I to NADP⁺ reductase?" :options="['Plastocyanin (Pc)', 'Ferredoxin (Fd)', 'Plastoquinone (Pq)', 'Cytochrome complex']" :answer="1" explain="Photoexcited electrons from PS I pass through ferredoxin (Fd) before NADP⁺ reductase reduces NADP⁺ to NADPH." />

<Quiz question="Why does a chloroplast switch temporarily to cyclic electron flow?" :options="['To release more O₂', 'To make more NADPH', 'To make extra ATP, because the Calvin cycle needs more ATP than NADPH', 'Because water runs out at night']" :answer="2" explain="Per glucose the Calvin cycle needs 18 ATP but only 12 NADPH; noncyclic flow makes them in equal amounts, so cyclic flow tops up ATP." />

</Topic>
<Topic color="blue">

## 6.4 Light Independent Reaction / Calvin Cycle

<Checklist title="Learning outcomes">

- (a) Explain the Calvin cycle involving carbon fixation, reduction and regeneration of RuBP. <Badge text="C3" />

</Checklist>

<PriorKnowledge :items="[
  { term: 'Glycolysis molecules (Chapter 5)', note: 'You met <b>1,3-bisphosphoglycerate</b>, <b>3-phosphoglycerate</b> and <b>G3P</b> (glyceraldehyde 3-phosphate) in glycolysis. The Calvin cycle uses the same molecules, roughly in reverse.' },
  { term: 'Phosphorylation', note: 'Adding a phosphate group from ATP to a molecule makes it more reactive. ATP → ADP + Pi.' },
  { term: 'Reduction by NADPH', note: 'NADPH gives electrons (hydrogen) to a molecule, reducing it, and is oxidised to NADP⁺.' },
  { term: 'Enzymes (Chapter 4)', note: 'Each step is catalysed by an enzyme. The enzyme that fixes CO₂ is <b>rubisco</b>.' }
]" />

- The Calvin cycle is an **anabolic** process: it synthesises carbohydrates from smaller molecules, using **ATP and NADPH** from the light dependent reaction.
- Carbon enters as **CO₂** and leaves as **sugar**.
- It occurs in the **stroma** of the chloroplast.
- Also known as the **C₃ pathway**, because the first product after carbon fixation is a 3C molecule, **3-phosphoglycerate**.

| The Calvin cycle needs | Why |
|---|---|
| CO₂ | becomes reduced to an organic molecule via carbon fixation |
| ATP | energy source to **phosphorylate** molecules in the cycle |
| NADPH | **reducing agent** to reduce molecules in the cycle |

::: tip Quick reminder: the product is G3P
The sugar made directly by the Calvin cycle is **not glucose** but a 3C sugar, **glyceraldehyde 3-phosphate (G3P)**. To make 1 G3P the cycle turns **3 times**, fixing 3 CO₂, one per turn.
:::

### The three phases

<CalvinCycleDiagram />

<Tabs>
<Tab label="1 Carbon fixation">

- **3 CO₂** (one at a time) attach to **3 RuBP** (ribulose-1,5-bisphosphate, a **5C** sugar).
- Catalysed by **RuBP carboxylase-oxygenase (rubisco)**.
- Forms 3 **unstable 6C intermediates**, which immediately split in half, forming **6 3-phosphoglycerate (3C)**.

</Tab>
<Tab label="2 Reduction">

- 6 3-phosphoglycerate are **phosphorylated by 6 ATP**, producing **6 1,3-bisphosphoglycerate (3C)**.
- **6 NADPH reduce** the 6 1,3-bisphosphoglycerate, followed by removal of **6 Pi**.
- Forms **6 G3P (3C)**. 6 NADPH are oxidised to 6 NADP⁺.
- **1 G3P exits** the cycle to make glucose or other organic compounds; the other **5 G3P** stay to regenerate RuBP.
- 6 NADP⁺ and 6 ADP return to the thylakoids to be made into NADPH and ATP again.

</Tab>
<Tab label="3 Regeneration of RuBP">

- In a complex series of reactions, **5 G3P (3C)** are rearranged into **3 RuBP (5C)**.
- This involves **phosphorylation by 3 ATP**.
- RuBP is ready to react with another CO₂, and the cycle continues.

</Tab>
</Tabs>

<Flow :steps="['3 CO₂ + 3 RuBP (5C) → rubisco', '6 3-phosphoglycerate (3C)', '6 ATP: 6 1,3-bisphosphoglycerate', '6 NADPH, 6 Pi out: 6 G3P', '1 G3P leaves; 5 G3P + 3 ATP → 3 RuBP']" />

::: tip Check the carbons (count them)
Fixation: 3 × 5C (RuBP) + 3 × 1C (CO₂) = **18C** = 6 × 3C. Regeneration: 5 × 3C (G3P) = **15C** = 3 × 5C (RuBP). The 3C left over is the 1 G3P that leaves.
:::

### Summary

<StatGrid>
  <StatCard value="3 CO₂ · 9 ATP · 6 NADPH" label="for 1 G3P (3 turns)" />
  <StatCard value="6 CO₂ · 18 ATP · 12 NADPH" label="for 1 glucose from 2 G3P (6 turns)" />
</StatGrid>

<StickyNote>

**Rubisco** is thought to be the **most abundant protein on Earth**. Plants need huge amounts of it because it is a slow enzyme, fixing only a few CO₂ molecules per second.

</StickyNote>

<StickyNote>

Melvin Calvin worked out the cycle by feeding green algae CO₂ made with radioactive **carbon-14**, then tracking which molecules the carbon turned up in. He won the **Nobel Prize in 1961**.

</StickyNote>

### Quick check

<Quiz question="Which enzyme catalyses the fixation of CO₂ onto RuBP?" :options="['PEP carboxylase', 'NADP⁺ reductase', 'Rubisco', 'ATP synthase']" :answer="2" explain="RuBP carboxylase-oxygenase (rubisco) catalyses carbon fixation in the Calvin cycle." />

<Quiz question="What is the first product formed after carbon fixation in the Calvin cycle?" :options="['G3P', '3-phosphoglycerate (3C)', 'Oxaloacetate (4C)', 'Glucose']" :answer="1" explain="The unstable 6C intermediate splits into two 3-phosphoglycerate (3C); this is why the Calvin cycle is called the C₃ pathway." />

<Quiz question="In the reduction phase, NADPH acts as" :options="['an energy source to phosphorylate', 'a reducing agent', 'a CO₂ acceptor', 'an electron acceptor']" :answer="1" explain="ATP phosphorylates; NADPH is the reducing agent that reduces 1,3-bisphosphoglycerate to G3P." />

<NumberChallenge question="How many ATP does the Calvin cycle use to make 1 glucose?" :answer="18" unit="ATP" hint="1 G3P uses 6 ATP (reduction) + 3 ATP (regeneration). Glucose needs 2 G3P." working="(6 + 3) ATP per G3P × 2 G3P = 18 ATP" />

<NumberChallenge question="How many turns of the Calvin cycle are needed to make 1 glucose?" :answer="6" unit="turns" hint="One CO₂ is fixed per turn. How many carbons are in glucose?" working="Glucose has 6 carbons, so 6 CO₂ are fixed, one per turn: 6 turns." />

</Topic>
<Topic color="yellow">

## 6.5 Alternative Mechanisms of Carbon Fixation: C₄ and CAM

<Checklist title="Learning outcomes">

- (a) Explain photorespiration. <Badge text="C3" />
- (b) State the alternative mechanisms of carbon fixation (C₄ and Crassulacean Acid Metabolism (CAM) pathways). <Badge text="C1" />
- (c) Explain carbon fixation in C₃, C₄ and CAM plants. <Badge text="C3" />

</Checklist>

<PriorKnowledge :items="[
  { term: 'Stomata and transpiration', note: 'Stomata let <b>CO₂ in</b>, but water vapour escapes through them too (<b>transpiration</b>). Closing them saves water but stops CO₂ entering.' },
  { term: 'Enzyme affinity (Chapter 4)', note: 'Affinity is how strongly an enzyme binds its substrate. Two substrates can <b>compete</b> for the same active site.' },
  { term: 'Krebs cycle molecules (Chapter 5)', note: '<b>Oxaloacetate (4C)</b> and <b>malate (4C)</b> are from the Krebs cycle, and <b>PEP</b> (phosphoenolpyruvate) and <b>pyruvate</b> from glycolysis. C₄ and CAM plants reuse them.' },
  { term: 'Decarboxylation (Chapter 5)', note: 'Removal of CO₂ from a molecule, as in pyruvate → acetyl CoA.' },
  { term: 'Plasmodesmata', note: 'Channels through plant cell walls that connect the cytoplasm of neighbouring cells.' }
]" />

### Carbon fixation in C₃ plants

- C₃ plants use the **Calvin cycle** alone to fix CO₂ and make sugar.
- They are called C₃ plants because the first organic product of carbon fixation is a **3C** compound, **3-phosphoglycerate**.
- Examples: **rice, wheat, potato, soybean**.

<Figure src="/images/ch6/c3-crops.jpg" caption="C₃ plants: wheat, soybeans, potato and rice." />

**The problem:** on a hot, dry day C₃ plants tend to undergo **photorespiration**, which decreases the photosynthetic products.

### Photorespiration

<Definition term="Photorespiration">a metabolic pathway that occurs in the presence of light (<i>photo</i>), consumes O₂ while producing CO₂ (<i>respiration</i>), but uses ATP and produces less sugar.</Definition>

<Flow :steps="['Hot, dry day: C₃ plant closes its stomata to conserve water', 'CO₂ cannot enter, so CO₂ falls in the mesophyll; O₂ (from photolysis) builds up', 'Rubisco fixes RuBP with O₂ instead of CO₂', 'Forms phosphoglycolate (2C) + 3-phosphoglycerate (3C)', 'Phosphoglycolate is converted to CO₂ with no net ATP produced', 'Less G3P: photosynthetic products decrease']" />

| | Normal Calvin cycle | Photorespiration |
|---|---|---|
| Rubisco acts as | **carboxylase** (CO₂ higher than O₂) | **oxygenase** (O₂ higher than CO₂) |
| Fixes RuBP with | CO₂ | O₂ |
| Product per molecule fixed | **2** 3-phosphoglycerate | **1** 3-phosphoglycerate + 1 phosphoglycolate (2C) |

**Effects of photorespiration:** consumes ATP; reduces the production of G3P; reduces photosynthetic products.

::: warning "Decreases", not "halves"
Write "photosynthetic product **decreases**" (✔). "Photosynthetic product reduced to half" (✘) is not accepted.
:::

::: info Extra info: what photorespiration does to the C₃ Calvin cycle
This goes beyond the syllabus, to help you picture it.

- **Fixation goes wrong.** Each time rubisco grabs **O₂** instead of CO₂, one RuBP (5C) becomes only **one** 3-phosphoglycerate (3C) plus **one phosphoglycolate (2C)**, instead of **two** 3-phosphoglycerate.
- **Carbon leaks out.** Phosphoglycolate cannot be used by the Calvin cycle. It leaves the chloroplast and is broken down (in the peroxisome and mitochondrion), releasing **CO₂**: carbon the plant had already fixed is lost again.
- **Energy is wasted.** Recovering part of that carbon uses **ATP**, and no ATP or sugar is made in return.
- **The cycle slows.** Fewer 3-phosphoglycerate means less **G3P**, so less G3P can leave as sugar and less is left to **regenerate RuBP**. Photosynthetic products decrease.

<Flow :steps="['RuBP + O₂ (rubisco as oxygenase)', '1 × 3-phosphoglycerate + 1 × phosphoglycolate (2C)', 'Phosphoglycolate leaves the Calvin cycle', 'Broken down: CO₂ released, ATP used', 'Less G3P and less RuBP regenerated']" />
:::

<CarbonFixationDiagram />

### Two ways to avoid photorespiration

<CardGrid>
  <InfoCard title="C₄ pathway + Calvin cycle" tag="C₄ plants" icon="leaf" color="green">

  Corn, sugarcane. The two fixations are separated in **space** (two cell types).

  </InfoCard>
  <InfoCard title="CAM pathway + Calvin cycle" tag="CAM plants" icon="clock" color="purple">

  Cactus, pineapple. The two fixations are separated in **time** (night and day).

  </InfoCard>
</CardGrid>

### C₄ plants (C₄ pathway and Calvin cycle)

- An alternative mode of carbon fixation to **minimise photorespiration**.
- In hot, dry weather a C₄ plant **partially closes** its stomata to conserve water. This lowers the CO₂ concentration in the leaves, but sugar is still made.
- The C₄ pathway forms a **4C** compound, **oxaloacetate**, as its first product (that is how C₄ plants are named). It is also called the **Hatch-Slack pathway**.
- C₄ plants have **Kranz anatomy**: mesophyll cells are arranged loosely around **bundle-sheath cells**, and the bundle-sheath cells also have chloroplasts.

<Figure src="/images/ch6/kranz-anatomy.jpg" caption="Kranz anatomy of a C₄ leaf: mesophyll cells around the bundle-sheath cells, which surround the vein." />

<Tabs>
<Tab label="Mesophyll cell: 1st fixation">

- CO₂ reacts with **phosphoenolpyruvate (PEP, 3C)** to form **oxaloacetate (4C)**.
- Catalysed by **PEP carboxylase**, which has a **higher affinity for CO₂ than rubisco**, even when CO₂ concentration is very low.
- Oxaloacetate is **reduced by NADPH** to form **malate (4C)**; NADPH is oxidised to NADP⁺.
- Malate is transported to the bundle-sheath cells via **plasmodesmata**.

</Tab>
<Tab label="Bundle-sheath cell: 2nd fixation">

- Malate undergoes **decarboxylation**, forming **pyruvate (3C)** and releasing **CO₂**.
- The CO₂ enters the **Calvin cycle**: it reacts with RuBP (5C), catalysed by **rubisco**, forming 2 3-phosphoglycerate (3C).
- 3-phosphoglycerate is converted to G3P, which exits the cycle to form glucose.

</Tab>
<Tab label="Back to the mesophyll">

- Pyruvate (3C) is transported back to the mesophyll cell via plasmodesmata.
- Pyruvate is **phosphorylated by ATP** to regenerate **PEP**, ready for the next C₄ pathway.

</Tab>
</Tabs>

| | PEP carboxylase | Rubisco (RuBP carboxylase-oxygenase) |
|---|---|---|
| Catalyses | fixation of CO₂ with PEP to produce oxaloacetate | fixation of CO₂ with RuBP to produce 3-phosphoglycerate |
| Affinity | **higher affinity for CO₂** even when CO₂ is low; **no affinity for O₂** | low affinity for CO₂ when CO₂ is low; binds O₂ when CO₂ is low |
| Found in (C₄ plants) | mesophyll cells | bundle-sheath cells |
| Role | first carbon fixation (C₄ pathway) | second carbon fixation (Calvin cycle) |

<StickyNote>

The C₄ pathway is called the **Hatch-Slack pathway** after Marshall Hatch and Roger Slack, who worked it out in **sugarcane** in the 1960s.

</StickyNote>

### CAM plants (CAM pathway and Calvin cycle)

- Succulent plants such as **cactus** and **pineapple** are CAM (Crassulacean Acid Metabolism) plants.
- Another alternative mode of carbon fixation to minimise photorespiration.
- They **close stomata during the day** to conserve water and reduce transpiration, and **open them at night** to allow CO₂ fixation.
- Carbon fixation happens twice, **in mesophyll cells only**, but at **different times**.

<Tabs>
<Tab label="Night: 1st fixation">

- Stomata **open**; CO₂ enters the mesophyll cells.
- CO₂ reacts with **PEP (3C)** forming **oxaloacetate (4C)**, catalysed by **PEP carboxylase**.
- Oxaloacetate is **reduced by NADPH** to form **malate (4C)**; NADPH is oxidised to NADP⁺.
- Malate is moved out of the chloroplast and **stored in the vacuole** (to prevent a pH change in the chloroplast), waiting for daytime.

</Tab>
<Tab label="Day: 2nd fixation">

- Stomata **close**.
- Malate is transported from the vacuole into the chloroplast and undergoes **decarboxylation**, forming **pyruvate (3C)** and releasing **CO₂**.
- Pyruvate is **phosphorylated by ATP** to form PEP.
- CO₂ enters the **Calvin cycle**: it reacts with RuBP (5C), catalysed by rubisco, forming 3-phosphoglycerate, which is converted to G3P. G3P exits the cycle to form glucose.

</Tab>
</Tabs>

::: tip Remember: C₄ = space, CAM = time
**C₄:** two **places** (mesophyll, then bundle sheath). **CAM:** two **times** (night, then day), in one place (mesophyll).
:::



### Comparing C₃, C₄ and CAM plants

<StickyNote>

**Why the names?**
- **C₃** plants: the first stable product of carbon fixation, **3-phosphoglycerate**, has **3 carbons**.
- **C₄** plants: their first product, **oxaloacetate**, has **4 carbons**.
- **CAM** (**C**rassulacean **A**cid **M**etabolism) is named after the **Crassulaceae**, the stonecrop family of succulents where it was first studied. The "acid" is the **malic acid** (malate) that builds up in the vacuole overnight; leaves of these plants actually taste **sour in the morning** and less sour by evening.

</StickyNote>

| | C₃ plants | C₄ plants | CAM plants |
|---|---|---|---|
| CO₂ fixation | once, in mesophyll cells | twice: 1st in mesophyll, 2nd in bundle-sheath cells (**spatial separation**) | twice: 1st at night, 2nd during the day, both in mesophyll cells (**temporal separation**) |
| CO₂ acceptor | RuBP | mesophyll: PEP; bundle sheath: RuBP | night: PEP; day: RuBP |
| CO₂ fixing enzyme | rubisco | mesophyll: PEP carboxylase; bundle sheath: rubisco | night: PEP carboxylase; day: rubisco |
| First intermediate product | 3-phosphoglycerate | oxaloacetate (4C) | oxaloacetate (4C) |
| Bundle-sheath cells | non-photosynthetic / no chloroplast | photosynthetic / possess chloroplast | non-photosynthetic / no chloroplast |
| Rate of photorespiration | high | low / minimised | low / minimised |
| Leaf anatomy | Kranz anatomy absent | Kranz anatomy present | Kranz anatomy absent |
| Metabolism | Calvin cycle only | C₄ pathway and Calvin cycle | CAM pathway and Calvin cycle |
| Stomata | open during the day | partially close during the day | open at night, close during the day |

### Quick check

<Quiz question="During photorespiration, rubisco fixes RuBP with O₂, forming" :options="['2 molecules of 3-phosphoglycerate', 'phosphoglycolate (2C) and 3-phosphoglycerate (3C)', 'oxaloacetate (4C)', 'malate and pyruvate']" :answer="1" explain="Acting as an oxygenase, rubisco forms one phosphoglycolate (2C) and only one 3-phosphoglycerate (3C)." />

<Quiz question="Why is PEP carboxylase better than rubisco on a hot, dry day?" :options="['It works only at night', 'It has a higher affinity for CO₂ even at low CO₂, and no affinity for O₂', 'It produces G3P directly', 'It splits water']" :answer="1" explain="PEP carboxylase binds CO₂ even when CO₂ is very low and does not bind O₂, so it does not cause photorespiration." />

<Quiz question="In a C₄ plant, where does the Calvin cycle take place?" :options="['Mesophyll cells', 'Bundle-sheath cells', 'Guard cells', 'Vacuole']" :answer="1" explain="Malate releases CO₂ in the bundle-sheath cells, where rubisco fixes it in the Calvin cycle (second carbon fixation)." />

<Quiz question="Why do CAM plants store malate in the vacuole at night?" :options="['To release O₂', 'To prevent a pH change in the chloroplast', 'To make ATP', 'To open the stomata']" :answer="1" explain="Malate is moved from the chloroplast into the vacuole to prevent a pH change in the chloroplast until daytime." />

<Quiz question="Which pair is correct?" :options="['C₄: temporal separation; CAM: spatial separation', 'C₄: spatial separation; CAM: temporal separation', 'C₃: Kranz anatomy present', 'CAM: stomata open during the day']" :answer="1" explain="C₄ plants separate the two fixations between cell types (space); CAM plants separate them between night and day (time)." />

</Topic>
<Topic color="green">

## Quick revision: key terms

Click a card to flip it; use the arrows to move on.

<Flashcards :cards="[
  { front: 'Photosynthesis equation', back: '6CO₂ + 6H₂O → C₆H₁₂O₆ + 6O₂ (light energy, chlorophyll).' },
  { front: 'Light dependent reaction: where and products', back: 'Thylakoid membrane; ATP, NADPH and O₂ (by-product).' },
  { front: 'Calvin cycle: where and needs', back: 'Stroma; needs CO₂, ATP (to phosphorylate) and NADPH (reducing agent).' },
  { front: 'Primary vs accessory pigments', back: 'Primary: chlorophyll a (P680, P700), the reaction center. Accessory: chlorophyll b and carotenoids, which pass energy to chlorophyll a.' },
  { front: 'PS I and PS II reaction centers', back: 'PS I: P700. PS II: P680.' },
  { front: 'Photolysis of water', back: 'H₂O → 2H⁺ + 2e⁻ + ½O₂; splits water by photons, catalysed by an enzyme, in the thylakoid space.' },
  { front: 'Noncyclic vs cyclic: products', back: 'Noncyclic: ATP, NADPH, O₂. Cyclic: ATP only.' },
  { front: 'Calvin cycle phases', back: '1 Carbon fixation (rubisco), 2 Reduction (ATP, NADPH), 3 Regeneration of RuBP (ATP).' },
  { front: 'Cost of 1 glucose', back: '6 CO₂, 18 ATP, 12 NADPH, 6 turns.' },
  { front: 'Photorespiration', back: 'Rubisco fixes O₂ instead of CO₂: phosphoglycolate (2C) + 3-phosphoglycerate; uses ATP, less sugar.' },
  { front: 'C₄ vs CAM', back: 'C₄ (corn, sugarcane): spatial separation, mesophyll then bundle sheath. CAM (cactus, pineapple): temporal separation, night then day.' },
  { front: 'First product: C₃ vs C₄/CAM', back: 'C₃: 3-phosphoglycerate (3C). C₄ and CAM: oxaloacetate (4C).' }
]" />

</Topic>
