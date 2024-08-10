The .dvd file contain mission data. The DvdParser object in dvd_parser.py is in charge to read dvd sections from the file bytes stream. A dvd section is always composed as follows:

```
section_name     char[4];
size             int32;
data             bytes[size];
```
Note that `data` always starts with `section_version  int32;`

Here are the different sections of each dvd file (in order):