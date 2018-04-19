#### Registreeritud klientrakendused

TARA klientrakendustena on registreeritud kaks Heroku rakendust:

Heroku rakendus | CLIENT_ID  | redirect-URL | 
-----------|--------------|--------------
 `tarademo` | `ParmaksonResearch` | `https://tarademo.herokuapp.com/Callback`
 `tarawelcome` | `TARAWelcome` | `https://tarawelcome.herokuapp.com/Callback`

TARA-Java-t saab tööle nii ühe kui ka teise all.
 
#### Ümberlülitamine

TARA-Java-t saab üles panna mõlemasse Heroku rakendusse. Kui oli seotud teisega, siis teha:

- rakenduse koodis, failis `application.properties` seada ClientId ja RedirectUri vastava Heroku rakendusega seotud väärtustega (vt eelmine tabel).
- commit-da muudatused.
- siduda lokaalse masina TARA-Java repo lahti senisest Heroku rakenduse git-repost: `git remote rm heroku`.
- Heroku seadistuslaual `https://dashboard.heroku.com/apps` eemaldada uue rakenduse seadistustes senine Buildpack (Node.js).
- siduda lokaalse masina TARA-Java repo uue Heroku rakenduse git-repoga: `git remote add heroku https://git.heroku.com/tarademo.git`.
- kontrollida: `git remote -v`.
- laadida üles: `git push -f heroku master`.
- avada rakendus: `heroku open`.