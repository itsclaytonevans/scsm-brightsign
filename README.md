- 4D Theater: https://itsclaytonevans.github.io/scsm-brightsign/4d.html
- Planetarium: https://itsclaytonevans.github.io/scsm-brightsign/planetarium.html


## Settings tab

The Settings tab in "BrightSign Schedules.xlsx" controls the signs. Each setting is a label in column B, with its value in the cell directly below that label.

- Planetarium Status and 4D Theater Status: Open or Closed. Closed hides that theater's schedule and shows its closed-message lines, centered in the zone.
- Closed-message lines are Line 1 through Line 5, beside each status. Blank lines are skipped.
- Closed-message Text Size, Line Height, and Text Color are beside each status, with each value directly below its header. Text Size is in pixels. Line Height is the extra space in pixels between message lines. Text Color (or Color) sets the message color.
- Refresh Rate: seconds between workbook checks, limited to 10–3600. After a failed download, the sign keeps the saved schedule and retries after 2 minutes.
- Max Text Size: largest size for show times and titles, in pixels.
- Note Size: note text and badge size, in pixels, when the title is at Max Text Size. It scales down when the title shrinks.
- Note Distance: gap between the show title and the note, in pixels, when the title is at Max Text Size. It scales down when the title shrinks.
- Planetarium and 4D Theater each have Background Color, Text Color, and Expired Show Color. The expired color is also used for past note badges. Badge text stays white.

If a setting is missing or invalid, the page uses its built-in default and writes a console warning.
