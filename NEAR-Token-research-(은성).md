- to do list
- [x] wiki 페이지 만들기
- [x] 개념 정의
- [x] Speicifation
- [ ] 이해를 돕기 위한 코드 예시
- [ ] 해당 주제와 관련된 보안 내용들

## Token 개념 및 설명
- What is Token?
  - 모든 암호화폐는 특정 블록체인 네트워크 위에서 운영된다. 이더리움 블록체인 네트워크 위에 ETH라는 "암호화폐"가 운영되고 있는 것처럼 말이다. ETH는 블록체인 네트워크가 지속되는데 반드시 필요한 요소로 (채굴 보상, 가스로 이용) 누군가 임의로 추가, 삭제, 수정할 수 없는 first-class asset이다.

  - 따라서 ETH는 기능이 한정되어있고 수정이 불가능하기 때문에 더욱 다양한 기능을 가진 코인을 발행하고 싶어하는 dapp 개발자들도 존재할 것이다. 그러나 새로운 코인을 발행하기 위해서는 채굴자와 노드를 모으고, 독자적인 블록체인 네트워크 생태계를 새로 구축해야 하는데 이는 매우 어려운 일이다.
   
  - 그래서 이더리움 네트워크는 새로운 코인을 발행하고 싶지만 독자적인 블록체인을 새로 개발할 여력이 없는 개발자들을 위해서 이더리움 블록체인 위에서 스마트계약을 통해 'Token' 을 발행할 수 있도록 허용하였고 'Token'을 발행하기 위해 반드시 지켜야 할 표준 규약을 만들었는데 이것이 ERC-20, ERC-721 등이다. 

  - 토큰은 발행 표준 규약(ERC-20, ERC-721 등)만 지키면 개발에 제한이 없기 때문에 정말 다양하고 재미있는 가치를 창출할 수 있다. 개발자들은 자신들의 dapp 서비스에 재화로 사용하기 위한 독자적인 토큰을 발행하며, 우리가 흔히 아는 스테이블코인, NFT도 모두 '토큰'의 일종이다.

  - '토큰'은 엄밀히 말하면 '코인'과는 다른 개념이다. '토큰'은 독자적인 블록체인 위에서 형성된 것이 아닌데다가 계정 자체에 자산에 대한 정보가 저장되는 '코인'과 달리 스마트 컨트랙 위에 존재하는 변수 값일 뿐이기 때문이다. 이더리움 네트워크 상에서 발행된 토큰의 경우, '토큰'과 관련된 트랜젝션(이동, 생성 등)을 승인 받기 위해서는 결국 가스비로 ETH가 필요하다. 이더리움은 ETH 외에 다른 토큰들은 자산으로 인정하지 않는다. ( 실제로 코인 거래소에 들어가보면 이더리움은 코인으로 분류가 되어있지만 ERC-20 기반의 이오스(EOS), 덴트(DENT), 트론(TRX) 등은 토큰으로 분류되어 있다. )

  - 이더리움 외에도 다양한 블록체인 네트워크에서 토큰 발행에 대한 표준 프로토콜을 제공한다. PDAO에서 사용하는 chain중 하나인 NEAR protocol의 경우 NEP-141 ( ERC-20과 유사) , NEP-178 (ERC-721과 유사) 등의 표준 프로토콜을 제공한다. 

## 표준 프로토콜

- ERC-20 (FT)
  - ERC20은 이더리움에서 제공하는 대체 가능한 토큰(fungible token)에 대한 표준 프로토콜이다. ERC20을 준수하기 위해서는 토큰 발행 컨트랙트에 다음 여섯 가지 기능이 필수적으로 포함되어야 한다. 
  - 전체 공급량(totalSupply), 잔고(balanceOf), 전송(transfer), ~에서 전송(transferFrom), 승인(approve), 허용(allowance)
  - ERC20 토큰을 발행하려면 컨트랙트에 erc20을 상속하고 위 6가지 함수들을 overriding 한다. 따라서 같은 표준을 사용하는 토큰들은 주요 기능에 대한 함수명이 같기 때문에 거래소에 상장하거나, 다른 토큰으로 전환하기 쉽다. 예를 들어 ERC20에 A와 B 토큰이 발행되어 있으면 A토큰을 재화로 사용하는 dapp 서비스들은 B 토큰을 사용하도록 쉽게 전환할 수 있다.

- ERC-721 (NFT)
  - ERC721은 이더리움에서 제공하는 대체 불가능한 토큰(non-fungible token)에 대한 표준 프로토콜이다. ERC721을 기반으로 발행된 토큰 들은 각각이 고유한 가치를 지니며, 다른 metadata를 지닌다. 이러한 특징 덕분에 NFT에 저장된 디지털 정보는 고유성이 입증되며, NFT는 디지털 자산의 증명서 역할로 쓰일 수 있다는 평가를 받는다.

- NEP-141 (FT)
  - https://nomicon.io/Standards/Tokens/FungibleToken/Core

- NEP-178 (NFT)
  - NEAR에서 제공하는 NFT 토큰 발행을 위한 표준 프로토콜. 이더리움의 ERC-721과 유사하다. (NEAR의 기존 NFT 표준은 NEP-4 였는데 NEP-178로 업데이트 되었음.)
  - https://nomicon.io/Standards/Tokens/NonFungibleToken/ApprovalManagement#1-simple-approval

 ## NEAR Market place
- https://awesomenear.com/categories/marketplaces
- NEAR protocol은 POS 방식의 컨센서스와 독자적인 "sharding" 기술을 통해서 계속해서 발전해 나가고 있다. 2022년의 경기 침체의 여파로 수많은 coin, token 시장이 큰 하락세를 보이고 있으나 NEAR의 생태계는 계속해서 많은 개발자들이 모여들고, 규모가 커지고 있는 추세이다.

### 1. Paras ( https://paras.id/market )
<img src="https://user-images.githubusercontent.com/105369802/187066522-41fe6a28-52c3-4d72-b65a-ac168c767251.png" width="80%" height="80%"/>

 - "Paras"는 NEAR protocol 기반의 NFT를 판매하는 사이트 중 가장 규모가 큰 마켓으로 분당 1개 꼴로  활발히 거래가 일어난다. 당연히 거래 시 사용되는 화폐는 NEAR이다.  market place만 보면 opensea와 유사한 사이트처럼 보이지만 Paras는 단순히 마켓을 넘어서 다양한 서비스를 운영 중인다. PARAS는 특이하게 "PARAS" 라는 NEAR 기반의 자체 토큰을 발행하여 사용자가 이 토큰을 staking하면 거버넌스 참여, 로열티, 마켓 수입의 일부 지급 등 다양한 혜택을 제공한다.
 
<img src="https://user-images.githubusercontent.com/105369802/187070910-a010ad3e-c3e6-4d57-b53a-2ea2fad901d3.png" width="80%" height="80%"/>

 -  또한 PARAS는 "PARAS COMIC" 이라는 웹툰 사이트를 운영하는데 정말 재미있는 점은 각 웹툰의 챕터를 일종의 토큰으로 만들어 판매한다. (이더리움으로 치면 ERC-1155 기반 토큰과 비슷하다)
 - 특징: 마켓 수수료 5%, IPFS 지원, PARAS token staking 서비스 지원, 다양한 ranking 시스템, comics 전용 플랫폼 지원.

### 2. Mintbase ( https://www.mintbase.io/ )
<img src="https://user-images.githubusercontent.com/105369802/187071552-2cc75ec2-9e75-450f-9bff-6e0002b4db79.png" width="80%" height="80%"/>

- NEAR protocol 기반의 NFT market place 중 하나로 nft를 building 및 minting 하기 위한 자체 develop tool을 제공한다. PARAS에 비해서 큰 activity를 가지지는 않는다.

- 특징: 마켓 수수료 2.5%, 자체적인 minting 및 smart contract tool 지원, Mintbase 전용 DAO 존재

### 3. Uniq Art ( https://uniqart.io/market )
<img src="https://user-images.githubusercontent.com/105369802/187072043-fef54e82-cbb3-490f-9c0e-7e4c6a7a6068.png" width="80%" height="80%"/>

- Uniq Art는 예술가들이 자신의 작품을 쉽고, 저렴하게 사람들에게 공유하고 알릴 수 있도록 하자는 취지를 가진 market place이다. 

- 다른 사이트들과 달리 Uniq Art는 누구나 nft를 판매할 수 있는 open platform이 아니다. 작품을 올리기 위해서는 별도의 creator 인증 과정을 거쳐야 한다. 

- 특징: 마켓 수수료 2%, 다양한 미디어 유형 지원

### 4. Apollo42 ( https://apollo42.world/realbirds/493 )
<img src="https://user-images.githubusercontent.com/105369802/187072874-db16d501-78ad-439d-bed2-47fda71d1eb2.png" width="80%" height="80%"/>

- Apollo 42는 런칭된지 얼마 되지 않은 신생 market이다. 앞선 market들에 비해 규모는 작지만 재미있는 기능을 가지고 있는데, NFT market에 소셜 네트워크를 연결하여 각 NFT에 코멘트를 달거나, 마치 인스타처럼 서로의 계정을 팔로우 할 수 있다.

- 특징: 팔로우, 코맨트 기능 지원

- 이 외에도 NFT와 DeFi를 연결 시키려는 "Few and Far"(https://fewfar.com/), NFT 이벤트 티켓팅 기능을 통해 아티스트와 팬 간의 긴밀한 연결을 구축하려는 "Seatlab" ( https://www.seatlabnft.com/) 등 NEAR protocol 기반의 다양한 market place 가 존재하며, 만들어지고 있다.   

## NEAR 


