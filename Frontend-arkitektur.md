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
Varje intygstyp har ett eget subprojekt under intygstyper repot. 


###minaintyg

##Egenutvecklade komponenter



##Modulladdning