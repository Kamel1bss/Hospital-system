# Hospital queue simulation

If two urgent patients arrive in a row, who goes first? In this C++ exercise the latest urgent arrival goes to the front. Regular arrivals join the back of their specialization’s queue.

Build from the repository root with GNU g++ and libstdc++ for `<bits/stdc++.h>`.

```bash
g++ -std=c++17 "Project #1 - Hospital System/Hospital-System/main.cpp" -o hospital
./hospital
```

Enter these lines at the menu and prompts. Each `1` adds a patient with a specialization, a one-word name and a status.

```text
1
3 Sam 0
1
3 Rio 1
1
3 Kit 1
2
3
3
3
4
```

Option 2 lists `Kit 1`, `Rio 1`, `Sam 0`. Option 3 calls Kit and shifts the remaining entries forward. Option 4 exits.

[The queue code](Project%20%231%20-%20Hospital%20System/Hospital-System/main.cpp) refuses a sixth patient. Use specializations 1–19 and try removal with fewer than five entries. The count array has no index 20, and the shift loop reads one slot past the row when full.
