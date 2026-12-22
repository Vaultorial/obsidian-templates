| What | Result |
| --- | --- |
| Today | <% tp.date.now("YYYY-MM-DD") %> |
| Tomorrow | <% tp.date.tomorrow("YYYY-MM-DD") %> |
| Yesterday | <% tp.date.yesterday("YYYY-MM-DD") %> |
| In two weeks | <% tp.date.now("YYYY-MM-DD", 14) %> |
| Next Monday | <% moment().isoWeekday(8).format("YYYY-MM-DD") %> |
| First day of this month | <% moment().startOf("month").format("YYYY-MM-DD") %> |
| Last day of this month | <% moment().endOf("month").format("YYYY-MM-DD") %> |
| Same day last year | <% tp.date.now("YYYY-MM-DD", "P-1Y") %> |
| Written out | <% tp.date.now("dddd, MMMM D, YYYY") %> |
| Week number | <% tp.date.now("GGGG-[W]WW") %> |
| Time | <% tp.date.now("HH:mm") %> |
