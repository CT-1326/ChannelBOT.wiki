프로젝트 개요
=============
학교 생활을 하다보면 자꾸 까먹거나 긴가민가해서 같은 정보를 여러번 반복해서 찾는 경우가 종종 있는데

* *학교 전화번호를 찾는다*
    
* *셔틀버스 시간대를 조회한다*

등등 에타나 학교 사이트를 접속해야만 알 수 있는 이러한 정보들을 이젠 **응답형 카카오 챗봇** 으로 좀 더 빠르고 가볍게 접근하는 서비스를 해보려한다.
- - -
프로젝트 구조
=============
<img src = "https://user-images.githubusercontent.com/33346331/79341715-2eb20880-7f67-11ea-9a4d-186deb04b928.jpg"/>

* 클라이언트인 챗봇이 서비스를 요청하면 해당 서비스 내용을 응답주기 위해 *Firebase Cloud Functions* 를 통해 HTTP 통신으로 이어준다

* 서비스 내용은 *Firebase real-time DB* 에서 제어 및 관리하는데 주기적인 업데이트를 위해 일정 시간대에 자동으로 스케줄링을 걸어 크롤링을 시도하고 결과 값을 DB에 저장한다

* 챗봇 응답 시 응답 블록 형태에 맞게 끔 DB 값을 파싱하여 내보낸다

- - -
개발 내용
=========
## 인프라 구축
### 1. 카카오 i 오픈빌더 가입
<img src = "https://user-images.githubusercontent.com/33346331/77988664-e0421e80-7357-11ea-94a0-d6588c74d460.png"/>

> 카카오 개발자 서비스 플랫폼 화면

여담으로 가입 시 별에별 사유로 가입이 반려될 수 있으므로 가입 내역을 잘 기재해야 한다 ~~농담이 아니고 가입만으로 2주를 날려먹었다~~

### 2. 시나리오 구성
<img src = "https://user-images.githubusercontent.com/33346331/78221755-ec1c1500-74fe-11ea-8ba3-9879b6ae3b31.png"/>

> 기획하였던 서비스 별로 시나리오를 생성하고 제네릭 메뉴에 추가

<img src = "https://user-images.githubusercontent.com/33346331/78221754-eb837e80-74fe-11ea-9648-01994e8b89c9.png"/>

> 메뉴 추가를 통해 예상되는 봇 제네릭 메뉴 모습

### 3. expressJS 생성 및 라우팅
    const express = require('express');
    const cors = require('cors');
    const sb = require('./Router/school_bus');
    
    const app = express();
    app.use(cors());
    app.use('/sb', sb);
> 카카오 콘솔에서 작성하였던 시나리오별로 모듈 생성 및 라우팅 처리

### 4. 크롤링
#### 4.1 계획이 변경된 크롤링 작업
<img src = "https://user-images.githubusercontent.com/33346331/78641437-33821700-78ec-11ea-94b9-a989fa50ed2e.jpg"/>

사실 초기 기획단계에선 Firbase 무료 요금제 상태서 작업을 진행하는 관계로 스케줄링에는 *Heroku* 를 크롤링 에는 *Nightmare* 를 이용하여 각각 해당 역할을 수행할 계획 이였으나

* Firebase 무료 요금제 상태에선 스케줄링을 포함해 *Function* 이용 시 타 사이트 URL 이동 및 참조가 불가능

* *Nightmare* 크롤러는 일렉트론 브라우저 모델로 *GUI* 의존 즉 Firebase 환경과의 호환성 문제로 로컬에선 작동하여도 실제 서버리스 배포 상태선 작동이 불가능

이러한 사유들로 개발에 난항이 생겨 작업 방향을 바꾸게 되었다.

#### 4.2 그로인해 Axios & Cheerio 구축
    const getData = async () => {
        try {
            return await axios.get(
                'url'
            );
        } catch (error) {
            console.log(error);
        }
    };

    getData()
        .then(html => {
            const $ = cheerio.load(html.data);
            const $bodaylist = $("#selector value");
            return $bodaylist;
        })
        .then((res) => {
            console.log(res);
        });
> url 관련 제어는 *Axios* 를 스크래핑에는 *Cheerio* 를 통해 각각 역할을 수행하게 끔 구축

### 5. Cloud function 연동
    exports.helloWorld = functions
        .region('asia-northeast1')
        .https
        .onRequest(app);
> *Firebase functions* 를 연동해 서비스 하고자 하는 내용을 실제 카카오 챗봇에서도 동작되게 끔 exports

### 6. Herouku 스케줄러 구축
<img src = 'https://user-images.githubusercontent.com/33346331/83961954-51abc980-a8d3-11ea-97e0-d239da30202c.png'/>

*Firebase scheduler* 는 계정 마다 3개 이상의 스케줄러를 생성하면 **유료 서비스** 로 전환된다

그렇기에 갯수 제한없는 *Herouku scheduler* 에드온을 설치하여 크롤링 함수들의 HTTP 트리거 역할에 이용하였다

## 셔틀버스 시나리오
### 1. 크롤링
        try {
            const getData = async () => {
                try {
                    return await axios.get(
                        'https://www.sungkyul.ac.kr/mbs/skukr/subview.jsp?id=skukr_010802000000'
                    );
                } catch (error) {
                    console.log(error);
                }
            };
> 학교 버스 관련 페이지에 크롤링을 시도하게 끔 미들웨어 처리

### 2. 크롤링 결과를 DB에 저장
        getData()
            .then(html => {
                const $ = cheerio.load(html.data);
                const title = $(
                    "#con-wrap > div.content > dl:nth-child(6) > dd > p:nth-child(1)"
                )
                    .text()
                    .replace(/\n|\t/g, "");
                const body = $(
                    "#con-wrap > div.content > dl:nth-child(6) > dd > ol:nth-child(2)"
                )
                    .text()
                    .replace(/\t/g, "");
                const title2 = $(
                    "#con-wrap > div.content > dl:nth-child(6) > dd > p.sub_title.mt10"
                )
                    .text()
                    .replace(/\n|\t/g, "");
                const body2 = $(
                    "#con-wrap > div.content > dl:nth-child(6) > dd > ol:nth-child(4)"
                )
                    .text()
                    .replace(/\s+$|\t/g, "");

                const result = title + body + '\n\n' + title2 + body2;
                return result;
            })
            .then((res) => {
                console.log(res);
                admin
                    .database()
                    .ref('School_Bus/')
                    .set({info: res});
            });
> 태그별로 스크래핑을 하면 문단 자체가 엉망이 되는 관계로 정규표현식을 거쳐 문단을 수정하고 하나의 string으로 저장해 *Firebase DB* 에 input

### 3. DB 값 추출
    const text = await admin
        .database()
        .ref('School_Bus/')
        .child('info')
        .once('value')
        .then((snapshot) => {
            return snapshot.val();
        })
        .catch((e) => {
            console.log(e);
        });
> 저장된 DB 값을 서비스 요청이 들어올 때 마다 string 형태로 추출

### 4. 텍스트 카드 응답처리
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
> 추출된 값은 응답 블록 형태에 맞게 끔 문단이 처리된 값으로 전송만 하면 끝

## 학교번호 시나리오
### 1. 에타에 로그인
                const browser = await puppeteer.launch({
                    args: ['--no-sandbox', '--disable-setuid-sandbox']
                });
                const page = await browser.newPage();
                await page.setDefaultNavigationTimeout(0);
                const ID = "";
                const PW = "";
                await page.goto('https://everytime.kr/login', {waitUntil: "domcontentloaded"});
                await page.evaluate((id, pw) => {
                    document
                        .querySelector('#container > form > p:nth-child(1) > input')
                        .value = id;
                    document
                        .querySelector('#container > form > p:nth-child(2) > input')
                        .value = pw;
                    document
                        .querySelector('#container > form > p.submit > input')
                        .click();
                }, ID, PW);
                console.log('login success');
> 로그인 처리 같은 좀 더 복잡한 크롤링 작업에는 *puppeteer* 를 이용해 ID와 Password 값을 로그인 페이지에 넘겨 로그인 버튼을 클릭

> 계정만 올바르게 입력되면 원하는 페이지로 이동이 가능
### 2. 크롤링
                await page.waitForNavigation();
                await page.goto(
                    'https://everytime.kr/389111/v/79312283',
                    {waitUntil: "domcontentloaded"}
                );
                await page.waitForSelector('#container > div.wrap.articles > article > a > p');
                const info = await page.$eval(
                    '#container > div.wrap.articles > article > a > p',
                    e => e.outerText
                );
                await browser.close();
                return info;
> 추출하고자 하는 페이지로 이동해 원하는 DOM 요소에 CSS 선택자를 찾아 스크래핑 및 리턴
### 3. DB에 저장
            getData().then(res => {
                console.log(res);
                admin
                    .database()
                    .ref('School_Number')
                    .set({info: res});
                return null;
            });
> 리턴 값을 DB에 input

## 도서관 열람실 좌석 서비스
### 1. 도서관 홈페이지에 로그인
                const browser = await puppeteer.launch({
                    args: ['--no-sandbox', '--disable-setuid-sandbox']
                });
                const page = await browser.newPage();
                const ID = "";
                const PW = "";
                await page.goto(
                    'https://clicker.sungkyul.ac.kr/Clicker/LogOnClicker',
                    {waitUntil: "domcontentloaded"}
                );
                await page.evaluate((id, pw) => {
                    document
                        .querySelector('#textUserId')
                        .value = id;
                    document
                        .querySelector('#textUserPassword')
                        .value = pw;
                    document
                        .querySelector('#buttonLogin')
                        .click();
                }, ID, PW);
                console.log('login success');
> 에타 방식과 유사
### 2. 열람실 마다 좌석 상태 크롤링 및 구분
                await page.waitForNavigation();
                const max_laptop = await page.$eval(
                    '#table_board_list > tbody > tr:nth-child(1) > td:nth-child(2)',
                    e => e.outerText
                );
                const now_laptop = await page.$eval(
                    '#clicker_ajax_room_status_absent_20150629114729638',
                    e => e.outerText
                );
                const max_normal = await page.$eval(
                    '#table_board_list > tbody > tr:nth-child(2) > td:nth-child(2)',
                    e => e.outerText
                );
                const now_normal = await page.$eval(
                    '#clicker_ajax_room_status_absent_20150629114747516',
                    e => e.outerText
                );
                const info = new Array();
                info[0] = now_laptop + '/' + max_laptop;
                info[1] = now_normal + '/' + max_normal;
                await browser.close();
                return info;
> 열람실 갯수만큼 DOM 요소의 CSS 선택자를 스크래핑 하여 전체 좌석과 현재 남은 좌석 수 추출

> 배열을 통해 열람실마다의 좌석 상태를 저장 및 리턴
## 3. DB에 저장
            getData().then(res => {
                console.log(res);
                admin
                    .database()
                    .ref('Library_State/1f_laptop')
                    .set({state: res[0]});
                admin
                    .database()
                    .ref('Library_State/1f_normal')
                    .set({state: res[1]});
                return null;
            });
> 리턴된 배열 값을 따로따로 DB에 input
## 4. 5분 간격으로 평일만 트리거
    exports.scheduledFunction = functions
      .region('asia-northeast1')
      .pubsub
      .schedule('*/5 * * * 1-5')
      .timeZone('Asia/Seoul')
      .onRun(async () => {
          try {
              return await axios.get(
                  'https://asia-northeast1-channelbot-d349b.cloudfunctions.net/library'
              );
          } catch (error) {
              console.log(error);
          }
      });
보다 구체적인 내용이 수행되는 트리거로써 기존의 *Heroku scheduler* 에선 구현이 불가능 하기에

*Firebase scheduler* 를 이용해 *Crontab* 값을 활용한 시간&날짜 설정을 할 수가 있었다.
## 5. 리스트 카드 응답처리
                    "listCard": {
                        "header": {
                            "title": "학술정보관 열람실 좌석 현황",
                            "imageUrl": "https://img1.daumcdn.net/thumb/R800x0/?scode=mtistory2&fname=https%3A%2F%2Ft1." +
                                "daumcdn.net%2Fcfile%2Ftistory%2F1133B8485059B01703"
                        },
                        "items": [
                            {
                                "title": "1층 일반 열람실",
                                "description": text + ' [남은 좌석 / 전체 좌석]'
                            }, {
                                "title": "1층 노트북 열람실",
                                "description": text2 + ' [남은 좌석 / 전체 좌석]'
                            }
                        ],
                        "buttons": [
                            {
                                "label": "학술정보관 사이트",
                                "action": "webLink",
                                "webLinkUrl": "http://library.sungkyul.ac.kr/lib/SlimaPlus.csp"
                            }
                        ]
                    }
> 헤더로는 학교 도서관 사진이 담긴 이미지 처리

> 리스트 아이템으로 열람실 DB 값을 실시간 상태로 출력 

> 버튼에는 학교 도서관 페이지로 연결되는 네비게이션 형태의 버튼으로 생성
- - -
TMI
===
현재 바이러스 사태로 인해 학교 운영이 축소되고 온라인 수업 관계로 초기에 기획하였다 짤린 메뉴가 몇개 존재한다.

사태가 진정되는데로 메뉴 추가 같은 업데이트와 이용하는 학우들의 편의성을 위해 끊임없는 유지보수가 관건으로 꼽힐 것 같다.

<img src = 'https://user-images.githubusercontent.com/33346331/81382822-f35fbf80-9149-11ea-9932-c116ff19fe24.png'/>

올리고 이틀정도 지났다 나름 홍보도 해보니까 이용자가 무난하게 오르는듯 보인다. 앞으로 더 늘어날 수 있게 신경써야겠다.