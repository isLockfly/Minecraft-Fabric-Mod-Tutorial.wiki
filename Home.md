## 개요
Fabric 모딩의 튜토리얼들을 정리한 문서.

### 전제 조건
Fabric 모딩을 하려면 다음과 같은 조건이 갖춰져 있어야 한다:

1. 중급 이상의(람다, 제네릭, 다형성등) Java 프로그래밍 실력.
2. Fabirc API, 실행 환경등 기본적인 개발 환경.

## 목차
Fabirc 모딩 개발을 위한 목차

* Home
* Items(아이템)

## 모드 폴더 만들기
 모드 폴더을 만들려면 https://fabricmc.net/develop/template/ 에 들어가 자신이 원하는 템플릿의 모드 파일을 제작한다.
이름, 패키지 이름, 버전을 설정할 수 있다. 또한 Advantced Options에서 2번째 체크박스를 활성화 하고 나머지는 모두 비활성화한다.
그 다음 Download Template 버튼을 눌러 다운로드를 하면 된다.

 다운로드 한 폴더을 자신이 원하는 파일 위치에 옮긴 후에, (선택사항: 하위 문서의 `.github`폴더를 지운다, `LINCENSE`파일을 지운다)
다음으로 해당 폴더의 압축을 풀어준다. 그리고 해당 폴더의 주소를 복사해 intellij프로그램에서 폴더 경로를 가져와 폴더를 불러온다.

폴더를 불러오면 해당 사진과 같이 JAVA_HOME을 Project SDK로 변경해준다.

![Fabric_mod_tutorial#1](https://github.com/isLockfly/Minecraft-Fabric-Mod-Tutorial/assets/129037234/c68d6e70-caad-4487-a084-14fc050e9f1f)

Tree Appearance의 Compact Middle Packages의 체크박스를 비활성화 해준다.

![Fabric_mod_tutorial#2](https://github.com/isLockfly/Minecraft-Fabric-Mod-Tutorial/assets/129037234/580c1284-55c8-49f3-8b41-0debd504d8a6)
