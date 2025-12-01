* Touch command
```
find . -name "css_hifi" -prune -o -name "assembly" -prune -o -exec touch {} +
```
_Exclude two folder, **css_hifi** and **assembly** and change date for others._

> For all
```
find . -exec touch {} +
```