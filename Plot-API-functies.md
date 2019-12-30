# Plot class
Dit is de kern van de Plot plugin en hier heb je zeer veel methods ter beschikking.

Er zijn verschillende manieren om een instance van de Plot class te krijgen.

## Plot::get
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

## Plot::getPlotByName
Deze method doet exact wat je denkt dat het doet, je geeft de method de naam van het Plot en dan returned die een instance van de Plot class of null als het Plot niet bestaat.
