**1. SQL injection**

1. lisasime .gitignore faili application.yml, et igal uuel commitimisel enam ei commitititaks sellist faili, kus on meie andmebaasi parool sees - > suur turvarisk kõrvaldatud (algselt committisime, seejärel kohe muutsime parooli)
2. kuna kasutame Spring Booti, siis on automaatselt kasutatud JPA - > sisestasime vormist lause DELETE%20%FROM%20%user%20%WHERE%20%id=1, aga ei kustutatud midagi, vaid loodi kasutaja. Ei saa seega DROP TABLE teha mõni halbade kavatsustega kasutaja.

**2. Üldine**

Kasutame POST, mitte GET - > URLi kaudu ei saa muuta kunagi.
Sisselogimisel küsitakse parooli, aga seda USERS lehel ei kuvata.
