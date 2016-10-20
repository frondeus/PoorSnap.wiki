W moim zakresie pracy znajduje się rozwijanie implementacji `IBluetoothManager` dla iOS.

Moduł ten odpowiada za najniższą warstwę zależną od systemu iOS. Będzie on odbierać pakiety, wysyłać je, skanować otoczenie oraz łączyć z danym użytkownikiem.

Moduł ten ma 4 publiczne metody (input):

* Scan -> Polecenie które mówi aby przeskanować okolicę. Jako output wysyłamy listę użytkowników (`Models.User`)