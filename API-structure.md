API 구조
# 1. 공연 정보
## GET requestShowInfo
* return : 모든 공연 정보
### Example Response
[ { name: "A", place: "교분", startperiod: "2021.12.01", endperiod: "2021.12.31", time: "100분", img: poster }, { name:"B" ... } ] 

## POST showname
* 선택한 공연 이름

## GET showSelected
* return : 선택한 공연의 공연 날짜와 시간 및 좌석
### Example Response
{ "12-01-2021": [{startTime: "10:00", endTime: "12:00", reservedSeat: 100, allSeat: 600} , {} ... ], "12-02-2021":[ ... ] }

## POST show
* 선택한 공연 날짜/시간

# 2. 좌석 정보
## GET seatInfo
* 특정 공연의 좌석 배치도 및 예약한 좌석 정보를 return
#### Resource Information
Response format : JSON

#### Input Data Example
|Name|Required|Description|Example|
|------|---|---|---|
|show_name|necessary|The name of show for which to return results|겨울 이야기|
|date|necessary|The date info of show for which to return results|21.11.24|
|time|necessary|The time info of show for which to return results|16:00|

#### Output Data Example
{<br/>
            jsonFilePath: "data base url",<br/>
            reserved: ['A10', 'B16', 'C2', 'D5'],<br/>
            progress: ['A8', 'C25']<br/>
}
* Format of json file
`{
"map" : {
 "size" : {
 "width" : 982,
 "height" : 610
},
"background" : "#f0f0f0"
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

## GET checkSeatReservation
* 특정 공연 좌석 배치도에서 선점된 좌석을 list로 return
#### Resource Information
Response format : JSON

#### Parameters
|Name|Required|Description|Example|
|------|---|---|---|
|show_id|necessary|The id of show for which to return results|12345|
|date_id|necessary|The date info of show for which to return results|12-11-10:00|

#### Example Response
`['A1', 'A2', 'B2', 'B3']`

## POST seatClicked
* 특정 좌석을 선택했을 때

## POST seatUnclicked
* 특정 좌석 선택을 해제했을 때
# 3. 예약 정보
## POST addReservationInfo
공연 정보, 사용자 개인정보 (전화번호, 비밀번호), 선택한 좌석
-> 공연의 좌석 정보 수정 & 예약 정보 추가
- input data format example

    {
        title: "겨울이야기",
        date: "21.11.24",
        time: "16:00",
        place: "인사동",
        phone:"01012345678",
        password:"abcdef1!",
        seat:["A1","A2"]
        
    }
## GET 