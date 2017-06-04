## Contents
* <a href = "#1"> Issue 활용</a>
* <a href = "#2"> Project 활용</a>
* <a href = "#3"> Tag 활용</a>
* <a href = "#4"> Wiki + Git 활용</a>
* <a href = "#5"> 홈페이지 제작 및 활용</a>

***
## Issue 활용 <br>
<p align ='center'>
[[images/issue0.PNG]]
<a name = "1"> </a>
<br>
 [ISSUE MENU]</p>

&nbsp;&nbsp; 위의 이미지는 우리팀의 ISSUE 창을 활용한 부분이다. 프로젝트를 수행 도중 생긴 문제나 문제가 발생한 이후의 처리과정을 상세히 명시하기로 하였다. 각 ISSUE에는 Tag 를 붙여서 해당 ISSUE 가 어떤 것에 관련된 ISSUE 인지를 알수 있게 하였다. 예를들어 도움이 필요하거나 코딩 도중 문제가 발생 하였을 때에는 'bug' 'help wanted' 'question' 과 같은 태그를 사용하여 Collaborator 들이 확실히 인지할 수 있도록 하였다.

***
## Project 활용
<p align ='center'>
[[images/project1.PNG]]
<a name = "2"> </a>
<br>
 [PROJECT MENU]</p>

&nbsp;&nbsp; 위의 이미지는 우리팀이 Github의 PROJECT 기능을 활용한 부분이다. 프로젝트 수행을 할시에 어떤 부분이 어떻게 잘못되었는지 확인을 하여야 할때 아주 유용하게 사용되었다. 무엇보다도 PROJECT 가 전체적으로 어떻게 흘러가는지 조감할 수 있었다. 프로젝트 수행 초기에는 이 기능을 활용하지 못하여 충돌이 발생하거나, push 도중 오류가 발생하였을 때, 카카오톡과 같은 SNS 서비스를 이용하는 방법 밖에 없었다. 하지만 Project 기능을 활용하여 어떤 Issue 로 인해 충돌이 일어났는지, 누가 언제 Pull Request 를 하여 문제가 발생하였는지 알 수 있었다. 추가적으로 회의에 불참하였거나, 늦게 온 사람들은 Project 기능을 활용하여 현재 프로젝트 상황을 단시간에 파악할 수 있게 하였다.

***
## Tag 활용
<p align ='center'>
[[images/tag0.PNG]]
<a name = "3"> </a>
<br>
 [RELEASE MENU] </p>

&nbsp;&nbsp; 위의 이미지는 우리팀의 Release 부분을 캡쳐한 것이다. 이 부분은 프로젝트 수행 도중 commit 을 하고 tag 를 push 하였을 때, 하나씩 생성된다. 우리팀은 처음 tag 기능을 사용하였을 때, 회의를 거쳐 V2.0 (버전 2.0) 부터 매번 tag를 붙일 때마다 0.2 씩 증가하여 붙이기로 결정하였다. 최종 프로젝트 제출때에는 V3.0 을 만들수 있도록 하였다. tag 의 0.2 증가 기준은 다음과 같다.

<br>

<center>

코드라인 변경 | 코드라인 추가 | Commit 횟수 | 팀원동의 
:---: | :---: | :---: | :---: 
100줄 이상| 50줄 이상 | 3회 이상 | 2명 이상 

</center>

<br>

&nbsp;&nbsp; 위의 기준 외에도 이전 버젼과의 차이가 시각적으로 많이 나면서, 모든 팀원의 동의가 있을 시 Tag 0.2 를 증가하였다. <br>

***

## Wiki + Git 활용
<p align ='center'>
<a name = "4"> </a>
</p>

&nbsp;&nbsp; Github 의 Wiki 기능은 프로젝트 수행 중에 발생하는 모든 문서 작업들을 정리하는 공간으로 활용하였다. 대표적으로 매주 마다 한번씩 있는 회의에 대한 회의록을 정리한다거나, 초기에 작성하였던 프로젝트 계획서 등을 Wiki 에 업로드하였다. 처음에는 Wiki 사용법이 매우 미숙할 뿐더러 일반적으로 우리 팀이 문서 작업을 할 때 사용하는 Word 혹은 한글 파일과 같은 형식으로 Wiki 를 사용할 수 있는 것이라 생각하였다. 하지만 기대한것에 비해 Wiki 는 Word 나 한글만큼 편리한 interface 를 보유하고 있지 않았다. <br>
&nbsp;&nbsp; 프로젝트 진행 초반이 지날 무렵쯤 Github 의 전반적인 기능들을 살펴본 결과, Github 의 대부분 문서 작업들은 Markdown 이라는 언어를 기반으로 문서 작업이 이루어진다는 것을 알게되었다. Markdown 언어는 일부 HTML5 를 호환한다는 점도 알게되었고, 사용법도 생각 외로 간편하다는 것을 알게되었다. 이를 활용하여 기존에 업로드 하였던 회의록들과 새로이 작성되는 문서들을 Markdown 언어를 기반으로 새로이 정리하였다. 아래 표는 우리팀이 Markdown 언어로 작성한 Wiki 문서의 예시이다.
<br>

~~~~
# 오픈소스SW개론 5월25일 회의록

참여자: 전원 참여

***

### 1. 프로젝트 진행 상황 공유 및 추가 아이디어"
~~~~

<br>

&nbsp;&nbsp; Wiki 를 사용할 때, Github홈페이지상에서 직접 관리하는 방법도 있지만, Git Bash 를 활용하여 로컬에서 관리하는 방법도 알게되었다. 이 방법은 특히나 이미지를 업로드 할때 매우 편리하였다. 왜냐하면 일반적인 포털사이트(Naver, Daum 등)들은 이미지를 업로드하는 서비스를 제공할때 로컬PC 에서 직접적으로 업로드 할수있도록 하였지만, Wiki에서는 그러한 방법이 전혀 적용되지 않기 때문이다. 이미지를 업로드 할수 있는 방법은 단 두가지 밖에 없었다.
<br>

~~~~
1. 인터넷 상에 업로드 되어있는 이미지를 가져오는 것                                                            ![](url)
2. 로컬PC에 존재하는 이미지를 Git Bash를 활용하여 Push 한 후 이미지를 직접 사용하는 것                          [[IMAGE]]
~~~~

<br>

&nbsp;&nbsp; 따라서 우리팀은 Git Bash 를 사용하여 Wiki 문서 및 이미지들을 직접 관리하기로 하였다. 아래 이미지는 Wiki Repository 를 로컬로 clone 하는 부분과 pull 하는 부분을 캡쳐한 것이다.

<br>

<p align = 'center'>
[[images/wiki0.PNG]]
[CLONE]
</p>

<br>

<p align = 'center'>
[[images/wiki3.PNG]]
[PULL]
</p>

<br>

&nbsp;&nbsp; 아래의 캡쳐 이미지와 같이 필요한 이미지가 있으면 해당 Directory 에 이미지를 복사한 후, 곧바로 원격저장소인 Github 로 push 하였다. 대부분은 Wiki 문서 작업은 Github 홈페이지에서 이루어졌으며, 필요에 따라서 (예를들어 여러사람이 동시에 Wiki 를 사용할 경우) Github 상의 Wiki 를 pull 하여 로컬pc에서 작업을 하였다.
<br>

<p align = 'center'>
[[images/directory.PNG]]
[Directory of Wiki]
</p>

<br>

<br>

<p align = 'center'>
[[images/wiki1.PNG]]
[PUSH]
</p>

<br>


***
<a name = "5"> </a>
## 홈페이지 제작 및 활용 <a href = 'https://okjcd123.github.io/OSS12/'> CLICK HERE </a>

<p align = 'center'>
[[images/homepage0.PNG]]
[홈페이지 제작]
</p>

&nbsp;&nbsp;수업에서도 배웠듯이 Github에서는 사용자가 직접 홈페이지를 개설할 수 있도록 여러 서비스를 제공하고 있다. 기본적인 홈페이지 디자인도 제공할뿐만 아니라, DNS 제공자만 있다면 홈페이지 ```domain``` 도 사용자 마음대로 설정할 수 있게 하였다. 하지만 우리 팀은 홈페이지를 개설하되 ```domain```을 별도로 바꿀 필요성을 느끼지 못하여 Github 가 제공하는 ```domain```을 사용하기로 하였다.<br>
 &nbsp;&nbsp; branch 에 따라서 홈페이지 html 파일을 어디에 둘지 설정할 수 있으며, 우리 팀의 경우 master branch 에 html 파일을 두기로 하였다. 이외에 홈페이지 디자인의 경우 Github 에서 제공하는 템플릿을 사용하지 않고 타사이트 무료로 배포하는 디자인을 별도로 사용하였다(<a href = 'https://html5up.net/'> 홈페이지 디자인 출처 </a>).

<p align = 'center'>
[[images/homepage1.PNG]]
[OSS12 공식 홈페이지]
</p>

&nbsp;&nbsp; 홈페이지는 총 3페이지로 구성하였으며, 각각 Program 개요, 설치 및 사용법, 라이선스 내용이 포함된다. 일반 사용자들에 프로그램에 대한 간략한 설명과 사용법을 알려주기 위한 목적으로 홈페이지를 개설하는 것이었기 때문에 구체적인 개발 내용은 홈페이지가 아닌 Wiki 에 기록하기로 하였다. 홈페이지를 제작하기 위해선 html 과 css 를 다룰줄 알아야 하기 때문에 이를 사용할줄 아는 팀장, 팀원들이 서로 협의한 후에 제작하였다.<br>
&nbsp;&nbsp; 홈페이지 제작은 기존 프로젝트 개발과 마찬가지로 로컬pc에서 코드를 수정 및 추가한 후 commit, push 를 통해 Github에 업로드하는 형식으로 이루어졌다. 홈페이지로 활용되는 파일들은 다음과 같다. ```asset images index.html howtouse.html License.html```

***