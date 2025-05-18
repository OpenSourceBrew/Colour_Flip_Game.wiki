# **Open Source Brew**

## Mūsų projekto komandos nariai
Kauno technologijos universiteto, Informatikos fakulteto, IFZ-3/3 grupės studentai:
* Ema Nickutė
* Urtė Jankauskaitė
* Dominykas Šimonis
* Marijus Domskis

## Projekto aprašymas
Colour Flip - tai 2D nuotykių žanro vieno žaidėjo žaidimas, kuriame pasiklydęs Pelėdukas bando ieškoti išėjimo iš gilių urvų. Juose galima išvysti ir žėrinčių įvairiaspalvių kristalų, ir pražūtingų aštrių prarajų. Čia taip pat slypi ir paslaptinga gravitacijos galia, kuria Pelėdukas gali pasinaudoti, pasiekiant aukštas urvų papėdes. Žaidimas skirtas Windows operacinei sistemai, veikėjo valdymas yra suderinamas ir klaviatūrai, ir žaidimų pulteliui.

## Techninis aprašymas
Žaidimas buvo sukurtas naudojantis žaidimų kūrimo programa "Godot". Projekto valdymui ir komandos darbui buvo pasitelktos priemonės: "JIRA", "Discord".

Pagrindinis projekto techninis reikalavimas - sukurti 2D platformer tipo žaidimą, kuris turėtų lygių bei gyvybių sistemą, veikėjas klaviatūros klavišų pagalba galėtų judėti pirmyn - atgal ir pašokti į viršų, o pagrindinė veikėjo kliūtis būtų netinkami (spalva išsiskiriantys) blokai, ant kurių užlipus būtų prarandama viena gyvybė iš daugiausia galimų.

Įgyvendintos užduotys:
* Veikėjas gali šokinėti, judėti pirmyn (į dešinę) - atgal (į kairę).
* Suprogramuota gravitacijos mechanika.
* Suprogramuota gyvybių sistema ir mirties mechanika.
* Sukurta veikėjo duomenų sistema, parodanti veikėjo dabartinį lygį bei gyvybių skaičių iš visų galimų.
* Sukurti lygių, interaktyvių elementų bei veikėjo dizainai.
* Suprogramuoti lygiuose judantys blokai (aukštyn-žemyn, dešinėn-kairėn).
* Integruota muzika lygiuose, pradiniame Menu lange.
* Suprogramuota lygių perėjimo (portalo) mechanika.
* Sukurtas pradinis Menu, Instrukcijų, Istorijos, Pauzės, Mirties bei Laimėjimo langai su jų funkcionalumais (veikiantys mygtukai, leidžiantys įeiti, išeiti iš žaidimo, sugrįžti atgal į žaidimą, paleisti jį iš naujo).

## Projekto testavimas
![Ekrano kopija 2025-05-07 205958](https://github.com/user-attachments/assets/a7e1d27f-1e77-4923-9d2d-c90451f8468f)
![Ekrano kopija 2025-05-07 210148](https://github.com/user-attachments/assets/11254e40-b871-46dc-a7bb-b34f6bf16dab)

## Vartotojo dokumentacija

Atidarius žaidimą, matomas pradinis Menu langas.
![image](https://github.com/user-attachments/assets/368d9828-ee2c-49c7-9787-1ebeb50c129d)

Jame galima pasirinkti nueiti į Instrukcijų langą.
Čia yra nurodomos pagrindinės veikėjo valdymo komandos:
* judėti į dešinę ("D" arba →);
* judėti į kairę("A" arba ←);
* pašokti į viršų ("W", "Space" arba ↑);
* pakeisti gravitaciją ("Shift" arba "Enter");

![image](https://github.com/user-attachments/assets/9ff12e6b-2459-4485-ade9-1ea2ddef9296)

Menu lange paspaudus mygtuką „Pradėti žaidimą“, pasirodys Istorijos langas, kur darkart paspaudus tą patį mygtuką, žaidėjas pradės žaisti.
![image](https://github.com/user-attachments/assets/e4844518-c639-49cf-9f84-74e32674be5a)

Žaidimas prasideda pirmame lygyje, kurį įveikus lygio gale reikia pereiti per portalą, kad žaidėjas patektų į kitą lygį.
![image](https://github.com/user-attachments/assets/e106cd40-1e6f-4ec0-bfd7-dcbd886d9806)

Iš viso žaidimas turi 12 skirtingų lygių, kurie tampa vis sudėtingesni didėjant lygiams.
![image](https://github.com/user-attachments/assets/6de99465-5feb-44f5-b565-f448871d6308)
![image](https://github.com/user-attachments/assets/8668f271-d44f-4799-95a6-95e7f3553318)
![image](https://github.com/user-attachments/assets/2f75dba0-94c1-4e5d-990f-e1ae856e2918)
![image](https://github.com/user-attachments/assets/e9e5fea7-c08a-4698-bb0d-552e2795a629)

Žaidimo veikėjas iš viso turi 10 gyvybių. Kai jas visas praranda žaidimo metu, žaidėjui iškrenta Mirties langas, kuriame jis gali pasirinkti pradėti žaidimą iš naujo arba grįžti į pagrindinį Menu langą. 
![image](https://github.com/user-attachments/assets/fc58c591-8d21-4ead-acb6-bbf8ffe7bf73)

Norint sustabdyti žaidimą, reikia paspausti "Esc" klavišą. Pauzės lange galima pasirinkti tęsti žaidimą, pradėti iš naujo arba sugrįžti į pradinį Menu langą.
![image](https://github.com/user-attachments/assets/3cfd39fb-4735-4d65-861e-cdac0b5b04a6)

Sėkmingai perėjus visus lygius, žaidėjui bus parodomas Laimėjimo langas su pasirinkimais grįžti į pradinį Menu langą arba išeiti iš žaidimo.
![image](https://github.com/user-attachments/assets/c69f1315-7963-4aaf-8519-c445c54c5a25)

## Žaidimo taisyklės

* Žaidimą sudaro 12 galimų lygių, kuriuos visus perėjus bus laimimas žaidimas.
* Norint įveikti kiekvieną lygį, reikia išvengti netinkamų (spalva išsiskiriančių) blokų ir pasiekti lygio pabaigoje esantį portalą į lygį
![image](https://github.com/user-attachments/assets/82a122e7-dbfd-4a8a-95cb-e2132f938593)
.
* Kiekvieną kartą užlipus ant netinkamos spalvos bloko bus prarandama po vieną gyvybę iš visų 10 galimų. Tuo atveju žaidėjas turės pradėti žaidimą nuo dabartinio lygio pradžios. Kai žaidėjas nebetenka visų 10 gyvybių, jam pasirodo Mirties langas ir žaidimas būna baigtas.
* Viso žaidimo metu galima surinkti 6 papildomas širdutes 
![image](https://github.com/user-attachments/assets/a48b28e8-43a8-4a24-87ab-49c3cbb112de)
, kurios sugrąžina prarastas veikėjo gyvybes.
* Žaidėjui įveikiant lygį gali tekti pasiekti aukštas vietas, o tą galima padaryti pakeitus veikėjo gravitaciją iš traukimo žemyn į traukimo aukštyn (tereikia paspausti "Shift" arba "Enter" klavišą). Darkart paspaudus tą patį klavišą, gravitacija pasikeis į prieš tai buvusią.
***
