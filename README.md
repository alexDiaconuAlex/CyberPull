# CyberPull: Tug of War Digital

## Descriere
Acesta este un joc interactiv de tip arcade pentru doi jucatori, inspirat din jocul clasic "trage de sfoara". In loc de forta fizica, sistemul testeaza viteza de reactie a jucatorilor. 

La start, un punct luminos apare fix pe centrul unei benzi LED. Fiecare jucator are un buton pe care trebuie sa il apese cat mai repede pentru a trage punctul luminos in jumatatea lui. Jocul include dificultate reglabila manual in timp real, feedback sonor si un afisaj pentru scor si statistici.

## Componente hardware folosite
* **Microcontroler:** Arduino Uno (sau ATmega328P)
* **Afisaj principal:** Banda LED adresabila WS2812B (1 metru, 60 de LED-uri)
* **Input / Senzori:**
  * 2 x Butoane de tip Arcade (pentru input-ul jucatorilor)
  * 1 x Potentiometru rotativ 10k ohmi (folosit ca senzor analogic pentru a seta "greutatea" sforii / dificultatea jocului)
* **Feedback audio:** 1 x Buzzer pasiv (pentru a genera sunete scurte la fiecare mutare si o melodie cand cineva castiga)
* **Afisaj secundar:** 1 x Display LCD 16x2 cu modul I2C (pentru afisarea scorului curent si a timpului scurs din runda)
* **Alimentare:** Sursa de alimentare externa de 5V (obligatorie, deoarece Arduino nu poate da suficient curent pentru toate LED-urile de pe banda)
* **Conectica:** Breadboard, fire Dupont, rezistente.

## Ce laboratoare (de PM) folosesc?

* **Laboratorul 2: Intreruperi si Timere**
  * Butoanele jucatorilor sunt citite folosind intreruperi externe (INT0 / INT1 sau PCINT) pentru a inregistra instant fiecare apasare, fara a pierde vreun input prin folosirea functiei clasice digitalRead in bucla.
  * Timerele interne sunt folosite pentru cronometrarea rundei si pentru logica de debouncing a butoanelor.

* **Laboratorul 3: Timere si PWM**
  * Buzzerul pasiv este controlat cu un timer setat in modul Fast PWM. Se genereaza frecvente diferite in functie de actiunile din joc (un sunet cand punctul merge spre stanga, alt sunet pentru dreapta si o melodie la final).

* **Laboratorul 4: Convertorul Analog-Digital (ADC)**
  * Convertorul ADC este folosit pentru a citi valoarea de pe potentiometru (0-1023). Aceasta valoare calculeaza dificultatea jocului (cate apasari fizice de buton sunt necesare pentru a muta LED-ul cu o singura pozitie pe banda).

* **Laboratorul 6: I2C (Inter-Integrated Circuit)**
  * Protocolul I2C este folosit pentru a comunica cu display-ul LCD 16x2. Se folosesc pinii SDA si SCL pentru a actualiza pe ecran, in timp real, statisticile jocului si scorul final.


Through-Hole Technology (THT) si placa de prototipare