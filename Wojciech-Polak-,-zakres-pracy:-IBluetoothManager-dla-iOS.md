W moim zakresie pracy znajduje się rozwijanie implementacji `IBluetoothManager` dla iOS.

Moduł ten odpowiada za najniższą warstwę zależną od systemu iOS. Będzie on odbierać pakiety, wysyłać je, skanować otoczenie oraz łączyć z danym użytkownikiem.

Moduł ten ma 4 publiczne metody (**input**):

* Scan -> Polecenie które mówi aby przeskanować okolicę. Jako **output** wysyłamy listę użytkowników (`Models.User`) do `IConnectionHandler`.
* Connect -> Polecenie nakazuje łączyć się z określonym użytkownikiem. Po połączeniu jako **output** wysyłamy informacje do `IConnectionHandler`.
* Disconnect -> Polecenie kończące rozmowę z użytkownikiem. Po rozłączeniu jako **output** wysyłamy informację do `IConnectionHandler`.
* SendMessage -> Polecenie przyjmuje `Models.Message`. Wysyła wiadomość przez sieć do obecnie podłączonego użytkownika. Nie zwraca żadnego **output**.

Oprócz tego implementacja ta wysyła output do `IMessageHandler` wszystkie wiadomości odebrane przez sprzęt (`Models.Message`)