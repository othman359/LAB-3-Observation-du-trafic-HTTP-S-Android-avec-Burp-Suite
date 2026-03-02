 # LAB-3-Observation-du-trafic-HTTP-S-Android-avec-Burp-Suite 
 
AUDIT DE FLUX MOBILE : 

1-Informations Générales : 
 
Périmètre : Émulateur de labo (Pixel 6 API 36), cible autorisée (neverssl.com)
Date/Heure : 24 février 2026 à 15h15
Configuration Technique :
Version Burp : Burp Suite Community Edition v2026.1.5.
IP Hôte (<IP_HOTE>) :192.168.32.1
Port Proxy (<PORT_PROXY>) : 8080.

2-Realisation : 

Phase 1 : Préparation de Burp Suite
<img width="1017" height="711" alt="image" src="https://github.com/user-attachments/assets/2c6e31b9-3bd7-4381-bea4-aaccea2f737e" 
<img width="1019" height="649" alt="image" src="https://github.com/user-attachments/assets/b7966c3a-9ef8-4549-b075-bb2e4059633f" />

3- Pour autoriser le trafic entrant, on exécute la commande : 

<img width="550" height="29" alt="image" src="https://github.com/user-attachments/assets/27ac89dc-7bc6-4939-a8b1-f006e02a39c3" />
<img width="962" height="252" alt="image" src="https://github.com/user-attachments/assets/c18ed83f-22b3-4fd9-9f7e-4b593c1ae93e" />

 4-Configuration de l'Émulateur (La Cible) : 
 
  <img width="321" height="435" alt="image" src="https://github.com/user-attachments/assets/ed370dcb-d809-4288-aefd-ae0685a4e5d1" />
 Sur le navigateur de l'emulateur, on tape http://neverssl.com pour vérifier l'apparition des requêtes dans l'onglet Proxy : 
  <img width="268" height="602" alt="image" src="https://github.com/user-attachments/assets/7400cb19-1d09-4d46-84b2-b6f541aa4fa4" />
  <img width="772" height="416" alt="image" src="https://github.com/user-attachments/assets/721bd25d-0ecf-4534-95cc-abc41ba97139" />











