ChannelBOT Ver1.1 수정사항
===
학교 홈페이지가 새로 리뉴얼 되면서 기존의 주소와 페이지 소스 내용이 달라지게 되었다.

이에 맞춰 본 채널봇도 작업 내용을 수정하고 기존의 어색하거나 간단하게 처리하였던 문법을 보완해본다.
- - -
## 셔틀버스 안내 서비스 수정
    axios
         .get('https://www.sungkyul.ac.kr/skukr/262/subview.do')
         .then(html => {
               const $ = cheerio.load(html.data);
기존의 const 변수 선언식으로 axios 처리 작업을 처음부터 axios를 선언하는 식으로 처리 (이는 타 소스에도 동일하게 적용)

get 주소는 당연히 변경된 주소로 input

                    const title = $("#menu262_obj3182 > h3").text();
                    const body = $("#menu262_obj3183 > ul ")
                        .text()
                        .replace(/\n/g, "")
                        .split(')')
                        .join(')\n');
버스 목적지와 시간표가 적힌 구간의 dom 을 각각 크롤링 하여 변수로 저장

body 경우 여백, 공백 같은 문자열 처리가 되어 있기에 replace를 통한 정규식 필터링을 거쳐 DB의 I/O 및 카카오톡 메시지 규격에 맞춘 문맥으로 수정

## 학식 안내 서비스 수정
                    const trSize = $('#viewForm > div > table > tbody > tr').length;
                    const result = new Array();
                    for (let index = 1; index <= trSize; index++) {
학식 메뉴 경우 해당 dom이 table로 구성되어 있기에 우선 음식 종류를 가르키는 tr 갯수부터 crawling 및 for문 작성
 
또한, 학식 메뉴를 저장할 배열 역시 선언

                        const tdSize = $(
                            '#viewForm > div > table > tbody > tr:nth-child(' + index + ') > td'
                        ).length;
                        result[index] = new Array();
                        for (let jndex = 2; jndex <= tdSize - 2; jndex++) {
종류 하나 당 요일별로 메뉴가 구성되어 있기에 마찬가지로 요일별 td 갯수를 crawling 및 for문 작성
 
또한, 앞에 선언하였던 배열을 음식 종류 그리고 종류마다의 요일별 메뉴를 저장하기 위해 2차원 배열로 구성

                            result[index][jndex] = $(
                                '#viewForm > div > table > tbody > tr:nth-child(' + index +
                                ') > td:nth-child(' + jndex + ')'
                            )
                                .text()
                                .replace(/ⓣ/g, '')
                                .replace(/,/g, '\n');
2중 for문 안에서 요일마다의 메뉴 내용을 crawling 및 DB I/O 그리고 카카오톡 메시지 규격에 맞춰 정규식 필터링 및 저장

                .then(async (res) => {
                    console.log(res);
                    for (let index = 1; index <= 3; index++) {
                        await admin
                            .database()
                            .ref('School_Cafe/' + index)
                            .set({menu: res[index]});
                    }
                });
음식 종류 갯수만큼 for문으로 돌려 DB에 학식에 해당하는 key에 위의 배열을 input
                                
## 공지사항 안내 서비스 수정
                    const liSize = $('#menu160_obj5589 > div._fnctWrap > div > ul > li').length;
                    const title = new Array();
                    const date = new Array();
                    const url = new Array();
                    for (let index = 1; index <= liSize; index++) {
                        const inliSize = $(
                            '#menu160_obj5589 > div._fnctWrap > div > ul > li:nth-child(' + index + ') > di' +
                            'v > ul > li'
                        ).length;
                        title[index] = new Array();
                        date[index] = new Array();
                        url[index] = new Array();
                        for (let jndex = 1; jndex <= inliSize; jndex++) {
학식 안내 서비스와 같은 내용으로 공지사항 게시판 종류 갯수, 메인 페이지에 노출된 게시판 마다의 게시물 갯수를 crawling 하여 for문 작성
 
차별점으론 해당 서비스는 게시물이 업로드 된 날짜와 제목 그리고 해당 게시물의 주소를 받아야 하기에 따로따로 배열을 선언

                            title[index][jndex] = $(
                                '#menu160_obj5589 > div._fnctWrap > div > ul > li:nth-child(' + index + ') > di' +
                                'v > ul > li:nth-child(' + jndex + ') > div > div > a > strong'
                            ).text();
                            date[index][jndex] = $(
                                '#menu160_obj5589 > div._fnctWrap > div > ul > li:nth-child(' + index + ') > di' +
                                'v > ul > li:nth-child(' + jndex + ') > div > span'
                            ).text();
                            url[index][jndex] = $(
                                '#menu160_obj5589 > div._fnctWrap > div > ul > li:nth-child(' + index + ') > di' +
                                'v > ul > li:nth-child(' + jndex + ') > div > div > a'
                            )
                                .attr('href')
                                .replace(/^/, 'https://www.sungkyul.ac.kr');
게시물의 제목, 업로드 날짜 그리고 주소에 해당하는 dom 구간을 crawling 하여 각각의 배열에 저장
 
주소 경우 상대 경로로 소스가 작성되어 있어 정규식을 통한 절대경로로 수정

                    const item = [
                        '학사',
                        '새소식',
                        '장학+등록',
                        '입학',
                        '취업',
                        '행사',
                        '글로벌',
                        '일반',
                        '비교과'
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
게시판 종류 갯수 만큼 for문을 돌려 DB에 게시판 종류 Key 마다 배열 내용을 input

## 그 외
    const bus = await admin
        .database()
        .ref('School_Bus/')
        .child('info')
        .once('value')

    const number = await admin
        .database()
        .ref('School_Number/')
        .child('info')
        .once('value')
시나리오 응답처리 소스에 쓰이는 DB value값 호출 변수명들을 좀 더 알아보기 쉽게 해당 DB key의 유사 명칭으로 수정

        .then(snapshot => {
            return snapshot.val();
        })
또한, parameter가 하나인 리턴 함수 경우엔 괄호가 아닌 변수명만을 기재