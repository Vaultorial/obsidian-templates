| Quoi | Résultat |
| --- | --- |
| Aujourd'hui | <% tp.date.now("YYYY-MM-DD") %> |
| Demain | <% tp.date.tomorrow("YYYY-MM-DD") %> |
| Hier | <% tp.date.yesterday("YYYY-MM-DD") %> |
| Dans deux semaines | <% tp.date.now("YYYY-MM-DD", 14) %> |
| Lundi prochain | <% moment().isoWeekday(8).format("YYYY-MM-DD") %> |
| Premier jour du mois | <% moment().startOf("month").format("YYYY-MM-DD") %> |
| Dernier jour du mois | <% moment().endOf("month").format("YYYY-MM-DD") %> |
| Même jour l'an dernier | <% tp.date.now("YYYY-MM-DD", "P-1Y") %> |
| En toutes lettres | <% tp.date.now("dddd D MMMM YYYY") %> |
| Numéro de semaine | <% tp.date.now("GGGG-[W]WW") %> |
| Heure | <% tp.date.now("HH:mm") %> |
