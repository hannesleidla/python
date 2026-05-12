## Pythoni koolitusel tehtud tööd

# EMTA analüüs

Fail emta.ipynb kasutab analüüsiks teeke 'pandas', 'duckdb', 'matplotlib' ja 'seaborn'. Algandmed on csv-failides 'tasutud_maksud_kaesolev_aasta' ja 'tasutud_maksud_varasemad_aastad'.
andmetega tutvumine - loeme failid sisse nii otse csv-failist, kui ka duckdb teegi abil, kasutades SQL-päringukeelt. Võrdleme kas kahel sisendfailil on sarnane struktuur ja seejärel
liidame nad duckdb sees SQL-i kasutades kokku üheks tabeliks. Kvartal on eraldi tunnus veerus, teeme andmed paremini loetavaks viies selle tunnuse ridadele. Kasutame selleks samuti
SQL keelt. Loome Pythonis funktsioonid stringide töötlemiseks (maakond, tegevusala, kvartal), viimaks andmestiku puhastatud kujule, mille kuvame kasutades SQL-i. Avastuslik andmeanalüüs
toob SQL-i abil esile e/v arvud ja käibed maakondade lõikes ning kuvab erinevaid visuaale kasutades imporditud teeke. Lõpus kasutame veel mannwhitheyu teeki kasutades p-karakteristikut,
mille abil tõestame, et e/v käibe ja töötajate arvu vaheline seos on statistiliselt oluline.
