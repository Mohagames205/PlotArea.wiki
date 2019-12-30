# Plots fetchen

Voordat je kan beginnen met het aanpassen van Plots etc, moet je eerst een Plot kunnen fetchen. Hierin lees je hoe je een Plot kan fetchen met de static methods in de Plot class.

Er zijn verschillende manieren om een instance van de Plot class te krijgen.

## Plot::get(Position $pos, bool $grouped);
Met deze method kan je een Plot krijgen op de huidige locatie van een block, speler, ... De method returned een instance van de Plot class als er een Plot staat op de gegeven locatie of returned NULL als er geen Plot is.

```php
$plot = Plot::get(Position $pos);
if($plot !== null){
   echo "Hier staat een plot!";
}
```
Het kan ook zijn dat een Plot gegroepeerd is met andere Plots, in dat geval kan je kiezen als je het Plot wilt op de gegeven locatie of de **Master Plot** van het Plot op de gegeven locatie, standaard returned de method de **Master Plot** van het Plot op de gegeven Locatie, als je dit niet wilt dan kan je als 2de argument `false` opgeven.

```php
$plot = Plot::get(Position $pos, false),
if($plot !== null){
   echo $plot->getName();
}
```

## Plot::getPlotByName(string $name)
Deze method doet exact wat je denkt dat het doet, je geeft de method de naam van het Plot en dan returned die een instance van de Plot class of NULL als het Plot niet bestaat.

```php
$plot = Plot::getPlotByName("Peter");
if($plot !== null){
   echo "Het plot met de gegeven naam bestaat!";
}
```

## Plot::getPlotById(int $id)
Met deze method kan je een Plot krijgen aan de hand van het ID van de Plot, wanneer een Plot is gevonden dan returned de method een instance van de Plot class, wanneer er geen Plot is met de gegeven ID dan returned de functie NULL.

```php
$plot = Plot::getPlotById(int 12)
if($plot !== null){
   echo $plot->getOwner();
}
```
