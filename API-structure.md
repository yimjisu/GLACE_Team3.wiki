# 1. 공연 정보
## GET shows
* return : 모든 공연 정보
* Input Data Format Example<br/>
No input data requires
* Output Data Format Example<br/>
>          [{
>                   title : "공연 제목",
>                   place : "장소",
>                   startDate : "21.11.11",
>                   endDate : "21.11.21",
>                   runTime: "120",
>                   img : "img url"
>          }, ...]



## GET show/:name
* return : 선택한 공연의 공연 날짜와 시간 및 예약된 좌석 개수
* Input Data Format Example<br/>
No input data requires
* Output Data Format Example<br/>
>          {  
>                  '11-24-2021': [
>                      { time: '10:00', reservedSeat: 3 },
>                      { time: '14:00', reservedSeat: 2 }
>                  ],
>                  '11-26-2021': [ { time: '10:00', reservaedSeat: 2 } ]
>            }


# 2. 좌석 정보
## GET seatInfo
* 특정 공연의 좌석 배치도 및 예약한 좌석 정보를 return
* Input Data Format Example<br/>
>          {
>                  title: "겨울이야기",
>                  date: "21.11.24",
>                  time: "16:00"
>           }

* Output Data Format Example
>         {
>                 jsonFile: "data base url",
>                 reserved: ['A10', 'B16', 'C2', 'D5'],
>                 progress: ['A8', 'C25']
>          }

* Format of data of jsonFile(path)
>         {"map" :
>          {"size":
>                 {
>                    "width" : 982,
>                    "height" : 610
>                 },
>                  "background" : "#f0f0f0"
>             },
>          "seats" : [
>           {
>           "color":"#36c",
>           "rectangles" : [
>           "lefttop" : {
>           "x" : 17,
>           "y" : 251
>           },
>           "size" : {
>           "width" : 20,
>           "height" : 20
>           }, ...,
>           ]
>          } , ..., ]
>          }

## POST seat/:seatID
* 특정 공연 좌석 배치도에서 선점된 좌석을 list로 return
* Input Data Format Example
>         {
>                  title: "겨울이야기",
>                  date: "21.11.24",
>                  time: "16:00"
>                  seat: "A8",
>                  type: "Progress" or "Cancel" or "Reserved"
>         }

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
> 
>         phone:"01012345678",
>         password:"abcdef1!"
> 

* Output Data Format Example
>         [{  
>             password: 'qwerty1!',
>             seat: [ 'A115' ],
>             date: '11-28-2021',
>             place: 'C',
>             time: {
>             endTime: '14:00',
>             allSeat: 400,
>             startTime: '12:00',
>             reservedSeat: 200
>             },
>             title: '방방콘',
>             phone: '01023433333'
>         },
>         ...
>         ]