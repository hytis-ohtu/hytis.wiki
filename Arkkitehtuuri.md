# Arkkitehtuuri

## Openshift
Openshift on kubernetespohjainen konttipalvelu. HYTiS toimii tietotekniikkakeskuksen hallinnoimalla klusterilla. Openshift deployment koostuu podeista. Podien määrä on muutettavissa. Jos podi kaatuu, se käynnistyy uudestaan automaattisesti. Podin sisällä on yksi docker kontti, mikä on määritelty docker imagessa. Openshiftissä ei käsitellä docker imageja vaan kaikki konfigurointi tapahtuu joko imagen build vaiheessa tai deploymentin omissa .yaml tiedostoissa.
### Hakemistot
 Kaikki Openshiftiin liittyvät tiedostot ovat `manifest/` kansion alla
 - `deployment.yaml` päätiedosto mikä luo deploymentin minkä sisällä itse sovellus on
 - `imagestream.yaml` docker imagen päivittäminen
 - `route.yaml` antaa deploymentille url osoitteen ja uudelleenohjaa liikenteen oikeaan porttiin
 - `service.yaml` yhdistää kaksi porttia keskenään. Tämän sovelluksen tapauksessa sitä ei oikeastaan käytetä

## Actions-workflow
Repositoryn actions workflow käynnistyy jos käyttäjä pushaa main-branchille tai tekee pull-requestin tai luo releasen. Se ensin pyörittää testit ja lintterit samaan aikaan erikseen frontend ja backend kansioille. Sen jälkeen se buildaa ja pushaa docker imagen. Jos kyseessä oli push tai pull request, tulee imagelle tagi `:staging` kun taas releasen julkaisemisessa tagi on `:release`