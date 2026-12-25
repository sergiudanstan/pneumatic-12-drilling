# 12 Drilling: unitate specială de găurit

> Model CAD 3D la mărime reală, după un exemplu din cartea Festo *99 examples of pneumatic applications*. Desenele din carte nu sunt incluse; geometria și dimensiunile sunt refăcute de la zero, iar componentele cumpărate sunt simplificate, nu modele Festo oficiale.
>
> Este un concept. Nu a fost construit sau certificat. O persoană calificată trebuie să verifice proiectul înainte de orice utilizare.

![Cadru din simulare](images/overview.png)

O masă rotativă cu mandrine duce piesele, pas cu pas, prin fața a două unități de găurire care lucrează din părți opuse. Un manipulator pe portal scoate piesa gata, o lasă pe jgheab și pune un semifabricat în loc.

**[Film MP4](https://github.com/sergiudanstan/pneumatic-12-drilling/releases/download/film-1/12-drilling.mp4)**, înregistrat din simularea interactivă.

![Vederi](images/views.png)

## Date principale

| Mărime | Valoare |
|---|---|
| Avansul fiecărei unități de găurire | 0–98 mm |
| Masa rotativă | pași de 90° |
| Deplasarea manipulatorului | 440 mm pe X, 150 mm pe Y |
| Masa modelului | aprox. 1061 kg, 51 de corpuri |

Cartea nu dă dimensiuni. Toate cotele de aici sunt alese.

## Ce s-a verificat

- Poziția de pornire: fără suprapuneri între piese (verificare exactă a nucleului CAD).
- 14 poziții ale ciclului, fără suprapuneri (verificare rapidă pe plase).
- Ciclul a rulat complet în simularea fizică.

Prinderea în gheare și în mandrine este ilustrată. Găurile și așchiile nu se formează în simulare.

Nu s-au verificat rezistența, sudurile, șuruburile, ancorarea, vibrațiile, debitul de aer și toate combinațiile de mișcări.

## Pericole nerezolvate în model

- **Lipsește îngrădirea.** Burghiele, mandrinele și portalul se mișcă la vedere. Este nevoie de carcasă cu ușă interblocată.
- **Așchii și piese aruncate** dacă o mandrină pierde presiunea. Sunt de prevăzut prindere cu autoblocare și supraveghere a presiunii.
- **Axa verticală** poate coborî la pierderea aerului. Este nevoie de blocare pe tijă.

## Fișiere

- `drilling.step`: ansamblul complet, în mm
- `model/`: sursa parametrică Partdown (`main.asm.txt` este ansamblul)
