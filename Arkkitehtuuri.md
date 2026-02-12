# Arkkitehtuuri

## Openshift
Openshift on kubernetespohjainen konttipalvelu. HYTiS toimii tietotekniikkakeskuksen hallinnoimalla klusterilla. Openshift deployment koostuu podeista. Podien määrä on muutettavissa. Jos podi kaatuu, se käynnistyy uudestaan automaattisesti. Podien sisällä on yksi docker kontti, mikä on määritelty docker imagessa.  
### Hakemistot
 Kaikki Openshiftiin liittyvät tiedostot ovat `manifest/` kansion alla
 - `deployment.yaml` päätiedosto mikä luo deploymentin minkä sisällä itse sovellus on
 - `imagestream.yaml` docker imagen päivittäminen
 - `route.yaml` antaa deploymentille url osoitteen ja uudelleenohjaa liikenteen oikeaan porttiin
 - `service.yaml` yhdistää kaksi porttia keskenään. Tämän sovelluksen tapauksessa sitä ei oikeastaan käytetä