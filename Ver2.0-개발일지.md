ChannelBot Ver2.0
===
앞 버젼인 1.1를 배포 이후 받은 피드백과 발견한 버그 혹은 리팩토링 내용과

새로운 기능 그리고 인수인계에 필요한 내용의 자동화 혹은 환경변수 설정 등을 작성해본다.
- - -
## 새로 추가한 서비스
### 현재 학교 날씨 조회
#### 1. Openweather API 요청
            let config = {
                method: 'get',
                url: `https://api.openweathermap.org/data/2.5/weather?lat=37.38&lon=126.927&lang=kr&appid=${functions
                    .config()
                    .api_key
                    .weather}`,
                headers: {}
            };

            axios(config)
                .then(async (response) => {
                    const result = response.data;
학교 위치 좌표를 토대로 해당 날씨 API를 요청
#### 2. 응답 값을 DB 처리
                    await admin
                        .database()
                        .ref('School_Weather')
                        .set({
                            weather: {
                                state: `${result
                                    .weather[0]
                                    .description}`,
                                icon: `http://openweathermap.org/img/w/${result
                                    .weather[0]
                                    .icon}.png`
                            },
                            main: {
                                temp: `${result.main.temp}`,
                                feels: `${result.main.feels_like}`,
                                temp_min: `${result.main.temp_min}`,
                                temp_max: `${result.main.temp_max}`
                            }
                        });
응답 값 중 날씨의 상태와 온도 값을 각각 Key 값으로 분류해 파싱처리 및 DB에 저장

또한, 해당 API 요청은 한 시간 단위로 하여 실시간인 내용으로 안내가 될 수 있게 끔 트리거
#### 3. 아이템 카드 뷰 블록으로 데이터 출력
        const mainWeather = await admin
            .database()
            .ref('School_Weather/')
            .child('main')
            .once('value')
            .then(snapshot => {
                return snapshot.val();
            })
            .catch(err => {
                console.error(err);
            });
        // console.log(mainWeather);
        const statWeather = await admin
            .database()
            .ref('School_Weather/')
            .child('weather')
            .once('value')
            .then(snapshot => {
                return snapshot.val();
            })
            .catch(err => {
                console.error(err);
            });
        // console.log(statWeather);       
        description.push(
            parseFloat(mainWeather.temp) - 273.15,
            parseFloat(mainWeather.feels) - 273.15,
            parseFloat(mainWeather.temp_max) - 273.15,
            parseFloat(mainWeather.temp_min) - 273.15
        );
        title.forEach((value, index) => {
            itemList.push({
                "title": value,
                "description": parseInt(description[index]) + '도'
            });
        });
DB 처리 된 날씨 상태, 온도 값을 각각 분류하여 아이템 카드 뷰 본문 내용으로 작성하는데

해당 API 온도 값 기본 단위가 `Kelvin` 임으로 섭씨 값으로 변환하여 작성처리

### 학교 Wi-Fi 연결 안내
#### 1. 