# 1.1 Namen Projekta
- Projekt se osredotoča na integracijo umetne inteligence v kontekst avtonomne vožnje z namenom
izboljšanja varnosti, uporabniške izkušnje in odzivnosti sistema.
- Skupine uporabnikov: 
  * uporabniki ki potrebujejo pomožne funkcije, ki prepečujejo človeške napake in nesreče.
  * razvijalci avtomobilskih sistemov, ki iščejo AI rešitve za vključitev v sisteme za pomoč vozniku
- Kakšne so njihove potrebe?
  * Upravljanje avtomobila brez fizičnega dotika (za udobje in varnost).
  * Samodejna prilagoditev vozila vremenskim in svetlobnim razmeram.
  * Opozorilo na voznikovo utrujenost, preden pride do kritične situacije.

# 1.2 Opis Rešitve
Projekt vključuje razvoj treh ločenih AI modelov, ki naslavljajo konkretne potrebe:
1. **Model za upravljanje z gestami:** Omogoča nadzor nad določenimi funkcijami vozila (npr. upravljanje radia, upravljanje klime...) s pomočjo ročnih gest, zajetih preko kamere.
2. **Model za prepoznavo okoljskih razmer:** Analizira sliko okolice in določi, ali je dan/noč in kakšno je vreme (sončno, deževno, megleno). To omogoča avtomatsko prilagajanje svetlobnega sistema in hitrosti.
3. **Model za zaznavanje utrujenosti voznika:** Spremlja obrazne značilnosti voznika (npr. pogostost mežikanja, položaj glave) in opozarja ob znakih utrujenosti.

# 1.3 Funkcionalne Zahteve Projekta
## Ključne funkcionalnosti:
* Zaznavanje in interpretacija ročnih gest v realnem času
* Razvrščanje vremenskih pogojev iz kamere
* Spremljanje obraza in prepoznava znakov utrujenosti
* Enotni GUI vmesnik za prikaz rezultatov vseh treh modelov
* Simulacijsko okolje za testiranje modelov (npr. s posnetki ali preko kamere)

## Sistemske zahteve:
* Python <= 3.12.2
* OpenCV, TensorFlow/Keras, Mediapipe
* Angular v20
* Node.js >= 20
* npm <= 10.9.1
* nameščen mosquitto eclipse (https://mosquitto.org/download/)
* Kamera ali vnaprej posneti videi
* Vzpostavljeno ZeroTierVPN omrežje

## Pomembno
* zaradi OpenCV MediaPipe, ki je uporabljena za analizo gest, ne sme nobena pot vsebovati presledkov ali šumnikov