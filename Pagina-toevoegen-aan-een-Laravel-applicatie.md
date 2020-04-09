# Pagina toevoegen aan een Laravel applicatie

Hoe voeg je een (statische) pagina toe aan een laravel applicatie, en dan specifiek de HNNW applicatie.
Voordat je hieraan begint is het slim als je de [Language bestanden aanpassen](https://github.com/SSC-ICT-Innovatie/HNNW-project/wiki/Language-bestanden-aanpassen-in-Laravel) guide eerst leest.

### MVC

Het Laravel framework houdt zich aan de Model-View-Controller principes. Daarnaast worden er, door zowel Laravel als het HNNW project een aantal best practices aangehouden zoals [SOLID design principles](https://scotch.io/bar-talk/s-o-l-i-d-the-first-five-principles-of-object-oriented-design). Zal er verder niet te ver op in gaan maar als dit je niks zegt is het het waard om dat door te lezen om een idee te krijgen van de filosofie achter deze manier van programmeren.

### Flow

De volgende stappen worden doorlopen bij het laden van een pagina van de HNNW website:
0. Gebruiker doet een request naar de website / probeert een pagina te bekijken
1. URL wordt gematched aan een gedefinieerde route
2. Middleware wordt uitgevoerd (voor o.a. sessie management)
3. Request wordt gevalideerd (+ redirect als ongeldig)
4. Controller methode wordt aangeroepen die is gekoppeld aan de route
5. Controller methode roept services aan voor data
   5.a. Service roept Models aan voor database gegevens
6. Controller methode roept services aan voor logica die uitgevoerd moet worden (optioneel)
7. Controller methode rendered een view
8. View wordt als response terug gestuurd naar de gebruiker
9. Gebruiker bekijkt de pagina en is blij

## Een statische pagina toevoegen
Volg het volgende stappen plan om een statische pagina toe te voegen.

## 1. Route definiëren

Open het ```routes/web.php``` bestand en vul daar je route in als volgt:

```
<?php

Route::get("url-in-je-browser", "StaticPageController@getYourNewPageMethod")->name("static.your-new-page");
```

Het is belangrijk dat je voor de eerst (url) parameter zogenaamde kebab-casing gebruikt en voor de tweede (controller) parameter CamelCasing.

Zoals je ziet wordt er na de get() method de name() method aangeroepen waarin we de key definiëren waarmee we kunnen refereren naar de route. Op die manier kunnen we redirects en links definiëren in de applicatie die niet afhankelijk zijn van de URL. Dus kunnen we de URL aanpassen zonder dingen kapot te maken. Er worden geen harde links gebruikt binnen de HNNW applicatie dus een name definiëren is vereist.

> Een link naar deze pagina zou kunnen genereren met ```<a href="{{ route('static.your-new-page') }}">Link</a>```.

## 2. Controller methode 

Vervolgens open je de controller die vindt in: ```app\Http\Controllers\StaticPageController.php``` en voeg je daar de door jouw gedefinieerde methode aan toe like this:

```
<?php

namespace App\Http\Controllers;

class StaticPageController extends Controller
{
    // ... other methods
   
    public function getYourNewPageMethod()
    {
        return view("pages.static.your-new-page");
    }
}
```

Zoals je ziet returned de methode een view. Die bestaat op dit moment nog niet dus maak hem maar aan in: ```resources/views/pages/static/your-new-page.blade.php```.

Er zouden je een aantal dingen moeten opvallen:
1. als je view(""); aanroept begint het pad naar de view die je opgeeft in je resources/views directory
2. met een . geef je directory structuur aan i.p.v. bijv. /
3. je view bestand heeft een extra extensie (.blade.php) op die manier weet laravel dat we de Blade templating engine willen gebruiken die ingebakken zit bij Laravel. Die gebruiken we o.a. voor de template en is dus essentieel.

Wanneer je een variabel mee wilt geven zoals de ```$numProjects``` uit een eerder voorbeeld zou je dat doen als volgt:
```
return view("pages.static.your-new-page", [
    "numProjects" => 1337
]);
```

## De view

Je vindt voorbeelden van bestaande pagina's maar ter illustratie hier een basic skeleton van een pagina zonder content:

```
@extends("tessify-core::layouts.app")

@section("breadcrumbs")
    {!! Breadcrumbs::render("do-more") !!}
@stop

@section("content")
    <div class="content-section__wrapper">
        <div class="content-section">

            <h1 class="page-title centered">@lang("static.do_more_title")</h1>

        </div>
    </div>
@stop
```

Zoals je ziet zijn er een aantal zogenaamde "slots" waar je content kunt invoeren. Deze slots worden weer gedefinieerd in de layout. In ons geval is dat de layout die in de core package zit.

## Breadcrumbs

Breadcrumbs worden gedefinieerd in ```routes/breadcrumbs.php``` en in theorie zou elke route (die breadcrumbs wilt renderen, maar dat is in ons geval bijna elke pagina) een matchende breadcrumb definitie moeten hebben.

Dus om ons voorbeeld aan te houden zouden we voor onze pagina de volgende breadcrumb definiëren:
```
Breadcrumbs::for("static.your-new-page", function($t) {
    $t->parent("home");
    $t->push(__('static.your_new_page_breadcrumb'), route("static.your-new-page"));
});
```

## Content

Vervolgens voeg je content toe naar wens en style je die met een entry in de ```app.scss``` stylesheet terwijl je ```npm run watch``` hebt draaien zodat je live-updates krijgt zonder te hoeven refreshen.

### Plaatjes

Als je plaatjes toevoegt zul je die in de ```storage/public/images``` directory moeten plaatsen, het liefst in een directory die duidelijk aangeeft waar je dit ongeveer terug kan vinden in de applicatie. In dit geval zou dat bijv ```storage/public/images/static/your_new_page/``` kunnen zijn.

Vervolgens als je ze wilt inladen in je view gebruik je de volgende code:
```
<img src="{{ asset('storage/images/{de rest van je url}') }}">
```

## Layout

Navigatie links worden allemaal gedefinieerd in ```app/packages/Tessify/Core/resources/views/layouts/app.blade.php``` en de strings in ```app/packages/Tessify/Core/resources/lang/{en/nl}/layouts.php```.

Dus daar zou je ook de juiste entries voor moeten invullen indien relevant.

## Updaten

Niet vergeten dat wanneer je een update wilt pushen naar Github en daarna de server dat je eerst de package moet committen en pushen en daarna de laravel app zelf. Zodra je de package pushed verander je namelijk bestanden waardoor de applicatie zelf weer changes krijgt en dan krijg je vervelende toestanden met detached heads en dat voelt even heftig als het klinkt.

Dus voor een update ga je naar de HNNW applicatie root directory in je terminal en voer je de volgende commands uit om een update te pushen:

```
cd packages/Tessify/Core
git add .
git commit -m "mijn awesome update"
git push origin master
git push azure master (indien je een remote hebt ingesteld en je wilt publiceren naar de productie server)
cd ../../..
git add .
git commit -m "mijn awesome update"
git push origin master
git push azure master
```