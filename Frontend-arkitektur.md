Här hittar du en genomgång av viktiga koncept för att kunna utveckla i Mina Intyg applikationens frontend. Du förutsätts vara utvecklare och känna till hur angularJS fungerar och är uppbyggt.

##Ramverk & Verktyg
Frontend i Mina Intyg är baserad på följande ramverk
* angularjs
* angular-ui-bootstrap
* angular-ui-router
* bootstrap
* jquery
* [webjars](https://github.com/sklintyg/webcert/wiki/Webjars)

Koden som utgör frontend är distribuerad i 3 olika repositories:
* [common](https://github.com/sklintyg/common)
* [intygstyper](https://github.com/sklintyg/intygstyper)
* [minaintyg](https://github.com/sklintyg/minaintyg)

###common
Gemensamma komponenter som används av flera intygstyper i applikationen är samlade under:
`/web/src/main/resources/META-INF/resources/webjars/common/minaintyg/js`

Till skilland från den mer komplexa applikationen webcert är koden organiserad utifrån typ av komponent:
```
/controllers
/directives
/filters
/services
messages.js        (gemensamma resource keyes)
module.js          (module definition)
module-deps.json   (ingående dependencies, i princip alla .js under resp. katalog)
```

common-delen av min intyg [byggs enligt samma princip](https://github.com/sklintyg/webcert/wiki/Frontend-arkitektur#byggprocess) som andra moduler i intygsprojekten.

###intygstyper
Varje intygstyp har ett eget subprojekt under intygstyper repot. Delarna som implementerar funktionalitet för Mina Intyg för en intygstyp ligger under `/src/main/resources/META-INF/resources/webjars/<intygstyp>/minaintyg` och innehåller vyer och funktioner för att visa och skicka intyg av den aktuella typen. En gemensam struktur för alla intygstyper är:

```
/css                   (intygstyp-specifika css regler/overrides)
/img                   (intygstyp-specifika bilder)
/js
    /controllers   
 messages.js           (intygs-specifika message-resource-keys)
 module.js             (modul deklaration)
 module-deps.json      (ingående dependencies)
 router.js             (ui-router state definition - för vissa inbakad i module.js)
/views                 (vyer/funktioner som moduler implementerar) 
 error.html       
 recipients.html
 send-summary.html
 sent-cert.html
 view-cert.html
``` 

###minaintyg

```
├── WEB-INF
│   └── pages            (innehåller jsp entrypoints för app)
├── app
│   ├── base
│   │   ├── app.js       (app bootstrapping kod)
│   │   └── app.min.js   (genererad sammanslagen fil)
│   ├── directives
│   ├── filters
│   ├── ie
│   ├── partials
│   ├── services
│   ├── views            (vy + controller grupperat per feature)
│   │   ├── about
│   │   ├── consent
│   │   ├── error
│   │   ├── help
│   │   └── list
│   ├── app-deps.json    (definerar appens dependencies)
│   ├── app.js           
│   ├── app.min.js
│   ├── messages.js
│   ├── router.js
│   └── templates.js
├── css
├── health-check
├── img
├── mvk-topbar
├── error.jsp
├── index.jsp
├── version.jsp
└── welcome.jsp
```

##Egenutvecklade komponenter



##Modulladdning