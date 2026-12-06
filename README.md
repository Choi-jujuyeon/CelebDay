# CELEBDAY

**받고 싶은 생일 선물을 올리면 친구들이 토큰으로 조금씩 금액을 채워 주고, 함께한 친구들의 이름을 NFT로 남기는 생일 선물 펀딩 서비스**

- **과정** · 멋쟁이사자처럼 블록체인 스쿨 3기 부트캠프 최종 발표
- **기간** · 2023.06 ~ 07 (3명, 팀 MOTZA)
- **내 역할** · UI/UX · Full-Stack — 서비스 디자인, React 페이지, Firebase 데이터

<p align="center"><img src="docs/images/cover.png" alt="CELEBDAY 첫 화면" width="760"></p>

---

## 1. 한눈에 보기

**"원하는 선물만 받고 싶다"는 생일의 고민을, 친구들이 함께 금액을 채우는 펀딩과 NFT 기념품으로 풀었다.**

- **문제** · 생일 선물은 원하지 않는 것을 받거나, 자잘한 선물 여러 개로 흩어지기 쉽다.
- **해결** · 생일인 사람이 받고 싶은 선물과 금액을 올리면, 친구들이 CT 토큰으로 금액을 채운다. 금액이 다 모이면 채워 준 친구들의 이름이 담긴 NFT를 발행한다.
- **차별점** · 기존 선물하기 서비스와 달리 입점 브랜드에 묶이지 않아 어떤 선물이든 올릴 수 있다. 토큰 환전 말고는 수수료가 없다.

---

## 2. 내가 맡은 일

**서비스의 UI/UX 디자인 전체를 맡고, 팀원들과 함께 React 페이지와 Firebase 데이터를 만들었다.**

- **UI/UX 디자인** · 서비스에 쓰인 이미지와 3D 애니메이션(Spline), 메인 · 커버 페이지, 모달과 버튼, 전체 페이지 디자인을 만들었다.
- **Full-Stack** · React(Next.js)로 페이지를 구성하고, Firebase에 회원가입 정보와 선물 정보를 저장했다.

---

## 3. 주요 기능

**지갑을 연결해 가입하고, 선물을 올리고, 친구들이 금액을 채우면 NFT가 발행된다.**

| 선물 등록 | 금액 채우기 |
|---|---|
| <img src="docs/images/gift-register.png" alt="선물 등록 모달 — 선물 링크, 이름, 금액 입력" width="400"> | <img src="docs/images/funding.png" alt="선물 상세 — 모인 금액과 충전 현황" width="400"> |
| **다 모이면 NFT 발행** | **OpenSea에서 확인** |
| <img src="docs/images/funded.png" alt="목표 금액 달성 후 민팅 확인" width="400"> | <img src="docs/images/opensea-nft.png" alt="OpenSea에 올라간 CELEBDAY NFT" width="400"> |

- **가입** · MetaMask 지갑을 연결하고 이름, 생일, 연락처를 등록한다.
- **선물 등록** · 받고 싶은 선물의 링크, 이름, 금액을 올린다. 내 페이지 링크를 친구에게 공유한다.
- **금액 채우기** · 친구는 CT 토큰을 사서 선물에 채운다. 충전 현황이 막대로 보인다.
- **NFT 발행** · 목표 금액이 다 모이면 채워 준 사람들이 담긴 NFT를 발행한다.

---

## 4. 기술 스택

| 영역 | 기술 |
|---|---|
| Frontend | Next.js(React) · Chakra UI · NextUI · framer-motion · Spline |
| Backend | Firebase |
| Blockchain | Solidity · OpenZeppelin(ERC-20 · ERC-721) · web3.js · MetaMask SDK |

- **스마트 컨트랙트** · `Contract/token.sol`은 결제용 CT 토큰(ERC-20), `Contract/nft.sol`은 선물 NFT(ERC-721)다. 토큰 구매, 선물 충전, 충전 비율 조회, NFT 발행을 맡는다. 컨트랙트는 박범진이 작성했다.

---

## 5. 팀

| 이름 | 역할 | 맡은 일 |
|---|---|---|
| 이현진 | PM · Full-Stack | 서비스 흐름, 기능 상세, UX |
| 박범진 | Contract · PM · Full-Stack | 토큰 구매, NFT 발행 등 컨트랙트 |
| 최주연 | UI/UX · Full-Stack | 이미지, 애니메이션, 페이지 디자인 |

> 저장소의 커밋은 팀원 한 명의 계정으로 올라가 있다.

<details>
<summary><b>발표 자료 (11장)</b></summary>

![CELEBDAY 발표 자료 1/11](https://github.com/MotJa-Team/MotJa-Project/assets/107535534/bd772948-87ae-4892-8f67-be823e79d03d)
![CELEBDAY 발표 자료 2/11](https://github.com/MotJa-Team/MotJa-Project/assets/107535534/61820dce-c903-490c-b56b-9a70982e38ea)
![CELEBDAY 발표 자료 3/11](https://github.com/MotJa-Team/MotJa-Project/assets/107535534/e2e92c07-b782-4c00-933e-f9bf410e18f7)
![CELEBDAY 발표 자료 4/11](https://github.com/MotJa-Team/MotJa-Project/assets/107535534/89817046-9599-481b-adae-c7c88ca45d2e)
![CELEBDAY 발표 자료 5/11](https://github.com/MotJa-Team/MotJa-Project/assets/107535534/0bbe139c-2afa-4a70-9fdc-505c993425d0)
![CELEBDAY 발표 자료 6/11](https://github.com/MotJa-Team/MotJa-Project/assets/107535534/4b328e40-f7a7-4d65-bf4e-765b5bf067e7)
![CELEBDAY 발표 자료 7/11](https://github.com/MotJa-Team/MotJa-Project/assets/107535534/79a59853-7d59-4008-adc4-9cde4cc5ac3d)
![CELEBDAY 발표 자료 8/11](https://github.com/MotJa-Team/MotJa-Project/assets/107535534/ca214e73-43b5-4bb0-b413-0b84b55c4b45)
![CELEBDAY 발표 자료 9/11](https://github.com/MotJa-Team/MotJa-Project/assets/107535534/571acd37-38c5-4f1e-b5e9-1540ced60ae7)
![CELEBDAY 발표 자료 10/11](https://github.com/MotJa-Team/MotJa-Project/assets/107535534/07ee6f1a-c48d-4a7a-b5a4-aadaf525f51b)
![CELEBDAY 발표 자료 11/11](https://github.com/MotJa-Team/MotJa-Project/assets/107535534/dc4c878d-b0dd-430f-90e4-1d93d5713c66)

</details>
