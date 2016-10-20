Jako zakres moich obowiązków przyjmuję implementację części logiki na system Android, reprezentowanej przez interfejs IBluetoothManager.
Na rzecz procesu developmentu aplikacji, przyjmuję, że docelowa wersja systemu to 6.0

W ramach interfejsu, do zaimplementowania są następujące metody:

* Scan - odpowiadająca za wyszukiwanie dostępnych urządzeń (outputem jest w tym przypadku lista znalezionych użytkowników - Models.User, przekazywana do IConnectionHandler)
* Connect - odpowiadająca za połączenie ze wskazanym urządzeniem (zwraca informację przekazywaną dalej do IConnectionHandler - metoda OnConnect)
* Disconnect - odpowiadająca za przerwanie połączenia (zwraca informację przekazywaną dalej do IConnectionHandler - metoda OnDisconnect)
* SendMessage - odpowiadająca za wysyłanie wiadomości w postaci Models.Message

Prawdopodobnym jest powstanie dodatkowych metod pomocniczych na etapie produkcji.