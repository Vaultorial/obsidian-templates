| Was | Ergebnis |
| --- | --- |
| Heute | <% tp.date.now("YYYY-MM-DD") %> |
| Morgen | <% tp.date.tomorrow("YYYY-MM-DD") %> |
| Gestern | <% tp.date.yesterday("YYYY-MM-DD") %> |
| In zwei Wochen | <% tp.date.now("YYYY-MM-DD", 14) %> |
| Nächster Montag | <% moment().isoWeekday(8).format("YYYY-MM-DD") %> |
| Erster Tag dieses Monats | <% moment().startOf("month").format("YYYY-MM-DD") %> |
| Letzter Tag dieses Monats | <% moment().endOf("month").format("YYYY-MM-DD") %> |
| Derselbe Tag im letzten Jahr | <% tp.date.now("YYYY-MM-DD", "P-1Y") %> |
| Ausgeschrieben | <% tp.date.now("dddd, D. MMMM YYYY") %> |
| Kalenderwoche | <% tp.date.now("GGGG-[W]WW") %> |
| Uhrzeit | <% tp.date.now("HH:mm") %> |
