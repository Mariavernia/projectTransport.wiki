
![image](https://user-images.githubusercontent.com/61872017/204837843-34605346-9dc1-429e-ac21-dd487b7f5fec.png)



`@startuml

class Customer {
String name
String idCard
String email
String mobilePhone
Bool premium
String idAddress;
list<String> idOrder
}

class Product {
String id
String name
String description
String id
Bool fragile
int price
int weight
int height
int widht
int high
}

class Order {
String id
List<String> idProduct
String trackingCode
Bool fragile
Date shippingDate
Date arrivalDate
int weight
int height
int widht
int high
}

class Address {
String id
String address
String country
String province
String city
int zipCode
	}

	
enum Conveyance {
PLANE
TRAIN
SHIP
VAN
}

enum Sizes{
EXTRASMALL
SMALL
MEDIUM
LARGE
EXTRALARGE
UNPACKABLE
}

Order "1" *--> "1..n" Product
Customer "1" o--> "0..n" Order
Customer "1" o--> "1" Address
Order "1" --> "1" Conveyance
Order "1" --> "1" Sizes
@enduml`