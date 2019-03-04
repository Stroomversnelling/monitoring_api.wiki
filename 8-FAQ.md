## {connection_id}/profile
**name: is me niet duidelijk wat hier in moet staan. Lijkt me vreemd dat het een free-form string is terwijl er wel specifieke verwachtingen zijn**  
Dit is wel degelijk bedoeld als free-form, want de API moet breder inzetbaar zijn dan alleen voor bijvoorbeeld NOM Keur. Op deze manier kunnen we bijvoorbeeld zeggen: voor NOM Keur moet er een profile zijn aangemaakt met de naam "nom_keur" waar tenminste x en y variabelen aan gekoppeld zijn. En daarnaast kun je ook andere profielen aanmaken die voor andere klanten relevant zijn.

**version: versie van welke standaard?**  
Hiermee wordt bedoeld de versie van het profiel. Bijv. NOM Keur 1.2 heeft andere vereisten dan 1.1.

**object_id van rel_data_objects: hoe uniek moet dit zijn? binnen de connectie of binnen het systeem of … ?**  
Ik ben geen db-deskundige, maar ik denk dat het slim is om deze object_id's uniek te maken binnen het systeem. Op die manier kun je namelijk dezelfde object_id's koppelen aan meerdere profielen (voor het aanbieden van verschillende diensten met verschillende data-behoefte bijvoorbeeld). 

**quality: wat zijn de opties, MID is er eentje van, wat zijn de anderen?**  
Goede vraag. Niet opgelost. Ik zou zeggen dat op dit moment, gezien de eerdere discussies, twee opties relevant zijn: "MID" of "not_MID". Dan zouden we er ook een boolean van kunnen maken.

## {connection_id}/config
**“lists variables per connection” -> wat wordt juist met ‘variables’ bedoeld?**  
De rel_data_objects, oftewel alle objecten waar data in staat die deze connection_id betreffen.

**waarin zijn de rel_data_objects in deze call verschillend van die in {connection_id}/profile?**  
Het zijn dezelfde objecten. Het verschilt van elkaar in die zin dat je, naast dat je wilt weten welke variabelen allemaal per connection_id beschikbaar zijn, óók wilt weten welke van de beschikbare objecten onderdeel uitmaken van bepaalde standaarden (zoals NOM Keur of de Monitoring Norm).

**waarvoor dient het ‘measurement’ veld binnen een data_object?**  
Goede vraag. In de code staat nu toegelicht "Lists the data_point object where the data is stored." Maar er staat ook een vraag bij of dat klopt. Als ik het goed lees zou het object_id voldoende referentie moeten zijn, toch?

## data_objects/{connection_id}
**kan je wat meer uitleggen over de ‘option’ query parameter en wat deze juist moet doen?**  
Het idee hierachter is dat het systeem on-the-fly cumulatieve waarden over een bepaalde tijdsperiode berekent. Dus niet alleen alle metingen tussen start en end time, maar ook de totalen per tijdseenheid. 

**wat is de bedoeling van de ’data_objects’ query parameter? Begrijp niet goed waarom daar een array van objecten (geen id’s) aan meegegeven moet worden.**  
Het idee hierachter is dat je in één keer van meerdere data_objects gegevens met een bepaalde start- en eindtijd en resolutie kunt ophalen. Dat staat er inderdaad niet zo duidelijk.