# Implementacija skupnega GUI vmesnika, ki združuje vse AI skripte, ki smo jih ustvarili pri predmetu Umetna inteligenca
## SCRUM-125 Ustvarjanje skupne aplikacije GUI za 3 modele
### Namen implementacije
- Da imamo eno vmesnik, preko katerega lahko uporabljamo posamezne naučene modele
### Način implementacije
- Ustvarjen python GUI vmesnik kateri izvaja posamezne modele in vrača rezultate

# Izdelava spletnega vmesnika za vizualizacijo rezultatov
## SCRUM-110 Izdelava spletnega vmesnika za vizualizacijo rezultata modelov
### Namen implementacije
- Da lahko prikažemo izvedbo funkcionalnosti za posamezen rezultat modela
### Način implementacije
- Z tehnologijo Angular v20, ustvarjen spletni vmesnik v katerem je v TypeScriptu izvedena logika oz. mapiranje rezultatov v funkcionalnosti

# Vzpostavitev ZeroTierVPN-a in dograditev povezave na skupni broker v backend-u
## SCRUM-20 Mosquitto MQTT, Docker, Python (paho-mqtt), VPN
### Namen implementacije
- Da lahko sistem uporabljamo na oddaljenih računalnikih, ki so povezani na skupnem virtualnem omrežju
### Način implementacije
- Z uporabo ZeroTierVPN ustvarjeno virtualno privatno omrežje, ustvarjen mosquitto.conf konfiguracija, ki ustrezno zažene naš broker

# Nadgradnja spletnega vmesnika za povezavo na MQTT
## SCRUM-128 Nadgradnja spletnega vmesnika - podpora MQTT in dodatne funkcionalnosti
### Namen implementacije
- Da lahko tudi spletni vmesnik pridružimo na enako omrežje in beremo realno-časovne rezultate backend pythobn skript
### Način implementacije
- Ustvarjen mqtt.service.ts, ki se poveže na dano omrežje, subsriba na sporočila in te ustrezno opredeli
