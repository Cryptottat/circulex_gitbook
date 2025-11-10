# GitBook 커스텀 CSS 적용 가이드

## ⚠️ 중요: GitBook 클라우드에서 CSS 적용 방법

GitBook 클라우드 버전에서는 `book.json`의 CSS 설정이 **자동으로 적용되지 않을 수 있습니다**. 
다음 방법 중 하나를 사용하세요:

---

## 방법 1: GitBook 웹 인터페이스에서 직접 추가 (가장 확실한 방법)

1. **GitBook 웹사이트** (app.gitbook.com)에 로그인
2. 해당 **Space(문서)**로 이동
3. 왼쪽 사이드바에서 **⚙️ Settings** (설정) 클릭
4. **Customization** (커스터마이징) 메뉴 선택
5. **CSS** 섹션으로 스크롤
6. `.gitbook/styles/website.css` 또는 `styles/website.css` 파일의 **전체 내용**을 복사
7. CSS 입력란에 **붙여넣기**
8. **Save** (저장) 클릭
9. 페이지를 새로고침 (Ctrl+F5 또는 Cmd+Shift+R)

---

## 방법 2: GitHub 동기화 후 확인

1. GitHub 저장소에 푸시된 내용이 GitBook에 자동 동기화되는지 확인
2. GitBook에서 **Settings > Integrations > GitHub** 확인
3. 동기화가 완료되면 `.gitbook/styles/website.css` 파일이 자동으로 인식될 수 있음
4. 그래도 안 되면 **방법 1** 사용

---

## 방법 3: 브라우저 캐시 삭제

CSS를 적용한 후에도 변경사항이 보이지 않으면:
- **하드 리프레시**: `Ctrl + F5` (Windows) 또는 `Cmd + Shift + R` (Mac)
- 또는 브라우저 캐시 완전 삭제

---

## CSS 파일 위치

CSS 파일은 다음 경로에 있습니다:
- `.gitbook/styles/website.css` - GitBook 표준 경로 (권장)
- `styles/website.css` - 대체 경로

두 파일의 내용은 동일하므로 어느 것을 사용해도 됩니다.

---

## 확인 방법

CSS가 제대로 적용되었는지 확인:
- 사이드바가 어두운 그라디언트 배경인지 확인
- H1 제목이 인디고→보라→핑크 그라디언트인지 확인
- 링크가 인디고 색상인지 확인

