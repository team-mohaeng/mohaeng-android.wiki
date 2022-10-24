## Journey Coding Convention
:heavy_check_mark: [Kotlin Style Guide](https://developer.android.com/kotlin/style-guide)  

## Package Convention
base -> base class
di -> module
model -> data layer
util -> 애매한 singleton들..?
ui -> view, viewmodel

## Source File 
모든 소스 파일은 UTF-8로 인코딩되어야 합니다. 

## Naming

1.  변수명은 비전공자가 알아볼 수 있을 정도로 약어를 사용하지 않는다. 
2.  상수는 UPPER_SNAKE_CASE를 사용한다. 
3.  패키지 이름은 한단어 & 소문자로 사용한다. 
4. 레이아웃은 What_Where.XML 을 사용한다. 
5. xml 뷰들의 id명은 클래스 이름 약어로 시작한다. ex) tv_title

2) Subject

 - 제목은 명령어로 작성한다. 
 - 마침표를 붙이지 않는다. 
 - 한글 및 영어 모두 사용 가능하다.

3) Body (선택)

 - 부연 설명이나 커밋의 이유를 작성한다.

4) Footer (선택)

 - 주로 이슈번호를 남긴다.

ex) Issue: #00, Resolves: #00, See Also: #00, etc

## Commit Message Convention 사용 이유 

개발자 간 협업 시에 잘 작성된  _Commit Message_  는 굉장히 유익하다.

_Commit Log_  의  **가독성을 높여주고, 협업과 리뷰 프로세스에 도움을 주며, 유지보수를 조금 더 용이하게**  만들어 준다.

좋은  _Commit Message_  에 정답은 없고, 기준 또한 모두가 다르지만 약속을 정해서 작성하는 것은 좋은 효과를 가져올 것이라 생각이 된다.


## Git Branch Message Convention

-   master : 제품으로 출시될 수 있는 브랜치
-   develop: 다음 출시 버전을 개발하는 브랜치
-   feature: 기능을 개발하는 브랜치

쟈니 안드로이드에서는 develop 브랜치를 Default로 하고 앱잼 기간에는 feature/기능 브랜치를 사용한다. 

<html>
<body>
<!--StartFragment-->

<table style="border-collapse: collapse; width: 100%; height: 719px;" border="1" data-ke-style="style3">

  | <tbody>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">아이콘</td>
  | <td style="width: 18.5658%; height: 19px;">코드</td>
  | <td style="width: 35.7366%; height: 19px;">설명</td>
  | <td style="width: 38.8759%; height: 19px;">원문</td>
  | </tr>
  | <tr style="height: 25px;">
  | <td style="width: 6.82168%; height: 25px;"><span style="color: #333333;">🎨</span></td>
  | <td style="width: 18.5658%; height: 25px;">:art:</td>
  | <td style="width: 35.7366%; height: 25px;">코드의 구조/형태 개선</td>
  | <td style="width: 38.8759%; height: 25px;"><span style="color: #333333;">Improve structure / format of the code.</span></td>
  | </tr>
  | <tr style="height: 25px;">
  | <td style="width: 6.82168%; height: 25px;"><span style="color: #333333;">⚡️</span></td>
  | <td style="width: 18.5658%; height: 25px;">:zap:</td>
  | <td style="width: 35.7366%; height: 25px;">성능 개선</td>
  | <td style="width: 38.8759%; height: 25px;"><span style="color: #333333;">Improve performance.</span></td>
  | </tr>
  | <tr style="height: 25px;">
  | <td style="width: 6.82168%; height: 25px;"><span style="color: #333333;">🔥</span></td>
  | <td style="width: 18.5658%; height: 25px;">:fire:</td>
  | <td style="width: 35.7366%; height: 25px;">코드/파일 삭제</td>
  | <td style="width: 38.8759%; height: 25px;">Remove code or files.</td>
  | </tr>
  | <tr style="height: 25px;">
  | <td style="width: 6.82168%; height: 25px;"><span style="color: #333333;">🐛</span></td>
  | <td style="width: 18.5658%; height: 25px;">:bug:</td>
  | <td style="width: 35.7366%; height: 25px;"><b>버그 수정</b></td>
  | <td style="width: 38.8759%; height: 25px;">Fix a bug.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">🚑</td>
  | <td style="width: 18.5658%; height: 19px;">:ambulance:</td>
  | <td style="width: 35.7366%; height: 19px;">긴급 수정</td>
  | <td style="width: 38.8759%; height: 19px;">Critical&nbsp;hotfix.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">✨</td>
  | <td style="width: 18.5658%; height: 19px;">:sparkles:</td>
  | <td style="width: 35.7366%; height: 19px;"><b>새 기능</b></td>
  | <td style="width: 38.8759%; height: 19px;">Introduce&nbsp;new&nbsp;features.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">📝</td>
  | <td style="width: 18.5658%; height: 19px;">:memo:</td>
  | <td style="width: 35.7366%; height: 19px;">문서 추가/수정</td>
  | <td style="width: 38.8759%; height: 19px;">Add&nbsp;or&nbsp;update&nbsp;documentation.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">💄</td>
  | <td style="width: 18.5658%; height: 19px;">:lipstick:</td>
  | <td style="width: 35.7366%; height: 19px;">UI/스타일 파일 추가/수정</td>
  | <td style="width: 38.8759%; height: 19px;">Add&nbsp;or&nbsp;update&nbsp;the&nbsp;UI&nbsp;and&nbsp;style&nbsp;files.</td>
  | </tr>
  | <tr style="height: 25px;">
  | <td style="width: 6.82168%; height: 25px;">🎉</td>
  | <td style="width: 18.5658%; height: 25px;">:tada:</td>
  | <td style="width: 35.7366%; height: 25px;">프로젝트 시작</td>
  | <td style="width: 38.8759%; height: 25px;">Begin&nbsp;a&nbsp;project.</td>
  | </tr>
  | <tr style="height: 25px;">
  | <td style="width: 6.82168%; height: 25px;">✅</td>
  | <td style="width: 18.5658%; height: 25px;">:white_check_mark:</td>
  | <td style="width: 35.7366%; height: 25px;"><b>테스트 추가/수정</b></td>
  | <td style="width: 38.8759%; height: 25px;">Add&nbsp;or&nbsp;update&nbsp;tests.</td>
  | </tr>
  | <tr style="height: 25px;">
  | <td style="width: 6.82168%; height: 25px;">🔒</td>
  | <td style="width: 18.5658%; height: 25px;">:lock:</td>
  | <td style="width: 35.7366%; height: 25px;">보안 이슈 수정</td>
  | <td style="width: 38.8759%; height: 25px;">Fix&nbsp;security&nbsp;issues.</td>
  | </tr>
  | <tr style="height: 25px;">
  | <td style="width: 6.82168%; height: 25px;">🔖</td>
  | <td style="width: 18.5658%; height: 25px;">:bookmark:</td>
  | <td style="width: 35.7366%; height: 25px;"><b>릴리즈/버전 태그</b></td>
  | <td style="width: 38.8759%; height: 25px;">Release&nbsp;/&nbsp;Version&nbsp;tags.</td>
  | </tr>
  | <tr style="height: 25px;">
  | <td style="width: 6.82168%; height: 25px;">💚</td>
  | <td style="width: 18.5658%; height: 25px;">:green_heart:</td>
  | <td style="width: 35.7366%; height: 25px;">CI 빌드 수정</td>
  | <td style="width: 38.8759%; height: 25px;">Fix&nbsp;CI&nbsp;Build.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">📌</td>
  | <td style="width: 18.5658%; height: 19px;">:pushpin:</td>
  | <td style="width: 35.7366%; height: 19px;">특정 버전 의존성 고정</td>
  | <td style="width: 38.8759%; height: 19px;">Pin&nbsp;dependencies&nbsp;to&nbsp;specific&nbsp;versions.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">👷</td>
  | <td style="width: 18.5658%; height: 19px;">:construction_worker:</td>
  | <td style="width: 35.7366%; height: 19px;">CI 빌드 시스템 추가/수정</td>
  | <td style="width: 38.8759%; height: 19px;">Add&nbsp;or&nbsp;update&nbsp;CI&nbsp;build&nbsp;system.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">📈</td>
  | <td style="width: 18.5658%; height: 19px;">:chart_with_upwards_trend:</td>
  | <td style="width: 35.7366%; height: 19px;">분석, 추적 코드 추가/수정</td>
  | <td style="width: 38.8759%; height: 19px;">Add&nbsp;or&nbsp;update&nbsp;analytics&nbsp;or&nbsp;track&nbsp;code.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">♻️</td>
  | <td style="width: 18.5658%; height: 19px;">:recycle:</td>
  | <td style="width: 35.7366%; height: 19px;">코드 리팩토링</td>
  | <td style="width: 38.8759%; height: 19px;">Refactor&nbsp;code.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">➕</td>
  | <td style="width: 18.5658%; height: 19px;">:heavy_plus_sign:</td>
  | <td style="width: 35.7366%; height: 19px;">의존성 추가</td>
  | <td style="width: 38.8759%; height: 19px;">Add&nbsp;a&nbsp;dependency.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">➖</td>
  | <td style="width: 18.5658%; height: 19px;">:heavy_minus_sign:</td>
  | <td style="width: 35.7366%; height: 19px;">의존성 제거</td>
  | <td style="width: 38.8759%; height: 19px;">Remove&nbsp;a&nbsp;dependency.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">🔧</td>
  | <td style="width: 18.5658%; height: 19px;">:wrench:</td>
  | <td style="width: 35.7366%; height: 19px;">구성 파일 추가/삭제</td>
  | <td style="width: 38.8759%; height: 19px;">Add&nbsp;or&nbsp;update&nbsp;configuration&nbsp;files.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">🔨</td>
  | <td style="width: 18.5658%; height: 19px;">:hammer:</td>
  | <td style="width: 35.7366%; height: 19px;">개발 스크립트 추가/수정</td>
  | <td style="width: 38.8759%; height: 19px;">Add&nbsp;or&nbsp;update&nbsp;development&nbsp;scripts.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">🌐</td>
  | <td style="width: 18.5658%; height: 19px;">:globe_with_meridians:</td>
  | <td style="width: 35.7366%; height: 19px;">국제화/현지화</td>
  | <td style="width: 38.8759%; height: 19px;">Internationalization&nbsp;and&nbsp;localization.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">💩</td>
  | <td style="width: 18.5658%; height: 19px;">:poop:</td>
  | <td style="width: 35.7366%; height: 19px;"><b>똥싼 코드</b></td>
  | <td style="width: 38.8759%; height: 19px;">Write&nbsp;bad&nbsp;code&nbsp;that&nbsp;needs&nbsp;to&nbsp;be&nbsp;improved.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">⏪</td>
  | <td style="width: 18.5658%; height: 19px;">:rewind:</td>
  | <td style="width: 35.7366%; height: 19px;">변경 내용 되돌리기</td>
  | <td style="width: 38.8759%; height: 19px;">Revert&nbsp;changes.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">🔀</td>
  | <td style="width: 18.5658%; height: 19px;">:twisted_rightwards_arrows:</td>
  | <td style="width: 35.7366%; height: 19px;">브랜치 합병</td>
  | <td style="width: 38.8759%; height: 19px;">Merge&nbsp;branches.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">📦</td>
  | <td style="width: 18.5658%; height: 19px;">:package:</td>
  | <td style="width: 35.7366%; height: 19px;">컴파일된 파일 추가/수정</td>
  | <td style="width: 38.8759%; height: 19px;">Add&nbsp;or&nbsp;update&nbsp;compiled&nbsp;files&nbsp;or&nbsp;packages.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">👽</td>
  | <td style="width: 18.5658%; height: 19px;">:alien:</td>
  | <td style="width: 35.7366%; height: 19px;">외부 API 변화로 인한 수정</td>
  | <td style="width: 38.8759%; height: 19px;">Update&nbsp;code&nbsp;due&nbsp;to&nbsp;external&nbsp;API&nbsp;changes.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">🚚</td>
  | <td style="width: 18.5658%; height: 19px;">:truck:</td>
  | <td style="width: 35.7366%; height: 19px;">리소스 이동, 이름 변경</td>
  | <td style="width: 38.8759%; height: 19px;">Move&nbsp;or&nbsp;rename&nbsp;resources&nbsp;(e.g.:&nbsp;files&nbsp;paths&nbsp;routes).</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">📄</td>
  | <td style="width: 18.5658%; height: 19px;">:page_facing_up:</td>
  | <td style="width: 35.7366%; height: 19px;">라이센스 추가/수정</td>
  | <td style="width: 38.8759%; height: 19px;">Add&nbsp;or&nbsp;update&nbsp;license.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">💡</td>
  | <td style="width: 18.5658%; height: 19px;">:bulb:</td>
  | <td style="width: 35.7366%; height: 19px;">주석 추가/수정</td>
  | <td style="width: 38.8759%; height: 19px;">Add&nbsp;or&nbsp;update&nbsp;comments&nbsp;in&nbsp;source&nbsp;code.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">🍻</td>
  | <td style="width: 18.5658%; height: 19px;">:beers:</td>
  | <td style="width: 35.7366%; height: 19px;">술 취해서 쓴 코드</td>
  | <td style="width: 38.8759%; height: 19px;">Write&nbsp;code&nbsp;drunkenly.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">🗃</td>
  | <td style="width: 18.5658%; height: 19px;">:card_file_box:</td>
  | <td style="width: 35.7366%; height: 19px;"><b>데이버베이스 관련 수정</b></td>
  | <td style="width: 38.8759%; height: 19px;">Perform&nbsp;database&nbsp;related&nbsp;changes.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">🔊</td>
  | <td style="width: 18.5658%; height: 19px;">:loud_sound:</td>
  | <td style="width: 35.7366%; height: 19px;">로그 추가/수정</td>
  | <td style="width: 38.8759%; height: 19px;">Add&nbsp;or&nbsp;update&nbsp;logs.</td>
  | </tr>
  | <tr style="height: 19px;">
  | <td style="width: 6.82168%; height: 19px;">🙈</td>
  | <td style="width: 18.5658%; height: 19px;">:see_no_evil:</td>
  | <td style="width: 35.7366%; height: 19px;">.gitignore 추가/수정</td>
  | <td style="width: 38.8759%; height: 19px;">Add&nbsp;or&nbsp;update&nbsp;a&nbsp;.gitignore&nbsp;file.</td>
  | </tr>
  | </tbody>
  | </table>

<!--EndFragment-->
</body>
</html>
