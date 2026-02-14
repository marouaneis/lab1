# Lab 1 : Configuration Réseau et Environnement Mobexler

## 1. Objectifs du Lab
* Configuration des interfaces réseau sous Oracle VirtualBox.
* Vérification de la connectivité IP et du routage.
* Test d'accès Internet (DNS et ICMP).
* Établissement d'une connexion ADB avec un périphérique mobile.

---

## 2. Configuration VirtualBox
La machine virtuelle utilise deux adaptateurs pour séparer le flux Internet du flux de contrôle local.

### Adaptateur 1 : NAT (Accès Internet)
<img width="961" height="588" alt="Screenshot 2026-02-14 194242" src="https://github.com/user-attachments/assets/879d91d3-758c-4ddc-b866-4603865707b0" />


### Adaptateur 2 : Host-Only (Communication Hôte-VM)
<img width="957" height="593" alt="Screenshot 2026-02-14 194157" src="https://github.com/user-attachments/assets/d2b7d274-a492-49bf-9dfc-f63b70a0e0f0" />


---

## 3. Analyse Réseau (Système)

### Interfaces IP
Vérification de l'attribution des adresses IP sur les interfaces `enp0s17` (NAT) et `enp0s8` (Host-Only).
<img width="1918" height="931" alt="Screenshot 2026-02-14 193955" src="https://github.com/user-attachments/assets/65666065-1a88-42ea-a0d6-016f83ecfa58" />


### Table de Routage
Vérification de la passerelle par défaut pour s'assurer que le trafic sortant passe par l'interface NAT.
<img width="1403" height="183" alt="Screenshot 2026-02-14 194046" src="https://github.com/user-attachments/assets/4fca7bb8-1850-4c75-8b08-ceccaba3bbfa" />


---

## 4. Tests de Connectivité
Validation de la résolution DNS et de la connectivité vers l'extérieur avec `ping`.
<img width="1681" height="612" alt="Screenshot 2026-02-14 194104" src="https://github.com/user-attachments/assets/efa4098f-4fb2-4dca-9d5a-7ce78d4ca786" />


---

## 5. Connexion ADB
Mise en place du pont de débogage Android (ADB) pour l'analyse d'applications. 
* Commande : `adb connect 192.168.52.101:5555`
* Vérification : `adb devices`

<img width="890" height="332" alt="Screenshot 2026-02-14 195631" src="https://github.com/user-attachments/assets/b18c1a50-e326-403d-ab4b-d5df61f9998f" />


---

## 6. État de la Machine Virtuelle
Capture du snapshot de référence (Baseline) utilisé pour ce laboratoire.
<img width="890" height="332" alt="Screenshot 2026-02-14 195631" src="https://github.com/user-attachments/assets/6a830308-8de7-49bc-8bf4-8c127c0a756b" />
