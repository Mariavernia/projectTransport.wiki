
![image](https://user-images.githubusercontent.com/61872017/204842173-a17ef71e-e2ba-40b5-a235-8058874b6ee9.png)



`@startuml

class Customer {
String id
String name
String familyName
String idCard
String email
String mobilePhone
}

class Product {
String id
String name
String description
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
String origin
String destination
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

Order "1" --> "1..n" Product
Customer "1" --> "0..n" Order
Customer "1" --> "1" Address
Order "1" --> "1" Conveyance
Order "1" --> "1" Sizes
@enduml`