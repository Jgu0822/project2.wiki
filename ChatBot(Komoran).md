## 🤖 ChatBot(Komoran)
- 한국어 형태소 분석기 코모란(Komoran) 사용 <br>
⚠️ "이름" + "전화번호" 검색시 <br>
```
intention(의도)에 전화번호가 있는지
1차 분석 후 있으면 
2차 이름을 검색 있으면 
이름 + 전화번호 출력
```
![Untitled](https://user-images.githubusercontent.com/116870666/234747695-3e1e1adb-455e-4720-b278-9ae7ab4c63ed.png)
![Untitled (1)](https://user-images.githubusercontent.com/116870666/234747765-1fb94a24-b2d8-485c-9b32-fd6225a6dd16.png)
![Untitled (2)](https://user-images.githubusercontent.com/116870666/234747770-6274616b-9c05-4b96-8ebc-05c940ebfa57.png)

## 💻 code
<details>
<summary>build.gradle 설정</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```
repositories {
	mavenCentral()
	maven { url 'https://jitpack.io' }
}

dependencies {
	implementation 'com.github.shin285:KOMORAN:3.3.4'
}
```
</details>

## 🖥️ View
<details>
<summary>chat-bot.html</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```html
<!DOCTYPE html>
<html xmlns:th="https://www.thymeleaf.org">
<head>
<meta charset="UTF-8">
<title>chat-bot</title>

	<!--챗봇 -->
	<script th:src="@{/js/chat.js}"></script>
	<script th:src="@{/js/chatBotWeather.js}" defer> </script>
</head>
<body>
	<dl id="chat-disp">
		<dt id="chat-header">
			<span>SOCCER_BOT</span>
			<span class="btn-wrap">
				<button type="button" id="btn-chat-close" onclick="disconnect()">X</button>
			</span>
		</dt>
		<dd id="chat-content">
			
		</dd>
		<dd id="chat-question" class="flex between">
<!--			<span class="flex column center"><i></i></span>-->
			<input type="text" id="question"  placeholder="질문을 입력하세요">
<!--			<button type="button" id="btn-msg-send" onclick="btnMsgSendClicked()">전송</button>-->
		</dd>
	</dl>
	
</body>
</html>
```
</details>

<details>
<summary>bot-message.html</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```html
<!DOCTYPE html>
<html xmlns:th="https://www.thymeleaf.org">
<div class="flex center date" th:if="${msg.today}" th:text="${msg.today}"></div>
<div class="msg bot flex">
	<div class="icon">
		<img th:src="@{/img/icon/chatbot.png}">
	</div>
	<div class="message">
		<!-- 문장 출력 -->
		<div class="part">
			<p th:utext="${msg.answer.content}"></p>
		</div>

<!--		<div class="part" th:if="${msg.answer.keyword ne '전화' or msg.answer.phone != null}"></div>-->
<!--		<div class="part" th:if="${msg.answer.keyword ne '주소' or msg.answer.address != null}"></div>-->
<!--		<div class="part" th:if="${msg.answer.keyword ne '포지션' or msg.answer.position != null}"></div>-->
<!--		<div class="part" th:if="${msg.answer.keyword ne '이메일' or msg.answer.email != null}"></div>-->


		<div th:if="${msg.answer.keyword eq '전화'}">
			<div class="part" th:if="${msg.answer.phone != null}">
				<p>
					<span th:text="${msg.answer.phone.deptName}"></span>&nbsp;:&nbsp;
					<span th:text="${msg.answer.phone.memberName}"></span>&nbsp;:&nbsp;
					<span th:text="${msg.answer.phone.phone}"></span>
				</p>
			</div>
			<div class="part" th:if="${msg.answer.phone == null}">
				<p>
					존재하지 않는 회원입니다.
				</p>
			</div>
		</div>
		<div th:if="${msg.answer.keyword eq '주소'}">
			<div class="part" th:if="${msg.answer.address != null}">
				<p>
					<span th:text="${msg.answer.address.deptName}"></span>&nbsp;:&nbsp;
					<span th:text="${msg.answer.address.memberName}"></span>&nbsp;:&nbsp;
					<span th:text="${msg.answer.address.address}"></span>
				</p>
			</div>
			<div class="part" th:if="${msg.answer.address == null}">
				<p>
					존재하지 않는 회원입니다.
				</p>
			</div>
		</div>
		<div th:if="${msg.answer.keyword eq '포지션'}">
			<div class="part" th:if="${msg.answer.position != null}">
				<p>
					<span th:text="${msg.answer.position.deptName}"></span>&nbsp;:&nbsp;
					<span th:text="${msg.answer.position.memberName}"></span>&nbsp;:&nbsp;
					<span th:text="${msg.answer.position.position}"></span>
				</p>
			</div>
			<div class="part" th:if="${msg.answer.position == null}">
				<p>
					존재하지 않는 회원입니다.
				</p>
			</div>
		</div>
		<div th:if="${msg.answer.keyword eq '이메일'}">
			<div class="part" th:if="${msg.answer.email != null}">
				<p>
					<span th:text="${msg.answer.email.deptName}"></span>&nbsp;:&nbsp;
					<span th:text="${msg.answer.email.memberName}"></span>&nbsp;:&nbsp;
					<span th:text="${msg.answer.email.email}"></span>
				</p>
			</div>
			<div class="part" th:if="${msg.answer.email == null}">
				<p>
					존재하지 않는 회원입니다.
				</p>
			</div>
		</div>
		<div th:if="${msg.answer.keyword eq '날씨'}">
			<div class="part" th:if="${msg.answer.weather != null}">
				<p>
<!--					도시: <span th:text="${msg.answer.weather.city}"></span>&nbsp;:&nbsp;<br>-->
					습도: <span th:text="${msg.answer.weather.humidity}"></span><br>
					바람 속도: <span th:text="${msg.answer.weather.wind}"></span><br>
					구름양: <span th:text="${msg.answer.weather.cloud}"></span><br>
					최저온도: <span th:text="${msg.answer.weather.temp_min}"></span><br>
					최고온도: <span th:text="${msg.answer.weather.temp_max}"></span><br>
					현재온도: <span th:text="${msg.answer.weather.temp}"></span><br>
					현재날씨 상태: <span th:text="${msg.answer.weather.weather_description}"></span>
				</p>
			</div>
			<div class="part" th:if="${msg.answer.email == null}">
				<p>
					존재하지 않는 지역입니다.
				</p>
			</div>
		</div>
		<div class="time" th:text="${msg.time}">메세지 작성 시간</div>
	</div>
</div>

</html>
```
</details>

<details>
<summary>chat.js</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```javascript
$(function () {
	$("#question").keyup(questionKeyuped);
});

function openChat() {
	setConnectStated(true);// 연결 버튼 클릭시 보이기
	connect();  // 연결
}

function showMessage(message) {
	// 메시지를 #caht-content 에 추가
	$("#chat-content").append(message);
	// 대화창 스크롤을 항상 최하위에 배치
	$("#chat-content").scrollTop($("#chat-content").prop("scrollHeight"));
}

// 접속 버튼 클릭시 토글
function setConnectStated(isTrue) {
	if (isTrue) {//true
		$("#btn-chat-open").hide();
		$("#chat-disp").show();
	} else {
		$("#btn-chat-open").show();
		$("#chat-disp").hide();
	}
	// 화면 초기화
	$("#chat-content").html("");
}

// 접속 해제
function disconnect() {
	//    if (stompClient !== null) {
	//        stompClient.disconnect();
	//    }
	setConnectStated(false);
	console.log("Disconnected");
}

// 연결버튼클릭시 접속
// 처음 접속시
function connect() {
	sendMessage("안녕");
}

function sendMessage(message) {
	$.ajax({
		url: "/botController",
		type: "post",
		data: { message: message },
		success: function (responsedHtml) {
			showMessage(responsedHtml);
		}
	});
}

function inputTagString(text) {
	var now = new Date();
	var ampm = (now.getHours() > 11) ? "오후" : "오전";
	var time = ampm + now.getHours() % 12 + ":" + now.getMinutes();
	var message = `
		<div class="msg user flex end" id="userMsgBox" style="text-align: right">
			<div class="message">
				<div class="part" style="text-align: right">
					<p style="magin: 0">${text}</p>
				</div>
				<div class="time">${time}</div>
			</div>
		</div>
	`;
	return message;
}
//메뉴클릭시 메뉴 텍스트 화면에 표현
function menuclicked(el) {
	var text = $(el).text().trim();
	var fToken = $(el).siblings(".f-token").val();
	console.log("-----> fToken:" + fToken + "----");
	var message = inputTagString(text);
	showMessage(message);
}

//엔터가 입력이되면 질문을 텍스트 화면에 표현
function questionKeyuped(event) {
	if (event.keyCode != 13) return;
	btnMsgSendClicked()
}

//전송버튼 클릭이되면 질문을 텍스트 화면에 표현
function btnMsgSendClicked() {
	var question = $("#question").val().trim();

	console.log(question)

	// if(question=="서울") question="Seoul";
	weatherFn(question)


	if (question == "" || question.length < 2) return;
	//메세지 서버로 전달
	sendMessage(question);

	var message = inputTagString(question);
	showMessage(message);//사용자가 입력한 메세지 채팅창에 출력
	$("#question").val("");//질문 input 리셋
}



// 이 함수는 도시 이름을 입력으로 받아 OpenWeatherMap API를 사용하여 해당 도시의 날씨 정보를 가져옵니다.
function weatherFn(cityVal) {

	// API URL을 생성합니다.
	let appUrl = `https://api.openweathermap.org/data/2.5/weather?units=metric&q=${cityVal}&appid={키 값을 입력해주세요!}`;
	// let appUrl="https://api.openweathermap.org/data/2.5/weather?units=metric&q="+cityVal+"&appid=";

	// jQuery를 사용하여 AJAX 요청을 보냅니다.


	//  let data={result.clouds.all}

	$.ajax({
		url: appUrl,
		dataType: "json",
		type: "GET",
		success: function (result) {
			// 결과를 콘솔에 출력합니다.
			console.log(result + " <-rs" + (typeof result));
			console.log(result);

            let w_id = result.id
			let city_val = result.name;
//			let lon = result.coord.lon;
//			let lat = result.coord.lat;
			let cloud = result.clouds.all;
			let humidity = result.main.humidity;
			let temp = result.main.temp;
			let temp_max = result.main.temp_max;
			let temp_min = result.main.temp_min;
			let weather_description = result.weather[0].description;
			let wind = result.wind.speed;

			let query = `INSERT INTO chatweather (w_id, city_val, cloud, humidity, temp, temp_max, temp_min, weather_description, wind) VALUES (${connection.escape(city_val)}, ${cloud}, ${humidity}, ${temp}, ${temp_max}, ${temp_min}, ${connection.escape(weather_description)}, ${wind})`;
			// let query = `INSERT INTO chatweather (w_id,city_val, cloud, humidity, temp, temp_max, temp_min, weather_description, wind)`;

//			connection.query(query, function (error, results, fields) {
//				if (error) throw error;
//				console.log('Weather data inserted');
//			});
		}
	});
}
```
</details>
![Untitled (3)](https://user-images.githubusercontent.com/116870666/234748287-42b0fc9c-28d5-487d-87ff-bfc49ff21e7f.png)

