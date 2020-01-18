## instalacja
1. pobieramy [https://dev.mysql.com/downloads/file/?id=492166](https://dev.mysql.com/downloads/file/?id=492166)
(tak ma być wersja x32)

## ustawienie vs 2019
1. W Projekt>Właściwości otwieramy Katalogi VC++
2. Klikamy w `Katalogi plików nagłówkowych` po prawej rozwijamy i klikamy <edytuj>
3. Dodajemy linijkę `$(SolutionDir)iscom\connector\include` i klikamy enter dwa razy
4. Klikamy w `Katalogi bibliotek` > <edytuj>
5. Dodajemy linijkę `C:\dev\iscom\iscom\iscom\connector\lib` i dwa razy enter
6. W menu po prawej wybieramy Konsolidator > Dane wejściowe i edytuj
7. Dodajemy linijkę `$(SolutionDir)iscom\connector\lib\vs14\mysqlcppconn8.lib` i dwa razy enter
8. Klikamy **Zastosuj** i **OK**