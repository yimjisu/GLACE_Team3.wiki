API 구조
# 1. 공연 정보

# 2. 좌석 정보
## GET shows/seat
* 특정 공연의 좌석 배치도를 return
#### Resource Information
Response format : JSON

#### Parameters
|Name|Required|Description|Example|
|------|---|---|---|
|show_id|necessary|The id of show for which to return results|12345|
|date_id|necessary|The date info of show for which to return results|12-11-10:00|

#### Example Request

#### Example Response
`{
"map" : {
 "size" : {
 "width" : 982,
 "height" : 610
},
"backgroun" : "#f0f0f0"
},
"seats" : [
 {
 "color":"#36c",
 "rectangles" : [
 "lefttop" : {
 "x" : 17,
 "y" : 251
 },
 "size" : {
 "width" : 20,
 "height" : 20
 }, ...,
 ]
} , ..., ]
}`

## GET shows/reservation
## GET shows/seat
* 특정 공연 좌석 배치도의 예약 상태를 return
#### Resource Information
Response format : JSON

#### Parameters
|Name|Required|Description|Example|
|------|---|---|---|
|show_id|necessary|The id of show for which to return results|12345|
|date_id|necessary|The date info of show for which to return results|12-11-10:00|

#### Example Request

#### Example Response
`{ 'done' : ['A1', 'A2', 'B2', 'B3'],
  'doing' : ['A3', 'A4'],
}`
예약이 완료된 좌석과 선점만 하고 아직 예약까지는 안된 좌석 분리
# 3. 예약 정보
