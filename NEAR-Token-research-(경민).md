# Concept
## Token
토큰은 스마트 컨트랙트에 인코딩된 규칙들을 뜻한다. 각각의 토큰들은 하나의 블록체인 주소에 속한다. 블록체인에 암호학적으로 저장된 디지털 자산이다. 

## NFT/FT

### NFT(대체 불가능 토큰)
각각의 디지컬 자산이 고유한 인식값을 가지고 있어 재발행 될 수 없는 유일함을 지닌다. 

### FT(대체 가능한 토큰)
블록체인 네트워크에서 누구나 발행할 수 있는 지역화폐이다. 

### NTT(전송 불가능 토큰)
계정에 전송되는 게 아닌 부여되는 라이센스, 특정 계정에 주어지는 상품과 보상 등의 예를 들 수 있다. 

## Token Model
토큰 모델은 크립토분야에서 토큰의 경제를 말한다. 토큰의 목적성, 유틸리티(언제, 어떻게, 누가 이용하는가), 토큰의 분배 방식에 따라 세분화된다. 크립토 조직이 자금을 어떻게 운용할 것인가에 대한 정보를 보여준다.[[ref]](https://www.meetbunch.com/terms/tokenomics)

<details>
<summary>ERC-20</summary>
<div markdown="1">

이더리움 네트워크 상에서 유통할 수 있는 토큰의 호환성을 보장하기 위한 표준 사양이다. ERC-20 토큰은 스마트 계약의 속성을 지원해야만 한다. 스마트 계약은 온라인 환경에서 암호화폐 교환 시, 일정 행동이 불가역적으로 전개되는 기능을 통해, 중앙관리가 배제된 서비스를 구현할 수 있는 것이 바로 스마트 계약의 강점이며, 이더리움 블록체인에서 구현이 용이하다. 따라서, 디앱은 이더리움 블록체인 플랫폼을 활용해 자신의 비즈니스를 구현하고, 자금모집 및 거래체계, 플랫폼 사용료를 이더리움으로 지불하는 체계를 가지고 토큰을 발행할 필요가 크며, 실제로 이더리움 기반으로 토큰 발행이 많다. 즉, ERC-20 토큰이 되기 위한 기준은 스마트 계약 기능이 포함이 되었나, 되지 않았나로 볼 수 있다. 또한 ERC-20은 디앱이 발행하는 토큰이 이더리움의 통화인 이더리움과 호환성을 충족시키기 위해서 규정하고 있는 프로그래밍 기준이다. ERC-20 기준을 맞춰 디앱을 설계한 후 토큰을 발행하면, 이더리움과 쉽게 교환할 수 있고, 표준 이더리움 지갑(My Ether Wallet, Meta Mask, Mist 등)에 자유롭게 전송할 수 있게 된다. 결국 이더리움 블록체인을 활용하는 토큰의 경우 ERC-20 기준을 맞춰야 한다.

ERC-20이라는 표준을 사용하는 이유는 토큰끼리의 호환을 위해서이다. ERC-20 기반 토큰은 펀디엑스(NPXS), 오미세고(OMG), 비체인(VEN) 등이 있다. 이오스(EOS), 트론(TRX) 등은 이더리움 기반 토큰으로 생성되었지만, 자체 메인넷을 출시와 함께 독립적인 코인으로 재탄생했다. 안드로이드 운영체제를 사용하는 네이버 지도를 카카오톡으로 바로 공유할 수 있는 것처럼 ERC-20 기반으로 생성된 토큰은 상호 호환이 가능하다. ERC-20 기반 토큰들은 동일한 이더리움 지갑으로 전송이 가능하다.[[ref]](http://wiki.hash.kr/index.php/ERC-20#cite_note-1)

ERC-20 토큰은 [스마트 계약](http://wiki.hash.kr/index.php/%EC%8A%A4%EB%A7%88%ED%8A%B8_%EA%B3%84%EC%95%BD)을 통해 생성된다. 스마트 계약이 싸이클린(CyClean) 토큰을 만드는 데 사용되었고, 스마트 계약은 싸이클린의 채굴 시스템에서 중요한 역할을 한다. 스마트 계약을 통해 ERC-20 토큰을 생성하면 이 토큰을 다른 주소로 보낼 수 있으며, 토큰은 여러 가지 역할을 해준다.[[ref]](http://wiki.hash.kr/index.php/ERC-20#cite_note-CyClean-2)
***

### 규칙
`totalSupply` : 총발행량을 말하며, 총발행량은 토큰이 총 몇 개나 있는지 알려주고 생성되어 순황에 사용할 수 있는 토큰 수를 지정한다.

`transfer` : 송금을 말하며, 이 함수를 통해 토큰을 총 발행 주소에서 개인 계정으로 송금할 수 있다. 초기 토큰 배포를 지정된 지갑으로 실행한다. 이 함수는 ICO 토큰이 일반적으로 ERC-20 토큰이다.

`balanceOf` : 잔액을 말하며, 계정에 있는 토큰을 반환하고, 모든 지갑의 토큰 균형을 추적한다.

`transferFrom` : 사용자는 송금 기능을 사용하여 측정 토큰을 사용자가 전송하고 교환한 수 있다. 이 함수는 지갑 주소, 수령인, 송금액을 얻은 중개인처럼 작동한 다음 거래를 수행한다.

`approve` : 승인 기능은 사람들이 위조 토큰을 만드는 것을 방지한다. 토큰의 총 발행 양을 확인해 트랜잭션을 허용하거나 거부하고, 최대 토큰 수를 유지 관리하고 어떤 지갑에 어떤 토큰이 있는지 추적한다.

`allowance` : 허용 기능으로 누군가가 시스템을 속이고 본인이 소유한 것보다 더 많은 토큰을 보내고자 하는 상황일 때, 허용 기능 덕분에 사용자들은 자신들이 가진 것보다 더 많은 토큰을 보낼 수 없다. 거래가 이루어지면 취소된다. 모든 트랜잭션은 트랜잭션이 실행되기 전에 유효한지 이중으로 확인된다.

### 선택적 규칙
선택적 규칙은 모든 사람의 편의를 위해 존재한다. 이 옵션들은 토큰, 심볼 및 10진법 규칙이다. 토큰의 이름은 사람들이 어떤 토큰을 다루고 있는지 알 수 있도록 도와주는 역할을 한다. 싸이클린의 ERC-20 토큰 이름은 CyClean이다. 싸이클린의 심볼은 CCL이며, Dobitrade와 HitBTC에서 이러한 방식으로 표시되어 있다. 마지막으로 10진법 규칙이 있다. 이는 토큰을 몇 개의 10진수로 나눌 수 있는지를 알려준다. 싸이클린 토큰은 18개의 소수점으로 나눌 수 있다. 10진수 값이 0이면 토큰이 분리되지 않는다.

### 코인
이더리움 네트워크에서 이더는 자유롭게 거래된다. 이더는 모든 종류의 거래에 사용되는 토큰이나 암호화폐로 간주한다. 이더리움 네트워크에는 이더와 교환 가치에 기반해 사용되는 다른 토큰들도 존재한다. 이더리움 블록체인에서 또 다른 토큰을 실행하려면 ERC-20이라고 불리는 스마트 계약에서 코드나 기술 표준을 설정해야 한다.

</div>
</details>

# Security

## Problem of ERC-20
5년전의 자료이며 솔루션이 존재함
NEAR 141의 등장 배경에 대해 설명하기 위한 내용임

### 1. Lack of transaction handling
ERC20 토큰에서 transaction을 진행하는 두가지 방법은 다음과 같음      
1. `transfer` function      
2. `approve` + `transferFrom` mechanism

`transfer` funtion의 경우 recipient에게 transactio이 발생했다는 사실을 알리지 않는다. 결과적으로 unhandled transactions과 money losses라는 문제가 발생한다.[[illustration]](https://docs.google.com/document/d/1Feh5sP6oQL1-1NHi-X1dbgT3ch2WdhbXRevDN681Jv4/edit)
따라서 recipient가 contract 자체인 경우에 사용자들은 `approve` + `transferFrom` mechanism을 이용하여 token을 transfer해야 한다. 반면 recipient가 개인 사용자인 경우에 사용자는 `transfer`을 통해 token을 transfer해야 한다. 만약 사용자가 경우에 맞지 않는 방법을 고른다면 contractrk 해당 transcaction을 인식하지 못하고 token은 get  stuck inside contrat하게 될 것이다. 이러한 문제로 인해 최소 $4000,000의 손실이 있었다.

### 2. `approve` + `transferFrom` mechanism is potentially insecure. Reapporval attack
`approve` + `transferFrom` mechanism은 double spents를 허용한다. 

### The solution-ERC223 token standard
The [ERC #223](https://github.com/ethereum/EIPs/issues/223) token standard was specially developed to solve issues of the ERC #20 token standard. The most technically advanced developers who understand the problem already use the new token standard. Fortunately, Bittrex exchange has restandardized its deposit contracts to be ERC223 compliant. ([Source](https://twitter.com/ramikawach/status/897496228056911872))

### 3. batchOverflow bug
In April 2018, some crypto exchanges suspended the placement and withdrawal of ERC-20 tokens due to the batchOverflow bug.




### Reference
https://ihodl.com/analytics/2018-10-04/whats-wrong-erc-20-token/       
https://dexaran820.medium.com/previously-described-at-erc20-critical-problems-medium-article-db616c84acc1       
https://brunch.co.kr/@delight412/224 [(원문)](https://www.dapp.com/article/what-do-ercs-do-looking-at-erc-20-erc-721-and-more)      
[[batchOverflow]](https://peckshield.medium.com/alert-new-batchoverflow-bug-in-multiple-erc20-smart-contracts-cve-2018-10299-511067db6536)

# Specification

## NEP141-Fungible Token

Ethereum의 port로 디자인했던 NEP21대신 새로운 [Fungible Token Core Standard NEP-141](https://github.com/near/NEPs/discussions/146)

Starting from a clean state, NEAR has the opportunity to learn from ERC-20 mistakes and build a superior FT solution that provides a better developer and user experience that aligns with NEAR's platform and vision. 

### Nep-141 Advantages:Less is More 
NEP-141이 NEP-21에 superior한 이유는 
 - Simple for users
 - Simple for developers
 - Much more efficient and cheper

Trasfer는 한번의 function cal로 실행되는데 실행가능한 transfer mechanism에는 2가지가 있다. 첫번째로는 **user receiver accounts**를 target하는 transfer function이다. 이는 기존의 NEP-21의 transfer function과 같은데 차이점은 NEP-141이 transfer에 대한 memo기능을 추가했다는 것이다. 두번째는 **contract receiver accounts**를 target으로 하는 transfer call이다. allow + transfer_from mechanism을 따랐던 NEP-21에서 allowance부붑을 삭제함으로서 superior해졌다. 

결과적으로 UX flaw를 없애고 contract storage 사용을 최적화 할 수 있었다. NEAR의 storage staking costs 때문에 NEP-21은 sender에게 track allowances를 위한 storage를 cover 할 수 있을 정도의 충분한 deposit을 attach할 것을 요구했다. 더 복잡한 문제는 storage staking cost은 contract implementation에 기반하여 게약마다 다르다는 것이다. 

In addition, this adds overhead and costs to each transfer workflow while providing no value. NEP-141 simplifies and optimizes the UX and workflows to transfer tokens to contracts. Furthermore, removing all this complexity, makes it simpler for developers to implement and integrate. The overall mental model is easier to grasp and understand.

### Fungible Token Core Standard
NEP-141은 token transfer에 초점을 둔 "core" standard API를 정의한다. 완전한 FT 솔루션은 아니지만 최소한 다음의 2가지 standard를 개발에 목적으로 두었다.     
1. Account registration
2. Contract metadata.     
token burning과 minting을 정의하기 위해 추가적인 standard와 extension이 필요하다. 전반적인 standard design strategy는 divide and conquer approach를 사용한다. 모든 case와 edge case를 포함하는 하나의 거대한 standard를 정의하는 것 대신에 작고 집중화된 API로 나누어 standard를 접근한다. ㅓ

standardizing contrat metadata가 필요한 이유는 다음과 같다. 

- Standard metadata makes it simpler and smoother for wallet and application integration
- Standard metadata is used for presentation and build UI
- Standard metadata can be used to discover supported extensions and interfaces on contracts

... a picture says a thousand words ... NEP-141 core elevator pitch is:
 - Simple transfers
 - Reactive transfer calls to contract recipient with support for refunds
 - Account token balance queries
 - Token total supply queries

### Fungible Token API

### You Can Have Your STAKE and Trade It Too
You Can Have Your STAKE and Trade It Too: https://learn.figment.io/tutorials/stake-fungible-token-nep141

### Fungible Token Event

### Fungible Token Metadata

## Non Fungible Tokens

The New and Imporved Fungible Token Standard(NEP-141) had arrived: https://learn.figment.io/tutorials/stake-fungible-token.     
Fungible Token Metadata : https://nomicon.io/Standards/Tokens/FungibleToken/Metadata, https://github.com/near/NEPs/discussions/148.     
NFT: https://github.com/near-examples/NFT, https://github.com/near/NEPs/discussions/171



# Example
note와 test부분을 제외한 코드의 일부분을 발췌

### FT
```
use near_contract_standards::fungible_token::metadata::{
    FungibleTokenMetadata, FungibleTokenMetadataProvider, FT_METADATA_SPEC,
};
use near_contract_standards::fungible_token::FungibleToken;
use near_sdk::borsh::{self, BorshDeserialize, BorshSerialize};
use near_sdk::collections::LazyOption;
use near_sdk::json_types::U128;
use near_sdk::{env, log, near_bindgen, AccountId, Balance, PanicOnDefault, PromiseOrValue};

#[near_bindgen]
#[derive(BorshDeserialize, BorshSerialize, PanicOnDefault)]
pub struct Contract {
    token: FungibleToken,
    metadata: LazyOption<FungibleTokenMetadata>,
}

const DATA_IMAGE_SVG_NEAR_ICON: &str = "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 288 288'%3E%3Cg id='l' data-name='l'%3E%3Cpath d='M187.58,79.81l-30.1,44.69a3.2,3.2,0,0,0,4.75,4.2L191.86,103a1.2,1.2,0,0,1,2,.91v80.46a1.2,1.2,0,0,1-2.12.77L102.18,77.93A15.35,15.35,0,0,0,90.47,72.5H87.34A15.34,15.34,0,0,0,72,87.84V201.16A15.34,15.34,0,0,0,87.34,216.5h0a15.35,15.35,0,0,0,13.08-7.31l30.1-44.69a3.2,3.2,0,0,0-4.75-4.2L96.14,186a1.2,1.2,0,0,1-2-.91V104.61a1.2,1.2,0,0,1,2.12-.77l89.55,107.23a15.35,15.35,0,0,0,11.71,5.43h3.13A15.34,15.34,0,0,0,216,201.16V87.84A15.34,15.34,0,0,0,200.66,72.5h0A15.35,15.35,0,0,0,187.58,79.81Z'/%3E%3C/g%3E%3C/svg%3E";

#[near_bindgen]
impl Contract {
    /// Initializes the contract with the given total supply owned by the given `owner_id` with
    /// default metadata (for example purposes only).
    #[init]
    pub fn new_default_meta(owner_id: AccountId, total_supply: U128) -> Self {
        Self::new(
            owner_id,
            total_supply,
            FungibleTokenMetadata {
                spec: FT_METADATA_SPEC.to_string(),
                name: "Example NEAR fungible token".to_string(),
                symbol: "EXAMPLE".to_string(),
                icon: Some(DATA_IMAGE_SVG_NEAR_ICON.to_string()),
                reference: None,
                reference_hash: None,
                decimals: 24,
            },
        )
    }

    /// Initializes the contract with the given total supply owned by the given `owner_id` with
    /// the given fungible token metadata.
    #[init]
    pub fn new(
        owner_id: AccountId,
        total_supply: U128,
        metadata: FungibleTokenMetadata,
    ) -> Self {
        assert!(!env::state_exists(), "Already initialized");
        metadata.assert_valid();
        let mut this = Self {
            token: FungibleToken::new(b"a".to_vec()),
            metadata: LazyOption::new(b"m".to_vec(), Some(&metadata)),
        };
        this.token.internal_register_account(&owner_id);
        this.token.internal_deposit(&owner_id, total_supply.into());
        near_contract_standards::fungible_token::events::FtMint {
            owner_id: &owner_id,
            amount: &total_supply,
            memo: Some("Initial tokens supply is minted"),
        }
        .emit();
        this
    }

    fn on_account_closed(&mut self, account_id: AccountId, balance: Balance) {
        log!("Closed @{} with {}", account_id, balance);
    }

    fn on_tokens_burned(&mut self, account_id: AccountId, amount: Balance) {
        log!("Account @{} burned {}", account_id, amount);
    }
}

near_contract_standards::impl_fungible_token_core!(Contract, token, on_tokens_burned);
near_contract_standards::impl_fungible_token_storage!(Contract, token, on_account_closed);

#[near_bindgen]
impl FungibleTokenMetadataProvider for Contract {
    fn ft_metadata(&self) -> FungibleTokenMetadata {
        self.metadata.get().unwrap()
    }
}
```
https://github.com/near-examples/FT/blob/master/ft/src/lib.rs

### NFT
```
use near_contract_standards::non_fungible_token::metadata::{
    NFTContractMetadata, NonFungibleTokenMetadataProvider, TokenMetadata, NFT_METADATA_SPEC,
};
use near_contract_standards::non_fungible_token::{Token, TokenId};
use near_contract_standards::non_fungible_token::NonFungibleToken;
use near_sdk::borsh::{self, BorshDeserialize, BorshSerialize};
use near_sdk::collections::LazyOption;
use near_sdk::{
    env, near_bindgen, AccountId, BorshStorageKey, PanicOnDefault, Promise, PromiseOrValue,
};

#[near_bindgen]
#[derive(BorshDeserialize, BorshSerialize, PanicOnDefault)]
pub struct Contract {
    tokens: NonFungibleToken,
    metadata: LazyOption<NFTContractMetadata>,
}

const DATA_IMAGE_SVG_NEAR_ICON: &str = "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 288 288'%3E%3Cg id='l' data-name='l'%3E%3Cpath d='M187.58,79.81l-30.1,44.69a3.2,3.2,0,0,0,4.75,4.2L191.86,103a1.2,1.2,0,0,1,2,.91v80.46a1.2,1.2,0,0,1-2.12.77L102.18,77.93A15.35,15.35,0,0,0,90.47,72.5H87.34A15.34,15.34,0,0,0,72,87.84V201.16A15.34,15.34,0,0,0,87.34,216.5h0a15.35,15.35,0,0,0,13.08-7.31l30.1-44.69a3.2,3.2,0,0,0-4.75-4.2L96.14,186a1.2,1.2,0,0,1-2-.91V104.61a1.2,1.2,0,0,1,2.12-.77l89.55,107.23a15.35,15.35,0,0,0,11.71,5.43h3.13A15.34,15.34,0,0,0,216,201.16V87.84A15.34,15.34,0,0,0,200.66,72.5h0A15.35,15.35,0,0,0,187.58,79.81Z'/%3E%3C/g%3E%3C/svg%3E";

#[derive(BorshSerialize, BorshStorageKey)]
enum StorageKey {
    NonFungibleToken,
    Metadata,
    TokenMetadata,
    Enumeration,
    Approval,
}

#[near_bindgen]
impl Contract {
    /// Initializes the contract owned by `owner_id` with
    /// default metadata (for example purposes only).
    #[init]
    pub fn new_default_meta(owner_id: AccountId) -> Self {
        Self::new(
            owner_id,
            NFTContractMetadata {
                spec: NFT_METADATA_SPEC.to_string(),
                name: "Example NEAR non-fungible token".to_string(),
                symbol: "EXAMPLE".to_string(),
                icon: Some(DATA_IMAGE_SVG_NEAR_ICON.to_string()),
                base_uri: None,
                reference: None,
                reference_hash: None,
            },
        )
    }

    #[init]
    pub fn new(owner_id: AccountId, metadata: NFTContractMetadata) -> Self {
        assert!(!env::state_exists(), "Already initialized");
        metadata.assert_valid();
        Self {
            tokens: NonFungibleToken::new(
                StorageKey::NonFungibleToken,
                owner_id,
                Some(StorageKey::TokenMetadata),
                Some(StorageKey::Enumeration),
                Some(StorageKey::Approval),
            ),
            metadata: LazyOption::new(StorageKey::Metadata, Some(&metadata)),
        }
    }

    /// Mint a new token with ID=`token_id` belonging to `receiver_id`.
    ///
    /// Since this example implements metadata, it also requires per-token metadata to be provided
    /// in this call. `self.tokens.mint` will also require it to be Some, since
    /// `StorageKey::TokenMetadata` was provided at initialization.
    ///
    /// `self.tokens.mint` will enforce `predecessor_account_id` to equal the `owner_id` given in
    /// initialization call to `new`.
    #[payable]
    pub fn nft_mint(
        &mut self,
        token_id: TokenId,
        receiver_id: AccountId,
        token_metadata: TokenMetadata,
    ) -> Token {
        self.tokens.mint(token_id, receiver_id, Some(token_metadata))
    }
}

near_contract_standards::impl_non_fungible_token_core!(Contract, tokens);
near_contract_standards::impl_non_fungible_token_approval!(Contract, tokens);
near_contract_standards::impl_non_fungible_token_enumeration!(Contract, tokens);

#[near_bindgen]
impl NonFungibleTokenMetadataProvider for Contract {
    fn nft_metadata(&self) -> NFTContractMetadata {
        self.metadata.get().unwrap()
    }
}

```
https://github.com/near-examples/NFT/blob/master/nft/src/lib.rs
