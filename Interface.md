![image](https://user-images.githubusercontent.com/70205721/145036027-74484d6c-f731-4243-8c28-d5c4c2fe65b1.png)
> 사용자가 브라우저를 통해 사용자 인터페이스를 접하고 상호작용을 진행한다. 사용자가 특정한 입력을 하면, HTTP Request를 이용하여 서버에 데이터를 요청하고 서버는 해당 Request를 확인하여 데이터 베이스에서 필요한 데이터를 가져온 뒤, 정해진 Format에 맞추어 Client로 Response를 전달한다. 전송된 데이터는 클라이언트에서 적절한 가공 뒤 화면에 출력된다.           
# 사용자 인터페이스          
사용자가 직접적으로 상호 작용하는 인터페이스              
## 페이지별 사용자 인터페이스           
### 1. 공연 선택 화면                
![image](https://user-images.githubusercontent.com/70205721/145031256-2f62d214-6686-49d6-9242-a849ba055aad.png)                 

### 2. 공연 시간 선택 화면           
![image](https://user-images.githubusercontent.com/70205721/145031319-e58293f9-5ed8-4f61-80c9-c9331c4fdb96.png)           

### 3. 좌석 선택 화면           
![image](https://user-images.githubusercontent.com/70205721/145031468-66cee843-b1f4-4891-8f28-9ebe59e30a12.png)          

### 4. 개인정보 입력 화면            
![image](https://user-images.githubusercontent.com/70205721/145031644-84b5e373-7888-488e-8e51-14b0bf44a426.png)             

### 5. 예약 완료 화면           
![image](https://user-images.githubusercontent.com/70205721/145031778-7ad221e0-4c9e-4754-95af-1680c3ea41df.png)           

### 6. 예약 확인 화면              
![image](https://user-images.githubusercontent.com/70205721/145031850-db882d07-8136-4e18-b169-16d5f27ec724.png)            
![image](https://user-images.githubusercontent.com/70205721/145031898-8c752306-52e3-4c8d-9115-6243c34b3258.png)           

## 사용자 인터페이스 세부 컴포넌트          
### 모든 페이지         
- 상단 바
![image](https://user-images.githubusercontent.com/70205721/145038619-3a22a947-bc21-4cfa-9dd0-d132afcc403f.png)          
현재 진행 중인 단계를 표시해준다. 아직 진행하지 않은 단계는 검은색, 현재 진행중인 단계는 하늘색, 완료된 단계는 파랑색으로 표시된다.         
- 예약 확인 페이지               
![image](https://user-images.githubusercontent.com/70205721/145038660-b6143a54-193f-4d6c-8183-aca20c20c977.png)       
예약 확인 페이지로 이동한다.         
- 이전, 다음 버튼        
![image](https://user-images.githubusercontent.com/70205721/145039557-e0342d43-efbc-42a0-b5e3-d329d8d056b6.png)
![image](https://user-images.githubusercontent.com/70205721/145039589-ad93831f-d719-4764-b6ff-a60a9df29006.png)       
이전 페이지, 다음 페이지로 이동한다.
### 공연 선택 페이지              
- 공연 리스트     
![image](https://user-images.githubusercontent.com/70205721/145039126-4525d5c1-001d-42de-b2ce-b0e788055326.png)             
예약 가능한 공연 정보를 표시한다. 사용자가 특정 공연을 클릭할 경우 해당 공연의 시간 선택 페이지로 이동한다.
### 공연 시간 선택 페이지            
- 공연 날짜      
![image](https://user-images.githubusercontent.com/70205721/145039767-2970cc54-2b13-4f87-993e-8cef3c7d8fa6.png)    
공연을 예매할 수 있는 날짜를 보여준다. 사용자가 공연을 보고자 하는 날짜를 클릭하여 선택할 수 있다.      
- 공연 시간      
![image](https://user-images.githubusercontent.com/70205721/145040123-cfe21681-c6b6-4cd1-9a63-661f62d99261.png)
선택한 날짜의 공연 시간 및 좌석 정보를 보여준다. 사용자가 원하는 시간을 선택할 수 있다.      
### 좌석 선택 페이지
- 인원수 선택    
![image](https://user-images.githubusercontent.com/70205721/145040421-3821f655-1192-4bed-965f-e4883a9da7ba.png)    
공연 예매를 진행할 인원수를 선택할 수 있다. + 버튼을 누를 경우 인원수가 1늘어나며 - 버튼을 누를 경우 인원수가 1 줄어든다.
- 좌석 정보     
![image](https://user-images.githubusercontent.com/70205721/145040606-94c4dcaa-23f2-4fe7-91b2-582c19f52181.png)    
좌석 정보를 보여준다. 선택 가능한 좌석은 연한색으로 표시되며, 선택한 좌석은 진한색, 선택 불가능한 좌석은 X 표시가 되어 있다. 사용자가 마우스 휠을 이용하여 좌석도의 크기를 줄이거나 늘일 수 있으며 드래그를 통해 좌석도를 움직일 수 있다.     
### 개인정보 입력 페이지
- 예약 정보 확인      
![image](https://user-images.githubusercontent.com/70205721/145041080-fd6fe2fa-3544-4c1d-af4d-7de2cc4cef32.png)      
현재 예약을 진행하는 공연에 대한 정보를 표시한다. 사용자가 선택한 공연의 포스터, 장소, 날짜, 시간 및 좌석이 표시된다.      
- 개인정보 입력     
![image](https://user-images.githubusercontent.com/70205721/145041236-82dcfbb2-26a9-43b4-b384-ab867ecb44c9.png)      
예약을 구분할 수 있는 개인정보를 입력하는 부분이다.     