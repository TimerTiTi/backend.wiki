## 목차
1. [새줄 문자 LF vs CRLF](https://github.com/TimerTiTi/backend/wiki/Java-Code-Convention-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0#1-%EC%83%88%EC%A4%84-%EB%AC%B8%EC%9E%90-lf-vs-crfl)
    - [버전 관리와 새줄 문자 통일의 필요성](https://github.com/TimerTiTi/backend/wiki/Java-Code-Convention-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0#%EB%B2%84%EC%A0%84-%EA%B4%80%EB%A6%AC%EC%99%80-%EC%83%88%EC%A4%84-%EB%AC%B8%EC%9E%90-%ED%86%B5%EC%9D%BC%EC%9D%98-%ED%95%84%EC%9A%94%EC%84%B1)
    - [.gitattribute 파일 설정](https://github.com/TimerTiTi/backend/wiki/Java-Code-Convention-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0#gitattribute-%ED%8C%8C%EC%9D%BC-%EC%84%A4%EC%A0%95)
2. [.editorconfig 파일 설정](https://github.com/TimerTiTi/backend/wiki/Java-Code-Convention-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0#2-editorconfig-%ED%8C%8C%EC%9D%BC-%EC%84%A4%EC%A0%95)
3. [IntelliJ Checkstyle 적용](https://github.com/TimerTiTi/backend/wiki/Java-Code-Convention-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0#3-intellij-checkstyle-%EC%A0%81%EC%9A%A9)
    - [규칙 파일 추가](https://github.com/TimerTiTi/backend/wiki/Java-Code-Convention-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0#3-intellij-checkstyle-%EC%A0%81%EC%9A%A9)
    - [플러그인 설치](https://github.com/TimerTiTi/backend/wiki/Java-Code-Convention-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0#3-intellij-checkstyle-%EC%A0%81%EC%9A%A9)
    - [CheckStyle Scan](https://github.com/TimerTiTi/backend/wiki/Java-Code-Convention-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0#3-intellij-checkstyle-%EC%A0%81%EC%9A%A9)
    - [빌드 테스트](https://github.com/TimerTiTi/backend/wiki/Java-Code-Convention-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0#3-intellij-checkstyle-%EC%A0%81%EC%9A%A9)
4. [IntelliJ Formatter 적용](https://github.com/TimerTiTi/backend/wiki/Java-Code-Convention-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0#3-intellij-checkstyle-%EC%A0%81%EC%9A%A9)


## 1. 새줄 문자 LF vs CRFL
> Unix 형식의 새줄 문자(newline)인 LF(Line Feed, 0x0A)을 사용한다. <br>
Windows 형식인 CRLF가 섞이지 않도록 편집기와 GIT 설정 등을 확인한다. [MDN Docs: CR LF](https://developer.mozilla.org/en-US/docs/Glossary/CRLF)

**CR(Carriage Return)**: 커서를 현재 줄에서 가장 왼쪽으로 보냄<Br>
**LF(Line Feed)**: 줄 바꿈

- Windows: **CRLF**
- Unix-like: **LF**

### 버전 관리와 새줄 문자 통일의 필요성
> [Git: Formatting and Whitespace](https://git-scm.com/book/ko/v2/Git%EB%A7%9E%EC%B6%A4-Git-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0#_formatting_and_whitespace)

OS에 따라 새줄 문자가 바뀌는 경우, 수정 내역이 없는 파일에 대해 수정된 것으로 인식될 가능성이 존재한다.<br>
따라서 협업간 이러한 문제가 발생하는 것을 방지하기 위한 설정이 필요하다.

- IntelliJ에서 프로젝트를 생성하면, 새줄 문자는 **LF**로 표기된다. <br>
![image](https://user-images.githubusercontent.com/68049320/227765434-1464e0fe-9cb9-438b-87e5-1e8ababbeaac.png)
- 원격 저장소에서 프로젝트를 clone하면, 새줄 문자는 **CRLF**로 표기된다. <br>
![image](https://user-images.githubusercontent.com/68049320/227765456-634881c4-45ec-4bcc-9051-406421aab97c.png)

### .gitattribute 파일 설정
**.gitattribute**
```
*.java text eol=lf
*.md text eol=lf
*.gitattribute text eol=lf
```
위 파일을 프로젝트 최상단에 추가한다.

## 2. .editorconfig 파일 설정 (현재 미적용)
> [EditorConfig](https://editorconfig.org/)

editorconfig는 여러 개발자가 하나의 프로젝트에서 작업할 때, 동일한 코드 스타일을 유지할 수 있게 도와준다.<br>
IntelliJ는 별도 플러그인 설치가 필요없고, Eclipse는 플러그인 설치가 필요하다. <br><br>
**.editorconfig**
```
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true

[*.java]
indent_size = 4
tab_width = 4

[*.{yml,yaml}]
indent_size = 2

```
이 파일을 프로젝트 최상단에 추가한다.

## 3. IntelliJ Checkstyle 적용 (현재 미적용)
Checkstyle은 코드 컨벤션을 검사하는 도구이다.<br>
Maven 혹은 Gradle 등의 빌드 도구를 활용하여 컨벤션을 위배한 파일이 존재하면 빌드를 실패하게 만들 수 있다.<br>
IDE를 사용해서 간편하게 XML 파일을 주입하는 방식으로 사용할 수도 있다.<br>

### build.gradle 설정 추가
```gradle
plugins {
    id 'org.ec4j.editorconfig' version '0.0.3'
    id 'checkstyle'
    id 'java'
}

editorconfig {
    excludes = ['build']
}

checkstyle {
    maxWarnings = 0 // 코드 컨벤션 어길 시, 빌드 실패
    configFile = file("${rootDir}/titi-checkstyle-rules.xml")
    configProperties = ["suppressionFile" : "${rootDir}/titi-checkstyle-suppressions.xml"]
    toolVersion = "9.2"
}

check.dependsOn editorconfigCheck

compileJava.options.encoding = 'UTF-8'
compileTestJava.options.encoding = 'UTF-8'
```

### 규칙 파일 추가
Notion에서 규칙 파일 두 개를 내려받아 프로젝트 최상단에 추가한다.<br>
![image](https://user-images.githubusercontent.com/68049320/227766221-ee2bfce2-55e4-4d2f-b7e2-9d03c75803e8.png)

### 플러그인 설치
IntelliJ에서 CheckStyle-IDEA 플러그인을 설치한다.<br>
![image](https://user-images.githubusercontent.com/68049320/227766319-0ce54c8c-8537-4113-880a-3e40bbf45076.png)

Settings > Tools > Checkstyle 에서 아래와 같이 설정한다.<br>
![image](https://user-images.githubusercontent.com/68049320/227766434-3c696161-239e-4c81-ab98-f657257cded1.png)

Configuration File에 titi-checkstyle-rules.xml 파일을 추가한다.<br>
![image](https://user-images.githubusercontent.com/68049320/227766503-7ffb46af-7a7c-4f2b-bd7e-5f73dbd6129b.png)

다음 창에서 Property Value에 titi-checkstyle-suppressions.xml 을 추가한다.<br>
![image](https://user-images.githubusercontent.com/68049320/227767021-1349e481-a698-44c6-a226-1c60c21d6d0f.png)

마지막으로 추가한 Configuration File을 Active한다.<br>
![image](https://user-images.githubusercontent.com/68049320/227767061-c62514ac-36fe-4f1f-aace-d88e38dd8363.png)

### CheckStyle Scan
하단 CheckStyle탭에서 단일 파일/모듈/프로젝트 범위로 스캔을 할 수 있다.<br>
탭 상단 Rules에서 생성한 규칙을 선택하고 스캔하면 아래와 같이 규칙에 위반한 내용을 상세하게 보여준다.<br>
![image](https://user-images.githubusercontent.com/68049320/227767247-e601f223-3908-4bee-9548-8d6ba62cc17d.png)

### 빌드 테스트
인덴트 규칙을 어기고 `./gradlew build` 명령을 실행한 결과, 성공적으로 빌드에 실패한 것을 확인할 수 있다.<br>
![image](https://user-images.githubusercontent.com/68049320/227767859-fa11a2e3-41d4-4814-8ce4-3b68ffe70911.png)

또한 `.editorconfig` 파일 규칙에 어긋난 경우는 `./gradlew editorconfigFormat` 명령을 실행하면 자동으로 컨벤션에 맞게 수정해준다.<br>
![image](https://user-images.githubusercontent.com/68049320/227767968-4b4006ce-6f64-46c9-bd7b-bb7031580fc1.png)


## 4. IntelliJ Formatter 적용
Settings > Editor > Code Style > Java 에서 Scheme를 `titi-formatter.xml` 파일로 설정한다.<br>
![image](https://user-images.githubusercontent.com/68049320/227768353-333f854b-519d-428d-8e70-fbea88d2a0cd.png)
이후 `Ctrl + Alt + L` 단축키를 누르면 자동 정렬 시 위의 formatter에 맞게 정렬된다.