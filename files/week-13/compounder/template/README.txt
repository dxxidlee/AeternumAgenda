rows.csv columns (numeric, no quoting, header required)

id          anonymous index. never a name.
v001..v010  level index of each variable, 0 = lowest. empty = unknown at that gate.
            001 Seniority  JR DS SD ACD CD ECD CCO
            002 Title      IC LEAD MGR DIR VP SVP C
            003 Credential NONE BA MA PHD IVY
            004 Wealth     DEBT WAGE SALARY EQUITY CAPITAL
            005 Access     OUT LIST ROOM TABLE CALL
            006 Visibility 0 1K 100K 1M VERIFIED
            007 Lineage    FIRST-GEN SECOND LEGACY HEIR
            008 Language   NONE ACCENTED FLUENT NATIVE
            009 Appearance UNSEEN PLAIN POLISHED CAMERA-READY
            010 Machine    FLAGGED FILTERED RANKED RECOMMENDED
power       the quantity distributed (pay, votes, seats, decision rights). empty = no record, row excluded.
start, end  first and last year active. the era filter keeps rows with start <= era <= end.

power.csv (optional): id,year,power. per-year power; summed over the era range, overrides rows.csv power.
