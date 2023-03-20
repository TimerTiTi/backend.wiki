### install JDK 17 
1. [Oracle JDK 17](https://www.oracle.com/java/technologies/downloads/#java17) 설치하기
2. 환경 변수 설정하기 <br>
   ![image](https://user-images.githubusercontent.com/68049320/226220821-46606bd0-4843-4a58-80a4-f000c6d93309.png)
   > 내 PC 속성 > 시스템 정보 > 고급 시스템 설정 > 환경 변수

   ![image](https://user-images.githubusercontent.com/68049320/226221140-3b91340b-44bc-42dd-9e8a-e14f708531a5.png)
   - JAVA_HOME에 JDK 17 경로 추가하기


### Set up IntelliJ
1. Project SDK JDK 17로 변경하기 <br>
    ![image](https://user-images.githubusercontent.com/68049320/226221387-63506feb-95c1-403f-8c47-bde6bc2202bd.png)
    > Project Structure > Project Settings > Project > Project SDK

    ![image](https://user-images.githubusercontent.com/68049320/226221886-2991f87a-bba3-4c6d-ba62-801ba8b70f51.png)
    > Project Structure > Project Settings > Modules > Language level

2. Gradle sourceCompatibility 버전 17로 변경하기 <br>
    ![image](https://user-images.githubusercontent.com/68049320/226221588-c46f37d1-5d36-4a77-909f-a418c82828ea.png)
3. Gradle JVM JDK 17로 변경하기 <br>
    ![image](https://user-images.githubusercontent.com/68049320/226221696-ea070717-dbcf-4cca-b4a0-2d7590ca6f60.png)
    > Preferences/Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JVM


### Reference
- https://jojoldu.tistory.com/698