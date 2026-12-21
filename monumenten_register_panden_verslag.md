# Monumenten uit het register: pandomtrek tegen vlak

Raster van 0.5 m binnen elke BAG-pandomtrek; aandeel = deel van de rasterpunten van het pand dat in het registervlak valt.

- FOUT https://service.pdok.nl/lv/bag/wfs/v2_0?service=WFS&version=2.0.0&request=GetFeature&typeName=bag%3Apand&outputFormat=application%2Fjson&srsName=urn%3Aogc%3Adef%3Acrs%3AEPSG%3A%3A28992&count=1000&bbox=187556.848%2C428143.262%2C187576.781%2C428159.34%2Curn%3Aogc%3Adef%3Acrs%3AEPSG%3A%3A28992: HTTPError HTTP Error 470: status code 470
- 1044 vlakken (260 rijksmonument, 784 gemeentelijk monument), 1 zonder antwoord van de BAG
- 6486 paren vlak-pand met overlap
- 28 paren deels in het vlak (0,01 tot 0,99) met de verblijfsobjecten erbij: 568 verblijfsobjecten, waarvan 307 in het vlak; 0 keer geen antwoord van de BAG
- velden van bag:verblijfsobject: {'identificatie': 'str', 'rdf_seealso': 'str', 'oppervlakte': 'int', 'status': 'str', 'gebruiksdoel': 'str', 'openbare_ruimte': 'str', 'huisnummer': 'int', 'huisletter': 'str', 'toevoeging': 'str', 'postcode': 'str', 'woonplaats': 'str', 'bouwjaar': 'int', 'pandidentificatie': 'str', 'pandstatus': 'str'}

## Verdeling van aandeel_pand (deel van het pand in het vlak)
- 0.00 tot 0.01: 5365
- 0.01 tot 0.05: 10
- 0.05 tot 0.10: 0
- 0.10 tot 0.25: 3
- 0.25 tot 0.50: 2
- 0.50 tot 0.75: 2
- 0.75 tot 0.90: 4
- 0.90 tot 0.99: 7
- 0.99 tot 1.00 (incl.): 1093

## Som per pand, rijksmonument (2401 panden)
- 0.00 tot 0.05: 2128
- 0.15 tot 0.2: 1
- 0.20 tot 0.25: 1
- 0.45 tot 0.5: 1
- 0.65 tot 0.7: 1
- 0.70 tot 0.75: 1
- 0.80 tot 0.85: 1
- 0.85 tot 0.9: 3
- 0.90 tot 0.95: 2
- 0.95 tot 1.0: 10
- 1.00 tot meer: 252

## Som per pand, gemeentelijk monument (2432 panden)
- 0.00 tot 0.05: 1617
- 0.15 tot 0.2: 1
- 0.25 tot 0.3: 1
- 0.90 tot 0.95: 1
- 0.95 tot 1.0: 2
- 1.00 tot meer: 810

## St. Anthoniusplaats 15-16 (31169)

## Paren tussen 0,05 en 0,9 (de twijfelzone)
- pastorie en begraafplaats (): pand 0268100000006251, 0.289
- Schutsluis + verkeersbrug (523034): pand 0268100000020438, 0.215
- Complex OLV Geboorteparochie (522953): pand 0268100000036618, 0.813
- Landgoed Oosterhout complex (520307): pand 0268100000058586, 0.724
- Complex Berg en Eik (522921): pand 0268100000058095, 0.673
- Sterreschansweg 77 (): pand 0268100000031196, 0.453
- Complex Neboklooster (522982): pand 0268100000069018, 0.863
- Complex Neboklooster (522982): pand 0268100000069019, 0.167
- Complex Museum Kam (522949): pand 0268100000018561, 0.893
- Complex Museum Kam (522949): pand 0268100000018653, 0.889
- kantoor (): pand 0268100000092719, 0.151

## Voorraadpanden met het pandpunt in een vlak, die de BAG bij dat vlak niet teruggaf
- 0 gevallen
