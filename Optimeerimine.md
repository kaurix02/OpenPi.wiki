#Optimeerimine

Kasutasime Google PageSpeed teenust veebilehe hindamiseks.

##Algne seis:

![Pealeht](https://2ltj0w-ch3302.files.1drv.com/y3mPEyKPvAkV93Mgmzl-aigXM9RPSFW0XC5DofoqKPBRv2oGgzyji9Wa0-M0GVDtPR9xTJ5zi07YthKI3FjJZHD7UpNCN4QP1fvDWECOSH1lGtg3K7_dWUOeo29-dXGlfc1MlFmkUGWCiGqc136uGsi7k2XxIpsDeZ-ld9kTZyX55Y?width=982&height=438&cropmode=none)

![Login leht](https://07qsdg-ch3302.files.1drv.com/y3mj0sNE5u8e2TvlI83mkfOJKLBcPaRgeDLmdEF0F4e7ZiS-5OfV3AefbnWDP4d79h2LWOGTrT37fYUe3tRtvrZdjTO6Acj434CzrzYLqwCechAfBCo47N142Yid1rhYWalVmdLuezblyRFd6gwpfFFapueqYa2ksE-sYFNredro6I?width=980&height=442&cropmode=none)

![Pitsade leht](https://2btj0w-ch3302.files.1drv.com/y3mhwl-1NjGo1sdUcbd7ftJpxs264Ee8F5CBU4nEDNgVy-0Zb3L8wnusk-oAHRAR5PG-E3VSALbHoqVBThHSabO9vd9ZmHIGibk0YVQVcDHR5XWpUC5uLCXeqh6SuWs2grhtw7_BnQfkP3K_JZIZZCM5z8ooYEfacCwIi8iVdybx5s?width=978&height=381&cropmode=none)

![Faktide leht](https://3lqsdg-ch3302.files.1drv.com/y3mKSaefcnhsCFzq8cQ0WFTMfKLqguSAHdUnGHCo_eNbucNQQVBMe4Lt6b2R-dbHtsXbhWeRavs-GZBDJizrEI4yqLFlj31ul-hgNh5UKnuGEHVNl3e_77S2Qt5h-wiXlDp6NgphfKsE0dUhfRigLrv6SMh--GQwdtcLLsIftCAqAQ?width=980&height=387&cropmode=none)

Kontaktide ja meiepoolse info lehed on kõige lihtsamad lehed, mistõttu keskendusime keerulisematele lehtedele. Läbivad probleemid/võimalused rakendasime ka nendele, kuid täpne optimeerimiseelne hinnanguinfo puudub.

##Muudatused:

**Eliminate render-blocking JavaScript and CSS in above-the-fold content:**

Eeldab js ja css sisu otse HTML-i kirjutamist. Läheks vastuollu kursuse sisuga. JavaScripti skriptid muutsime asünkroonselt laetavateks, lehekülje funktsionaalsust ei piiranud.

**Enable compression:**

Nõuab Azure'i IIS serveri konfiguratsioonimuudatust. Vaikimisi pakitakse enamus saadetavaid faile kokku, eranditena ei pakita Facebooki pluginaga seotud kahte faili, mille kohta PageSpeed spetsiifiliselt kaebas. Azure'i IIS serveri sätetele on ligipääs piiratud. Muudatusi ei tehtud.

**Leverage browser caching:**

Tahab, et päringu header sisaldaks infot, kui kaua hoida saadud asju cache'is. Seda saab teha serveripoolset konfiguratsiooni muutes (Azure'i IIS server). Muudatusi ei tehtud.

**Prioritize visible content:**

Väidab, et HTML kirjeldab vaid 8% lõpuks nähtavast infost. Täpsemalt ülejäänud 92% on Google Maps kaart, mida HTML otseselt ei kirjelda, vaid kasutab skripti. Soovitatakse ka HTML/CSS/JavaScripti faile väiksemaks teha tühikute eemaldamisega ja lühemate muutujanimede kasutamisega. Soovitatud tööriist HTML Minifier suutis ainsaks muudatuseks pakkuda kõikide tühikute/reavahetuste/treppimise eemaldamist, muutes HTML faili väga raskesti loetavaks ja hallatavaks. Eemaldasime vaid osad liigsed reavahetused, mis muutis failid vaid veidi väiksemaks. Loetavus säilis.

##Seis pärast muudatusi:

![Pealeht](https://2rtj0w-ch3302.files.1drv.com/y3mRX3UaRXm19G8RRbKLF5iIvXT4--LGajeASd_oWLmwzCH6tc6TTU_xEnkXgduWG3yTRJtFr0jIbihr48W9FuLJfrh9lf73TyJJQnmwt7MqrlogfPKdT7jN_ruxgFKDSYTBnwB-sZosn3sNFGaWCrDbUEiGAi1UwaT6eL2p4fcjuA?width=1009&height=370&cropmode=none)

![Login leht](https://0rqsdg-ch3302.files.1drv.com/y3m7YRpkC1E2BeVFzmZiPGTjTPA7-BYX8ruo3DlsuvKI9jk0WEc4z_b2TFy_P50MtbUHm30Cs0uomkWtLdmGp5cfgUZ3dvJqte6AHzEeLlbZAMb_Mm0SYJ07xPSzku8YNppx3hNT-tCBzPZ_XDhAcuZETYodU8ntUMhXwOQMQW2Pc8?width=977&height=397&cropmode=none)

![Pitsade leht](https://3bqsdg-ch3302.files.1drv.com/y3mMnWHEyurbSN8OCrrc2iJPRutF5i72DpSv67LsK0MYGjOek0HvxNUdanvWPhQagvR67_WV11iFhxKMu49LMPaiyatJ383G8QLhIjHS7m4at7m2hlUWukTOfZaFAKMDlQpVVVRoJHmSz3UVKl08F7F18A2G9rBUKFn0qPmvKy5kdU?width=985&height=341&cropmode=none)

![Faktide leht](https://27tj0w-ch3302.files.1drv.com/y3mPDtAfUI_PI0uuXGd3hVsP45eF1iSLPGL4Vhp8Ev3yCGS0_dqI6Syu1s0OZj_vTp4Jafa9MBjxFyvjDKsFt0l9ddf-470PHOsYQxuU9YsfIwNt9gbOCTWvplk8NCDl5OtcmOLTMBHdDsubBNTJUfU5AUUvXbyfrQTInBDq8J_DKs?width=989&height=337&cropmode=none)

Keskmiselt paranesid lehekülgede hinnangud 4.75 punkti võrra, kõik leheküljed said 'rohelise' hinnangu (85+ punkti). Alguses vaatlemata lehed ('Meist', 'Kontakt') said lõpptulemuseks 90/100.

Märkus: lehekülje hindamiseks PageSpeediga soovitame eelnevalt lehekülg teises aknas/sakis avada - nõnda on kindlustatud, et lehekülg on 'ärkvel' ning analüüs toimib. (Azure'i tasuta veebirakenduse eripära)