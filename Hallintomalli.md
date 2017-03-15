# Johdanto 

Hallintomalli määrittelee periaatteet ja  käytännöt, joilla kehitetään ja hallintaan 3K00D1-ohjelman ohjelmistotuotantoa ja artefakteja. Hallintomalli on ensisijaisesti tarkoitettu ohjelman sidosryhmille, mutta se on vapaasti kaikkien käytössä. Tärkein tavoite on tutustuttaa opiskelijat yleisesti ohjelmistotuotannon hallintomalliin. Hallintomalli päivitetään ja tarkennetaan jatkuvasti.

Hallintomallissa hyödynnetään muita suomalaisia avoimia hallintomalleja:
* [JulkICT - Avoimen tuotteen hallinta](https://wiki.julkict.fi/julkict/projektit/avoimen-tuotteen-hallinta)
* SAFE : http://www.scaledagileframework.com/


Periaatteet ovat lakeja ja käytännöt pykäliä :)



# Periaatteet

Periaatteet määrittelevät 3K00D1-ohjelman johtavat ajatukset ja perussäännöt.     

## Ajattele, Tutki ja "Älä jää jumiin"

Koodaajan omat motivaattorit ohjelmistotuotannossa.

![Motivaattorit](https://github.com/ekoodi/ekoodi.github.io/blob/master/governance/img/think.png) 

[Ajattele](https://en.wikipedia.org/wiki/Thomas_J._Watson#Famous_motto): 
* Miksi jokin malli tai teknologia on käytössä? 
* Miten jokin ongelma ratkaistaan?
* Kuinka on mahdollista parantaa nykytilaa?
* "Vapaus"

Tutki;
* Seuraa markkinoita ja mitä maailmalla tapahtuu.
* Analysoi eri mahdollosuuksia
* Tee uusia avauksia ja innovaatioita.
* "Virtaus"

"Älä jää jumiin":
* Olet vastuussa ammattitaidostasi ja urapolustasi.
* Osaamisen kehittäminen on pakollinen vaatimus.
* Jos ei muu auta, Ajattele :)
* "Vastuu"

[Vapaus, virtaus ja vastuu: Sisäisen motivaation kolme tukipilaria](https://ajattelunammattilainen.fi/2012/11/28/vapaus-virtaus-ja-vastuu-sisaisen-motivaation-kolme-tukipilaria/)

Tutki, tutki ja nalysoi uusia mahdollisuuksia, tekniikoita...

"Älä jää jumiin": älä tyydy vanhoihin ratkaisumalleihin. Pitkässä juoksussa kangistut -> Ajattele

## Toimintaympäristö

Toimintaympäristö määrittelee 3K00D1-ohjelman vaikuttavat tekijät ja ajurit. Toimintaympäristö määritellään analysoimalla ohjelmistoalaa seuraavien sidosryhmien näkökulmasta:
* Toimialat (esim. julkinen, palvelu, teollisuus, finassi, terveydenhuolto)
* Tuotannon tekijät: työvoima, pääoma, luonnonvarat, kansalaiset, yksilöt
* Tiedeyhteistö: humanistinen, yhteiskuntatiede, luonnontiede, soveltavat tieteet

### Toimialat

@TODO

### Tuotannon tekijät

@TODO

### Tiedeyhteisö

@TODO

## Ohjelmistotuotanto

### Versionhallinta

* Kaikki ei binääri-muotoiset artefaktit tallennetaan versionhallintaan. 
* Versionhallintaan saa laittaa vain kääntyvää ja yksikkötestattua koodia.
* Kaikki dokumentaatio versionhallintaan.

### Olio-ohjelmointi

@TODO

### Suunnittelumallit

#### Kuluttaja-tuottaja

![](https://github.com/ekoodi/ekoodi.github.io/blob/master/governance/img/cs.png)

@TODO

#### MVC - Model-View-Controller

[MVC Wiki](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)

![](https://github.com/ekoodi/ekoodi.github.io/blob/master/governance/img/mvc.png)

@TODO

#### Kerrosarkkitehtuuri

[Multitier Architecture Wiki](https://en.wikipedia.org/wiki/Multitier_architecture)

Kerrokset kuvaavat ohjelmiston rakenteen loogisella tasolla (multilayer).

![](https://github.com/ekoodi/ekoodi.github.io/blob/master/governance/img/layer.png)

Tasot kuvaavat kuinka järjestelmä kokonaisuuden fyysisellä tasolla (multitier).

![](https://github.com/ekoodi/ekoodi.github.io/blob/master/governance/img/tier.png)

@TODO

# Käytännöt

Käytännöt kuvaa yleisimmät menettelytavat.

## Dokumentointi

Dokumentoinnissa käytetään GitHub-palvelun tekniikoita (Markdown,Wiki). Kaikki tuotetut dokumentit tallennetaan versionhallintaan (Wiki kuuluu joukkoon). PDF-, Word- tai vastaavat binääri-muotoiset dokumentit ovat raportteja ja niitä ei tallenneta versionhallintaan.