# 路徑

- ContextPath: Eatogo_Store_Service
- ServletPath: RequestFoodByType.do

# 傳入參數格式

- Method: POST
    - key: foodTypeSearch
    - value: Json字串

## 傳入Json字串格式

1. {"food_type":"xxxxx","store_latitude"="xx.xxxxx","store_longitude"="xxx.xxxxx"}
2. {"food_type":"xxxxx"}

# 回傳參數格式

- Method: POST
    - key: searchResult
    - value: Json字串

## 回傳Json字串格式

[{"food_id":234,"food_name":"威尼斯牛肉丸",...},{"food_id":2714,"food_name":"翅子湯",...},...]

回傳值為List<Food>包裝成Json字串，Food類別性質及其型態，請參考src/main/java/_00_global/model/Food.java

# 簡要說明

此Servlet主要處理依照餐點種類food_type尋找餐點的請求，可以依照地理位置(經緯度)搜尋附近2.5公里以內的該種類餐點，但也可以不依照地理位置直接回應該種類餐點列表(List<Food>)