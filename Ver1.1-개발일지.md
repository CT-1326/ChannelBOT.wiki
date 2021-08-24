ChannelBot Ver1.1
===
앞 버젼 1.0 에서 미처 추가되지 못한 서비스들을 신규 서비스로 추가하고 

1.0에서 문제되었던 *Firebase functions* 의 고질적인 문제점인 *cold start* 를 개선해

사용자에 대한 응답시간을 최대한 단축시켜본다.
- - -
## 학식 메뉴 안내 서비스
### 1. 식단 데이터가 존재할 때만 작업 수행
                    const $ = cheerio.load(html.data);
                    const size = $('#con-wrap > div.content > div.menubody > div > table').length;
                    if (size == 0) {
                        const result = "현재 식단이 존재하지 않습니다!";
                        return result;
                    }
> 학식 메뉴 관련 데이터가 존재할 때와 아닐때를 구분하는 조건문

> 존재하지 않을 땐 관련 *string* 값을 리턴
### 2. 요일별로 크롤링 & 배열 처리
                    const result = new Array(size + 1);
                    for (let index = 1; index <= size; index++) {
                        const size2 = $(
                            '#con-wrap > div.content > div.menubody > div > table:nth-child(1) > tbody > tr'
                        ).length;
                        result[index] = new Array(size2 + 1);
                        for (let jindex = 1; jindex <= size2; jindex++) {
                            if (jindex % 2 == 0) {
                                continue;
                            } else {
                                result[index][jindex] = $(
                                    '#con-wrap > div.content > div.menubody > div > table:nth-child(' + index + ') ' +
                                    '> tbody > tr:nth-child(' + jindex + ') > td'
                                )
                                    .text()
                                    .replace(/\s/g, '')
                                    .replace(/,/g, '\n');
                            }
                        }
                    }
                    return result;
> 요일별 순서로 식단 데이터를 크롤링 및 배열에 저장

> 깔끔한 데이터 출력을 위해 정규표현식을 거친 파싱처리
### 3. DB 처리
                    if (typeof(res) == "string") {
                        await admin
                            .database()
                            .ref('School_Cafe/')
                            .set({info: res});
                    } else {
                        await admin
                            .database()
                            .ref('School_Cafe/')
                            .remove();
                        for (let index = 1; index <= 5; index++) {
                            await admin
                                .database()
                                .ref('School_Cafe/' + index)
                                .set({menu: res[index]});
                        }
                    }
> 앞에서 *string* 값을 리턴으로 받은 경우 식단 데이터가 없는 상태임을 알리는 내용이기에 *string* 값만 DB에 저장

> 아닌 경우 배열 순서가 요일 순으로 저장처리 되었으니 그대로 DB에 연동
### 4. 학식 종류별로 퀵 버튼 생성
            outputs: [
                {
                    simpleText: {
                        text: "원하시는 메뉴 분야를 선택해주세요!"
                    }
                }
            ],
            quickReplies: [
                {
                    "messageText": "면 종류 메뉴 알려줘",
                    "action": "block",
                    "blockId": "",
                    "label": "면 종류"
                },
> 종류 갯수만큼 퀵 버튼을 생성 및 배치

> 버튼에는 타 블록 ID를 연동하는 버튼으로 사용자가 누르는 버튼에 해당하는 내용이 출력될 수 있게 커스텀 처리 해주는 내용의 블록 처리
### 5. 넘어온 발화문에 해당하는 내용 출력
        const userRequest = req.body.userRequest;
        const check = userRequest.utterance;

           switch (check) {
                case "면 종류 메뉴 알려줘":
                    const text = await admin
                        .database()
                        .ref('School_Cafe/' + day)
                        .child('menu/1')
                        .once('value')
                        .then(snapshot => {
                            return snapshot.val();
                        })
                        .catch(e => {
                            console.log(e);
                        });
                    const responseBody = {
                        version: "2.0",
                        template: {
                            outputs: [
                                {
                                    simpleText: {
                                        text: text
                                    }
                                }
                            ]
                        }
                    };
                    res
                        .status(200)
                        .send(responseBody);
                    break;
> 앞에서 *messageText* 라는 발화문을 *request*로 넘겨받아 *switch/case* 문으로 구별해 발화문에 해당하는 DB 데이터를 연동 및 텍스트 카드로 응답처리
### 6. 주말과 휴일 관련 처리
        const non = await admin
            .database()
            .ref('School_Cafe/')
            .child('info')
            .once('value')
            .then(snapshot => {
                return snapshot.val();
            })
            .catch(e => {
                console.log(e);
            });
        let today = new Date();
        let day = today.getDay();

        if (day == 0 || day == 6) {
            const responseBody = {
                version: "2.0",
                template: {
                    outputs: [
                        {
                            simpleText: {
                                text: "오늘은 주말이라 학식당 운영이 없어요"
                            }
                        }
                    ]
                }
            };
            res
                .status(200)
                .send(responseBody);
        } else if (non) {
            const respon = {
                version: "2.0",
                template: {
                    outputs: [
                        {
                            simpleText: {
                                text: non
                            }
                        }
                    ]
                }
            };
            res
                .status(200)
                .send(respon);
        }
> 서비스 요청날이 주말인 경우 학식당이 운영되지 않는다는 내용의 메시지 처리

> 평일이지만 *방학, 황금연휴* 등 학식당이 운영되지 않는 주기에도 마찬가지로 관련 내용의 메시지 처리

## 학교 공지사항 안내 
### 1. 게시판별로 크롤링 & 배열 처리
                    const size = $('#main > div.main-bottom > div > div.recent-board > ul > li').length;
                    const result = new Array();
                    const date = new Array();
                    const url = new Array();
                    for (let index = 1; index <= size; index++) {
                        const size2 = $('#new-tabscon' + index + '> ul > li').length;
                        result[index] = new Array();
                        date[index] = new Array();
                        url[index] = new Array();
                        for (let jindex = 1; jindex <= size2; jindex++) {
                            result[index][jindex] = $(
                                '#new-tabscon' + index + '> ul > li:nth-child(' + jindex + ') > a'
                            )
                                .text()
                                .replace(/\t/g, '');
                            date[index][jindex] = $(
                                '#new-tabscon' + index + '> ul > li:nth-child(' + jindex + ') > span'
                            ).text();
                            url[index][jindex] = $(
                                '#new-tabscon' + index + '> ul > li:nth-child(' + jindex + ') > a'
                            )
                                .attr('href')
                                .replace(/^/, 'https://www.sungkyul.ac.kr');
                        }
                    }
                    return ([result, date, url]);
> 학교 사이트에 게시된 N개의 게시판과 게시판마다의 게시물 갯수만큼 반복문을 돌려 각기 내용을 배열에 저장

> 또한, 게시물 업로드 날짜와 실제 게시물 페이지 URL을 추가로 배열처리
### 2. 게시판 순서로 DB 처리
                    const item = [
                        '학사',
                        '새소식',
                        '장학+등록',
                        '입학',
                        '행사',
                        '글로벌',
                        '일반',
                        '취업'
                    ];
                    for (let index = 0; index < item.length; index++) {
                        await admin
                            .database()
                            .ref('School_Notice/' + item[index])
                            .set({
                                title: res[index + 1],
                                date: req[index + 1],
                                url: rex[index + 1]
                            });
                    }
> 게시판 갯수 만큼 반복문을 돌려 처리되었던 배열 값들을 내용에 맞춰 DB에 연동
### 3. 공지사항 메뉴 퀵 버튼 생성
            outputs: [
                {
                    simpleText: {
                        text: "원하시는 학교 공지사항 메뉴를 선택해주세요!"
                    }
                }
            ],
            quickReplies: [
                {
                    "messageText": "학사 관련 알려줘",
                    "action": "block",
                    "blockId": "",
                    "label": "학사"
                },
> 게시판 갯수만큼 퀵 버튼을 생성 및 배치

> 학식 서비스와 마찬가지로 커스텀 출력이 가능한 내용의 블록을 연동하는 타 블록 ID 연동 블록으로 처리
### 4. 넘어온 발화문에 해당하는 내용 출력
#### 4.1 게시물 제목,날짜,URL 불러오기
        const userRequest = req.body.userRequest;
        const check = userRequest.utterance;

        switch (check) {
            case "학사 관련 알려줘":
                const result = await admin
                    .database()
                    .ref('School_Notice/학사')
                    .child('title')
                    .once('value')
                    .then(snapshot => {
                        let text = new Array();
                        snapshot.forEach(item => {
                            text.push(item.val());
                        });
                        console.log(text);
                        return text;
                    })
                    .catch(e => {
                        console.log(e);
                    });
                const date_result = await admin
                    .database()
                    .ref('School_Notice/학사')
                    .child('date')
                    .once('value')
                    .then(snapshot => {
                        let text = new Array();
                        snapshot.forEach(item => {
                            text.push(item.val());
                        });
                        console.log(text);
                        return text;
                    })
                    .catch(e => {
                        console.log(e);
                    });
                const url_result = await admin
                    .database()
                    .ref('School_Notice/학사')
                    .child('url')
                    .once('value')
                    .then(snapshot => {
                        let text = new Array();
                        snapshot.forEach(item => {
                            text.push(item.val());
                        });
                        console.log(text);
                        return text;
                    })
                    .catch(e => {
                        console.log(e);
                    });
> 앞에서 한 게시물 마다의 *제목, 날짜, 페이지 URL* 을 관련 DB에 저장 하였기에 이제는 출력 담당 변수에 각각의 DB 값을 연동
#### 4.2 리스트 카드 응답처리
                const responseBody = {
                    version: "2.0",
                    template: {
                        outputs: [
                            {
                                "listCard": {
                                    "header": {
                                        "title": "학사 공지사항"
                                    },
                                    "items": [
                                        {
                                            "title": result[0],
                                            "description": date_result[0],
                                            "link": {
                                                "web": url_result[0]
                                            }
                                        }, {
                                            "title": result[1],
                                            "description": date_result[1],
                                            "link": {
                                                "web": url_result[1]
                                            }
                                        }, {
                                            "title": result[2],
                                            "description": date_result[2],
                                            "link": {
                                                "web": url_result[2]
                                            }
                                        }, {
                                            "title": result[3],
                                            "description": date_result[3],
                                            "link": {
                                                "web": url_result[3]
                                            }
                                        }, {
                                            "title": result[4],
                                            "description": date_result[4],
                                            "link": {
                                                "web": url_result[4]
                                            }
                                        }
                                    ],
                                    "buttons": [
                                        {
                                            "label": "학사 공지사항 페이지",
                                            "action": "webLink",
                                            "webLinkUrl": "https://www.sungkyul.ac.kr/mbs/skukr/jsp/board/list.jsp?boardId=29&id=skukr_06" +
                                                "0102000000"
                                        }
                                    ]
                                }
                            }
                        ]
                    }
                };
                res
                    .status(200)
                    .send(responseBody);
                break;
> 출력 변수에 각각의 DB 값들이 저장되었으니 리스트 카드 내용에 맞춰 변수들을 Input

> 하단에는 게시판마다의 페이지 주소를 담아 다이렉트 되는 버튼을 배치처리

## ChannelBot 응답시간 단축
시간과 날짜에 상관없이 ChannelBot 이용하려는 첫 서비스 요청에는 항상 응답시간이 오래 걸린다는 단점이 존재한다.

이는 Firebase의 *cold start* 와 연관된 issue 인데

핵심은 5분이상 호출이 없던 함수가 다시 깨어나기 위해 걸리는 시간을 단축하는 방법에 달렸다는 것이다.

다양한~~노가다~~ 방식을 시도해보며 시간 단축을 위한 코딩을 해보았지만 모두 실패 하였고

결국 가장 해결책 가까운 방식으로 서비스를 응답 하는 함수 자체를 직접 5분 단위로 호출하는 스케줄링 방식을 이용 하였다.

    버스부터 좌석현황 까지의 서비스 -> 해당 서비스 함수 주소를 get 방식으로 호출
    
    학식 그리고 공지사항 서비스 -> 해당 서비스 함수 주소를 post 방식으로 호출, body 에는 발화문 내용을 직접 input
    
<img src = "https://user-images.githubusercontent.com/33346331/96110791-4f114e80-0f1b-11eb-9f2d-357fc4737511.png"/>
  
> cold start 완화 이전 함수 호출 시간
    
<img src = "https://user-images.githubusercontent.com/33346331/96110797-50427b80-0f1b-11eb-943e-41ca99144e18.png"/>

> cold start 완화 이후 함수 호출 시간
    
완화 이후에는 아무리 늦어도 1500ms를 넘지 않는 단축된 시간성을 가지게 되었다.

- - -
TMI
===
## ChannelBot 사용료 절감
Ver1.0에서 5분 단위로 크롤링이 이루어졌던 도서관 서비스 경우 *puppeteer* 라이브러리로 작업을 진행하였는데

해당 라이브러리는 Firebase의 cpu와 메모리를 적지않게 사용하며 또한, 매일 5분 단위 라는 스케줄링 작업 관계로

한달 결제 마다 유료 범위로 측정 되어 1100원 정도의 금액이 매번 발생하였다.

이를 절감해보고자 도서관 서비스 내용을 본 Ver1.1에서 방식을 바꾸어 보았는데

    puppeteer -> axios + cheerio
> 코딩 기법을 바꾼 현재 도서관 서비스에 이용되는 라이브러리

<img src = "https://user-images.githubusercontent.com/33346331/96089478-db167c80-0f01-11eb-928c-b73338d7c31c.png"/>

> Ver1.0 당시 사용료
    
<img src = "https://user-images.githubusercontent.com/33346331/96089483-dce04000-0f01-11eb-9deb-3fb1c1062139.png"/>

> 현재 Ver1.1 사용료
    
스케줄링 단위도 5분에서 1분으로 줄였는데 여전히 사용료가 무료 범위로 측정되어 결제되고 있다. ~~만세~~