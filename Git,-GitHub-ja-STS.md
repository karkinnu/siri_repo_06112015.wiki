Uusi projekti:
  * tee uusi kansio
  * kopio projekti tiedostot
  * git init
  * 


Vanhan projektin haku GitHub:ssa:
  * tee kansio
  * git clone esim. https://github.com/karkinnu/siri_repo_06112015.git
  * cd esim. siri_repo_06112015
  * git status --> katso tilanne
  * git pull origin master --> kopio projekti GitHubista
  * STS tai Eclipse
    * workspace --> kansio (kts. yllä)
    * import - maven - existing maven project - next
    * browse kansio --> valitse pom file - finnish

Muutoksen teko projektiin:
  * tee muutos tiedostoon / tiedostoihin
  * STS
    * tee Pull
    * Add to index
    * Commit - kirjoita kommentti - Commit and Push
    * mikäli ei onnistunut (reject status) tee Pull ja yritä uudestaan
  * Komentorivi
    * git pull
    * git status
    * git add "tiedosto/tiedostot" tai git --all/"folder"
    * git commit -m "kommentti" tai git commit -am "kommentti" (tehdään samalla ADD)
    * git push origin master

DANGER ZONE
  * Edellisen commitin tuhoaminen --> git reset --soft HEAD~1

 Tiedoston palauttaminen reposta 
  * git checkout -- <file>
    