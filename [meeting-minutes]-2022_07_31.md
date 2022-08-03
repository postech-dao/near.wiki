Meeting 시각 : 2022/07/31 11:00~12:00

# 1. Review

 - 병준님 : simple-counter deploy 성공, deploy script 작성 완료, yarn 관련하여 PR 올림. 
 - 승준님 : simple-counter 오류 수정하여 deploy함. 
 - 재현님 : colony-chain 코드 작성하여 main에 merge함.
 - 경민님 : 트랜잭션 로그 관련 리서치.
 - 은성님 : gas model 관련하여 리서치.
 - 해빈님 : Token Research 자료 올림.

# 2. simple-counter 오류 수정

 - simple-counter deploy 과정에서, 트랜젝션 validatation 관련하여 오류 발견함. 
     - 준수님이 담당하는 것으로 결정. issue #42

 - NEAR는 컨트랙트랑 스테이트가 동일함. 그래서 한번 new를 부르면 다시 부를 수가 없는데, 이를 해결하기 위해 auths에 현재 인증계정 조회, 추가, 삭제 기능이 필요함. 
     - 현재 상황에서 필요하지 않은 기능이라고 생각됨. 진행하지 않기로 함.


# 3. yarn

 - yarn이 어디에 쓰이는가?
     - NEAR CLI, near-api-js 사용에 yarn을 build 하는 것이 필수적.
     - deploy 외에 interact 등에도 사용됨.
 
 - zero-install로 일단 사용해보는 것으로 결정.
 
 - 디렉토리 구조
     - crate 안쪽에 test 디렉토리 만들어서 하기
     - package.json 수정 필요


# 4. Communication 스레드 운영
 - 일전에 승준님이 discord에 올렸던 세 가지(업무 상황 공유 스레드, 업무 진행 중 스레드, Team off-topic 스레드) 중에서,

Team off-Topic 스레드를 사용하는 것으로 결정. 추가적으로 Launch 멤버 전원을 위한 private off-topic channel을 운영하겠음.

# 5. Next week assign
 - 각 섹션에 대해서 우선순위를 기준으로 작성됨.

 - blocked-by
     - Interact interface (병준님)
         - pbc <-> interact <-> near
         - 콜로니 체인의 메소드
             - 쿼리 요청, tx 전송이 안될 때 -> interact
     - Integration test (준수님)

 - feature
     - 토큰 모델 (해빈님, 경민님, 은성님, 준수님)
         - 밈토큰 컨트랙트
         - 트레저리
     - 크로스 컨트랙트 (영호님)
         - light-client
     - 콜로니 체인 (재현)

# 6. Near Token Research
 - 경민님 : 세미나 진행 (상황따라)
     - 현재 세 분의 token research가 wiki에 작성됨.
     - 해빈님이 조사한 자료 있다면 그거 포함해서 하기.
     - 은성님 자료까지.

# 7. Action Item
 - 병준님 : 빌드 오류 해결법 공유
 - 병준님 : 인터렉트 테스트 최대한 빨리 완료하기
 - Research TODO : NEAR Account Model
     - Master, sub-account (승준님)