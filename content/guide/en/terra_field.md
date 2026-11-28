# RockFace Terra: the field team, field packages and the review

## What it is for

Organise the field work of a site and bring what the field records into the site without retyping it:

* the **team**: who sees the site, who sends field entries, who reviews them and who manages the team;
* **field forms**: the SPT, a layer, a water level, a sample with its laboratory data, the daily report, and
  your own forms;
* **field packages**: the site's data taken to a laptop or a tablet with RockFace, where the **field mode** records
  entries without a signal; the package comes back to the office;
* the **review**: every entry from the field (a phone or a package) waits in the site's inbox until a reviewer
  accepts or rejects it, with a log of who decided what.

The phones of the team use the field app of the next page,
[RockFace Terra: field collection on the phone](terra_field_phone.md).

## Before you start

A site with its holes. For the photos, videos and audio notes, a folder: by default the project's folder
(`<project>_media`); a project on a server needs one chosen on the **Team** tab.

## Step by step

1. Open the **Field** tab.
2. On **Team**, add each member: **Login**, **Name**, **Role** and, if the member works on some holes only,
   **Holes** (codes separated by commas). Click **Save the member**.
3. **New access code** gives the member's code for the phone app. It is shown once; a new code replaces the old.
4. To work on another computer: on **Field packages**, choose the member (or all the holes), keep **With the maps**
   ticked and click **Make a field package…**. Copy the `.rfield` file to the laptop or tablet.
5. On that computer, **Field mode on a package…** opens the package: choose the hole and the form, fill it in and
   click **Save the entry in the package**. A hole code that is not in the package becomes a new hole.
6. Back at the office, **Receive a package back…** puts the package's entries and files into the inbox.
7. On **Review**, the list shows what is **to decide**. Select one or more entries and click **Accept**, or
   **Reject…** with the reason (the author sees it on the phone).
8. An audio note: **Transcribe the audio** writes its text on this computer; the text goes with the attachment.
   **Open the file** opens a photo, a video or an audio note.
9. The **Log** tab lists every decision: when, by whom, the author, the hole and the content.

## Options

| Field | What it changes |
|---|---|
| Role | **viewer** sees; **field** also sends entries; **reviewer** also accepts and rejects; **manager** also changes the team |
| Holes | The holes the member sees and sends entries for (empty = all); new holes are always allowed |
| Entries wait for review | Off: the entries are applied as they arrive (one person in the field) |
| Folder of the photos… | Where the field files are kept; the hole's attachments point there |
| With the maps | The package carries the background maps of the site, reduced for a small screen |
| Forms | RockFace's five forms, and the forms of your template sets (kind *field*): fields of number, depth, text, choice or yes/no, each with its unit, and what the form becomes — an SPT, a layer, a water reading, a sample with its laboratory values or a note |

## How it works

* **An entry** carries its kind (a new or corrected hole, a position, layers, an SPT, a water reading, a note, a
  photo, a video or an audio note), the hole, the author, the device, the time and the revision of the hole it was
  made on. Each entry has its own identifier, so an entry sent twice is kept once.
* **Conflicts**: each accepted entry advances its hole's revision. An entry that changes a hole's data, position or
  layers and was made on an older revision is marked **conflict**: it goes in only with **Accept the conflict**.
* **Failures**: an entry whose values the site refuses (a depth below zero, a reading kind that does not exist) is
  marked **could not be applied**, with the reason.
* **Accepted entries** change the site as if typed in the program: the SPT is entered with its three segments, the
  water reading with its kind, the position converted to the site's coordinates, the files attached to the hole.
* **Access codes** are kept only as salted hashes; in the server mode the team's roles follow the server's
  (petrographer → field, manager → reviewer, administrator → manager).

## From a script

```python
s.set_member("ana", "Ana", "field", holes=["SP-03"])
s.set_member("rui", "Rui", "reviewer")
code = s.issue_code("ana")
e = s.form_entry("SPT (3 × 15 cm)", {"top_m": "12,0", "b1": 9, "b2": 11, "b3": 13}, "SP-03", author="ana")
s.receive_field([e])
s.accept_field([e["id"]], reviewer="rui")
s.field_package("ana.rfield", "ana")
s.receive_field_package("ana.rfield")
```

## Limits and common problems

* An audio note recorded by another app (not WAV) is transcribed only when ffmpeg is installed; the field app
  records WAV.
* The review applies one entry at a time in the order they were made; a conflict left undecided does not stop the
  others.
* A package belongs to its site: a package of another site is refused.

## Coverage

COVERAGE E2, E28, GD5, GD6 — RockFace Terra 1.12.0.
