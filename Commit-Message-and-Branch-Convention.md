

## Commit message Convention

    type: subject
    body
    footer

1) Commit Type

|Type|의미  |
|--|--|
|feat  |새로운 기능  |
|fix  |버그 수정  |
|refactor  |리팩토링  |
|style  |스타일   |
|docs  |문서   |
|test  |테스트   |
|chore  |기타 변경사항   |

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

  
