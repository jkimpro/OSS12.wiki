### ## Git 활용 법

## Contents
* <a href = "#1"> git에서 Commit 방법 </a>
* <a href = "#2"> Branch 이용</a>
* <a href = "#3"> Release 태그 넣기</a>
***
## Git에서 Commit 하기 <br>
<p align ='center'>
<a name = "1"> </a>
<br>
<strong> Commit을 하기 위한 순서 </strong></p>
우리 팀은 Commit 한 파일을 원격 저장소에 올릴 때 다음과 같은 순서로 Git을 이용하였다.  <br><br>
 
<strong>1. Git bash를 실행하고 git pull 혹은 git fetch + merge를 사용해 원격 저장소와 로컬 저장소 사이의 동기화를 시켜준다.</strong><br>
<p align ='center'> [[images/capture2.png]]<br>[git fetch를 실행한 모습] </p> 
<br>
<strong>2. 새로운 이슈를 처리하거나, 프로젝트에 개선하고 싶은 부분이 있다면 먼저 git checkout -b 'branch 이름' 를 사용하여 브런치를 생성 후 checkout 한다.</strong> <br>
<p align ='center'> [[images/capture3.png]]<br>[git checkout -b 'branch 이름'을 실행한 모습] </p> 
<br>
<strong>3. vi 편집기를 사용해 파일을 수정한다.</strong> <br><br>
4. <strong> 수정된 파일이 있는 브런치는 Visual Studio에서 test를 거친다.</strong>  <br> <br>
    Git에서는 내 컴퓨터에 존재하는 로컬 저장소가 어떤 브런치의 위킹 디렉토리인지 확인할 방법이 없다. 따라서 자기가 만든 브런치나, 다른 팀원이 Github에 올린 브런치를 테스트하기 위해서 Git 상에서 브런치를 테스트할 방법이 필요했다. Git bash에서도 GCC 컴파일러를 사용하여 컴파일이 가능하지만, 테스트만은 간편한게 Visual Studio를 활용했다. Viusal Studio에서도 Git을 지원하기 때문에 별도의 작업없이 테스트 할 수 있었다. [[images/capture4_1.PNG]]
<p align ='center'> [컴퓨터에 존재하는 Git 저장소] </p> 
먼저 Visual Studio에서 [팀] - [연결]을 누르면 내 컴퓨터에 존재하는 Git 저장소들을 볼 수 있다. 빨간색 네모 박스에 있는 저장소가 현재 프로젝트의 로컬 저장소이다.  [[images/capture4_2.png]]
<p align ='center'> [프로젝트 로컬 저장소의 내용] </p> 
프로젝트 로컬 저장소를 더블 클릭하면 위와 같이 나온다. 여기서 분기란 branch를 뜻하는데 분기를 더블 클릭하면 다음과 같은 화면이 나온다. [[images/capture4_3.png]]
<p align ='center'> [프로젝트의 브런치 종류] </p> 
현재 프로젝트의 존재하는 브런치의 이름들이 보여진다. 테스트 하고 싶은 이름의 브런치를 더블 클릭하거나 오른쪽 마우스를 누르면 checkout을 할 수 있다. 브런치가 checkout 된 상태에서 빌드를 하면, checkout 된 브런치만 테스트가 가능하고 오류가 발생하면 오류목록에 해당하는 오류를 볼 수 있다. 

<strong>5. 테스트가 완료되면 추가하거나 개선한 기능에 대해 git commit -a를 사용하여 커밋 메시지를 남긴다.</strong><br>
[[images/capture5.png]]
<p align ='center'> [git commit -a 실행한 모습] </p> 
<strong>6. git push origin 'branch 이름'을 사용하여 Github에 해당 브런치를 올린다.</strong><br>
[[images/capture6.png]]
<p align ='center'> [git push origin 'branch 이름' 실행] </p> 
<strong>7. 팀원들에게 SNS로 Github에 올린 브런치에 대해 테스트를 요청한다.</strong><br>

<strong>8. 팀원들이 문제가 없다고 확인 메시지가 들어오면, 개인의 로컬 저장소에서 master 브런치로 merge를 실행한다.</strong><br> 
[[images/capture7.png]]
<p align ='center'> [master로 checkout후 merge 실행] </p> 
<strong>9. git push를 하기전에 마지막으로 한번더 git fetch를 실행한다. </strong><br> 
<br>

<strong>10. git push origin master를 사용해 Github에 동기화 시킨다.</strong><br> 
[[images/capture8.png]]
<p align ='center'> [git push origin master 실행] </p> 
<br>


***
