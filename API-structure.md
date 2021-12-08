# 1. 공연 정보
## GET shows
* Output : 모든 공연 정보 (제목, 장소, 기간, 런타임, 포스터 이미지, 전체 좌석 개수)
* Output Data Format Example<br/>
>          [{
>                   title : "공연 제목",
>                   place : "장소",
>                   startDate : "21.11.11",
>                   endDate : "21.11.21",
>                   runTime: "120",
>                   img : "img url",
>                   totalSeatNumber : 586,
>          }, ...]



## GET show/:name
* Output : 선택한 공연의 공연 날짜와 시간 및 예약된 좌석 개수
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
* Input : 선택한 공연 정보 (제목, 날짜 및 시간)
* Output : 특정 공연의 좌석 배치도 및 현재 선점된 좌석
* Input Data Format Example<br/>
>          {
>                  title: "겨울이야기",
>                  date: "21.11.24",
>                  time: "16:00"
>           }

* Output Data Format Example
>         {
>                 jsonFile: SeatLayout,
>                 reserved: ['A10', 'B16', 'C2', 'D5'],
>                 progress: ['A8', 'C25']
>          }

* Format of Seat Layout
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
* Input : 선택한 공연 정보, 좌석 및 해당 좌석을 선점 / 취소 / 예약하고자 하는지
* Output : 해당 좌석이 선점되었는지 아닌지
* Result
1. Progress : 선점이 안된 경우 Firestore에서 해당 좌석이 Progress로 저장됨
2. Cancel : Firestore에서 해당 좌석이 delete됨
3. Reserved : Firestore에서 해당 좌석이 Reserved로 저장됨 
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
* Input : 공연 정보, 사용자 개인정보 (전화번호, 비밀번호), 선택한 좌석
* Result : 예약 정보를 Firestore에 추가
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
* Input : 핸드폰 번호, 비밀번호
* Output : 사용자가 예약한 모든 공연 정보
* Input Data Format Example
> 
>         phone:"01012345678",
>         password:"abcdef1!"
> 

* Output Data Format Example
>         [{  
>             phone:"01012345678",
>             password: 'abcdef1!',
>             seat: [ 'A115' ],
>             date: '11-28-2021',
>             place: 'C',
>             time: {
>             endTime: '14:00',
>             allSeat: 400,
>             startTime: '12:00',
>             reservedSeat: 200
>             },
>             title: '방방콘'
>         },
>         {  
>             phone:"01012345678",
>             password: 'abcdef1!',
>             seat: [ 'A100' ],
>             date: '11-28-2021',
>             place: 'C',
>             time: {
>             endTime: '14:00',
>             allSeat: 400,
>             startTime: '12:00',
>             reservedSeat: 200
>             },
>             title: '겨울이야기',
>         },
>         ...
>         ]