API 구조
# 1. 공연 정보
## GET shows
* return : 모든 공연 정보
* Input Data Format Example<br/>
No input data requires
* Output Data Format Example<br/>
`[{
title : "공연 제목", place : "장소", startDate : "21.11.11", endDate : "21.11.21", runTime: "120", poster : "img url"
}, ...]`

## POST show/:name
* 선택한 공연 이름

## GET showSelected
* return : 선택한 공연의 공연 날짜와 시간 및 좌석
* Input Data Format Example<br/>
No input data requires
* Output Data Format Example<br/>
> {
><br/>         // 공연 날짜 시간: 예약 완료 좌석 (예약 완료, 예약중 두 상태 모두)
> <br/>        "21.11.24 16:00": 6,
><br/>         "21.11.24 18:00": 0,
><br/>         "21.11.24 20:00": 0 
><br/> }
## POST show
* 선택한 공연 날짜/시간

# 2. 좌석 정보
## GET seatInfo
* 특정 공연의 좌석 배치도 및 예약한 좌석 정보를 return
* Input Data Format Example<br/>
> {<br/>
>         title: "겨울이야기",<br/>
>         date: "21.11.24",<br/>
>         time: "16:00"<br/>
>     }

* Output Data Format Example
>{ <br/>
>        jsonFile: "data base url",<br/>
>        reserved: ['A10', 'B16', 'C2', 'D5'],<br/>
>        progress: ['A8', 'C25']<br/>
> }
`{ <br/>
        jsonFile: "data base url",<br/>
        reserved: ['A10', 'B16', 'C2', 'D5'],<br/>
        progress: ['A8', 'C25']<br/>
 }`
* Format of data of jsonFile(path)
> {
> "map" : 
>>    {
>>    "size" : 
>>>        {
>>>           "width" : 982,
>>>           "height" : 610
>>>        },
>>        "background" : "#f0f0f0"
>>    },<br/>
> "seats" : [<br/>
>  {<br/>
>  "color":"#36c",<br/>
>  "rectangles" : [<br/>
>  "lefttop" : {<br/>
>  "x" : 17,<br/>
>  "y" : 251<br/>
>  },<br/>
>  "size" : {<br/>
>  "width" : 20,<br/>
>  "height" : 20<br/>
>  }, ...,<br/>
>  ]<br/>
> } , ..., ]<br/>
> }<br/>

## GET checkSeatReservation
* 특정 공연 좌석 배치도에서 선점된 좌석을 list로 return
* Input Data Format Example
> {<br/>
>         title: "겨울이야기",<br/>
>         date: "21.11.24",<br/>
>         time: "16:00"<br/>
>         seat: "A8"<br/>
> }

* Output Data Format Example
> 0: 좌석 선점 중, 좌석 선택 불가능<br/>
> 1: 좌석 선택 가능
## POST seatClicked
* 특정 좌석을 선택했을 때

## POST seatUnclicked
* 특정 좌석 선택을 해제했을 때
# 3. 예약 정보
## POST addReservationInfo
공연 정보, 사용자 개인정보 (전화번호, 비밀번호), 선택한 좌석
-> 공연의 좌석 정보 수정 & 예약 정보 추가
* Input Data Format Example
>     {
>         title: "겨울이야기",
>         date: "21.11.24",
>         time: "16:00",
>         place: "인사동",
>         phone:"01012345678",
>         password:"abcdef1!",
>         seat:["A1","A2"]
>         
>     }
## POST checkReservationInfo
핸드폰 번호, 비밀번호
->예약한 공연 정보
* Input Data Format Example
> {<br/>
>         phone:"01012345678",<br/>
>         password:"abcdef1!"<br/>
> }

* Output Data Format Example
> [<br/>
>         {  
>             password: 'qwertyui',<br/>
>             seat: [ 'A115' ],<br/>
>             date: '11-28-2021',<br/>
>             place: 'C',<br/>
>             time: {<br/>
>             endTime: '14:00',<br/>
>             allSeat: 400,<br/>
>             startTime: '12:00',<br/>
>             reservedSeat: 200<br/>
>             },<br/>
>             title: '방방콘',<br/>
>             phone: '01023433333'<br/>
>         },<br/>
>         ...<br/>
> ]