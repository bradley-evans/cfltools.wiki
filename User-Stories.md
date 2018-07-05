# User Stories #
This lists user stories for different `cfltools` modules. It is an ongoing design document.

### `getuniqueips` module. ###
* The user has a `.csv` log file obtained from a victim server. The user would like to parse this file for unique IP addresses.
    * The user enters `cfltools <filename.csv> --getuniqueips`. The system produces a report containing unique IP addresses and the frequency of each IP address' occurrence.
    * This report will generate:
        * A text file report of all of the unique IP addresses discovered.
        * A machine-readable file that contains the list of unique IP addresses discovered, so that unique IP address discovery doesn't have to be run repeatedly.