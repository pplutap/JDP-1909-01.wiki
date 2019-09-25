Kontroler dotyczący zamówień (`OrderController`) oraz powiązana z nim klasa `OrderDto` (która w dużym stopniu określi późniejszy kształt encji `Order`) nie zostały ujęte w specyfikacji projektu - oznacza to, że musimy sami ustalić szczegóły implementacji i interfejsu kontrolera między sobą.

Robert Musialik zrealizował już taska `JDP190901-4 OrderController - wstępna implementacja endpointów`, w którym zaproponował następującą strukturę klasy `OrderDto`:  
`public class OrderDto {`  
`    private Long id;`  
`    private Long buyerId;`  
`    private Long sellerId;`  
`    private LocalDateTime purchaseDate;`  
`    private List<ProductDto> products;`  
`    private String status;`  
`    private LocalDateTime deliveryDate;`  
`}`  

Jeśli chodzi o sam interfejs, czyli metody kontrolera, to ich działanie było zasadniczo jasne:  
1. lista wszystkich zamówień,
2. dodanie nowego zamówienia,
3. wyświetlenie zamówienia,
4. aktualizacja zamówienia,
5. usunięcie zamówienia.

Doprecyzowania wymaga jedynie działanie metody odpowiadającej za dodawanie nowego zamówienia, ze względu na to, że metoda o podobnej funkcjonalności znajduje się również w kontrolerze `CartController` - znajduje się w nim metoda, która ma utworzyć zamówienie na podstawie koszyka.

Aby nie dublować funkcjonalności wydaje się sensownym następujący podział:
* metoda `createOrder()` w kontrolerze `CartController` powinna tworzyć zamówienie na podstawie koszyka; metoda przyjmowałaby dwa argumenty: `id` koszyka oraz obiekt `OrderDto` (z pustą listą produktów, bo i tak w miejsce tej listy byłaby wstawiana lista z koszyka);
* metoda `createOrder()` w kontrolerze `OrderController` powinna tworzyć zamówienie od podstaw; metoda przyjmowałaby pełny obiekt `OrderDto` łącznie z listą produktów.

Chciałbym prosić wszystkich o zapoznanie się z tą propozycją i wyrażenie swojej opinii na czacie. Najłatwiej byłoby to zrobić na spotkaniu, ale nie ma sensu czekać z tym aż do piątku.