### Server
* **users (id**(int, self incremented)**, first_name**(string)**, last_name**(string)**, username**(string)**, email**(string)**, password_digest**(string)**, has_registered**(bool)**, score**(int)**)**

### Lokalno
* **pitanja (id**(int, self incremented)**, kategorija**(enum)**, tezina**(int)**, tocanOdg**(enum ili int)**)**
* **pitanjaHR (id**(int, self incremented)**, idpitanja**(int)**, tekst**(string)**, odg1**(string)**, odg2**(string)**, odg3**(string)**, odg4**(string)**)**
* **pitanjaEN (id**(int, self incremented)**, idpitanja**(int)**, tekst**(string)**, odg1**(string)**, odg2**(string)**, odg3**(string)**, odg4**(string)**)**
* **korisnikovaRjesenja (id**(int, self incremented)**, idkorisnika**(int)**, kategorija**(enum)**, rjesenaRazina**(int)**)**
