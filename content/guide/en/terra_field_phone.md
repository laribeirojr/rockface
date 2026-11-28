# RockFace Terra: field collection on the phone

## What it is for

Record the field on the phone, with or without a signal, and send it to the site when the network is reached:

* the holes nearest to you, with their distance and bearing, and an arrow that **guides you to a hole**;
* **your position** recorded on a hole, or a **new hole** where you stand;
* the **SPT**, a **layer**, a **water level**, a **sample with its laboratory data** (moisture, limits, unit
  weight, pocket penetrometer), a **note** and your own **forms**;
* **photos**, **videos** and **audio notes**;
* a **map** of the site with the holes, the boundary, the background maps and you.

## Before you start

On the computer of the site, the **Field** page of RockFace Terra (see
[RockFace Terra: the field team, field packages and the review](terra_field.md)): a member with the role *field* and
an access code. The phone and the computer on the same network (the office's Wi-Fi, or the phone's own hotspot).

## Step by step

1. On the computer, **Field** → **Phones**: keep **HTTPS** ticked and click **Start the field server**. The page
   shows the addresses to open.
2. On the phone, open one of the addresses in the browser. The first time, the browser asks to trust the
   program's certificate: accept it. Then add the page to the home screen.
3. Type the **access code** and a name for the phone, and **Sign in**. The app keeps the site's data: from now on it
   opens without a signal.
4. **Holes** lists your holes, nearest first. Tap a hole to see its layers and SPT and to record:
   * **Go to the hole**: the arrow, the distance and the bearing;
   * **Record my position here**: the GPS position, with its accuracy;
   * **SPT**, **Layer**, **Water level**, **Sample, lab**, **Note**, or another form from **Forms**;
   * **Photo** and **Video** (the camera), **Audio note** (tap again to stop).
5. **+ New hole** creates a hole at your position.
6. **To send** lists what is waiting; with a signal, tap **Sync**. After the review, each entry shows **accepted**,
   **rejected** (with the reason) or **conflict**.
7. On the computer, the entries arrive in **Field** → **Review**.

## Options

| Field | What it changes |
|---|---|
| HTTPS | The phone gives the position, the camera, the microphone and the offline app only to a secure page; HTTPS makes the program's own certificate |
| Port | The port of the field server (8765) |
| Holes of the member | The phone shows and sends only those (new holes are always allowed) |
| Language | The app follows the phone's language: English, Portuguese or Spanish |

## How it works

* The app is a web page that the phone keeps (a progressive web app). The site's data, the entries and the files
  stay in the phone's storage until they are sent.
* Nothing leaves for an outside service: no map tiles, no fonts, no analytics; the server is the RockFace program.
* Distances and bearings use the haversine formula on a sphere of 6 371 km, the same as the program.
* The author of an entry is the member whose code sent it.
* Audio notes are recorded as WAV at 16 kHz, so the program transcribes them on the computer (Whisper or Vosk). For
  a note typed by voice, the keyboard's own microphone works in every text field.
* The colours of the app follow the identity of the installation.

## From a script

```python
srv = s.field_server(port=8765, https=True)
srv.start()
print(srv.urls)          # the addresses for the phones
srv.poll()               # call it from time to time: the phones' entries into the inbox
srv.stop()
```

## Limits and common problems

* **The phone does not open the page**: the phone and the computer must be on the same network, and the computer's
  firewall must let the port through.
* **No position, camera or microphone**: the page is not secure; use HTTPS and trust the certificate.
* **iPhone**: the compass arrow needs the motion permission; the bearing in degrees works without it.
* The maps on the phone are the site's background pictures, reduced; there are no street maps.

## Coverage

COVERAGE GD1, GD2, GD3, GD4, GD5, GD6, E2 — RockFace Terra 1.12.0.
