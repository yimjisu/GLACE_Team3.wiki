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



## GET show/:name
* return : 선택한 공연의 공연 날짜와 시간 및 예약된 좌석 개수
* Input Data Format Example<br/>
No input data requires
* Output Data Format Example<br/>
> {
>         '11-24-2021': [
>             { time: '10:00', reservaedSeat: 3 },
>             { time: '14:00', reservaedSeat: 2 }
>         ],
>         '11-26-2021': [ { time: '10:00', reservaedSeat: 2 } ]
> }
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

* Format of data of jsonFile(path)
> {  
> "map" :<br/>
> {<br/>
>    "size":<br/>
>        {<br/>
>           "width" : 982,<br/>
>           "height" : 610<br/>
>        },<br/>
>         "background" : "#f0f0f0"<br/>
>    },<br/>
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

## POST seat/:seatID
* 특정 공연 좌석 배치도에서 선점된 좌석을 list로 return
* Input Data Format Example
> {<br/>
>         title: "겨울이야기",<br/>
>         date: "21.11.24",<br/>
>         time: "16:00"<br/>
>         seat: "A8"<br/>,
>         type: "Progress" or "Cancel" or "Reserved"
> }

* Output Data Format Example
> 0: 좌석 선점 중, 좌석 선택 불가능<br/>
> 1: 좌석 선택 가능

# 3. 예약 정보
## POST reservation
공연 정보, 사용자 개인정보 (전화번호, 비밀번호), 선택한 좌석
-> 예약 정보 db에 추가
* Input Data Format Example
>     {
>         title: "겨울이야기",
>         date: "21.11.24",
>         time: "16:00",
>         place: "인사동",
>         phone:"01012345678",
>         password:"abcdef1!",
>         seat:["A1","A2"]  
>     }
## POST /user/reservation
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