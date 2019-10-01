Repozytorium frontendu znajduje się pod linkiem: https://github.com/pplutap/JDP-1901-01_front
Link do Node.js: https://nodejs.org/en/download/

1. Sklonuj repozytorium
2. Pobierz Node.js 
3. Zainstaluj Node.js (bez Chocolatey, instalator będzie o to pytał)
4. Otwórz Node.js command prompt i przejdz do folderu z repozytorium
5. Zainstaluj zależności komendą: npm install
6. Zostaniesz poinformowany o wykrytych podatnościach, komenda do naprawy to: npm audit fix
7. Kiedy wszystko skończy się ładować możesz użyć komendy: npm start

Jeżeli wszystko wykonało się poprawnie (Poniższe dane można znależć w pliku readme klonowanego repo):

http://localhost:3000 - strona sklepu 
http://localhost:4000 - fake rest api

-- products: 
1. lista wszystkich produktów GET /products 
2. pobranie pojedynczego produktu GET /products/1 
3. utworzenie produktu POST /products 
4. aktualizacja danych produktu PATCH /products/1 
5. usunięcie produktu DELETE /products/1

-- groups (grupy produktów): 
1. lista wszystkich grup GET /groups 
2. dodanie grupy POST /groups 
3. aktualizacja wybranej grupy PATCH /groups/1 
4. wyświetlenie grupy o podanym id GET /groups/1

-- carts: 
1. utworzenie pustego koszyka GET /cart 
2. pobranie elementów z pustego koszyka GET /cart 
3. dodanie elementów (produktów) do koszyka POST /cart 
4. usunięcie konkretnego produktu z koszyka DELETE /cart/1 
5. utworzenie zamówienia na podstawie koszyka POST /orders

-- orders:
1. lista wszystkich zamówień GET /orders 
2. dodanie nowego zamówienia POST /orders 
3. wyświetlenie zamówienia GET /orders 
4. aktualizacja zamówienia PATCH /orders 
5. usunięcie zamówienia DELETE /orders/1

-- users: 
1. utworzenie użytkownika POST /users 
2. zablokowanie użytkownika PATCH /users/1 
3. wygenerowanie losowego klucza ważnego godzinę po podaniu poprawnych danych użytkownika PATCH /users/1