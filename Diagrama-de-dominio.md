
![image](https://user-images.githubusercontent.com/61872017/204490872-3d9a5249-c2f0-4462-b569-974abde5ae62.png)

PlanText code:
`@startuml

class Client {
String name
String namilyName
String idCard
String email
String mobilePhone
String country
String state
String address
Bool premium
}
class Product {
String name
String description
String id
Bool fragile
int price
int weight
}
class Order {
String id
String trackingCode
Bool fragile
Date shippingDate
Date arrivalDate
int weight
String state
}
enum TransportTypes{
PLANE
TRAIN
SHIP
VAN
TRUCK
}

class Dimension {
int height
int widht
int high
}`