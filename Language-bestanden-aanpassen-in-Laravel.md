# Language bestanden aanpassen in Laravel

De HNNW applicatie ondersteund verschillende talen; dit heet localization met een mooi woord (mocht je ernaar willen google'en). Laravel ondersteund dit out of the box en voor de HNNW applicatie hebben we momenteel support voor Nederlands en Engels met de mogelijkheid om heel snel nieuwe vertalingen toe te voegen.

[Lees de Laravel documentatie over localization](https://laravel.com/docs/7.x/localization)

## Language files

Strings (of tekst) die je wilt laten zien in op je pagina's (in je views) wordt niet meer hardcoded in de views zelf maar wordt nu gedefinieerd in taal bestanden. Elk stukje tekst krijgt een key/identifier en je definieert de vertaalde tekst voor die key/identifier in je language bestand.

Je vindt de language files in de ```resources/lang``` directory van de applicatie. Daarin vindt je per ondersteunde taal een directory. In ons geval dus ```nl``` en ```en```. Vervolgens vind je verschillende bestanden die alle language strings bevatten voor verschillende secties van de website. Deze worden gebundeld om het overzichtelijk te houden.

## String renderen

Normaal gesproken heb een een view met daarin tekst; zoals bijvoorbeeld hier:
```
<div id="some-div">
    <div id="some-div__text">
        Lorem ipsum dolor sit emet.
    </div>
</div>
```

Nu hebben we 2 bestanden ```resources/lang/en/somepage.php``` en ```resources/lang/nl/somepage.php``` gedefinieert met daarin:
```
return [
    "some_div_text" => "Lorem ipsum dolor sit emet.",
];
```

En kunnen we die string met behulp van helper methods van Laravel als volgt dynamisch laten renderen o.b.v. de huidige localisatie:
```
<div id="some-div">
    <div id="some-div__text">
        @lang("somepage.some_div_text")
    </div>
</div>
```
of
```
<div id="some-div">
    <div id="some-div__text">
        __("somepage.some_div_text")
    </div>
</div>
```

De key die je invoert in de helper methode bestaat uit 2 onderdelen die door een punt gescheiden wordt. Het eerste deel is de naam van je language bestand en de tweede is de key in dat bestand die je wilt renderen.

## Package language files

Onze applicatie bevat een package die zijn eigen language files heeft. Op die manier kan de package ingeladen worden in andere projecten zonder dat de localisatie functionaliteit verloren gaat.

Deze bestanden vindt je in ```packages/Tessify/Core/resources/lang/{en/nl}```.

Om deze strings te gebruiken moet je in de helper methode een prefix toevoegen die Laravel verteld onder welke naam de language bestanden zijn geregistreerd. In ons geval is de namespace van de package "tessify-core".

Voorbeeld:
```
@lang('tessify-core::somepage.some_text')
__('tessify-core::somepage.some_text')
```

## Variables

Je kunt variabelen toevoegen wanneer bepaalde onderdelen van de tekst dynamisch zijn. Een goed voorbeeld hiervan is de "er zijn al 100 projecten geregistreerd" tekst op de voorpagina van HNNW.

De language file entry daarvoor ziet er als volgt uit:
```
return [
    "homepage_text" => "Er zijn al :num_projects projecten geregistreerd",
];
```

Zoals je ziet hebben we een variabel gedefineerd (met ":") genaamd "num_projects". Nu kunnen we deze variabel vervangen met onze dynamische waarde als volgt:

```
@lang("homepage.homepage_text", ["num_projects" => $numProjects])
```