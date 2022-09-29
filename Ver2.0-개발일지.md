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
#### 1. OS별 안내 이미지 출력
        switch (userRequest) {
            case "안드로이드야":
                responseBody = {
                    version: "2.0",
                    template: {
                        outputs: [
                            {
                                simpleImage: { 
                                    "imageUrl": "https://firebasestorage.googleapis.com/v0/b/channelbot-d349b.appspot.com/o/10." +
                                        "241.0.2_wifi4.php%20(1).png?alt=media&token=ef46a504-c13f-44ff-b694-a8dc09a666" +
                                        "56",
                                    "altText": "안드로이드일 때 연결 가이드"
                                }
                            }
                        ],
                        quickReplies: quickReplies
                    }
                };
                break;
학교 Wi-Fi 연결 안내 이미지가 특정 페이지에 존재하지 않는 관계로

직접 OS별 이미지들을 다운받아 Firebase의 storage에 저장 후 해당 이미지 경로를 이용해 이미지 뷰 블록으로 출력

## 개선한 기능
### 학교 번호 안내 서비스
                const addData = '시설관재과: 031 467 8257\n[각종 교내 시설 관리 관련 문의]\n\n#'; // 피드백 받은 추가 내용 작성
                result = result.replace('#', addData);
피드백 내용 중 하나로 시설관재과 번호를 추가해달라고 번호가 적힌채로 요청이 들어와

크롤링 이후에 해당 데이터를 임의로 추가해 DB 처리에 활용

### 뒤로가기 생성
    const quickReplies = [
        {
            "messageText": "뒤로 돌아갈래",
            "action": "block",
            "blockId": functions
                .config()
                .service_key
                .cafe_hub,
            "label": "↩ 뒤로가기"
        }
    ];
            responseBody = {
                . . .
                    quickReplies: quickReplies
                }
            };
`Depth`가 한층 더 들어가는 서비스들은 뒤로가기 내용인 바로가기 버튼을 추가해 사용자의 접근성을 강화

### 셔틀 버스 안내
                        carousel: {
                            type: "itemCard",
                            items: [
                                {
                                    "head": {
                                        "title": `${inBus.title}`
                                    },
                                    "itemList": [
                                        {
                                            /* 시간대와 시간 간격을 제목, 본문으로 나누어 출력 */
                                            "title": `${inBus
                                                .start
                                                .substr(0, 3)
                                                .replace(':', '')
                                                .trim()}`,
                                            "description": `${inBus
                                                .start
                                                .substr(5)
                                                .trim()}`
                                        }, {
                                            "title": `${inBus
                                                .end
                                                .substr(0, 3)
                                                .replace(':', '')
                                                .trim()}`,
                                            "description": `${inBus
                                                .end
                                                .substr(5)
                                                .trim()}`
                                        }
                                    ],
                                    "title": "해당 안내 내용은 학교 홈페이지의 내용을 기반으로 작성되었습니다."
                                }, {
                                    "head": {
                                        "title": `${outBus.title}`
                                    },
                                    "itemList": [
                                        {
                                            "title": `${outBus
                                                .start
                                                .substr(0, 3)
                                                .replace(':', '')
                                                .trim()}`,
                                            "description": `${outBus
                                                .start
                                                .substr(4)
                                                .trim()}`
                                        }, {
                                            "title": `${outBus
                                                .end
                                                .substr(0, 3)
                                                .replace(':', '')
                                                .trim()}`,
                                            "description": `${outBus
                                                .end
                                                .substr(4)
                                                .trim()}`
                                        }
                                    ],
                                    "title": "해당 안내 내용은 학교 홈페이지의 내용을 기반으로 작성되었습니다."
                                }
                            ]
                        }
해당 서비스 안내 내용을 좀 더 가독성 있는 모습으로 바꾸고자

가로형 케로셀 구조의 아이템 카드 뷰 출력으로 응답 블록을 새로 작성

물론 새로운 응답 모델 작성을 위해 DB 데이터 파싱처리와 구조 또한 모델에 맞춰 변경

### 오늘의 학식 안내
                case "면 종류 메뉴를 알려줘":
                    menu = noodel.split('\n');
                    menu.forEach((value, index) => {
                        // console.log(value, index);
                        itemList.push({
                            "title": index + 1,
                            "description": value
                        });
                    });

                    responseBody = {
                        version: "2.0",
                        template: {
                            outputs: [
                                {
                                    itemCard: {
                                        "head": {
                                            "title": "🍜 면 종류"
                                        },
                                        "itemList": itemList
                                    }
                                }
                            ],
                            quickReplies: quickReplies
                        }
                    };
                    break;
셔틀 버스 안내 서비스와 마찬가지로 가독성 있는 모습으로 바꾸고자

아이템 카드 뷰 블록으로 새로 작성

                case "모든 메뉴를 알려줘":
                    menu = [noodel, rice, fried];
                    menuTitle = ['🍜 면 종류', '🍛 밥 종류', '🍤 튀김 종류'];
                    for (let index = 0; index < menu.length; index++) {
                        let items = [];
                        const element = menu[index].split('\n');
                        element.forEach((value, index) => {
                            // console.log(value, index);
                            items.push({
                                "title": index + 1,
                                "description": value
                            });
                        });
                        itemList.push({
                            itemCard: {
                                head: {
                                    "title": menuTitle[index]
                                },
                                itemList: items
                            }
                        });
                    }
                    // console.log(itemList);
                    responseBody = {
                        version: "2.0",
                        template: {
                            outputs: itemList,
                            quickReplies: quickReplies
                        }
                    };
                    break;
또한, 피드백 내용 중 하나로 학식 종류와 상관없이 전체적으로 메뉴 출력이 있으면 좋겠다는 요청이 들어와

한번에 모든 메뉴가 출력될 수 있게 끔 응답 횟수를 학식 종류 개수에 맞춰 DB 데이터를 객체 처리 및 배열에 저장하여 해당 출력이 가능 하게 끔 구현

## 인수인계, 자동화 도입
### 환경변수 설정
                "blockId": functions
                    .config()
                    .service_key
                    .cafe,
Firebase의 config를 이용해 은닉이 필요한 값은 환경변수로 등록 및 호출방식으로 사용

        "config": "firebase functions:config:get > .runtimeconfig.json",
또한, packge.json 파일에 `config`라는 명령어로 서버에 등록된 환경변수 값들을 json 포맷으로 프로젝트에 상시 호출

### 크롤링 요청에 어드민 key 값 대조
        if (req.body.admin === functions.config().api_key.admin) {
            . . .
        } else {
            console.error('No have key');
            res.sendStatus(400);
        }
크롤링 요청에 있어 body 값에 지정한 어드민 key 값이 있을 경우에만 크롤링이 수행될 수 있게끔 보안과 제한성을 설계

### eslint, mocha 패치
    "rules": {
        "semi": "error", // 세미콜론 없으면 에러
        "no-unused-vars": "error", // 변수 선언 후 안쓰면 에러
        "default-case": "error", // switch/case 문에 default 없으면 에러
        "default-case-last": "error", // default 문이 마지막으로 없으면 에러
        "id-length": "error", // 변수 작명이 2글자 미만이면 에러
        "max-depth": [
            // 로직 깊이를 4개 이상으로 하면 에러
            "error", {
                "max": 4
            }
        ],
        "max-nested-callbacks": [
            // 콜백 함수 깊이를 4개 이상으로 하면 에러
            "error",
            4
        ],
        "spaced-comment": ["error", "always"] // 주석처리 시작부분에 공백이 없으면 에러
    }
eslint를 패치 후 커스텀 룰을 도입

        "test_crawling": "mocha test/crawling/*.js -t 10000",
        "test": "mocha test/crawling/bus_spec.js -t 10000",
또한, mocha를 추가로 도입해 각 스크립트 단위에 맞춰 테스트 코드를 작성하고 

packge.json에 관련 명령어들을 등록해 Firebase emulators를 통해 로컬 환경상에서 원활한 테스트 환경을 진행

### 개발/배포 모드 구분
`process.env.NODE_ENV = ( process.env.NODE_ENV && ( process.env.NODE_ENV ).trim().toLowerCase() == 'production' ) ? 'production' : 'development';`

                    if (process.env.NODE_ENV === 'development') {
                        const result = . . .;
                        res
                            .status(201)
                            .send(result);
                    } else {
                        res.sendStatus(201);
                    }
mocha 테스트 코드 수행 시 결과 값을 받아야 하기에

개발/배포 모드를 구분해 개발 시엔 결과 값을 함께 받고, 배포 시엔 성공/실패 관련 상태 코드만 받을 수 있게 끔 설계

### CI/CD 구축
    - name: Install npm packages
      run: |
        cd functions
        npm install
    # Deploying the functions to firebase
    - name:  Deploy to Firebase
      uses: w9jds/firebase-action@master
      with:
          args: deploy --only functions
      env:
          FIREBASE_TOKEN: ${{ secrets.FIREBASE_TOKEN }}
저장소에 commit 시 Firebase에 자동으로 배포될 수 있게 끔 자동화 설정

해당 설정에는 저장소 설정에 `FIREBASE_TOKEN` 값이 필요