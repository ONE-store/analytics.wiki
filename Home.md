# Overview


![enter image description here](https://lh3.googleusercontent.com/-q8vwCjje0i8/V45JUeWAbsI/AAAAAAAAe6E/yVJlio9jrcg24po419xleqP1TZx06_-bACKgB/s0/001.png "001.png")


## GA/FA 연동 원칙


> 참고: [Hits, Sessions & Users: Understanding Digital Analytics Data](http://cutroni.com/blog/2014/02/05/understanding-digital-analytics-data/)



**GA 기본 개념**
GA에 보내는 digital analytics data의 기본 구성은 일반적으로 users, sessions and hits 라는 계층구조(hierarchy)를 갖추고 있습니다. 데이터가 웹, 모바일 앱 또는 키오스크 등 어디서 수집되어서도 이 구조는 그대로 유지됩니다.

![GA](http://cutroni.com/blog/wp-content/uploads/2014-02-04_12-01-23.png) 


**ONE스토어의 GA 활용**
ONE스토어의 경우 웹/샵클/웹뷰 등 동일한 상품을 전시하는 다양한 frontend 를 가지고 있으므로 각 POC에서 동일한 규칙으로 `HIT`를 GA로 보내는 것으로 모든 웹/앱은 동일한 view에서 데이터를 모아서 볼 수 있습니다. 

**요약**
>* 필요없는 통계 코드는 모두 삭제하고 GA로 자동 생성하자 
* 전자상거래 HIT 등 필요한 것만 추가로 GA로 보내자 (MP)
* 꼭 이벤트는 `firebase` 로도 수집해서 raw 데이터를 남기자

![enter image description here](https://lh3.googleusercontent.com/-BO2_Pfq8oy0/V5hAVfAtOOI/AAAAAAAAe_A/q-ZpystGhSoqxPXkze09Civec2ajAFISwCKgB/s0/mobileWebSample.png "mobileWebSample.png")


## 스토리보드 

![enter image description here](https://lh3.googleusercontent.com/SU3ZkIkHS4rfIR3goQLur7tbQzPnUz5ACIqEUCcWDhIbVuB0tymNPgzxuoNns_pEw1qkQn60=s480 "001.png")

```{javascript}
// 클릭 이벤트
$('객채').click(function(){

    // impression 추가
    ga('ec:addImpression', { 
        'id': 'OA00699043',  
        'name': '크라이',
        'brand': '(주)아이덴티티 모바일', 
        'category': '게임/롤플레잉', 
        'price': '0', 
        'list': 'CRD0000551(강력 추천 Hot 게임)',
        'position': 1        
    });
    
    ga('ec:addImpression', { 
        'id': 'OA00699044',  
        'name': '헬리오스',
        'brand': 'uqsoft', 
        'category': '게임/롤플레잉', 
        'price': '0', 
        'list': 'CRD0000551(강력 추천 Hot 게임)',
        'position': 2        
    });

    ga('ec:addImpression', { 
        'id': 'OA00699045',  
        'name': '검과마법 for Kakao',
        'brand': 'Longtu Korea Inc.', 
        'category': '게임/롤플레잉', 
        'price': '0', 
        'list': 'CRD0000551(강력 추천 Hot 게임)',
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
        'list': 'CRD0000551(강력 추천 Hot 게임)'
    });

};

```

![enter image description here](https://lh3.googleusercontent.com/y2thIx-wSr3an3k9umPaKJgGg8d33S3mhSjtGEnZFFKkrZCkL8V4uxEacI1IVmq_KPhwjeRR=s0 "002.png")

**모바일 웹**

```{javascript}
// 클릭 이벤트
$('다운로드 버튼').click(function(){
    // 상품정보 추가
    ga('ec:addProduct', { 
        'id': 'OA00699045',  
        'name': '검과마법 for Kakao',
        'brand': 'Longtu Korea Inc.', 
        'category': '게임/롤플레잉', 
        'price': '0', 
        'quantity':1
    });
    
    // 안드로이드 클라이언트 실행
    ga('ec:setAction', 'detail');

};

```

**안드로이드 앱**

```{java}

// firebase_상세 페이지
public static final String VIEW_ITEM



// firebase_무료앱 다운로드 완료
public static final String ECOMMERCE_PURCHASE

```

**안드로이드 (MP)**
```{http}

// 다운로드(purchase)완료 액션 전송
v=1&t=transaction&tid=UA-XXXXXXX-5&cid=e6b96b7f-cecb-44ed-a738-f5ac10569854&uid=US20160720000000000&pr1id=OA00699045&pr1nm=EA%B2%80%EA%B3%BC%EB%A7%88%EB%B2%95%20for%20Kakao&pr1br=Longtu%20Korea%20Inc.&pr1ca=%EA%B2%8C%EC%9E%84%2F%EB%A1%A4%ED%94%8C%EB%A0%88%EC%9E%89&pr1pr=0&pr1qt=1&pa=purchase&ti=TSTORE00420160301000001&ta=Longtu%20Korea%20Inc.&tr=0

```

// 자바스크립트로는 해석하면 아래와 같다.

```{javascript}
// 클릭 이벤트
$('다운로드 버튼').click(function(){
    // 상품정보 추가
    ga('ec:addProduct', { 
        'id': 'OA00699045',  
        'name': '검과마법 for Kakao',
        'brand': 'Longtu Korea Inc.', 
        'category': '게임/롤플레잉', 
        'price': '0', 
        'quantity':1
    });
    
    // 무료 다운로드 완료 
    ga('ec:setAction', 'purchase', {
        'id': 'TSTORE00420160301000001',
        'affiliation': 'Longtu Korea Inc.',
        'revenue': '0',
        // 검토 대상
        'coupon': 'CID2016030100001'
    });
    // 다운로드 > 게임 >  검과마법 for Kakao (OA00699045) 전송
    ga('send', 'event', download_type, item_category, item_label);

};

```

![enter image description here](https://lh3.googleusercontent.com/3hKiKtnFa-QwQ5-8ZUkI8y1uReUxWbWqCl9bYh-1dHlW0OLzdW8xAZEMlJIY9CsJw-jPv-bY=s0 "003.png")

```{javascript}
ga('ec:addProduct', { 
    'id': 'OA00699045/0000000011',  
    'name': '체력회복 물약',
    'brand': '검과마법 for Kakao', 
    'category': '게임/롤플레잉', 
    'price': '20000', 
    'variant':'T_BPAY_03_201606090588479'
});
```


> **3rd party 개발자 옵션**
> 아래 글을 참고한다. 


![enter image description here](https://lh3.googleusercontent.com/tdpOrHs3njVgmJJqVzardoVe7P2I5eJHqM_xJTZYMpRDOuI6hA8gBgiyqFb-KMl7qjDQObJh=s0 "004.png")

**결제 진행**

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

$('주결제선택_버튼').click(function(){
    ga('ec:setAction','checkout_option',
    {
        'step': 2,
        'option': '네이버페이'
    });
});

```

**결제 완료**

웹뷰

```{javascript}
ga('ec:addProduct', { 
    'id': 'OA00699045/0000000011',  
    'name': '체력회복 물약',
    'brand': '검과마법 for Kakao', 
    'category': '게임/롤플레잉', 
    'price': '20000', 
    'variant':'T_BPAY_03_201606090588479'
});

ga('ec:setAction', 'purchase', {
    'id': 'TSTORE00420160301000001',
    'affiliation': 'Longtu Korea Inc.',
    'revenue': '20000',
});
```

안드로이드 앱

```{java}
public static final String ECOMMERCE_PURCHASE

```
