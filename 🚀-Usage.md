
`Usage: ecal [OPTIONS]`

|Short|Long|Description|
|:--:|:--|:--|
|  `-m`   |  `--month` \<MONTH\> | Start month (defult is current month)
|  `-y`   |  `--year` \<YEAR\> | Start year (default is current year)
|  `-n`   |  `--num-months` \<NUM\> | Number of months to display (1 - 12)
|  `-cols`|  `--columns` \<NUM\> | Number of calendar columns per row (default: 3)
|  `-mon` |  `--monday-first`    | Week starts on Monday (default)
|  `-sun` |  `--sunday-first`    | Week starts on Sunday
|  `-w`   |  `--weeks` [on \| off]  | Show week numbers (default: on)
|  `-c`   |  `--calendar-only`   | Show only calendar
|  `-e`   |  `--events-only`     | Show only events
|  `-f`   |  `--file` \<PATH\>     | Path to events file (default: events.txt)
|  `-h`   |  `--help`            | Display this help message

## Event format

# Usage

`Format: DateRule ;[type, [fg_color], [bg_color]]  Description`  
`Colors: black, red, green, yellow, blue, magenta, cyan, white`  
Foreground color (fg_color) and background color (bg_color) are optional

| DateRule | Description |
| :-- | :-- |
|   E            | (Easter Sunday) |
|   E+N / E-N    | (N days after/before Easter) |
|   MM/DOW#N     | (Nth Day of Week (DOW) of Month MM; |
|                |  DOW: 0=Sun, 1=Mon..6=Sat |
|                |  N:1-5. e.g. 5/1#1 is 1st Mon of May)|
|   MM/DD        | (Annual event on MM/DD of current year)|
|   MM/DD?       | (Same as MM/DD)|
|   MM/DD?YYYY   | (Event on MM/DD of specified YYYY)|
|   MM/DD?D[+-]N |(If MM/DD of year is DOW D (0=Sun..6=Sat), offset N days. e.g. 3/17?6+2) |
|   MM/DD/YYYY   | (Full US date)|
|   DD-MM-YYYY   | (Full date)|