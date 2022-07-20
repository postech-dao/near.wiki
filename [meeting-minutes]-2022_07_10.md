Meeting 시각  : 2022/07/10 11:00 ~ 12:00

# 1. Review
 - Simple Counter 구현의 난이도는 어떠했는가?
 	- 대체적으로 괜찮았다.
 	- Near SDK 쪽 많이 볼 수 있어서 좋았다.
	- 처음 개발하는 케이스의 팀원의 경우 무엇을 해야하는지 감이 안잡혀 어려움을 겪는 case가 있다. 
	 	- 막히면 channel 많이 이용하고, 본인 생각대로 PR 계속 올리기
 - auth 기능 구현?
 	- Near 문서에서 auth 구현 관련은 nft 관련 등 밖에 없어서 아직 감이 안잡히는 상황.
 	- auth쪽 하면서 분야가 방대해서 헷갈리는 부분이 있다.
 	- (auth - 임시로 붙인 이름, global하게 현재의 context에서 트랜젝션을 실행하는 사람을 확인하는 기능들을 위주로 체크하여 구현.)
 	- transectin caller가 누구인지 체크하는 로직 위주로 확인


# 2. 개발 계획
 - 매주 일요일 오전 정기회의가 생기면서, milestone 기한을 전부 이에 맞출 계획.
 - interact 구현
 	- interact 구현에 있어서 mentor가 구현을 거의 진행하고 review를 다같이 하는 것이 좋을 지,
각자 코드를 짜는 것이 좋을지?
 		- interact의 경우, async도 있고, http request하는 library 등 새로 배울 것이 많아 mentor가 짜둔 test를 보며 다음 것 준비 하는게 효율적으로 생각됨.
 - mentor의 interact 관련 PR 보고 공부하기
 - auth 없는 simple counter 구현 = 전원 구현
 - 현재 auth 구현 시작한 사람은 auth 구현을 목표로 하기.

# 3. 개발 review?
 - 개발하면서 어려웠던 점?
 	- 프로젝트 milestone (계획), Team 단위의 계획이 잘 파악이 되지 않아 지금 하는 project가 무엇을 위해 하는 것인지 파악하기 힘든 면이 있다.
	- milestone이 정리 된 것이 있는가? (현재 정확히 문서로 된 것은 없음)
 	- 1~2달 scale의 milestone을 곧 작성하여 공유하도록 하겠다. (Mods)

# 4. 미팅 시간?
 - 이대로 괜찮나? 괜찮다.
 - 여러명이 갑자기 안되는 경우는 유동적으로 스케쥴을 조정하면 되니 큰 문제는 없을 것이다. 

# 5. 다음주 task 계획
 - simple counter main에 merge하기.(누구의 code?)
 - wasm build 하는 CI 넣기 (관련 내용은 issue에 작성)
 - token.( hold, send )
 - dummy lite client를 바탕으로 lite client를 짜 interaction 할 수 있도록 구현
 	-(3,4주는 2주간의 계획)

6. simple counter 관련
 - simple counter (auth 포함 version)의 due가 원래 오늘(7/10) 까지였으니, auth를 포함하여 한번에 main에 merge 하는 것이 좋을 것 같다. 
 - 현재 auth 작업중인 준수님 영호님 auth 중점적으로 작업해서 PR 올리기 