| Qué | Resultado |
| --- | --- |
| Hoy | <% tp.date.now("YYYY-MM-DD") %> |
| Mañana | <% tp.date.tomorrow("YYYY-MM-DD") %> |
| Ayer | <% tp.date.yesterday("YYYY-MM-DD") %> |
| Dentro de dos semanas | <% tp.date.now("YYYY-MM-DD", 14) %> |
| El lunes que viene | <% moment().isoWeekday(8).format("YYYY-MM-DD") %> |
| Primer día de este mes | <% moment().startOf("month").format("YYYY-MM-DD") %> |
| Último día de este mes | <% moment().endOf("month").format("YYYY-MM-DD") %> |
| El mismo día del año pasado | <% tp.date.now("YYYY-MM-DD", "P-1Y") %> |
| Con letras | <% tp.date.now("dddd, D [de] MMMM [de] YYYY") %> |
| Número de semana | <% tp.date.now("GGGG-[W]WW") %> |
| Hora | <% tp.date.now("HH:mm") %> |
