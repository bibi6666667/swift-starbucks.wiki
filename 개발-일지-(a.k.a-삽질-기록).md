2주간의 개발 일지입니다.

---

## 1주차

### 220509(월)
- 프로젝트 초기 셋팅(브랜치 생성, 저장소 포크, 클론)
- 수업 열심히 듣기
- wiki에 개발계획 작성
- Issues, Projects, Milestones 가볍게 설정
- 탭 화면 만들기 (TabBarController)
- 삽질 : 깃 클론 잘못함.. 작업내용 복사해두고 저장소 날린 후 다시 생성😅
- 만들 화면들 그려보기 (excalidraw) - Home, Order, OrderDetail
- ❓ API를 보니 반찬 앱과 달리 실제 API라 상당히 복잡한데, 필요 없는 프로퍼티들까지 Codable모델에 바인딩?해야 하는가? 다른 방법이 있을듯 (분명히)

### 220510(화)
- ❓ API를 보니 반찬 앱과 달리 실제 API라 상당히 복잡한데, 필요 없는 프로퍼티들까지 Codable모델에 바인딩?해야 하는가? 다른 방법이 있을듯 (분명히)
  - 일단 `quicktype`라는 사이트를 활용해 구조체를 만들어 진행하고, 다음에 기회가 될 때 질문해 봐야겠다.
  - 에보니한테 질문해 봤더니 필요 없는 키는 무시하고 구조체를 만들어도 된다고 한다 :D..!!
- 탭 바 컨트롤러에 HomeVC 추가
- HomeVC에 HomeHeaderButton 추가
- 🪲 HomeVC에 HomeScrollView, HomeContentView 추가 -> 삽질 중.. 왜 스크롤이 안 되는가
  - ❗️ (로사의 도움🌹) HomeContentView에 들어가는 요소가 UILabel이었는데, UILabel의 Constraint 중 BottomAnchor가 없어서, UILabel을 담고 있는 HomeContentView의 크기도 잡히지 않았던 상황. 그래서 스크롤이 안 됐음 -> UILabel의 BottomAnchor 주니까 해결ㅠㅠ
  - 소거법 디버깅 : 확실히 잘 되는 걸 확인하며 차례차례 정확히 안 되는 부분이 어디인지 확인한다.

### 220511(수)
- 수업 열심히 듣기
- 기존 프로젝트에서 좋았고 반복 사용되던 코드들을 extension으로 가져와 적용
  - 블로그에 템플릿? 으로 올려놓음. 나중에 또 써야지
- HomeVC : contentView - HomeYourRecommandView 만들기
  - 컬렉션뷰로 만들어서 HomeVC에 넣긴 했는데 잘못 넣은 것 같다..ㅜ

### 220512(목)
- ❓홈 뷰 안에 필요한 작은 뷰들을 따로 만들어 넣는 것처럼, 홈VC안에도 작은 뷰들을 위한 컨트롤러를 만들어 넣으려 했는데 잘 안 된다.
  - 홈VC 안에 자식 뷰 컨트롤러로(`addChild()`) 작은 뷰들의 컨트롤러를 넣었는데, 넣은 후 자식 뷰컨들을 코드만으로 부르는 게 안 된다. 구글링 키워드도 잘 모르겠다.
  - 홈VC에 넣을 자식VC가 UICollectionViewController였는데, 자식VC내에서 뷰 초기화를 다 해주는데도 불구하고 홈VC에서 `self.view.addSubview(yourRecommandVC.view)`를 하니 컬렉션뷰 초기화 에러가 발생한다.
  - ❗️ (강운의 도움) 그냥 내가 yourRecommandVC에 `self.yourRecommandView.delegate = self`를 등록하지 않아서 그런 거였다..🤯 
  - 일단은 홈VC에서 필요한 기능을 만들고, 주변에 질문해 방법을 찾은 다음 분리해 봐야겠다.
  - 나중에 홈VC에 두 개의 컬렉션뷰를 추가해야 하는데, 이 때 한 뷰컨으로 관리하기는 힘들고 델리게이트도 중복되니 방법을 얼른 찾아야겠다ㅠ
- HomeYourRecommandView의 구현을 끝내고 헤더를 만들 차례였는데,
  - 나는 당연히(?) 가로로 스크롤되는 컬렉션 뷰에 가로 헤더를 넣을 수 있는 줄 알았다ㅠ
  - 그런데 구글링도 열심히 해보고 width,height도 바꿔봐도 잘 안 돼서, 그냥 헤더 뷰를 컬렉션뷰의 헤더(`UICollectionReusableView`) 가 아닌 UIView로 컬렉션뷰 위에 붙이기로 했다.

### 220513(금)
- 🪲잘 스크롤되던 yourRecommandView가 스크롤이 안 되길래 디버깅을 했는데, HomeVC에서 `self.view.addSubview(yourRecommandView)`를 해줘야 하는데 `contentView.addSubview(yourRecommandView)`를 하고 있었다.. 이 부분을 고치니 해결
- HomeView - 메인 이벤트 화면 넣기
- ❗️Gangwoon께 VC안에 VC를 넣는 방법을 여쭤보고, 중첩된 뷰를 관리하는 다른 방법도 알게 되었다.
  - (1) 목요일에 하려던 것처럼 .addChild()를 활용해 childVC로 작은 뷰의 컨트롤러들을 관리하기
  - (2) 상위 뷰컨에서는 하위 뷰와 하위 뷰를 관리하는 모델만 갖고, 그 모델에 뷰에 필요한 델리게이트를 확장하기
- HomeView의 나머지 요소들을 마저 만들고(yourRecommandView 재활용),
- (1)의 방식으로 리팩토링해야겠다. - 완료!

## 2주차

### 220516(월)
- 네트워크 작업 준비! 통신을 위한 클래스들을 가져오고, 필요한 모델을 설계해야겠다. 일단 홈 먼저!
- HomeData 모델을 만들고, http통신으로 가져오는 데 성공했다.

### 220517(화)
- http로 가져온 이미지URL으로 이미지를 다운로드 받는 작업 시작
- 지난 프로젝트 때 제대로 이해하지 못했던, 캐시를 사용해 비동기로 이미지를 다운로드 받는 과정을 공부했다
- 홈화면의 메인 이벤트 이미지를 받아 보여주는 데까지 성공
  - 홈뷰컨에서 viewDidLoad를 할 때 홈데이터를 가져오도록 networkManager에게 시킨다
  - networkManager는 API에 get요청을 통해 홈데이터를 HomeData로 가져와 넣은 다음, Notification을 홈뷰컨으로 보낸다
  - Notification을 받은 홈뷰컨은 imageCacheManager를 통해 주어진 이미지URL로 이미지를 다운받고 이미지뷰에 표시한다

### 220518(수)
- networkManager로부터 데이터 전달 시 Notification 대신 클로저를 사용하도록 변경 시도
- 네트워크 통신 및 이미지 캐싱 관련 작업을 나중에 다시 활용할 수 있도록 블로그에 정리
- 홈 화면 - yourRecommand 정보를 API로부터 받아서 보여주기 구현

### 220519(목)
- 홈 화면 - yourRecommand API 통신 코드 리팩토링
- 홈 화면 - thisTimeRecommand 정보를 API에서 받아 표시
- 홈 화면 - events 정보를 API에서 받아 표시
- 홈 화면 뷰 작업은 거의 마무리된 것 같다!
  - ❓분명히 앱 내에 API로부터 다운로드받은 이미지가 있는데 간헐적으로 표시가 될때도 있고 안 될때도 있다.. 왜그럴까??
- 주문(order)화면까지 도전해보기!
  - 반찬앱 만들때의 MainCollectionView 를 적절히 재활용하면 될 것 같다.

### 220520(금)
- 주문 화면 - 주문 리스트 뷰 만들기
  - ❓ constraint 문제... OrderListVC의 View Constraint 지정하는 부분에서, 왜 `orderListVC.view.bottomAnchor.constraint(equalTo: contentView.bottomAnchor)`는 안되고 `orderListVC.view.heightAnchor.constraint(equalToConstant: 800)`는 되는지???? 아마 서브뷰 크기 지정 때문인 것 같은데 bottomAnchor는 안되고 heightAnchor는 되는 이유가 있나..
  - 일단 보이게 하는것까지 진행했다!