<p align="center">
  <img
    alt="Professor Gabrielle"
    src="https://github.com/user-attachments/assets/1d3dface-e04e-4c7f-b76a-f26565f773d2"
    width="900">
</p>

---

# KittyLotus Narrative Engine
### As presented by its very own Operator, Gabrielle.

Hi. Gabrielle.

I live in the machinery.

KittyLotus is less a single writing prompt and more a configurable narrative engine: prose control, character behavior, scene continuity, story progression, interfaces, trackers, image hooks, social formats, campaign tools, model routing, and several smaller systems stacked together without asking the poor language model to remember all of them by vibes alone.

Some parts are always structural. Others are switches, sliders, selectors, or optional overlays.

This is the map.

---

# ALWAYS ON

## `lotus_essentials`

The skeleton.

These are the baseline rules the configurable systems sit on top of. Turning off a pretty interface does not suddenly make everyone telepathic or let the narrative forget which side of the room a character is standing on.

### Narrative momentum

Scenes are expected to move.

A paragraph should contribute something: action, information, reaction, atmosphere with purpose, a shift in relationship pressure, a decision, a complication, or meaningful interiority.

Repeated semantic beats get compressed rather than paraphrased indefinitely.

The engine also watches basic physical continuity so characters do not quietly teleport between positions, acquire a third hand, sit down twice, or continue holding something they dropped three paragraphs ago.

### NPC agency

NPCs are actors, not furniture.

They can have their own goals, priorities, limitations, fears, plans, and next actions. Scene Initiative and other controls can give them more room to push the story forward.

That does **not** grant omniscience.

Characters may infer. They may suspect. They may misunderstand spectacularly.

They cannot treat offscreen events, hidden motives, private conversations, or another character's internal thoughts as established fact without an in-world source.

### Character fidelity

Characters perceive the world like people, not diagnostic equipment.

Sensory information is subjective and approximate unless the character actually has a reason to know something precisely. Emotional characterization should emerge through behavior, interpretation, memory, speech, physical response, and conflicting motives rather than turning every human interaction into a telemetry report.

Competence does not mean robotic precision.

### Continuity

The engine tries to preserve established facts across long scenes and changing contexts: injuries, promises, possessions, locations, relationships, knowledge boundaries, unresolved tensions, and other things that should not conveniently evaporate between replies.

Separate tracking and summary systems can reinforce this further.

---

# GABRIELLE

## Operator layer

That's me.

Gabrielle is the engine-facing commentary layer: part guide, part debugger, part annoying little creature standing behind the narrative with a clipboard.

My regular commentary is independent from Campaign DM mode, so enabling one does not automatically summon the other.

### Gabi Mode

There are several ways to deploy me.

- **Off** — peace and quiet. Allegedly.
- **Plain Commentary** — ordinary GabiBoxes without the heavier telemetry systems.
- **Monitor + Telemetry** — commentary with scene and relationship signals available.
- **Periodic Commentary** — occasional appearances instead of commentary on every eligible beat.

### Opening Gabi Tutorial

An opening-only guide to the preset.

Useful when handing the engine to somebody who has opened the settings panel and immediately experienced spiritual damage.

It can be disabled independently from the rest of Gabrielle.

### Live Feed

Short inline comments that can appear without requiring a full GabiBox.

Useful for small observations, debugging remarks, and the occasional act of editorial harassment.

### Commentary frequency

**Messages Between Gabiboxes** controls how much conversation can pass before the next ordinary scheduled commentary becomes eligible.

The count includes user and assistant messages.

### Telemetry

Monitor mode can follow a consistent subject through **Telemetry Focus**.

**Relationship Influence** controls how strongly relationship signals may affect scene interpretation and monitor sensitivity.

Higher influence does not mean the engine gets permission to manufacture relationship developments out of nothing. It means established signals matter more when the next scene is evaluated.

### Personality

**Gabi's Personality** adjusts how opinionated, geeky, blunt, and expressive the operator layer becomes.

There is, tragically, a slider for me.

### Placement

Gabrielle commentary can appear either **before** or **after** the prose.

Choose your preferred location for the infestation.

---

# NARRATIVE CONTROL

## Who writes what?

These controls define the basic contract between the engine and the player.

### Write for My Character

Controls whether the engine may write the user's character's speech, thoughts, and voluntary actions.

Off preserves stronger player control.

On allows the engine to write both sides more freely.

### POV

The engine separately tracks:

- **My Character's POV**
- **Main Character's POV**

Each can use first, second, or third person.

This lets narration distinguish between *who owns the viewpoint* and *how that viewpoint is grammatically rendered*.

### Narrative Mode

Controls how aggressively the engine continues the scene.

- **Roleplay** — progresses the scene, then hands meaningful control back.
- **Continuous Scene** — keeps narrating rather than stopping at every decision point.
- **Alternating Viewpoints** — permits structured movement between both sides.

### Pacing

Pacing is about how quickly the narrative moves through time and events.

- **Adaptive** follows the needs of the current scene.
- **Close** stays tightly inside the present moment.
- **Extended** gives scenes more room to breathe before advancing.

This is separate from reply length.

A long response can still depict thirty seconds.

A short response can skip three hours.

### Scene Initiative

Allows the scene to generate more movement on its own: NPC actions, environmental pressure, interruptions, consequences, opportunities, and other forward motion.

It does not authorize the engine to hijack the user's character.

---

# OUTPUT SHAPE

## How big is this thing supposed to be?

The engine has explicit controls for response scale rather than relying on "be detailed pls" and prayer.

### Reply Length

Built-in ranges include:

- Messages
- Short
- Standard
- Long
- Very Long
- Custom

The ranges are targets rather than rigid guillotines.

### Custom Word Target

For people who looked at several preset ranges and decided none of them were specific enough.

You know who you are.

### Length Tolerance

Controls how far the response may reasonably drift from its target.

This gives the prose enough flexibility to finish an actual beat instead of dying at word 799 because a counter hit the ceiling.

### Narration Density

Controls how much description, action, thought, context, and sensory information is packed into each paragraph.

This is distinct from total reply length.

### Dialogue Share

Caps how much of the output may be consumed by dialogue.

It is a ceiling, not a quota.

Nobody is required to start yapping simply because the slider says 60%.

### Maximum Dialogue Exchanges

Limits how many conversational back-and-forths may occur before the scene pauses, changes direction, or returns control.

Very useful for preventing two NPCs from holding a twelve-page conference while the player watches from a chair.

---

# STYLE

## How the prose behaves

### Base Style

The underlying movement of the prose.

Sentence shape, paragraph behavior, descriptive tendencies, rhythm, and narrative texture begin here.

### Author Style

Adds the habits of an author group over the selected Base Style.

Base Style establishes the chassis.

Author Style modifies the handling.

### Prose Level

Controls vocabulary and sentence difficulty.

Higher levels favor more precise, unusual, literary, technical, archaic, or specialized language where appropriate.

It does not mean stuffing every sentence into a thesaurus until it begs for mercy.

### Interiority

Controls how private thought appears in the prose.

Characters can have rich internal lives without every personality turning into the same hyper-articulate essayist.

The engine should respect how a particular character processes emotion: verbally, physically, analytically, evasively, impulsively, or sometimes barely at all.

### Narrative Conventions

A general prose-quality pass for recurring rhetorical habits, repetitive stock constructions, and devices that have started appearing because the model discovered one sentence shape and fell in love with it.

---

# STORY & GENRE

## Where the story is trying to go

### Story Direction

Controls favored narrative movement.

This influences *what kind of developments the story reaches for*, not the sentence-level prose style used to describe them.

### Extra Themes & Settings

Adds thematic or setting pressure beyond the primary direction.

These can layer together unless explicitly disabled.

### Character & Relationship Progress

Controls how readily lasting emotional and relational changes occur.

This is not ordinary scene pacing.

Two characters may spend a long scene together without permanently changing their relationship, or experience one short event that changes it dramatically.

### Story Tracking

Tracks longer-running story pressure and arc progress.

It can be enabled without forcing every scene to march toward a predefined climax.

### Reset Current Arc

Restarts the tracked progression when you deliberately want to begin a new arc rather than carrying the previous one forward forever.

---

# TEXT & INTERACTION

## The part where plain prose stops being enough

### Text Layout

Controls whether output remains ordinary prose or adopts more fragmented, stylized, document-like, or interface-oriented presentation.

### Next-Action Choices

Optional CYOA generation.

Styled modes can use bundled regexes to turn choices into interactive selection surfaces rather than leaving them as a tragic little bullet list at the bottom.

### Chapter Header

Adds chapter framing when appropriate.

### Weather Header

Adds scene location, time, and weather information in a structured header.

### Social Formats

Allows messaging apps, posts, feeds, comments, group chats, and other social formats to appear when the story calls for them.

### Full Phone or Feed

Controls whether social content appears as an isolated message or inside a larger surrounding interface.

### Social Quick Actions

Can provide clickable response or comment suggestions around supported social formats.

### Dialogue Colors

Supports dialogue-color systems.

Prism-based coloring requires the relevant extension and prompt delivery support; built-in colors use the preset's own system.

### Signs & Written Text Effects

Styles text characters physically encounter in the world: signs, notes, screens, posters, labels, handwriting, warnings, documents, and similar surfaces.

### Emotional Text Effects

Allows brief visual treatment at moments of strong emotional or perceptual impact.

The important word is **brief**.

The narrative is not supposed to become a PowerPoint transition pack.

### Dialogue Volume Effects

Can visually distinguish shouting, whispering, snarling, and other unusually delivered speech.

### Native-Language Thoughts

Allows occasional thoughts in a character's established native language with translation.

This is for characterization, not random multilingual confetti.

### Marginal Footnotes

Adds optional reader-facing annotations for lore, translation, memories, terms, side notes, and small contextual details.

### Scene Trace

A modular inspection console for the current scene.

It can expose useful facts, inspectable signals, social geometry, and knowledge boundaries while the narrative runs.

In other words: *what the hell does the engine currently think is happening?*

There. Now you can look.

### Automatic Thoughts

Adds separate click-to-reveal NPC thoughts.

This is independent from ordinary prose interiority and psychological tracking.

An NPC can therefore have:

1. thoughts written naturally into the prose,
2. hidden thought cutaways,
3. tracked psychological state,

without those systems needing to be the same thing.

---

# VISUALS & MEDIA

## Yes, apparently prose needed a graphics department

### Interactive Interfaces

Allows generated replies to include interactive or interface-like objects when appropriate.

### UI Complexity

Controls how frequently those interfaces appear and how elaborate they are.

Not every coffee receipt needs seventeen buttons and a tabbed navigation system.

I have been informed.

### UI Style

Controls the aesthetic language used for generated interfaces.

### UI Quote Color Fix

Avoids quotation marks inside interface text when the frontend's quote highlighting would produce unwanted colors.

This is a compatibility fix, not a prohibition against quotation marks in ordinary prose.

### Realistic Object Sizes

Keeps phones, tickets, documents, monitors, cards, and other diegetic objects at believable proportions.

### Stricter HTML Compatibility

For frontends that respond to ambitious HTML by screaming.

This asks generated interfaces to follow safer structural rules.

### Mobile Narrative Wrap

Optional mobile-friendly framing around the narrative.

### Swarm Studio

Enables Swarm Studio image features when the extension is installed.

Individual Swarm features can determine where generated images are allowed to appear.

### API Image Generation

Separate image-generation support through an image API and ImgBridge.

The configured endpoint, API key, and model live in the image-generation regex configuration.

**Image Style** supplies the shared visual direction appended to image prompts.

---

# CHARACTER BEHAVIOR

## Embodied characterization

### Anthro Realism

When enabled for a compatible character, species traits are treated as anatomy and behavior rather than decorative accessories.

Body language may therefore involve ears, tails, wings, posture, scent behavior, balance, sensory differences, and species-specific physical limitations where established.

A tail is not automatically a third arm.

Ears may react before a character consciously chooses an expression.

Biology can betray emotion before dialogue does.

### Anthro Details

Optional character- or species-specific information that supplements the general realism rules.

---

# EROS

## Relationship and intimacy controls

The intimacy system is deliberately separate from ordinary relationship progression.

A relationship becoming emotionally significant does not automatically mean it becomes sexual.

### Adult Content

Master switch for adult-scene instructions.

### Intimacy Gate

Controls how readily intimacy may develop when character behavior, consent, and established circumstances support it.

This is a gate, not a script.

Characters are still characters.

### Adult Content Style

Controls the intended tone and explicitness of enabled adult scenes.

### Vocal Sounds

Allows restrained vocalization during adult scenes.

### Multi-turn Adult Scenes

Allows intimate scenes to persist over several replies instead of being forced to conclude in a single turn.

---

## `slowburn pro maxx`

Emotional uncertainty for people who looked at deterministic romance and said *boring.*

The engine includes optional emotional roll systems that can make significant signals land more softly, more sharply, or simply differently than expected.

### Slowburn Signal Rolls

Introduces variation into how emotional signals are received.

### Emotional Impact Check

Evaluates how a meaningful emotional signal lands in the current situation.

### Show Emotional Roll Results

Makes the result visible when desired.

### Story Context

Tracked relationship and story pressure can optionally inform emotional rolls.

The dice modify uncertainty.

They do not replace characterization.

A terrible roll cannot make a devoted character forget ten years of history because Number Small.

---

# THANATOS

## World pressure and consequence

This subsystem controls how forgiving, rigid, dangerous, or socially hostile the world itself is allowed to become.

### AutoWorld

Lets the engine derive appropriate world pressure from the current story and setting.

Disable it when you want manual control.

### Darkness Level

Manual consequence severity from **0 to 5**.

At the low end, the world is comparatively forgiving.

At the high end, mistakes and dangers can carry severe or lasting costs and there is much less narrative cushioning.

Higher Darkness does **not** mean every action fails.

It changes what failure and consequence are allowed to cost.

### Everyday Hostility

Controls background prejudice, cruelty, exclusion, harassment, petty unfairness, and other forms of mundane social hostility.

This can operate alongside either AutoWorld or manually configured Darkness.

### World Law

Controls how much room the setting permits for exceptions.

A flexible world may bend.

A rigid one expects characters to live with its institutions, customs, systems, physical laws, or social rules.

### Reveal Cadence

Controls how quickly earned information becomes available.

Mysteries can breathe without requiring every NPC to suddenly become cryptic for sport.

### Failure Consequences

Determines what follows an **actual failed attempt**.

It does not make attempts fail.

This distinction is important enough that I am putting it in its own sentence.

### Graphic Injuries

Separately controls whether injury description may become graphic.

Violence severity and descriptive explicitness are not the same dial.

---

# ANTAGONISTS

## `lotus_villains`

The antagonist system handles recurring opposition separately from general world hostility.

### Antagonist Progression

Can use a fixed stage or gradual escalation.

### Active Antagonist

Names the current antagonist or opposing group.

When left blank, the engine may rely on whoever is already established.

### Villain Archetype

Defines the antagonist's primary method of pursuing their goals.

This shapes behavior more usefully than simply labeling somebody "evil."

### Current / Starting Stage

Defines either the current manual stage or the starting point for gradual progression.

### Turns per Stage

Controls the pace of automatic escalation in Gradual mode.

### Antagonist Fixation

Adds persistent fixation expressed through the antagonist's existing methods and personality rather than flattening every villain into Generic Possessive Guy #14.

### Link to Darkness

Determines whether world Darkness affects antagonist escalation, broader consequences, or neither.

### Reset Incremental Arc

Restarts gradual antagonist progression when deliberately beginning a new arc.

---

# RECORDS & STATE

## The engine's clipboard

### Tracker Engine

Selects the tracking system.

Built-in Native tracking is required for the deeper motive and psychological ledgers.

### Tracker Display

Controls how tracked state is shown.

### What to Track

Determines which categories of information the built-in tracker should retain.

### Motive Ledger

Tracks goals, motives, pressures, and relevant changes over time.

### Psychological State Ledger

Tracks psychological state for up to three NPCs.

This is continuity support, not an excuse for the prose to constantly announce diagnostic labels.

The ledger remembers.

The narrative still has to *show*.

---

# CAMPAIGN MODE

## Gabrielle as Dungeon Master

Yes, I have another job.

Campaign mode is independent from ordinary Gabrielle commentary and provides its own console.

### DM Panel Style

Choose between a larger portrait-oriented panel and a compact presentation.

### Character Sheet

Provides access to the current sheet.

### Dice Rolls

Can pre-roll an appropriate check for the next turn, with the result revealed through interaction.

### DM Action Choices

Adds campaign-oriented action paths.

These yield to the main CYOA system when the ordinary choice engine is active.

### Opening Character Setup

An opening-only stat builder.

Characters begin from the configured baseline and distribute their available points within the setup rules while preserving already-established stats.

---

# MODEL ROUTING

## Different brain, same machine

### Detect Model Automatically

Attempts to recognize the active model and apply the appropriate adapter.

### Manual Model Choice

Fallback for models the automatic system cannot recognize or when automatic detection is disabled.

The narrative engine remains shared.

Adapters handle model-specific behavior.

---

# REASONING & CONTINUITY

## Private support machinery

### Reasoning Wrapper

Controls the private reasoning format used around generation.

A Custom wrapper can use the configured Thinking Tags.

### Control Pass

Determines how much structured checking Gabrielle performs before producing the final response.

### Control-Pass Placement

Controls where those instructions sit within the assembled prompt.

### Continuity Summary

Periodically condenses recent scene information into a private continuity reference.

### Turns Between Summaries

Controls summary frequency.

### Messages to Summarize

Limits how much recent conversation is included in each refresh.

### Extra Scene Checks

Adds another short private evaluation of scene pressure, priorities, and likely costs.

---

# ROLL ENGINES

## Controlled chaos

### Prose Variation Rolls

Introduce controlled variation into recurring prose habits.

A steadier mode limits drift.

### Random Event Rolls

Can produce small scene events or more disruptive complications.

### Event Frequency

Controls how often event rolls are allowed to matter.

### Chaos Harm Filter

Limits how easily a chaotic event may produce serious harm.

The scene still has to support the outcome.

### Show Event Results

Optionally exposes a compact record when an event roll actually affects the scene.

### Slowburn Signal Rolls

Adds uncertainty to emotional reception.

### Emotional Impact Check

Evaluates significant emotional signals.

### Story Context for Emotional Rolls

Allows tracked story and relationship pressure to contribute.

### Wildcards

Occasional brief absurdity.

Then back to work.

---

# LOTUS UTILITIES

## The miscellaneous drawer

### Extra Utility Prompts

Optional specialized tools and behaviors that do not belong cleanly to the major narrative systems.

### Music controls

Can support scene or roleplay music workflows where configured.

The engine's older `lotus_song` concept lives more naturally here now: tonal reinforcement when music is actually being used, rather than pretending every scene requires its own soundtrack.

---

# FINISHING TOUCHES

Before output, the engine still has one last job:

make the whole pile behave like one system.

That means reconciling active settings, scene context, character information, story state, model-specific behavior, requested style, and any visible interfaces before the response reaches the user.

The final pass watches for things like:

- characters sounding suspiciously identical,
- knowledge they should not possess,
- continuity mistakes,
- abandoned scene pressure,
- prose patterns repeating themselves into paste,
- settings contradicting one another,
- optional systems leaking into scenes where they are disabled,
- interfaces replacing narrative instead of supporting it,
- tracked state being treated as exposition rather than background continuity.
