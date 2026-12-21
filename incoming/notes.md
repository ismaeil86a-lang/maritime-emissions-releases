## Maritime Emissions 2.0.0

**New**
- 14 colour themes: 7 light and 7 dark. Changing theme is much faster.
- Choose the font and the text size (90 % to 140 %) in Settings → Text.
- New start window: a ship sailing to the EU on a map, with a progress bar. Click to skip.
- The update pop-up has the same new look.
- PDF reports print names in Arabic, Chinese, Greek, Cyrillic and other alphabets.

**Bug hunt**
Fixed:
- A PDF report failed when a ship or person name held characters such as `</para>`.
- Names outside Western European alphabets did not print correctly in PDF reports.
- An Excel export failed on a hidden control character in a name.
- A name starting with `=` became a formula in exported Excel files.
- Pages were cut off in a small window or with large text.
- A suggested file name could contain characters Windows does not accept.

Checked: random clicking and typing (2,400 steps) with no errors left; calculations compared with an independent
second calculation. Regulation values are still marked "not verified" until checked against the official texts.

**Updating from 1.8.1:** the old pop-up appears once more; the new one is used from the next update.

SHA256: c90dbf58be90b92b1a0495e9e82a578fa8b39594bb2f084e9ce5218424fa8224
