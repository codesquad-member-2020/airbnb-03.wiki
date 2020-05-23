# 👨🏻‍💻 Airbnb - iOS Ground Rule

[🗒 요구사항 기술서](https://docs.google.com/spreadsheets/d/16KADEgGEA3QFg9AMztSqdLGoR4wPMbWns9SoLhhbfHg/edit#gid=0)

<br>

## 🤖 컨벤션

- ViewController는 코드로 구현한다.
- View는 XIB로 구현하여 관리한다.
- 클래스 하나에 파일 하나를 갖도록 한다.
- 파일 생성시 자동으로 추가되는 주석들은 모두 제거한다.
- 상속을 하지 않을 class는 final class로 선언한다.
- class의 첫줄은 개행으로 유지한다. extension, struct는 개행없이 코드를 작성한다.
- 함수의 파라미터가 2개가 넘어가면 파라미터마다 개행을 준다.

  ```swift
  stayListCollectionView.constraints(topAnchor: filterViewLayout.bottomAnchor,
                                     leadingAnchor: view.leadingAnchor,
                                     bottomAnchor: view..bottomAnchor,
                                     trailingAnchor: view.trailingAnchor,
                                     padding: .init(top: 12,
                                                    left: 0,
                                                    bottom: 0,
                                                    right: 0))
  ```


### 📂 폴더 구조

- 기능단위로 폴더를 나눈다.
  - Views/Models/ViewControllers
- XIB를 사용한 뷰는 xib 파일과 swift 파일을 하나의 폴더에 넣는다.

### ✅ PR 리뷰

- dev-ios로 PR을 요청시에는 서로에게 review 요청한다.
- dev로 PR을 요청할 때 JK에게 review 요청한다.

### 📑 이슈 및 PR 관리
- 너무 크지 않게 이슈를 생성한다. (충돌 방지)
- PR도 GitHub Repository 프로젝트에 추가한다.

### ⏱ 마일 스톤
- 기본적으로 ViewController 단위로 마일스톤을 정한다.

### 💥 소스 충돌 방지
아래와 같은 요소들은 수정 하기 전 상의한다.
- 프로젝트 설정, info.plist, Assets
- storyboard, XIB 수정