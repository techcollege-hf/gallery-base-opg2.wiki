## globale variabler
   ### const myLoadTime
       bruges af fetchData funktionen til at simulere load tider. Angives i millisekunder.

   ### let myData
       variabel der skal indeholde det data vi bygger vores galleri udfra. format array med data objekter
       hvert data objekt indeholder følgende properties: name, picture, description og shortDescription.
       Er som default sat til null da data ikke 
       eksistere ved app start.
       eks:
            {
            name: 'Haj',
            picture: 'assets/img/great-white.jpg',
            description: 'Carcharodon carcharias, også kendt som en hvidhaj eller great white haj,
            er en stor rovdyr, der lever i kystfarvande...',
            shortDescription: 'Carcharodon carcharias, også kendt som en hvidhaj.'
            }
  

### let myApp
    variable der indeholder reference til det DOM element vores app skal bygges i.
    Er som default sat til null da elementet måske ikke 
    eksistere ved app start. 



## Funktionsbeskrivelser

### initApp()
    kræver ikke nogle parametre
    kaldes fra eventlistner der lytter på page load.
    starter hentning af data. 
    finder det tag voress app skal leve i. kaldet app og sætter myApp til det fundende element
    kalder createLoadingScreen uden parametre



### createLoadingScreen()
    kræver ikke nogle parametre
    byg loading screen her med html dom elementer. og evt et animeret gif eller billede. i vores app tag.


### initGallery(dataRecived)
    kræver et parameter, indeholdende et array med data objekter. her kaldet dataRecived.
    set myData variablen til det modtagne data, så det er tilgængelig for alle funktioner.
    kald funktionen resetGallery for at slette indhold i app tagget.
    kald buildGallery()


### resetGallery()
    kræver ikke nogle parametre
    kan slette alt html i app tagget ... husk det er indeholdt i  myApp variablen.


### buildGallery()
    kræver ikke nogle parametre, men er afhængig af at vi har data i myData variablen, der er korekt formateret. dvs som array.
    
    brug map funktionen paa myData.
    i din arrow funktion/anonyme funktion tilknyttet map: kald funktionen  buildCard med data objekt fra map.


 ### buildCard(myAnimalData)
     kræver et parameter indeholdende et dataobjekt som beskrevet i afsnittet om myData variablen øverst på denne side.
     byg DOM elementer, som er semantisk korrekte i forhold til HTML 5 udfra data fra myAnimalData.

 ### fetchData
     funktion der simulerer hentning af data fra ekstern API. den forsikker data retur
     med det antal milli sekunder der er defineret i myLoadTime.
     efter ent ventetid kaldes funktionen initGallery med et parameter som indeholder formateret
     data som beskrevet i afsnittet om  myData variablen 
     øverst på denne side.

     **DENNE FUNKTION ER EN SERVICE FUNKTION, DER SIMULERER API KALD. DEN MÅ IKKE ÆNDRES**