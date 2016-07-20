ONE스토어 클라이언트의 중요한 이벤트 (GA-전자상거래 기준)에 대해서 Reference에 맞게 통계를 수집함

> GA와는 완전히 별개로 데이터를 수집하는 것이며, raw 데이터를 남기는 것이 중요한 이벤트를 선별한다.

# setUserId

`public void setUserId (String id)`

|name|예시|설명|
|-----|-----|-----|
|ID|US20160720000012121|사용자 식별자(userKey)|

## UserProperty

`public void setUserProperty (String name, String value)`


|name|설명|예시|
|-----|-----|-----|
|SIGN_UP_METHOD |`facebook`|소셜 로그인 계정|
|DEVICE_KEY|b9b4f9ed-606a-4286-bf93-9a3501f4f9f7|기기식별자(UUID)|


# logEvent

`public void logEvent (String name, Bundle params)`


|parameters|Type|max|details|
|-----|-----|-----|-----|
|name|String|32|이벤트 이름|
|params|String|24|이벤트 파라미터|


## 회원 

`public static final String APP_OPEN`

앱 오픈 이벤트

`public static final String LOGIN`

로그인 이벤트

## impressionFieldObject

### 추천 카드 

`public static final String PRESENT_OFFER`

추천 카드의 분석용으로 사용하는 name으로 ECOMMERCE_PURCHASE 와 함께 사용사 자동으로 funnel이 생성돼서 보여진다고 한다.

**params**

|parameters|Type|details|Sample|
|-----|-----|-----|-----|
|ITEM_ID |String|AID|`OA00699045`|
|ITEM_NAME |String|상품명|검과마법 for Kakao|
|ITEM_CATEGORY |String||모상품 카테고리 정보<br/><br/>`/`를 이용해서 아래와 같이 표시 <br /><br />`{카테고리}/{세부카테고리}`| `게임/롤플레잉`|
|QUANTITY |long|쇼핑의 경우 갯수를 사용함`??`|2|
|PRICE |double|상품 가격|2000|
|CURRENCY |String|KRW|

### 검색

`public static final String SEARCH`

**params**

|parameters|Type|details|
|-----|-----|-----|
|[SEARCH_TERM](https://developers.google.com/android/reference/com/google/firebase/analytics/FirebaseAnalytics.Param.html#SEARCH_TERM) |String|검색어|


`public static final String VIEW_ITEM_LIST`

**params**

|parameters|Type|details|Sample|
|-----|-----|-----|-----|
|ITEM_CATEGORY |String|모상품 카테고리 정보<br/><br/>`/`를 이용해서 아래와 같이 표시 <br /><br />`{카테고리}/{세부카테고리}`| `게임/롤플레잉`|
| - | - | - | - |
|ITEM_ID |String|AID|`OA00699045`|
|ITEM_NAME |String|상품명|검과마법 for Kakao|
|LIST|String|상품정보가 노출되는 화면*<br /><br />아래 상세 구분 참고|`Search Results`|
|ITEM_BRAND |String|판매사명|Longtu Korea Inc.|
|ITEM_VARIANT|String|쇼핑 등에서 A/B 테스트용으로 사용`??` |`black color`|
|POSITION|long|몇번째 아이템인지를 위부터 [1~#] |`1`|
|PRICE |double|상품 가격|2000|



<!-- `public static final String SELECT_CONTENT`

**params**

|parameters|Type|details|Sample|
|-----|-----|-----|-----|
|ITEM_ID |String|AID|`OA00699045`|
|ITEM_NAME |String|상품명|검과마법 for Kakao|
|ITEM_CATEGORY |String|모상품 카테고리 정보<br/><br/>`/`를 이용해서 아래와 같이 표시 <br /><br />`{카테고리}/{세부카테고리}`| `게임/롤플레잉`|
 -->
~~|CONTENT_TYPE|String|상품명||~~

## productFieldObject


`public static final String VIEW_ITEM`


**params**

|parameters|Type|details|Sample|
|-----|-----|-----|-----|
|ITEM_ID |String|AID|`OA00699045`|
|ITEM_NAME |상품명|검과마법 for Kakao|
|ITEM_CATEGORY |String|모상품 카테고리 정보<br/><br/>`/`를 이용해서 아래와 같이 표시 <br /><br />`{카테고리}/{세부카테고리}`| `게임/롤플레잉`|
|PRICE |double| 가격| 2000 |
|CURRENCY |String| 통화|KRW|
|QUANTITY |long|쇼핑의 경우 갯수를 사용함`??`|2|
| - | - | - |커스텀|
|ITEM_BRAND |String|판매사명|Longtu Korea Inc.|
|ITEM_VARIANT|String|쇼핑 등에서 A/B 테스트용으로 사용`??` |`black color`|
|COUPON|String|상품 단위로 제공되는 프로모션ID|`promo_121212`|

**List Type reference** 

> [GA reference 참고](https://github.com/ONE-store/analytics/wiki/Reference#list_type_reference)
> 
 

## actionFieldObject

### Download & purchase

`public static final String ECOMMERCE_PURCHASE`

- 다운로드 완료
- 인앱결제 완료 

**params**

|parameters|Type|details|Sample|
|-----|-----|-----|-----|
|TRANSACTION_ID|String|TxID|`TSTORE00420160301000001`|
|COUPON|String|상품 단위로 제공되는 프로모션ID|`promo_121212`|
|ITEM_ID |String|AID|`OA00699045`|
|ITEM_NAME |상품명|검과마법 for Kakao|
|ITEM_CATEGORY |String|모상품 카테고리 정보<br/><br/>`/`를 이용해서 아래와 같이 표시 <br /><br />`{카테고리}/{세부카테고리}`| `게임/롤플레잉`|
|PRICE |double| 가격| 2000 |
|CURRENCY |String| 통화|KRW|
|QUANTITY |long|쇼핑의 경우 갯수를 사용함`??`|2|
|ITEM_BRAND |String|판매사명|Longtu Korea Inc.|
|ITEM_VARIANT|String|쇼핑 등에서 A/B 테스트용으로 사용`??` |`black color`|






