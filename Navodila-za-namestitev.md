### Nastavitev Repozitorija
- git clone https://github.com/simsss4/Upravljanje_z_gestami.git
- cd Upravljanje_z_gestami

### Nastavitev Frontend-a
- cd Frontend/DashboardUI
- npm install
- zagon: ng serve -o

### Nastavitev Backend-a
- cd Backend
- python -m venv venv
- .\venv\Scripts\activate
- pip install -r requirements.txt
- zagon: python merging_gui.py

### Nastavitev Broker-ja
- ustvariti zerotier omrežje: https://my.zerotier.com/
- povezava na dano omrežje npr. test network id: 41d49af6c2dcb5ce
- menjava na IP ustvarjenega omrežja v Backend skriptah (detect_env_data, drowsiness_detector, gesture_control_gui)
- menjava na IP ustvarjenega omrežja v Frontend (mqtt.serice.ts)

![image](https://github.com/user-attachments/assets/cfd68d19-c199-491e-8219-5be852b12ccc)
![image](https://github.com/user-attachments/assets/c40c8083-b66b-46fa-b80d-fb63629699c7)

Vzamemo tisti IP na katerem je zagnan Moquitto broker

V skriptah menjamo variable ZeroTierHostIP

![image](https://github.com/user-attachments/assets/01dca834-ecdf-493c-9762-41ae74101c1d)



### Zagon MQTT Broker-ja
- zagon terminala kot administrator nato zagon s ustvarjeno konfiugracijo:
- mosquitto -c "C:\Users\tergl\Desktop\School Repos\UI-projekt---Upravljanje-z-gestami\Končen_Projekt\Backend\mosquitto\config\mosquitto.conf" -v
