# RockFace Terra: dictation in the field

## What it is for

Say the log of a boring as you would say it to a colleague, and RockFace reads it into its fields:

* **layers**: "from two to four and a half metres, silty clay, red, soft, with gravel" — the depths, the main and
  subordinate soil, the colour, the consistency or compactness and the origin;
* **SPT**: "SPT at five metres: four, five, six"; "thirty in twelve" (30 blows in 12 cm); "own weight thirty";
* **water**: "water level at two point three metres, initial"; "dry hole";
* **the end of the hole**: "end of hole at twelve point four five metres, refusal";
* **samples**: "sample seven from six to six point four five".

It works in Portuguese, English and Spanish, with numbers said in words or written in digits. The speech is
recognised on the computer, without the network, by the same recognisers as the dictation at the microscope.

Nothing is written until you tick it: every proposal shows the words it came from, and a proposal with a doubt comes
unticked.

On the phone, record an **audio note** on the hole. In the office, **Read the dictation** turns it into entries that
wait for the review like any other. Mio also tells you what is still **pending** in a hole, asked in words or by
voice.

## Before you start

* Speaking needs a speech model (Whisper or Vosk). Download it once with **Voice models…**, as in the dictation at
  the microscope. Typing needs nothing.
* The hole must exist in the site.

## Step by step

1. On the computer: select the hole in the list, open its tab and click **Dictate…**.
2. Click **Listen** and speak, or type in the box. Each sentence is read as you go, and you can also click
   **Read**.
3. Check the table. **What** says if it is a layer, SPT, water, sample, the end or a note. **Read as** shows the soil,
   colour and state, or the SPT as in the field book. **Heard** shows the words used. **Doubts** says why a line is
   unticked: no depth, the base above the top, a state that does not suit the soil, an SPT that does not add up, a
   depth guessed from the last SPT, or words that could not be read.
4. Tick or untick, then click **Write the ticked to the hole**. A dictated layer takes its place among the hole's
   layers: the parts of the old ones it covers are cut away. An SPT gets its sample, and the end of the hole gets
   its reason.
5. **In the field without a signal** (the program's field mode, on a field package): choose
   **Dictation (layers, SPT, water, end)**, then speak or type. What is read with certainty becomes entries of the
   package, and the rest is kept in a note.
6. **From the phone**: in **Field → Review**, select the audio note and click **Read the dictation**. The note is
   transcribed first if needed. Its layers, SPT, water, samples and end become entries of the same author, pointing
   back to the note, and what could not be read is kept in a note.
7. **Ask Mio**: "o que falta no SP-03?", "what is missing in SP-03?", "¿qué falta en el SP-03?". Mio lists the
   office review's pending items of the hole and the field entries still waiting. You can type the question or use
   Mio's microphone.

## How it works

* **Clean-up:** the phrases recognisers invent on silence are dropped. So are the words a speaker adds while
  thinking ("hã", "então", "uh", "bueno"), and a word said twice in a row. Numbers keep their repeats, because
  "two, two" are two blows. In English, "um" is a pause and not "one".
* **Items:** the text is cut at the sentences, at the words that start another kind of entry (SPT, water, sample,
  end of hole), and at a new depth range ("from … to …", "até …"). So it also works without punctuation, as some
  recognisers give it.
* **Vocabulary:** the soils, origins and states are the program's own names in the three languages, with their
  adjectives ("siltosa", "sandy", "arcillosa") and synonyms ("rijo", "fofo", "firm"). The codes written are the
  program's, so the hatches, states and checks work as for typed layers.
* **Numbers:** "dois vírgula três", "two point three", "dos coma tres", "um metro e meio", "four and a half". An SPT
  is three segments of 15 cm unless a penetration is said ("thirty in twelve"). Its N is the sum of the last two, and
  an "N" said that disagrees is a doubt.

## From a script

```python
s = prj.terra_example()
r = s.read_dictation("SP-03", "SPT aos treze metros: dez, doze, quinze.")
print([(i["kind"], i["fields"], i["doubts"]) for i in r["items"]])
s.apply_dictation("SP-03", "De onze a doze metros, silte arenoso, compacto. SPT aos doze metros: 20, 25, 30.")
s.field_dictation(entry_id)                       # an audio note of the inbox, already transcribed
rf.terra_dictation.interpret("From 0 to 2 m, silty clay, red, soft.").to_dict()
```

## Limits and common problems

* The recognition is only as good as the speech model and the microphone. Read the **Heard** column before writing.
* An SPT said with only its N ("N nine") is not written: say the three segments.
* A layer said without depths, or with "até" (up to) where the top is not the last layer's base, needs a depth; it
  comes unticked.
* The phone does not recognise speech itself (it would need the network). It records the audio note, and the
  computer reads it.

## Coverage

Terra's innovation TI3 — RockFace Terra 1.15.0.
