<p><strong>git flow</strong> vs github flow</p>
<ul>
<li>git flow 결정(main과 dev를 구분하기 위해)
<ul>
<li>git flow를 사용하지만 feature 브랜치 세분화</li>
</ul>
</li>
<li>github flow는 main만 두고 바로 머지하는 구조라서 우리와 안맞음 → 실 서비스 운영에 더 적합</li>
</ul>
<h2>Feature 브랜치 세분화</h2>

<details>
<summary> <h3>브랜치명 정하기</h3></summary>
<p><s>ex) Config/jeongseok/#24</s></p>
<p><s>ex) Feat-jeongseok-24</s></p>
<p><s>ex) Feat/#24</s></p>
<p><strong>ex) Feat/FE/#24</strong></p>
<p><s>ex) Feat/KCH/#24</s></p>
<p>feature: origin / upstream</p>
<p>개인 포크 레포에 저장(upstream)</p>
<p>어짜피 개인 레포에만 해당 브랜치 존재 → dev에 PR 요청</p>
<p>현재까지의 과제 방식</p>
<p>장점 : 로그가 좀 깔끔해짐 → 실수해도 PR 안하면 크게 문제없음</p>
<p><strong>메인 레포에 저장(origin)</strong></p>
<p>메인 레포에서 피처 브랜치 만들어서 dev에 PR 요청(삭제ox)</p>
<p>장점: 실제로 브랜치가 보여서 누가 뭐하고 있는지 보임</p>
<p>git checkout -b bfm-100_login_layout <strong>–track</strong> upstream/feature-user</p>
<p>ex) <s>Config/jeongseok/install-axios</s> : 작업에 따라 브랜치명이 길어지므로 제외</p>
<p>ex) <s>Feat/install-axios</s> : 작업에 따라 브랜치명이 길어지므로 제외</p>
</details>
<h2>Git Flow의 기본 브랜치 명</h2>
<ul>
<li>master : 제품으로 출시될 수 있는 브랜치</li>
<li>dev : 다음 출시 버전을 개발하는 브랜치</li>
<li>feature : 기능을 개발하는 브랜치</li>
<li><s>release : 이번 출시 버전을 준비하는 브랜치</s> → 현재 단계에서 필요 없다고 생각함.
<ul>
<li>웹은 CI/CD 구축되면 자동 배포되는 구조라서 release 개념이 사라짐</li>
</ul>
</li>
<li>hotfix : 출시 버전에서 발생한 버그를 수정 하는 브랜치</li>
<li>config : 라이브러리 설치 등의 세팅 값을 위한 브랜치</li>
</ul>
<p><strong>⇒ {접두사}/{분야}/{#issue}</strong> (ex. <strong>Feature/FE/#24)</strong></p>
<h2>Feature 브랜치 세분화</h2>
<h3>접두사</h3>

브랜치 접두사 | 의미
-- | --
Feature | 기능추가(테스트코드 포함), CSS 등 사용자 UI 디자인 변경
Fix | 버그 수정
Refactor | 기능 변경 없이 코드수정된 경우
Test | 테스트 코드만 추가하거나 수정할 때
Config | 환경설정 및 라이브러리 설정(패키지 매니저 수정)
Chore | 파일 혹은 폴더명 수정하거나 옮기는 경우 그 외 기타 수정(코드 포맷팅), 오타 정정
Docs | 문서 작성 및 수정(README 수정)


<h3>분야</h3>
<p>BE or FE</p>

<h4>원본 링크</h4>  

[Branch Rule - Notion](https://www.notion.so/Branch-Rule-20791f6474c5462fad59c0a1b35faa84?pvs=4)  

<h5>Last Updated: 2023.12.12. 14:14</h5>