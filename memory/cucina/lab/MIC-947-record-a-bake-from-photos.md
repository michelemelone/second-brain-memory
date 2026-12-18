# MIC-947: record a bake in the Kitchen diary from photos (Luigi does it alone)

Done 2026-12-18. Skill: kitchen-diary. Command: personal-assistant/programs/bin/bigmike-cucina.

How, in order:
1. `bigmike-cucina bakes` (no duplicate), `bigmike-cucina recipes` (pick the id the owner named/saved: napoletana-contemporanea-3).
2. Read both photos (Read tool on lab-attachments/<id>/original.jpg). Crumb from the CUT photo: irregular, some large alveoli -> `aperta` (app predicted media 61, real aperta 82).
3. `bigmike-cucina bake --recipe <id> --crumb aperta --date YYYY-MM-DD --notes "<Italian: rim, bottom, crumb, toppings>" --photo <file1> --photo <file2>`; no --ext, no --minutes (the command sets ext = predicted and says so in the note).
4. Proof: read-back line "Bake bmxti9yp3 ... photos 2"; `bigmike-browser open http://192.168.12.200:3540/#/diario`, scroll, `shot` to data/media/outbox, Read it: 2 thumbnails; click a thumbnail (x,y) opens the lightbox (close with the X at top right). Delete the screenshots afterwards.
5. Never press "Applica correzione alle farine" when extensibility is not measured. If saved recipe times differ from what he did (here 24 h times, baked same day), say it in one line; do not change the recipe.
