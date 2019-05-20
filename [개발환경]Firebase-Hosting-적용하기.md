구글 파이어베이스(Google Firebase)는 구글에서 제공하는 클라우드 서비스로서 모바일앱을 위한 실시간 데이터베이스, 클라우드 저장소, 인증, 성능 모니터링 등의 여러 가지 다양한 기능을 제공합니다.
![](https://cdn-images-1.medium.com/max/1600/1*D7xsowu2IrhJ6UOQHsWAKw.png)

파이어베이스가 모바일앱을 위한 클라우드 서비스이긴 하지만, 간단하게 웹사이트를 호스팅할 때 사용하기에도 아주 좋은 서비스입니다.

새 프로젝트 만들기
“시작하기” 버튼을 누르면 [파이어베이스 콘솔](https://console.firebase.google.com/u/0/)로 이동합니다. 여기서 “프로젝트 추가“ 버튼을 클릭하여 새 프로젝트를 만들 수 있습니다.

프로젝트 이름을 지정하고 국가/지역을 설정한 다음 “프로젝트 만들기” 버튼을 클릭하면 프로젝트가 생성됩니다.
![](https://cdn-images-1.medium.com/max/1600/1*ta0ZckGT6aWF11gjvUENvQ.png)

프로젝트가 만들어 지면 프로젝트 관리 화면이 나오고 좌측에 여러 가지 메뉴들이 보입니다. 여기서 “Hosting” 메뉴를 클릭합니다. 그러면 아래와 같이 Hosting 관리 화면이 보이게 됩니다.
![](https://cdn-images-1.medium.com/max/1600/1*YPOO3BbdFE0UbMDogMEjqQ.png)

이제 여기서 “시작하기” 버튼을 클릭하면 아래와 같이 호스팅 설정에 관한 대화창이 표시됩니다.
![](https://cdn-images-1.medium.com/max/1600/1*j5AjIHo2uQ1G-Wu56r24fg.png)

이제 터미털을 열어 대화창에 표시된 대로 npm install -g firebase-tools 명령으로 Firebase 도구를 설치합니다. 그런 다음 “계속” 버튼을 클릭합니다.
![](https://cdn-images-1.medium.com/max/1600/1*2j7Aa-4dd6OHTsNPaZhQ0w.png)

“완료” 버튼을 누릅니다. 이것으로 파이어베이스로 웹사이트를 배포하는 데 필요한 모든 설정이 완료 되었습니다.
![](https://cdn-images-1.medium.com/max/1600/1*oBgTmQ7FMp4FuoPErNctIw.png)

## 웹사이트 배포하기
**$ firebase login**
**$ firebase init**
참고로, firebase init 명령을 주면 터미널 창에 다음과 같이 파이어베이스의 여러 기능들 중 어느 기능을 사용할 것인지를 묻는 대화창이 표시됩니다. 이 때 “Hosting”에 커서를 가져가서 스페이스 키를 눌러 주면 되며,

![](https://cdn-images-1.medium.com/max/1600/1*0QZZD7Fcujvc4ve6nsybUA.png)

이어지는 프로젝트 선택 창에서는 앞서 우리가 파이어베이스를 시작할 때 만든 프로젝트를 맵핑시켜 주면 됩니다.

![](https://cdn-images-1.medium.com/max/1600/1*yzrMfOMDT6uNEB5sUiPbaQ.png)

다음으로, 어느 디렉터리를 ‘public’ 디렉터리로 삼을 것인지를 물어 옵니다. deploy 디렉터리가 최종적으로 완성된 웹사이트가 올라가는 디렉터리이기 때문에, 여기서는 deploy 라고 입력해 주고 엔터키를 누르면 되며,
이어지는 “Configure as a single-page app (rewrite all urls to /index.html)?” 물음에는 그냥 디폴트로 N을 선택하고 엔터키를 누릅니다.

“파이어베이스의 초기화 완료(Firebase initialization complete!)” 라는 메시지가 나오면 말 그래로 설정이 완료된 것입니다. 터미널에서 확인해 보면 프로젝트 디렉터리 내에 firebase.json 이라는 파일이 하나 생성되어 있는 것을 볼 수 있을텐데, 이 파일이 바로 파이어베이스가 방금 전 init 과정에서 생성한 설정 파일입니다.

```
{
  "hosting": {
    "public": "dist",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ]
  }
}
```

**firebase deploy!**

firebase init 명령으로 배포를 위한 준비를 마쳤다면, 이제 마지막으로 ‘배포하기(deploy)’ 입니다. 터미널에서 다음 명령을 실행하면 내 웹사이트의 dist 디렉터리 내의 모든 파일들을 파이어베이스 클라우드로 전송합니다.

```
$ firebase deploy
```

전송을 완료한 후, 파이어베이스 콘솔로 돌아와 보면 다음과 같이 배포 기록이 추가되어 있는 것을 볼 수 있을 것입니다.

만약 웹사이트의 내용에 변경 사항이 발생한다면 어떻게 하면 될까요? 간단합니다. 업데이트한 후에 앞서와 마찬가지로 **firebase deploy** 명령만 주면 업데이트한 내용이 파이어베이스에 반영됩니다.