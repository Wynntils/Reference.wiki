For detection purposes, the entire world is split into the following areas:

1.  **Tutorial area**
1.  **Western Wynn** (west of the river; roughly between Katoa, Nemract, Time Valley, Pigmen Ravine and Elkurn)
1.  **Eastern Wynn** (east of the river; roughly between Saints Row, Roots of Corruption, Abandoned Mines, Bremminglar)
1.  **Almuj Desert** (Almuj, the desert, Rymek, the mesa)
1.  **Nesaak area** (Nesaak, Lusuco, House of Twain)
1.  **Dernel area** (Troms, Temple of Legends, Dernel Jungle, the Bridge)
1.  **Corkus** (Corkus + Legendary Island)
1.  **The Sea** (all other inhabited islands and POIs on the sea)
1.  **Western Gavel** (up to level 60 parts; roughly between Llevigar, Olux, Bucie, Geliboard)
1.  **Middle Gavel** (level 60+ to <80; between Eastern and Western Gavel; roughly between Kander, Efilim, Aldorei, Letvus and Gert Camp)
1.  **Canyon of the Lost** (Eltom, Thanos to  Kandon Beda).
1.  **Molten Heights** (MH, Maex, Rodoroc).
1.  **Sky Islands** (SI, Ahmsord, Jofash Dock).
1.  **Realm of Light**
1.  **The Void**
1.  **The Silent Expanse**

The purpose of a Detection Run is to let Wynntils gather information about POI (Points of Interest) in that area, such as NPCs, workstations, merchants, boss altars, dungeons, booth shops, etc. This is done by running around in that area, covering all parts where any POIs are known to exist (as a rule of thumb, a POI in this context is "anything with text or a nametag", but *not* loot chests). After the run is done, the result is saved by giving a special command.

When you are covering an area, make sure to err on the side of including too much, rather than too little. A bit of overlap is no problem, but missed areas area. If you are unsure what the reasonable borders of your area is, include a bit extra to be safe.

### How to do a Detection Run

⚠️ First, start by going to Wynntils settings, **Map** > **Telemetry** > **Enable Location Detection**. This needs to be turned on! 

You just need to run (or walk, or ride...) around in the area. You need to get close enough for the entities to load. If you are unsure, make sure you can see them. You do not need to cover areas where you *know* there is no POIs (like up on mountains, on unhabited parts of the sea and desert etc). You need to do nothing special to start a Detection Run (apart from turning on the setting). But to minimize noise in your file, please first go to a good place to start your run, log out and log in again to clear the detection buffer.

To save the POIs you've detected so far, give the command `/detection <filename>`. The file is then found in your `.minecraft` directory. You can save multiple times during the run, to be safe against crashes etc. The data is only cleared when you log out from the server. 

To get a feel for how "far" away detection works (as far as entities are loaded), you can make a small recording just after logging in. The `/detection` command will tell you how many POIs it wrote, and you can also look at the file (it's a normal text file, with one POI per line). You will soon understand roughly how close you need to be to places to have them recorded. (Ignore the lines marked `Other` -- they are most likely not correct and will not be included in the final dataset.)

When you have finished the Detection Run, please name the last saved file like this: `<version>-<area>-<nickname>.csv`, where `<version>` is `prod` (for the normal server) or `beta`, `<area>` is a suitable designation for the area (basically, what is in bold in this table) and `<nickname>` is a way to identify you (discord or minecraft username). An example: `/detection prod-nesaak-magicus.csv`

Finally, upload the file in the channel `#wynntils-dev` on our Discord, and please tag me (`@magicus`).

### Signed up helpers

⚠️ **Make sure you are on Cutting Edge versions, and not Stable releases of Wynntils.**

| Area                   | Helper Production | Helper Beta    |
|------------------------|-------------------|----------------|
| **Tutorial area**       | lucy ✅            |                |
| **Western Wynn**       | lucy ✅            |                |
| **Eastern Wynn**       | TGDevourer        |                |
| **Almuj Desert**       | TomaSajt ✅, Bill8 ✅ | 2eZ4u ✅        |
| **Nesaak area**        | GiantWolf ✅      | Ash ✅          |
| **Dernel area**        | Nic ✅            | SpartanBob      |
| **Corkus**             | Nic ✅             | Ash            |
| **The Sea**            | Massisei ✅        | Trekkie_Cow124 ✅, Ash |
| **Western Gavel**      | AAR360 (🇧🇩) ✅     |                |
| **Middle Gavel**       | Trekkie_Cow124 ✅  | Trekkie_Cow124 ✅  |
| **Canyon of the Lost** | TaintedLion ✅     | TaintedLion ✅ |
| **Molten Heights**     | TaintedLion ✅     | TaintedLion ✅ |
| **Sky Islands**        | TaintedLion ✅     | TaintedLion ✅ |
| **Realm of Light**     | SpartanBob ✅      | SpartanBob ✅   |
| **The Void**           | SpartanBob ✅      | SpartanBob ✅   |
| **The Silent Expanse** | DeadEndOfTheRoad ✅| Larree17 ✅    |
