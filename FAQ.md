## {connection_id}/profile/supported_norms
**name: This is not clear. Is this freeform or are there specific expectations?**  
Dit is wel degelijk bedoeld als free-form, want de API moet breder inzetbaar zijn dan alleen voor bijvoorbeeld NOM Keur. 

**version: versie van welke standaard?**  
Hiermee wordt bedoeld de versie van de listed supported norm. Bijv. NOM Keur 1.2 heeft andere vereisten dan 1.1.

## {connection_id}/config/rel_data_objects
**object_id van rel_data_objects: hoe uniek moet dit zijn? binnen de connectie of binnen het systeem of … ?**  
Dat mag de monitoring service provider zelf kiezen. Het zou in sommige gevallen handig kunnen zijn om ze uniek te houden binnen het systeem. Op die manier kun je dezelfde object_id's koppelen aan meerdere connection_id's. 