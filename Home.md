# Overview


![enter image description here](https://lh3.googleusercontent.com/-q8vwCjje0i8/V45JUeWAbsI/AAAAAAAAe6E/yVJlio9jrcg24po419xleqP1TZx06_-bACKgB/s0/001.png "001.png")


## GA/FA 연동 원칙

**GA 기본 개념**
GA에 보내는 digital analytics data의 기본 구성은 일반적으로 users, sessions and hits 라는 계층구조(hierarchy)를 갖추고 있습니다. 데이터가 웹, 모바일 앱 또는 키오스크 등 어디서 수집되어서도 이 구조는 그대로 유지됩니다.

![GA](http://cutroni.com/blog/wp-content/uploads/2014-02-04_12-01-23.png) 


**ONE스토어의 GA 활용**
ONE스토어의 경우 웹/샵클/웹뷰 등 동일한 상품을 전시하는 다양한 frontend 를 가지고 있으므로 각 POC에서 동일한 규칙으로 `HIT`를 GA로 보내는 것으로 모든 웹/앱은 동일한 view에서 데이터를 모아서 볼 수 있습니다. 

![enter image description here](http://cutroni.com/blog/wp-content/uploads/2014-02-04_10-28-41.png)


## 요약

**기존 방식**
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

![enter image description here](https://lh3.googleusercontent.com/1ZP1lZEw2TSMcC2WnOhyvsZGvrWDBPPij_w8s6Irv9At59awJPXofwMNhH_bLVqAv_bJb2h-=s0 "002.png")


**개편**
>* 필요없는 페이지뷰 코드를 삭제함. 
* 페이지뷰/스크린뷰는 자동으로 GA에서 자동으로 생성된 것을 활용함
* 꼭 이벤트만 `ga`와 `firebase` 로 취합함
* 전체 Flow는 향상된 전자상거래 를 중심으로 취합함.


![enter image description here](https://lh3.googleusercontent.com/-NrJNIQs65mg/V482Anae25I/AAAAAAAAe6k/gjMB__Z_ilYIFsBzXCMdK9U9F-P8GNkUQCKgB/s0/004.png "004.png")

> 참고: [Hits, Sessions & Users: Understanding Digital Analytics Data](http://cutroni.com/blog/2014/02/05/understanding-digital-analytics-data/)

