Meeting 시각  : 2022/07/17 11:00 ~ 12:00

# 1. Review

 - 7월 말 까지 ColonyChain을 구현해야함. 그 동안 로드가 빡빡할 수 있음.

- simple counter merge -> 먼저 올리신 준수님꺼로 진행하기로.
	- 준수님, 영호님 두분이서 simple counter with auth를 구현하셨는데,
준하님이 두 분 것을 별개로 review를 하고, 영호님 내용에서 차용할 만한 내용들을 준수님 branch에 포함시켜 merge하는 방향으로 진행.(준수님 것을 main에 merge한다고 생각하고 준하님이 review 진행)

- simple interact 마지막 테스트 (simple counter 배포에 보틀넥 걸려있음)
	- 마지막 테스트가 배포를 해야 수행가능함. 그래서 일단 merge를 하고 배포를 한 다음에 테스트를 확인해서 simple interact를 끝내야함.

- 컨트랙트 code-state model 조사 완료.(승준) ->
배포 스크립트가 아직 작성이 안된 상황인데, 배포 스크립트를 만들 사람이 이 내용과 직접적으로 관련 있음.
승준님이 배포 스크립트를 담당하면서 필요하면 조사 추가로 진행하면 될 듯함.
	- 배포를 한다는게 무슨 의미인가? -> interact test 내용을 보면, 이미 contract가 올라와 있다고 가정하고, rust side에 있는 것들이 작동을 하는데 배포는 한번만 하면 끝나는 것. 그래서 배포는 굳이 rust로 관리를 안하고 스크립트로(파이썬이던, 자바스크립트던, 쉘스크립트던) 간단하게 빨리 짜서 쓰자는 것이 목적. 그런데 현재 그것이 안되있으니 스크립트를 직접 작성을 해야 함.승준님이 조사한 내용이 배포와 직접적으로 관련된 내용이니 하신김에 스크립트까지 짜면 좋을 것 같음.

- CI 셋업 (병준)

# 2. Next Week To-Do List

- simple counter merge (준수) (due 월요일) ->준하님이 오늘(7/18) 내로 Review 전부 해주실 예정.

- simple counter improvement (영호) (due 화, 수)

- simple counter 배포 (승준) (due 화요일)

- Contract deploy script 기능 개발 (승준, 병준)

- simple interact 테스트 끝내기 (병준) ->simple counter merge 되면 테스트 바로 끝내도록 하겠음.

- ColonyChain 구현
	- ColonyChain에 대하여 문서가 있지만, 이해에 어려움이 있어 서로 공부를 하고 지식 공유를 하는 시간을 가져야 할 것 같다.
	- 회의 중 ColonyChain에 관한 QnA 잠시 진행함.(준하님)
	- ColonyChain 관련하여 부연설명 일부 추가. ColonyChain에 대해 전체 개발팀원 대상으로 설명하는 시간을 가지도록 하겠음.(준하님)

  - Light Client + Treasury 컨트랙트 인터페이스 정의 (우선순위 1)
  - Light Client, Treasury 기능 구현 + ColonyChain 구현 (우선순위 2) <- 이 업무 둘은 병렬적으로 진행할 수 있음.

- 개발 준비

  - Token 모델 (FT, NFT) (ex. ERC20 link token specification) (준수, 해빈, 경민, 승준, 은성) (다음 미팅까지)
    - 리서치
   	- wiki 1인당 페이지 하나씩 만들어서 다른 사람이 했더라도 자기가 직접 한번 씩 보기 
    	- 개념 정의
    	- Specification (특히 토큰)
   	- 코드가 들어간 예시
   	- 해당 주제와 관련된 보안 관련된 내용들
   	- 데모 (하고 나서 정하기)
		- Near example - NFT github 보고 진행해보면 좋을 것 같으나 다른 부분이 좀 있어 우선 데모를 만들고 나서 정하기
  - Cross-Contract interaction (영호, 병준) (다음 미팅까지)
    - 리서치 (due. ) (포함 내용은 위와 동일)
    - 데모 


- 전반적인 리서치 진행할 때, 보안에 대한 생각을 계속 하면 좋겠음.
	- 리서치 TODO: 해당 체인내에서 전반적인 해킹 사례들 찾기

- Near의 경우 ColonyChain이 끝나고 나서 업무가 추가적으로 매우 많음. Application 개발 업무가 이후에 있다는 것을 알고 진행하면 좋을 것 같음. 