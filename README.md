# hyogeunpark.github.io

앱 개인정보처리방침 등 공개 정책 문서를 호스팅하는 GitHub Pages 사이트.

## 구조

```
├── _config.yml
├── index.md                  # 앱 목록
└── <앱이름>/
    └── privacy/
        └── index.md          # → https://hyogeunpark.github.io/<앱이름>/privacy/
```

## 앱 추가하기

1. `<앱이름>/privacy/index.md` 생성 (front matter에 `layout: page`, `title` 지정)
2. `index.md`의 앱 목록에 링크 추가
3. 커밋 & 푸시 — 1~2분 내 자동 반영

## 현재 게시 중인 문서

| 앱 | 문서 | URL |
|---|---|---|
| Basket | 개인정보처리방침 | https://hyogeunpark.github.io/basket/privacy/ |

## 주의

- 개인정보처리방침을 수정하면 **Play Console 데이터 안전 양식도 실제 앱 동작과 일치하는지 함께 확인**할 것
- 이 repo가 각 정책 문서의 단일 원본. 앱 repo 안에 사본을 두지 말 것 (수정 시 어긋남)
