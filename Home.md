Welcome to the helloSpringBoot wiki!

현재 data.sql에
![Data.sql](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/data.png?raw=true)
를 추가했다.


나의 데이터베이스에 들어간 것을 확인할 수 있다.
![My Database](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/Database.png?raw=true)


**## * Get full list of products ##**

![All Product1](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/all%20product%201.png?raw=true)
![All Product middle](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/all%20product%20%EC%A4%91%EA%B0%84%EB%B6%80%EB%B6%84.png?raw=true)
![All Product2](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/all%20product%202.png?raw=true)

data.sql에 생성한 10개의 Product가 존재하는 것을 확인할 수 있다.



**## * Get details of products with id = 8**

![Id = 8 Product](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/id%208%20product.png?raw=true)

data.sql에 생성한 8번째 Product의 상세 정보를 확인할 수 있다.



**## * Fetch all products of a category (category = food)**

![Category Food Products](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/category%20food%20product.png?raw=true)

카테고리가 food인 두 개의 Product를 확인할 수 있다.



**## * Update: modify values of product with id = 2**

![Id 2 Product](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/update%20%EC%A0%84%20id%202%20product.png?raw=true)

처음에 Id가 2인 바나나의 가격이 3000임을 알 수 있다.

![Modify Id 2 Product](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/update%20id%202%20product.png?raw=true)

기존의 바나나의 가격 3000에서 2500로 변경된 것을 확인할 수 있다.



**## * Delete: delete product with id = 1**

![Delete Id 1 Product](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/id%201%20product%20delete.png?raw=true)

Id가 1인 Product를 삭제 한 후 다시 모든 Product 조회

![After Delete Id 1 Product](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/id%201%20product%20delete%EB%90%9C%EA%B1%B0%20%ED%99%95%EC%9D%B8.png?raw=true)

Id가 1인 Product 사과가 삭제된 것을 확인할 수 있다.



**## * Create/Add: create new product**

![Add Product](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/product%20%EC%B6%94%EA%B0%80.png?raw=true)

복숭아라는 Product를 추가 한 후 전체 Product 조회

![After Add Product](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/%EC%B6%94%EA%B0%80%20%ED%9B%84%20%EB%93%A4%EC%96%B4%EA%B0%84%20%EA%B1%B0%20%ED%99%95%EC%9D%B8.png?raw=true)

Id가 11인 새로운 Product가 생성된 것을 확인할 수 있다.


**## Spring Boot의 actuator를 활용하여 Products REST API에 대한 URL Mapping 정보를 캡처해보았다.**
![URL Mapping 1](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/URL%20Mapping1.png?raw=true)
![URL Mapping 2](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/URL%20Mapping2.png?raw=true)
![URL Mapping 3](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/URL%20Mapping3.png?raw=true)
![URL Mapping 4](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/URL%20Mapping4.png?raw=true)