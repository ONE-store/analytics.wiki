
[toc]
# HIT 구성 가이드
> [HIT builder](https://ga-dev-tools.appspot.com/hit-builder/)

- Pageviews/Screenviews
- Events
- Transactions
- Social interaction hit

## Pageviews/Screenviews

### 웹/웹뷰

|param|M/O|example|details|
|-----|-----|-----|-----|
|tid|M|UA-XXXXXXX-5|UA코드|
|cid|M|b9b4f9ed-606a-4286-bf93-9a3501f4f9f7|기기식별자(UUID)|
|userId|O|US20160720000012121|사용자 식별자(userKey)|


```{javascript}


var deviceKey = 'CCS의 device 식별자(UUID)'
var userKey = 'CCS의 user 식별자'

if (웹로그인 또는 웹뷰) {
	ga('create', 'UA-XXXXXXX-5', {
		'clientId': 'deviceKey', 
		'userID': 'userKey'
	});
} else {
	ga('create', 'UA-XXXXXXX-5', 'auto');
}

ga('require', 'ec');                // 전자상거래 플러그인 호출    
ga('set', '&cu', 'KRW');            // 원화로 설정


ga('send', 'pageview');

```


### 앱 (샵 클라이언트)

자바스크립트도 마찬가지지만 GA라이브러리는 데이터를 긁어다가 GA의 'Measurement Protocol'로 wrapping 해서 보내주는 역할을 한다. ONE스토어의 경우는 웹사이트 view를 중심으로 데이터를 분석할 것 이므로 `App->analytics.js` 로 보낼 수 있는 데이터 규격을 추가한다. 

**Basic parameter** 

|param|M/O|example|details|
|-----|-----|-----|-----|
|v|M|1|Measurement Protocol Version (1로 고정)|
|tid|M|UA-XXXXXXX-5|UA코드|
|cid|M|b9b4f9ed-606a-4286-bf93-9a3501f4f9f7|기기식별자(UUID)|
|t|M|pageview|HIT 타입|
|userID|O|US201607200000000|사용자 식별자|


**Additional Parameter**

`??` 검토 대상..

|param|M/O|example|details|
|-----|-----|-----|-----|
|ds|M|ONEstore|Data source(고정)|
|dp|M|/mobilepoc/apps/appsDetail.omp?scYn=`activity명`&prodId=0000701805 |{동일한 역할을 하는 web화면의 주소}?scYn={activity명}&{기타param}={값}|
|dt|M|상세페이지: 검과마법 for kakao|{activityLabel}: {상품명}|
|ua|M|ONEstore/5.0.4 (Linux; Android 6.0.1; Nexus 6P Build/IMM76B) OSS/5.10 carrier/SKT|ONEstore/{OSC버전} (Linux; {Android Version}; {device Info})<br />OSS/{OSS version} carrier/{통신사}|

#### 웹/모바일 화면 단위 통합

|Activity 명| 라벨| 웹 주소(dp)|웹 title(dt)|
|-----|-----|-----|-----|
|||/mobilepoc/search/searchMain.omp |검색 메인|
|||/mobilepoc/search/integrateSearch.omp |통합 검색  |
|||/mobilepoc/search/integrateSearch.omp |검색 결과 없을시    |
|||/mobilepoc/search/categorySearch.omp  |카테고리 검색    |
|||/mobilepoc/main/main.omp|모바일웹 메인  |
|||/mobilepoc/{카테고리명}/main.omp|카테고리별 메인|
|||/mobilepoc/card/cardLandingPage.omp?cardId=CRD\d*|카드: 랭킹/운영자 추천/테마 추천/자동 데이터 타입/카테고리 베스트 (쇼핑, 음악만 존재)|
|||/mobilepoc/webtoon/weekdayList.omp|요일별 웹툰 리스트  / 회차별 웹툰 리스트  |
|||/mobilepoc/webtoon/genreList.omp|장르별 웹툰 리스트 | 
|||/mobilepoc/webtoon/webtoonDetail.omp|웹툰 상세|
|||/mobilepoc/tstore/promptWinEvent.omp|즉시 당첨 이벤트 페이지|

> `??` 
> - 모웹과 샵클을 연결시켜야 하는 이유는? (현재 기준이라면 모웹도 사전정의된 URL 뒤에 파라메터가 잔뜩 붙는 구조)
> - 카드로 구분된 항목(랭킹 등) 어떻게 추적할 것인가?
> - 아래의 [리스트 화면의 종류](list_type_reference)와 위의 화면 단위 통합을 어떻게 엮을 것인가?
> - 웹으로 보낼까? 웹뷰로 보낼까?

## Events

> - 중요 이벤트는 기본적으로 firebase 로 raw data를 수집한다. 
	- 중요 이벤트란, 다운로드/구매/환불 등 [Transaction](#Transactions)에 해당 하는 이벤트를 의미한다.
- 일반 이벤트는 웹에서 처리한다.  (`ga('send', 'event')` )
- AOM을 GA Event로 처리.

## Transactions 
향상된 전자 상거래 기준으로 `HIT`를 수집, 발행

### impressionFieldObject

- 상품의 랭킹, 검색결과, 추천 카드 등에서 노출되는 상품 정보

|Key	|Value Type	|Required	|Description|Sample|
|------|-----|-----|-----|-----|
|id	|text	|Yes*	|AID |OA00699045|
|name	|text	|Yes*	|상품명|검과마법 for Kakao|
|list	|text	|No	|`{{cardID}}` ( `{{cardLabel}}` ) |CRD0000551(강력 추천 Hot 게임)|
|brand	|text	|No	|판매사명|Longtu Korea Inc.|
|category	|text	|No	|모상품 카테고리 정보<br/><br/>`/`를 이용해서 아래와 같이 표시 <br /><br />`{카테고리}/{세부카테고리}`| `게임/롤플레잉`|
|variant	|text	|No	|노출 위치`??`|메인/이벤트|
|position	|integer	|No	|몇번째 아이템인지를 위부터 [1~#] |1|
|price	|currency	|No	|유료인 경우, 상품 가격|2000|


#### list_type_reference

|List type|Description|Sample|
|-----|-----|-----|
|search_results|검색결과(통합검색)|Search_results|
|search_results_detail|검색결과(카테고리)|Search_results_detail|
|search_results_front|실시간 급상승 검색어|Search_front|
|search_results_theme|테마 검색어|Search_theme|
|`{{cardID}}` ( `{{cardLabel}}` )| 카드 |CRD0000551(강력 추천 Hot 게임)|
|`{{cardID}}` ( `{{cardLabel}}` )/detail| 카드 더보기 페이지|CRD0000551(강력 추천 Hot 게임)/detail|
|`{{AID}}`(`{{상품명}}`)/pop| 상세 하단 > 인기상품|OA00699045(검과마법 for Kakao)/pop|
|`{{AID}}`(`{{상품명}}`)/buy| 상세 하단 > 함께 구매한 상품|OA00699045(검과마법 for Kakao)/buy|
|`{{AID}}`(`{{상품명}}`)/view| 상세 하단 > 함께 본 상품|OA00699045(검과마법 for Kakao)/view|
|`{{AID}}`(`{{상품명}}`)/dev| 상세 하단 > 동일 개발자 상품|OA00699045(검과마법 for Kakao)/dev|
|`{{AID}}`(`{{상품명}}`)/free| 상세 하단 > 자유 이용 상품|OA00699045(검과마법 for Kakao)/free|
|`{{artistId}}`(`{{가수명}}`)| 가수 상세|12345(소녀시대)|
|`{{albumId}}`(`{{앨범명}}`)| 앨범 상세|56789(다시 만난 세계)|


```{javascript}

// 클릭 이벤트
$('객채').click(function(){
    // impression 추가
    ga('ec:addImpression', { 
        'id': 'OA00699045',  
        'name': '검과마법 for Kakao',
        'brand': 'Longtu Korea Inc.', 
        'category': '게임/롤플레잉', 
        'price': '0', 
        'list': 'Search Results',
        'position': 3        
    });
    
    // 상품정보 추가
    ga('ec:addProduct', { 
        'id': 'OA00699045',  
        'name': '검과마법 for Kakao',
        'brand': 'Longtu Korea Inc.', 
        'category': '게임/롤플레잉', 
        'price': '0', 
        'quantity':1
    });
    
    // click action.
    ga('ec:setAction', 'click', {
        'list': 'Search Results'
    });

};



```



### productFieldObject

- 제품 상세 페이지에서 수집되는 hit

|Key	|Value Type	|Required	|Description|Sample|
|------|-----|-----|-----|-----|
|id	|text	|Yes*	|AID |`OA00699045`|
|name	|text	|Yes*	|상품명|검과마법 for Kakao|
|brand	|text	|No	|판매사명|Longtu Korea Inc.|
|category	|text	|No	|모상품 카테고리 정보<br/><br/>`/`를 이용해서 아래와 같이 표시 <br /><br />`{카테고리}/{세부카테고리}`| `게임/롤플레잉`|
|variant	|text	|No	|`??`|`banner 표시 or not`|
|price	|currency	|No	|유료인 경우, 상품 가격|2000|
|quantity	|integer	|No	|멀티 구매의 경우 갯수를 사용함|2|
|coupon	|text	|No	|상품 단위로 제공되는 프로모션ID(결제완료 오퍼링?) |`promo_121212`|

> `??` PP의 경우, brand와 name을 다르게 씀.. 어떻게 통일을?
> 
|Key	|Type	|Required	|Description|sample|
|-----|-----|-----|-----|-----|
|id	|String|Yes*	| Product SKU<br/><br/>`{aid}/{product_id}` |OA00698376/0000000011| 
|name|	한글 50자, 영문 100자 이내	|Yes*	|`{모상품명}/{인앱상품명}` <br/> <br/>**개발자가 전달한 인앱이름이 없으면 개발자센터에 등록된 것을 활용함**|히트/체력회복 물약|
|brand	|text	|No	|개발사명|NEXON|


```{javascript}

ga('ec:addProduct', { 
    'id': 'OA00699045',  
    'name': '검과마법 for Kakao',
    'brand': 'Longtu Korea Inc.', 
    'category': '게임/롤플레잉', 
    'price': '0', 
    'quantity':1
});

```



### promoFieldObject

![enter image description here](https://lh3.googleusercontent.com/-BO2_Pfq8oy0/V5hAVfAtOOI/AAAAAAAAe_A/q-ZpystGhSoqxPXkze09Civec2ajAFISwCKgB/s0/mobileWebSample.png "mobileWebSample.png")


배너 카드들의 경우 활용함

|Key	|Value Type	|Required	|Description|Sample|
|------|-----|-----|-----|-----|
|id	|text	|Yes*	|promotion ID |EVENT_160721215456|
|name	|text	|Yes*	|promotion 명|인기게임 10종 마일리지 따블 업 이벤트|
|creative	|text	|No	|`??`|summer_banner2|
|position	|text	|No	|`??`creative 의 위치|banner_slot_1|

```{javascript}


ga('ec:addPromo', {               
    'id': 'EVENT_160721215456',             
    'name': '인기게임 10종 마일리지 따블 업 이벤트',
    // 'creative': 'summer_banner2', 
    // 'position': 'banner_slot1'    
});
```

### actionFieldObject

ONE스토어에서 사용하는 Product and Promotion Action 종류

|Action	|Description|Location|
|-----|-----|-----|
|click	|상품 정보 클릭 |리스트 목록, 상품 상세 등|
|detail	|더보기 클릭 |카드 더보기|
|checkout	|결제 첫 페이지 진입|제품 상세 or 상품 내 결제화면 -> 유료결제|
|checkout_option|결제 옵션전달	|유료결제|
|purchase	|결제 완료|무료상품 다운로드 or 유료결제|
|refund	|환불 버튼 클릭|어드민|
|promo_click|프로모션 배너 클릭|상세 페이지|`??`


**params**

|Key	|Value Type	|Required	|Description|Sample|
|-----|-----|-----|-----|-----|
|id	|text	|Yes*	|TxID|`TSTORE00420160301000001`|
|affiliation	|text	|No	|판매사 정보(`EXPO_SELLER_NM`)|Longtu Korea Inc.|
|revenue	|currency	|No	|거래금액, 무료 다운로드의 경우 0|2000|
|tax	|currency	|No	|세금|`??` 10%를 계산해줄까..?|
|coupon	|text	|No	|구매 당시 사용한 쿠폰번호|`coupon20160720`|
|list	|text	|No	|`?? 쓸 일이 있나? 리스트 타입을 한 번 더 남길까? `The list that the associated products belong to. Optional.
|step	|integer	|No	|유료결제에서 사용하는 step 옵션||
|option	|text	|No	|유료결제에서 사용하는 추가 기능||

#### 무료 다운로드 

```{javascript}

ga('ec:setAction', 'purchase', {
    'id': 'TSTORE00420160301000001',
    'affiliation': '(주)넥슨',
    'revenue': '0' // 유료상품인 경우는 checkout 이후 적용

});
```

#### 유료 다운로드 

> 아래 [checkout](#actionfieldobject-checkout) 항목을 참고

- - -

## 유료결제(PP) Transactions

> 유료결제의 경우, impression, product, purchase 가 달라짐
 


### impressionFieldObject

> [3rd party 개발자 옵션 참고](https://github.com/ONE-store/analytics/wiki/3rd-Party-Reference)


### productFieldObject

|Key    |Type   |Required   |Description|sample|
|-----|-----|-----|-----|-----|
|id |String|Yes*   | Product SKU<br/><br/>`{aid}/{product_id}` |OA00698376/0000000011| 
|name|  한글 50자, 영문 100자 이내  |Yes*   |`{인앱상품명}` <br/> <br/>**개발자가 전달한 인앱이름이 없으면 개발자센터에 등록된 것을 활용함**|체력회복 물약|
|brand  |text   |No |모상품명|히트|
|category   |text   |No |모상품 카테고리 정보<br/><br/>`/`를 이용해서 아래와 같이 표시 <br /><br />`{카테고리}/{세부카테고리}`| `게임/롤플레잉`|
|price  |currency   |No |상품가격|2000|
|variant|text|No|개발사 TID|ex) T_BPAY_03_201606090588479|


> `??` 상품의 자동 적용 쿠폰의 경우는 변경될 수 있는데..차라리 프로모션 정보로 따로 보는 것이 맞을까?


```{javascript}

ga('ec:addProduct', { 
    'id': 'OA00698376/0000000011',  
    'name': '체력회복 물약',
    'brand': '히트', 
    'category': '게임/롤플레잉', 
    'price': '20000', 
    'variant':'T_BPAY_03_201606090588479'
});

```


### promoFieldObject

> 상품정보에 자동 또는 사용자의 onClick 이벤트로 선택돼서 보여지는 프로모션 정보를 아래와 같은 정보로 전달함

|Key    |Value Type |Required   |Description|Sample|
|-----|-----|-----|-----|-----|
|id |text   |Yes*   |선택된 프로모션의 ID |CID2016030100001|
|name   |text   |Yes*   |프로모션 이름  |런칭 기념 100% 캐시백|

> `??` `addpromo` 는  ` campaign_code` 등을 넣을 수 있을까? 검토가 더 필요함  


### actionFieldObject: checkout

#### 1. 할인 및 보조 결제 수단

```{javascript}

$('할인선택_버튼').click(function(){
    ga('ec:setAction','checkout', {
        /* 
        할인 및 보조 결제 수단은 1
        + 로 구분해서 옵션명을 전달
        
        'step': 1, 
        'option': '할인 및 결제수단:' + {{결제수단 숫자}},
        'dimension1': '할인명',
        'metric1': 할인금액
        */
        
        'step': 1, 
        'option': '할인 및 결제수단:' + "2",
        'dimension1': 'OK캐시백',
        'metric1': "5000",
        'dimension2': '문화상품권',
        'metric2': "5000"
    });
});
```

#### 2. 주 결제 방법 선택 `??` step을 나눌 필요가 있을지? 

```{javascript}

$('주결제선택_버튼').click(function(){
    ga('ec:setAction','checkout_option',
    {
        'step': 2,
        'option': '네이버페이'
    });
});
```

#### 3. 결제 완료 (영수증) 

```{javascript}

ga('ec:setAction', 'purchase', {
    'id': 'TSTORE00420160301000001',
    'affiliation': '(주)넥슨',
    'revenue': '20000',
    // 검토 대상
    'coupon': 'CID2016030100001'
});
```

### actionFieldObject: refund

adminPOC refund 를 Measurement Protocol (http post)로 전송

|Key    |Type   |Required   |Description|sample|
|-----|-----|-----|-----|-----|
|pr<productIndex>id |String    |Yes*   | Product SKU<br/><br/>{aid}/{product_id}|`pr1id=OA00698376%20000000011`| 
|pr<productIndex>nm| 한글 50자, 영문 100자 이내 |Yes*   |`{인앱상품명}` 을 url excaping|`pr1nm=체력회복 물약`|
|pr<productIndex>br |text   |Yes |모상품명|`pr1br=HIT`|
|pr<productIndex>ca |text   |Yes |모상품 카테고리 정보<br/><br/>`/`를 이용해서 아래와 같이 표시 <br /><br />`{카테고리}/{세부카테고리}`| `pr1ca=게임/롤플레잉`|
|pr<productIndex>pr   |currency   |Yes |상품가격|`pr1pr=2000`|
|pr<productIndex>qt  |integer|Yes|수량 |`pr1qt=1`|
|pr<productIndex>va |text|No|개발사 TID|`pr1va=T_BPAY_03_201606090588479`|
|pa|text|Yes |액션 = 환불|`pa=refund`|
|ti|text|Yes |TxID|`ti=TSTORE00420160301000001`|

`??` 여러 개의 상품을 동시에 취소할 경우, <productIndex> 값을 올려서 처리한다. 

```{http}
POST /collect HTTP/1.1
User-Agent: {user_agent_string}
Host: www.google-analytics.com

// payload_data
v=1&t=transaction&tid=UA-XXXXXXX-5&cid=e6b96b7f-cecb-44ed-a738-f5ac10569854&uid=US20160720000000000&pr1id=OA00698376%2F0000000011&pr1nm=%EC%B2%B4%EB%A0%A5%ED%9A%8C%EB%B3%B5%20%EB%AC%BC%EC%95%BD&pr1br=HIT&pr1ca=%EA%B2%8C%EC%9E%84%2F%EB%A1%A4%ED%94%8C%EB%A0%88%EC%9E%89&pr1pr=2000&pr1va=T_BPAY_03_201606090588479&pr1qt=1&pa=refund&ti=TSTORE00420160301000001
```


```{javascript}

// 해석을 위해서 참고용으로 제공함

ga('ec:addProduct', { 
    'id': 'OA00698376/0000000011',  
    'name': '체력회복 물약',
    'brand': '히트', 
    'category': '게임/롤플레잉', 
    'price': '20000', 
    'variant':'T_BPAY_03_201606090588479'
});

ga('ec:setAction', 'refund', {
  'id': 'TSTORE00420160301000001',       // TxID partial refund.
});
