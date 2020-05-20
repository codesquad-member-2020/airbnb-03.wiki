## Branch 관리 컨벤션

- `master`: Code Freeze 때 릴리즈되는 브랜치
- `dev`: 각 클래스 별 기능 완료 시 PR보내는 브랜치, default 브랜치로 설정
- `dev-be`,`dev-ios`
- `feat/{class}/{contents}`: 기능 단위로 브랜치 클래스 분류해서 설정
    - Ex. feat/be/make-skeleton-code
    - 기능 단위 브랜치는 `dev` 로 머지 후에 삭제한다.
- `master`, `dev` 는 배포를 위해서 동작하는 상태의 산출물이 있어야합니다.

## 배포
- develop 브랜치에 deploy 브랜치를 만들어서 배포를 진행한다.