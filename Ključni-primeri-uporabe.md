# Primer 1: Uporabnik želi preveriti ali je sistem vzpostavljen pravilno
Korak 1: Nastaviti ustrezne IP-je v mqtt.servce.ts in v python skriptah

![image](https://github.com/user-attachments/assets/0b4e9db6-1445-49ce-ad83-cc2280944fd0)
![image](https://github.com/user-attachments/assets/d74ec7e1-9dc8-46e5-93c6-b616136048e6)

Korak 2: zagon frontend-a s 'ng serve -o', odpreti devtools v brskalniku s F12 in premik v konzolo, če je MQTT connected je povezava vzpostavljena.

![image](https://github.com/user-attachments/assets/43f14e13-b6c7-4baf-9b37-c185b29989dc)

Korak 3: Zagnati backend s 'python merging_gui.py', če se po kliku na posamezen model ne izpiše opozorilo je povezava skript uspešna
![image](https://github.com/user-attachments/assets/385e14cb-68e4-47f9-a439-b45e418f09a1)


# Primer 2: Uporabnik želi menjati radijsko postajo z gesto
Korak 1: Zagnati skripto gestne kontrole

![image](https://github.com/user-attachments/assets/350e0ff5-39f6-4d64-9cf8-e79f29dcce4f)

Korak 2: Uporabnik izbere željeno pod-skupino gest

![image](https://github.com/user-attachments/assets/514d5705-953e-4b5a-8676-e02c1001bdd0)

Korak 3: Uporabnik izbere zajem gest in prikaže gesto, po koncu izbere ustavi zajem

![image](https://github.com/user-attachments/assets/9f1b6063-6c75-476d-8cde-a5dd1b6f5828)


Korak 4: Prikaz rezultata na armaturni plošči v spletnem vmesniku

![image](https://github.com/user-attachments/assets/0dc19691-7814-4a8f-bb46-973dc2fb8254)

# Primer 3: Uporabnik želi analizirati okolico vožnje
Korak 1: Zagnati skripto analize okolja

![image](https://github.com/user-attachments/assets/54b186c0-1d81-4def-ad39-075bc34632de)

Korak 2: Uporabniku se prikaže zahteva za vnos slike

![image](https://github.com/user-attachments/assets/57621033-8984-4c0b-beb6-4e8ed38dc1a3)

Korak 3: Po vnosu slike se na spletnem vmesniku prikažejo spremembe na armaturni plošči in izpis podrobnosti v konzoli

![image](https://github.com/user-attachments/assets/727ef4f4-4bac-4bef-a8bc-64ce559c9eb4)


# Primer 4: Uporabnik želi preveriti ali je voznik utrujen
Korak 1: Zagnati skripto analize voznika

![image](https://github.com/user-attachments/assets/97632ea6-3322-43d1-bdb5-c0e95f499d78)

Korak 2: Uporabnik vnese željen video na katerem je viden voznik, katerega model analizira

![image](https://github.com/user-attachments/assets/3aff7b22-85ec-4b03-8be3-36284cb8e230)

Korak 3: Video je analiziran in na armaturni plošči v spletnem vmesniku se prikaže opozorilo če je bila zaznana utrujenost

![image](https://github.com/user-attachments/assets/ecaef5f6-ee22-445d-a877-608b744dbfec)


# Primer 5: Uporabnik želi preveriti statistiko modelov

Korak 1: V spletnem vmesniku v navigacijski vrstici uporabnik izbere 'Statistika'

![image](https://github.com/user-attachments/assets/0c571876-d1c0-473d-aae9-19f7a3448a72)

Korak 2: Uporabnik lahko navigira po modelih in preveri natančnost, matriko zmedenosti, funkcijo izgube...

![image](https://github.com/user-attachments/assets/86ac1153-e818-4f53-aa13-b74ce7e0278d)




