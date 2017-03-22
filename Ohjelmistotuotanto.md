# Määrittely

JHS-suositus
http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173/full

Suunnittelutyökalu: http://www.archimatetool.com/

## Epic

Ohjelmistotuotannon "isokuva" eli tarina siitä, mitä ollaan yleisellä tasolla tekemässä esim. _"Luodaan parannettu kauppapaikka joka ennakoi eri asiakasryhmien tarpeet..."_. Epicin perusteella ei voida tehdä työmääräarvioita, mutta se antaa lukijalle yleiskuvan miksi ja mitä ollaan tekemässä.

### Nykytilan kuvaus

Kuvaus nykytilasta ja sen ongelmista.

### Tavoitetilan kuvaus

Kuvaus mikä on tilanne, kun projekti tai hanke päättyy.

## Haastattelut

Mahdolliset loppukäyttäjien haastattelut.

## Vaatimukset

Vaatimukset määrittelevät tarkat vaatimukset tietojärjestelmälle. Vaatimuksissa käytetään RCF:n tasoja https://www.ietf.org/rfc/rfc2119.txt:

* Täytyy - vaatimuksen täytyy toteutua ja on pakollinen.
* Ei täydy - vaatimus ei saa toteutua ja on pakollinen.
* Tulisi - vaatimuksen olisi hyvä toteutua ja on optionaalinen.
* Ei tulisi - vaatimus ei saisi toteutua ja on optionaalinen.

### Liiketoimintavaatimukset

Liiketoimintavaatimukset määritellään organisaation liiketoiminnan näkökulmasta. Jos liiketoimintavaatimuksia ei ole tai ne ovat vähä pätöisiä, ei projektia kannata tehdä.

Esim. 

<table>
  <thead>
  <tr>
     <th>Tunnus</th>
     <th>Vaatimus</th>
     <th>Taso</th>
  </tr>
  </thead>
  <tbody>
  <tr>
      <td>L0</td>
      <td>Projektin kokonaiskustannus 100 000€</td>
      <td>Täytyy</td>
  </tr>
  <tr>
      <td>L1</td>
      <td>Käyttäjämäärät kasvavat 5 %</td>
      <td>Täytyy</td>
  </tr>
  <tr>
      <td>L2</td>
      <td>Liikevaihto kasvaa 15 %</td>
      <td>Tulisi</td>
  </tr>
  <tr>
      <td>L3</td>
      <td>Liikevaihto laskee</td>
      <td>Ei täydy</td>
  </tr>
  <tr>
      <td>L4</td>
      <td>Takaisinmaksuaika (RoI) 3 vuotta.</td>
      <td>Täytyy</td>
  </tr>
  </tbody>
</table>

### Toiminnalliset vaatimukset

Listataan järjetelmän toiminnallisuudet.
Esim. 

<table>
  <thead>
  <tr>
     <th>Tunnus</th>
     <th>Vaatimus</th>
     <th>Taso</th>
  </tr>
  </thead>
  <tbody>
  <tr>
      <td>T1</td>
      <td>Ostoskori toiminnallisuus.</td>
      <td>Täytyy</td>
  </tr>
  <tr>
      <td>L2</td>
      <td>Käyttäjällä usea käyttäjäprofiili.</td>
      <td>Tulisi</td>
  </tr>
  <tr>
      <td>L3</td>
      <td>Käyttäjä poistaa tuotteen tuoteluottelosta.</td>
      <td>Ei täydy</td>
  </tr>
  </tbody>
</table>

#### Käyttäjätarinat - User Stories

Käyttäjätarina kuvaa yhden toiminnallisuuden: _"Esimies hyväksyy työntekijän poissaolot ja lomat"_

Käyttäjätarinat antavat yksityikohtaisen kuvan ohjelmistotuotannon tavoitteista. Ne kuvaavat mitä yksittäiset käyttäjät tekevät esim. _"Muotitietoinen etsii uusia housuja ja tahtoo löytää ne nopeasti. Hänelle näytetään uudet Jamekset..."_. Käyttäjätarinat ovat aina loppukäyttäjän näkökulmasta. Niiden perusteella voidaan tehdä ensimmäisiä arvioita ohjelmiston koosta aka työmääristä.



#### Käyttötapaukset

Johdetaan käyttäjätarinoista ja toiminnallisista vaatimuksista käyttötapaukset.

http://www.jhs-suositukset.fi/c/document_library/get_file?folderId=76864&name=DLFE-1518.pdf

### Ei-toiminnaliset vaatimukset

#### Arkkitehtuurivaatimukset

#### Käyttettävyysvaatimukset

#### Tietoturvavaatimukset

#### Laadulliset vaatimukset



## Arkkitehtuuri

### Toiminta-arkkitehtuuri aka Toimintaympäristö

Prosessit ja sidosryhmät.

### Informaatioarkkitehtuuri

Käsitteet ja Master-data.

### Järjestelmäarkkitehtuuri

Kuvataan käytettävät järjejestelmät.

Järjestelmäsalkku

<table>
  <thead>
  <tr>
     <th>Järjestelmä</th>
     <th>Kuvaus</th>
  </tr>
  </thead>
  <tbody>
  <tr>
      <td>Maksujärjestelmä</td>
      <td>Maksujärjestelmä vastaa rahan siirrosta käyttäjältä kauppapaikkaan.</td>
  </tr>
  <tr>
      <td>Kauppapaikka</td>
      <td>Kaupapaikassa käyttäjä voi tehdä ostoksia.</td>
  </tr>
  <tr>
      <td>Tunnistuspalvelu</td>
      <td>Tunnistuspalvelu vastaa käyttäjien luetettavasta tunnistuksesta.</td>
  </tr>
  </tbody>
</table>


### Teknologia-arkkitehtuuri

Kuvataan käytetyt teknologiat. Voidaan kuvata esim. ylätason sijoittelukaavio.

Järjestelmäsalkku

<table>
  <thead>
  <tr>
     <th>Teknologia</th>
     <th>Kuvaus</th>
  </tr>
  </thead>
  <tbody>
  <tr>
      <td>.Net</td>
      <td>Ohjelmoinnin viitekehys.</td>
  </tr>
  <tr>
      <td>C#</td>
      <td>Palveluluiden ohjelmointikieli.</td>
  </tr>
  <tr>
      <td>Web2</td>
      <td>Käyttöliittymien arkkitehtuuri.</td>
  </tr>
  </tbody>
</table>


## Integraatiot

Kuvataan integraatioratkaisut ja tarvittavat liittymät.

http://camel.apache.org/enterprise-integration-patterns.html


