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
1. Git bash를 실행하고 git pull 혹은 git fetch + merge를 사용해 원격저장소와 로컬 저장소 사이의 동기화를 시켜준다.<br>
<br>
[[images/capture2.png]]
<br>
2. 새로운 이슈를 처리하거나, 수정하고 싶은 부분이 있다면 git checkout -b 'branch 이름' 를 사용하여 브런치를 생성 후 checkout 한다. <br> 
3. vi 편집기를 사용해 파일을 수정한다. <br>
4. 수정된 브런치는 Visual Studio에서 test를 거친다.
[[images/capture4_1.png]] <br><br>
<p align ='center'> [컴퓨터에 존재하는 Git 저장소] </p>
 git pull이나 git fetch를 완료했다 하더라도, 내 컴퓨터에 존재하는 로컬 저장소가 어떤 브런치의 위킹 디렉토리인지 확인할 방법이 없다. 따라서 방금 본인이 만든 브런치나, 다른 팀원이 Github에 올린 브런치를 테스트하기 위해서 Visual Studio를 활용했다. Viusal Studio에서도 Git을 지원하기 때문에 별도의 작업없이 테스트 할 수 있었다. <br> 먼저 Visual Studio에서 [팀] - [연결]을 누르면 내 컴퓨터에 존재하는 Git 저장소들을 볼 수 있다. 
5. 수정된 부분에 대해 git commit -a를 사용하여 커밋 메시지를 남긴다.<br>

6. git push origin 'branch 이름'을 사용하여 Github에 해당 브런치를 올린다.<br>

7. 팀원들에게 SNS로 Github에 올린 브런치에 대해 테스트를 요청한다.<br>

8. 팀원들이 문제가 없다고 확인 메시지가 들어오면, 개인의 로컬 저장소에서 master 브런치로 merge를 실행한다.<br> 

9. 수정한 git push origin master를 사용해 Github에 동기화 시킨다. <br> 
<br>


***
