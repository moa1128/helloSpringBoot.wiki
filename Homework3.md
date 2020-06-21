Welcome to the helloSpringBoot wiki!

현재 data.sql에
insert into product_table(name, category, price, manufacturer, unit_in_stock, description) values ("사과", "food", 2000, "맛있는 사과는 산지애", 50, "아주 달달해요!")
insert into product_table(name, category, price, manufacturer, unit_in_stock, description) values ("바나나", "food", 3000, "델몬트", 15, "영양가가 높은 버내너~")
insert into product_table(name, category, price, manufacturer, unit_in_stock, description) values ("휴지", "dailySupplies", 24900, "잘풀리는집", 23, "순수PURE 천연펄프 25m30롤 x3팩/휴지/화장지")
insert into product_table(name, category, price, manufacturer, unit_in_stock, description) values ("섬유유연제", "dailySupplies", 18900, "피죤", 50, "피죤 섬유유연제 3100ml 6개골라담기")
insert into product_table(name, category, price, manufacturer, unit_in_stock, description) values ("칫솔", "dailySupplies", 3900, "좋은칫솔", 80, "좋은칫솔 초극세모 10입")
insert into product_table(name, category, price, manufacturer, unit_in_stock, description) values ("Gram 노트북", "homeAppliances", 749000, "LG", 12, "울트라PC 그램 14Z960 6세대 i5탑재")
insert into product_table(name, category, price, manufacturer, unit_in_stock, description) values ("믹서기", "homeAppliances", 38900, "테팔", 22, "테팔 블렌더(믹서기) 블렌드포스 플러스 BL4258(블랙)")
insert into product_table(name, category, price, manufacturer, unit_in_stock, description) values ("스킨", "beauty", 30000, "설화수", 45, "자음생수 125ml")
insert into product_table(name, category, price, manufacturer, unit_in_stock, description) values ("백팩", "fashion", 18000, "샤오미", 7, "샤오미 비지니스 백팩")
insert into product_table(name, category, price, manufacturer, unit_in_stock, description) values ("반팔", "fashion", 4500, "슈프림", 68, "반팔 브이넥")
넣어준 상태

* Get full list of products

![All Product1](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/all%20product%201.png?raw=true)
![All Product2](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/all%20product%202.png?raw=true

data.sql에 생성한 10개의 Product가 존재하는 것을 확인할 수 있다.


* Get details of products with id = 8

![Id = 8 Product](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/id%208%20product.png?raw=true)

data.sql에 생성한 8번째 Product의 정보를 확인할 수 있다.


* Fetch all products of a category (category = food)

![Category Food Products](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/category%20food%20product.png?raw=true)

카테고리가 food인 두 개의 Product를 확인할 수 있다.

* Update: modify values of product with id = 2

![Modify Id 2 Product](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/update%20id%202%20product.png?raw=true)

기존의 Id가 2인 바나나의 가격 2000에서 2500로 변경된 것을 확인할 수 있다.

* Delete: delete product with id = 1

![Delete Id 1 Product](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/id%201%20product%20delete.png?raw=true)

Id가 1인 Product를 삭제 한 후 다시 모든 Product 조회

![After Delete Id 1 Product](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/id%201%20product%20delete%EB%90%9C%EA%B1%B0%20%ED%99%95%EC%9D%B8.png?raw=true)

Id가 1인 Product 사과가 삭제된 것을 확인할 수 있다.

* Create/Add: create new product

![Add Product](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/product%20%EC%B6%94%EA%B0%80.png?raw=true)

복숭아라는 Product를 추가 한 후 전체 Product 조회

![After Add Product](https://github.com/moa1128/helloSpringBoot/blob/master/homework3/src/main/resources/result/%EC%B6%94%EA%B0%80%20%ED%9B%84%20%EB%93%A4%EC%96%B4%EA%B0%84%20%EA%B1%B0%20%ED%99%95%EC%9D%B8.png?raw=true)

Id가 11인 새로운 Product가 생성된 것을 확인할 수 있다.