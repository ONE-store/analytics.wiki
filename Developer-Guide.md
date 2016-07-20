[toc]

# Overview
## 개편 내용

>* 필요없는 페이지뷰 코드를 삭제함. 
* 페이지뷰/스크린뷰는 자동으로 GA에서 자동으로 생성된 것을 활용함
* 꼭 이벤트만 `ga`와 `firebase` 로 취합함
* 전체 Flow는 향상된 전자상거래 를 중심으로 취합함.


```{javascript}
// Sample legacy code
clickRake('FUNC' {
	'page_id':'/detail/game', // 어떤 카테고리?
	'action_id':'top_click.purchasebtn', // 어떤 버튼 클릭?
	'product_id':'0000699045'// 어떤 상품?
	},
	'goShopClient(\'0000699045\')' // 실제 동작?
);

```


## GA/FA 연동 원칙


![enter image description here](https://lh3.googleusercontent.com/-q8vwCjje0i8/V45JUeWAbsI/AAAAAAAAe6E/yVJlio9jrcg24po419xleqP1TZx06_-bACKgB/s0/001.png "001.png")


> 참고: [Hits, Sessions & Users: Understanding Digital Analytics Data](http://cutroni.com/blog/2014/02/05/understanding-digital-analytics-data/)

**GA 기본 개념**

![GA](http://cutroni.com/blog/wp-content/uploads/2014-02-04_12-01-23.png) 

GA에 보내는 digital analytics data의 기본 구성은 일반적으로 users, sessions and hits 라는 계층구조(hierarchy)를 갖추고 있습니다. 데이터가 웹, 모바일 앱 또는 키오스크 등 어디서 수집되어서도 이 구조는 그대로 유지됩니다.

**ONE스토어의 GA 활용**

ONE스토어의 경우 웹/샵클/웹뷰 등 동일한 상품을 전시하는 다양한 frontend 를 가지고 있으므로 각 POC에서 동일한 규칙으로 `HIT`를 GA로 보내는 것으로 모든 웹/앱은 동일한 view에서 데이터를 모아서 볼 수 있습니다. 

![enter image description here](http://cutroni.com/blog/wp-content/uploads/2014-02-04_10-28-41.png)

> [HIT builder](https://ga-dev-tools.appspot.com/hit-builder/)

# HIT 구성 가이드

- Pageviews/Screenviews
- Events
- Transactions
- Social interaction hit

## Pageviews/Screenviews

### 웹/웹뷰

|param|M/O|example|details|
|--|--|--|--|
|tid|M|UA-XXXXXXX-5<br /><br />UA코드를 모웹 것을 쓸 예정 |
|cid|M|b9b4f9ed-606a-4286-bf93-9a3501f4f9f7|기기식별자(UUID)|
|userId|O|US20160720000012121|사용자 식별자(userKey)|


```javascript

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

ga('send', 'pageview');

```


### 앱 (샵 클라이언트)

자바스크립트도 마친가지지만 GA라이브러리는 데이터를 긁어다가 GA의 'Measurement Protocol' wrapping 해서 보내주는 역할을 한다. ONE스토어의 경우는 웹사이트 view를 중심으로 데이터를 분석할 것 이므로 `App->analytics.js` 로 보낼 수 있는 데이터 규격을 추가한다. 

**Basic parameter** 

|param|M/O|example|details|
|-----|-----|-----|-----|
|tid|M|UA-XXXXXXX-5<br /><br />UA코드를 모웹 것을 쓸 예정 |
|cid|M|b9b4f9ed-606a-4286-bf93-9a3501f4f9f7|기기식별자(UUID)|
|userID|O|US201607200000000|사용자 식별자|


**Additional Parameter**

`??` 검토 대상..

|param|M/O|example|details|
|-----|-----|-----|-----|
|ds|M|ONEstore|고정|
|dp|M|/mobilepoc/apps/appsDetail.omp?scYn=`activity명`&prodId=0000701805 |{동일한 역할을 하는 web화면의 주소}?scYn={activity명}&{기타param}={값}|
|dt|M|상세페이지: 검과마법 for kakao|{activityLabel}: {상품명}|
|ua|M|ONEstore/5.0.4 (Linux; Android 6.0.1; Nexus 6P Build/IMM76B) OSS/5.10 carrier/SKT|ONEstore/{OSC버전} (Linux; {Android Version}; {device Info})<br />OSS/{OSS version} carrier/{통신사}|

#### 웹/모바일 화면 단위 통합

|Activity 명| 라벨| 웹 주소(dp)|웹 title(dt)|
|-----|-----|-----|-----|
||||



## Events

> - 중요 이벤트는 기본적으로 firebase 로 low data를 수집한다. 
	- 중요 이벤트란, 다운로드/구매/환불 등 [Transaction](#Transactions)에 해당 하는 이벤트를 의미한다.
- 일반 이벤트는 웹에서 처리한다.  (`ga('send', 'event')` )

### firebase 사용자 ID

`public void setUserId (String id)`

|param|max|M/O|example|details|
|-----|-----|-----|-----|-----|
|id|36|O|US201607200000|사용자 ID|

### firebase Event

앱당 최대 500 타입, 각 이벤트당 최대 25개의 파라미터를 생성해서 보낼 수 있음


## Transactions 
향상된 전자 상거래 기준으로 `HIT`를 수집, 발행

### impressionFieldObject

- 상품의 랭킹, 검색결과, 추천 카드 등에서 노출되는 상품 정보

|Key	|Value Type	|Required	|Description|Sample|
|------|-----|-----|-----|-----|
|id	|text	|Yes*	|AID |`OA00699045`|
|name	|text	|Yes*	|상품명|검과마법 for Kakao|
|list	|text	|No	|상품정보가 노출되는 화면*<br /><br />아래 상세 구분 참고|`Search Results`|
|brand	|text	|No	|판매사명|Longtu Korea Inc.|
|category	|text	|No	|모상품 카테고리 정보<br/><br/>`/`를 이용해서 아래와 같이 표시 <br /><br />`{카테고리}/{세부카테고리}`| `게임/롤플레잉`|
|variant	|text	|No	|쇼핑 등에서 A/B 테스트용으로 사용`??` |`black color`|
|position	|integer	|No	|몇번째 아이템인지를 위부터 [1~#] |`1`|
|price	|currency	|No	|유료인 경우, 상품 가격|2000|

- - - 

**List Type reference** 

|List type|Description|
|-----|-----|
|search_results|검색결과|
|featured_card_{card id} |노출 카드|
|fearured_card_detail_{card id}|노출 카드 상세|
|`??` event...이벤트는 어떻게 처리를?|이벤트?|
|topselling_free|무료베스트|
|topselling_paid|유료베스트|
|topgrossing|최고매출|
|topselling_new|신규인기|
|`??`기타 등등|등등|



### productFieldObject

- 제품 상세 페이지에서 수집되는 hit

|Key	|Value Type	|Required	|Description|Sample|
|------|-----|-----|-----|-----|
|id	|text	|Yes*	|AID |`OA00699045`|
|name	|text	|Yes*	|상품명|검과마법 for Kakao|
|brand	|text	|No	|판매사명|Longtu Korea Inc.|
|category	|text	|No	|모상품 카테고리 정보<br/><br/>`/`를 이용해서 아래와 같이 표시 <br /><br />`{카테고리}/{세부카테고리}`| `게임/롤플레잉`|
|variant	|text	|No	|상세 페이지의 A/B 테스트용으로 사용|`banner 표시 or not`|
|price	|currency	|No	|유료인 경우, 상품 가격|2000|
|quantity	|integer	|No	|쇼핑의 경우 갯수를 사용함`??`|2|
|coupon	|text	|No	|상품 단위로 제공되는 프로모션ID |`promo_121212`|

> `??` 인앱의 경우, brand와 name을 다르게 씀.. 어떻게 통일을?
> |Key	|Type	|Required	|Description|sample|
|--|--|--|--|--|
|id	|숫자 10글자	|Yes*	| Product SKU<br/><br/>`{aid}/{product_id}` |OA00698376/0000000011| 
|name|	한글 50자, 영문 100자 이내	|Yes*	|`{인앱상품명}` <br/> <br/>**개발자가 전달한 인앱이름이 없으면 개발자센터에 등록된 것을 활용함**|체력회복 물약|
|brand	|text	|No	|모상품명|히트|



~~position	|integer	No	The product's position in a list or collection (e.g. 2).~~


### promoFieldObject

> - 상품 상세 또는 결제창에서 제공하는 프로모션ID를 바탕으로 자동으로 프로모션 효과를 분석해줌

|Key	|Value Type	|Required	|Description|Sample|
|------|-----|-----|-----|-----|
|id	|text	|Yes*	|promotion ID |PROMO_1234|
|name	|text	|Yes*	|promotion 명|Summer Sale|
|creative	|text	|No	|`??`|summer_banner2|
|position	|text	|No	|`??`creative 의 위치|banner_slot_1|

### actionFieldObject

ONE스토어에서 사용하는 Product and Promotion Action 종류

|Action	|Description|Location|
|-----|-----|-----|
|click	|상품 정보 클릭 |리스트 목록|
|detail	|더보기 클릭 |상세 페이지<br />`??`카드의 더보기는?|
|checkout	|결제 상세|인앱결제|
|checkout_option	|인앱결제|
|purchase	|제품 다운로드/구매버튼 클릭|상세 페이지|
|refund	|환불 버튼 클릭|어드민|
|promo_click|프로모션 배너 클릭|상세 페이지|

>~~|add	|쇼핑카트에 넣는 것|~~
>
~~|remove	|쇼핑카트에서 제거|~~

**params**

|Key	|Value Type	|Required	|Description|Sample|
|-----|-----|-----|-----|-----|
|id	|text	|Yes*	|상품ID 또는 TxID(결제, 환불의 경우)|`OA00699045`|
|affiliation	|text	|No	|판매사 정보(`EXPO_SELLER_NM`)|Longtu Korea Inc.|
|revenue	|currency	|No	|거래금액|2000|
|tax	|currency	|No	|세금|`??` 10%를 계산해줄까..?|
|coupon	|text	|No	|구매 당시 사용한 쿠폰번호|`coupon20160720`|
|list	|text	|No	|`?? 쓸 일이 있나?`The list that the associated products belong to. Optional.
|step	|integer	|No	|인앱결제에서 사용하는 step 옵션||
|option	|text	|No	|인앱결제에서 사용하는 추가 기능||


~~|shipping	|currency	|No	|The shipping cost associated with the transaction.|~~

# Reference

## HIT

|param|M/O|example|details|
|--|--|--|--|
|tid|M|UA-XXXXXXX-5<br /><br />UA코드를 모웹 것을 쓸 예정 |
|dataLayer|M|GTM-TKG35V|QA코드:GTM-PPCF48<br />상용코드:GTM-TKG35V|
|cid|O|b9b4f9ed-606a-4286-bf93-9a3501f4f9f7|기기식별자(deviceKey / UUID)|
|userID|O|US20160604000123456789|사용자 식별자(userKey)|

### 웹 sample code (anonymous)

- `</body>` 위에 아래 코드를 넣어주십시오.
- `Client_ID` 는 {CCS} 에서 `UUID` 를 받아서 넣어 주십시오 

```{javascript}
<!-- Google analytics -->
<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','https://www.google-analytics.com/analytics.js','ga');

// 로그인이 없는 데스크톱웹/모바일웹은 아래 코드를 추가
 ga('create', 'UA-XXXXXXX-5', 'auto');
 ga('send', 'pageview');
</script>
<!-- GA 끝 -->
```