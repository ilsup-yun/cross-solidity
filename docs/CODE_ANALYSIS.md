# Cross-Solidity 코드 분석 문서

## 개요

Cross-Solidity는 [Cross Framework](https://github.com/datachainlab/cross)의 Solidity 구현체로, 블록체인 간 원자적 트랜잭션(atomic cross-chain transaction)을 지원합니다. 이 프로젝트는 [yui-ibc-solidity](https://github.com/hyperledger-labs/yui-ibc-solidity) 위에 구축되어 IBC(Inter-Blockchain Communication) 프로토콜을 활용합니다.

### 주요 기능

1. **계약 레지스트리**: 개발자가 자신의 계약을 등록할 수 있는 기능
2. **Simple Commit 프로토콜**: 단순 커밋 프로토콜의 참여자(participant) 기능
3. **IBC 통합**: IBC 프로토콜을 통한 크로스체인 통신

## 아키텍처 개요

```
┌─────────────────────────────────────────────────────────────┐
│                    CrossSimpleModule                         │
│  (Simple Commit Protocol Implementation)                    │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────────┐  ┌──────────────────┐  ┌───────────────┐  │
│  │CrossModule  │  │SimpleContract    │  │TxAtomicSimple │  │
│  │             │  │Registry          │  │               │  │
│  │             │  │                  │  │               │  │
│  │- IBC Role   │  │- Module Mgmt    │  │- Packet       │  │
│  │- Callbacks  │  │                  │  │  Handling     │  │
│  └─────────────┘  └──────────────────┘  └───────────────┘  │
│         │                  │                     │           │
│         ▼                  ▼                     ▼           │
│  ┌─────────────┐  ┌──────────────────┐  ┌───────────────┐  │
│  │IBCKeeper    │  │ContractRegistry  │  │PacketHandler  │  │
│  └─────────────┘  └──────────────────┘  └───────────────┘  │
│                                                               │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
                  ┌───────────────────┐
                  │IContractModule    │
                  │(User Implementation)│
                  └───────────────────┘
```

## 핵심 컴포넌트

### 1. IContractModule (src/core/IContractModule.sol)

#### 목적
개발자가 Cross Framework를 사용하여 계약을 개발할 때 구현해야 하는 인터페이스입니다.

#### 주요 구성요소

```solidity
interface IContractModule {
    function onContractCall(
        CrossContext calldata context,
        bytes calldata callInfo
    ) external returns (bytes memory);
}
```

- **onContractCall**: Simple Commit 단계에서 호출되는 콜백 함수
  - `context`: 크로스체인 트랜잭션 컨텍스트 (txId, txIndex, signers)
  - `callInfo`: 트랜잭션별 호출 정보
  - 반환값: 실행 결과 (OnContractCall 이벤트로 방출됨)

#### CrossContext 구조체

```solidity
struct CrossContext {
    bytes txId;           // 트랜잭션 식별자
    uint8 txIndex;        // 트랜잭션 인덱스
    Account.Data[] signers; // 서명자 목록
}
```

#### 향후 확장 (주석 처리됨)
- `onContractPrepare`: 2PC(Two-Phase Commit)의 준비 단계
- `onCommit`: 2PC의 커밋 단계
- `onAbort`: 2PC의 중단 단계

### 2. CrossModule (src/core/CrossModule.sol)

#### 목적
IBC 모듈과 통합된 추상 기본 모듈로, 크로스체인 트랜잭션의 핵심 기능을 제공합니다.

#### 상속 구조
```
AccessControl (OpenZeppelin)
    ↓
IIBCModule
    ↓
IBCKeeper
    ↓
PacketHandler
    ↓
CrossModule
```

#### 주요 기능

1. **역할 기반 접근 제어**
   - `IBC_ROLE`: IBC 핸들러만 특정 함수를 호출할 수 있도록 제한
   - 모든 IBC 콜백 함수는 `IBC_ROLE` 검증 수행

2. **IBC 모듈 콜백 구현**

   a. **패킷 처리**
   ```solidity
   function onRecvPacket(Packet calldata packet, address relayer)
   ```
   - 수신된 패킷을 처리하고 acknowledgement 반환
   - `handlePacket()` 호출하여 실제 처리 위임

   b. **Acknowledgement 처리**
   ```solidity
   function onAcknowledgementPacket(
       Packet calldata packet,
       bytes calldata acknowledgement,
       address relayer
   )
   ```
   - 전송한 패킷의 acknowledgement 처리
   - `handleAcknowledgement()` 호출

   c. **타임아웃 처리**
   ```solidity
   function onTimeoutPacket(Packet calldata packet, address relayer)
   ```
   - 타임아웃된 패킷 처리
   - `handleTimeout()` 호출

3. **채널 라이프사이클 관리**
   - `onChanOpenInit`: 채널 초기화 시작
   - `onChanOpenTry`: 채널 연결 시도
   - `onChanOpenAck`: 채널 연결 확인
   - `onChanOpenConfirm`: 채널 연결 완료
   - `onChanCloseInit`: 채널 종료 시작
   - `onChanCloseConfirm`: 채널 종료 확인

#### 보안 고려사항
- 모든 IBC 콜백은 `IBC_ROLE` 검증을 통해 권한 없는 접근 차단
- Role 기반 접근 제어로 안전한 권한 관리

### 3. TxAtomicSimple (src/core/TxAtomicSimple.sol)

#### 목적
Simple Commit 프로토콜을 지원하는 트랜잭션 핸들러입니다.

#### 상속 관계
```
IBCKeeper + PacketHandler + ContractRegistry
    ↓
TxAtomicSimple
```

#### 주요 상수
```solidity
uint8 private constant TX_INDEX_PARTICIPANT = 1;
```
- Simple Commit 프로토콜에서 참여자의 인덱스 정의

#### 커스텀 에러
```solidity
error PayloadDecodeFailed();    // 페이로드 디코딩 실패
error UnexpectedTypeURL();      // 예상치 못한 타입 URL
error NotImplemented();         // 미구현 기능
```

#### 이벤트
```solidity
event OnContractCall(
    bytes indexed txId,
    uint8 indexed txIndex,
    bool indexed success,
    bytes ret
);
```
- 계약 호출 결과를 기록하는 이벤트
- `txId`: 트랜잭션 ID
- `txIndex`: 트랜잭션 인덱스
- `success`: 성공 여부
- `ret`: 반환값

#### 핵심 함수

1. **handlePacket(Packet memory packet)**

   패킷 처리 흐름:
   ```
   1. getModule() - 패킷에 해당하는 모듈 조회
   2. PacketData 디코딩
   3. Any 타입 페이로드 디코딩
   4. 타입 URL 검증 (/cross.core.atomic.simple.PacketDataCall)
   5. PacketDataCall 디코딩
   6. module.onContractCall() 실행
      ├─ 성공: COMMIT_STATUS_OK + 이벤트 발생
      └─ 실패: COMMIT_STATUS_FAILED + 이벤트 발생
   7. PacketAcknowledgementCall 반환
   ```

   - **try-catch 패턴**: 모듈 호출 실패 시 자동으로 실패 상태 반환
   - **CrossContext 생성**: txId, txIndex, signers를 포함한 컨텍스트 전달

2. **handleAcknowledgement()**
   - 현재 미구현 (`NotImplemented` 에러)
   - 향후 coordinator 기능 추가 시 구현 예정

3. **handleTimeout()**
   - 현재 미구현 (`NotImplemented` 에러)
   - 향후 타임아웃 처리 로직 추가 예정

4. **packPacketAcknowledgementCall()**
   - PacketAcknowledgementCall을 IBC acknowledgement 형식으로 인코딩
   - Protocol Buffers 형식 사용

#### 보안 특징
- Try-catch를 통한 안전한 외부 계약 호출
- 타입 URL 검증을 통한 페이로드 유효성 확인
- 실패 시 자동으로 FAILED 상태 반환하여 트랜잭션 중단 유도

### 4. ContractRegistry & SimpleContractRegistry

#### ContractRegistry (src/core/ContractRegistry.sol)

추상 계약으로 모듈 관리 인터페이스 정의:

```solidity
abstract contract ContractRegistry {
    function registerModule(IContractModule module) internal virtual;
    function getModule(Packet memory packet) internal virtual
        returns (IContractModule);
}
```

#### SimpleContractRegistry (src/core/SimpleContractRegistry.sol)

가장 단순한 레지스트리 구현:

```solidity
abstract contract SimpleContractRegistry is ContractRegistry {
    IContractModule internal contractModule;

    error ModuleAlreadyInitialized();
    error ModuleNotInitialized();
}
```

**특징:**
- 단일 모듈만 등록 가능
- 중복 등록 방지 (`ModuleAlreadyInitialized`)
- 미등록 상태 조회 방지 (`ModuleNotInitialized`)

**제약사항:**
- 하나의 모듈만 관리 가능
- 동적 모듈 교체 불가
- 패킷별 라우팅 불가

**향후 확장 가능성:**
- MultiContractRegistry: 여러 모듈 지원
- RoutingContractRegistry: 패킷 정보 기반 라우팅

### 5. PacketHandler (src/core/PacketHandler.sol)

#### 목적
IBC 패킷 및 acknowledgement 처리를 위한 추상 핸들러입니다.

```solidity
abstract contract PacketHandler {
    function handlePacket(Packet memory packet)
        internal virtual returns (bytes memory acknowledgement);

    function handleAcknowledgement(
        Packet memory packet,
        bytes memory acknowledgement
    ) internal virtual;

    function handleTimeout(Packet calldata packet) internal virtual;
}
```

**설계 철학:**
- 관심사의 분리: 패킷 처리 로직을 별도 계약으로 분리
- 유연성: 다양한 프로토콜(Simple Commit, 2PC 등) 지원 가능
- 확장성: 새로운 프로토콜 추가 용이

### 6. IBCKeeper (src/core/IBCKeeper.sol)

#### 목적
IBC 핸들러 참조를 관리하는 기본 계약입니다.

```solidity
abstract contract IBCKeeper {
    IIBCHandler internal immutable IBC_HANDLER;

    constructor(IIBCHandler handler_) {
        IBC_HANDLER = handler_;
    }

    function getIBCHandler() internal view returns (IIBCHandler) {
        return IBC_HANDLER;
    }
}
```

**특징:**
- `immutable` 키워드로 가스 최적화
- 배포 후 IBC 핸들러 변경 불가 (보안)
- 단순하고 효율적인 설계

### 7. CrossSimpleModule (src/core/CrossSimpleModule.sol)

#### 목적
Simple Commit 프로토콜의 완전한 구현체입니다.

#### 상속 체인
```
CrossModule
    ↓
SimpleContractRegistry
    ↓
TxAtomicSimple
    ↓
CrossSimpleModule
```

#### 생성자
```solidity
constructor(
    IIBCHandler ibcHandler_,
    IContractModule module,
    bool debugMode
) CrossModule(ibcHandler_)
```

**매개변수:**
- `ibcHandler_`: IBC 핸들러 인스턴스
- `module`: 등록할 사용자 계약 모듈
- `debugMode`: 디버그 모드 활성화 시 배포자에게 IBC_ROLE 부여

**디버그 기능:**
```solidity
if (debugMode) {
    _grantRole(IBC_ROLE, _msgSender());
}
```
- 테스트 시 IBC 핸들러 없이 직접 함수 호출 가능
- 프로덕션에서는 `false`로 설정 필수

#### 유틸리티 함수
```solidity
function getPacketAcknowledgementCall(
    PacketAcknowledgementCall.CommitStatus status
) public pure returns (bytes memory acknowledgement)
```
- 직렬화 디버깅 목적
- Acknowledgement 인코딩 검증

## 트랜잭션 흐름

### Simple Commit 프로토콜 흐름

```
Coordinator                Participant (CrossSimpleModule)
    │                              │
    │─────── Packet ──────────────>│
    │   (PacketDataCall)           │
    │                              │
    │                              ├─ 1. onRecvPacket()
    │                              ├─ 2. handlePacket()
    │                              ├─ 3. getModule()
    │                              ├─ 4. Decode Packet
    │                              ├─ 5. Validate TypeURL
    │                              ├─ 6. module.onContractCall()
    │                              │     │
    │                              │     ├─ Success: COMMIT_STATUS_OK
    │                              │     └─ Failure: COMMIT_STATUS_FAILED
    │                              │
    │<──── Acknowledgement ────────┤
    │   (PacketAcknowledgementCall)│
    │                              │
    │                              └─ 7. Emit OnContractCall Event
```

### 상세 단계 설명

1. **Packet 수신 (onRecvPacket)**
   - IBC 핸들러가 CrossModule의 onRecvPacket 호출
   - IBC_ROLE 검증 수행

2. **Packet 처리 (handlePacket)**
   - TxAtomicSimple의 handlePacket 실행
   - PacketData 디코딩

3. **모듈 조회 (getModule)**
   - SimpleContractRegistry에서 등록된 모듈 반환
   - 미등록 시 `ModuleNotInitialized` 에러

4. **Packet 디코딩**
   - PacketData → Any → PacketDataCall 순서로 디코딩
   - 각 단계에서 실패 시 에러 발생

5. **TypeURL 검증**
   - `/cross.core.atomic.simple.PacketDataCall` 확인
   - 불일치 시 `UnexpectedTypeURL` 에러

6. **Contract 호출 (onContractCall)**
   - 사용자 구현 모듈의 onContractCall 실행
   - CrossContext 전달 (txId, txIndex, signers)
   - Try-catch로 예외 처리

7. **이벤트 발생**
   - OnContractCall 이벤트 발생
   - 성공/실패 여부 및 반환값 기록

8. **Acknowledgement 반환**
   - PacketAcknowledgementCall 인코딩
   - IBC 핸들러로 반환

## 사용자 계약 개발 가이드

### 기본 구현 예시

```solidity
contract MyContract is IContractModule {
    function onContractCall(
        CrossContext calldata context,
        bytes calldata callInfo
    ) external override returns (bytes memory) {
        // 1. 서명자 검증
        require(context.signers.length > 0, "No signers");

        // 2. 비즈니스 로직 실행
        // callInfo를 디코딩하여 필요한 작업 수행

        // 3. 실패 시 revert
        // revert("Operation failed");

        // 4. 성공 시 결과 반환
        return abi.encode("Success");
    }
}
```

### MockCrossContract 분석 (src/example/MockCrossContract.sol)

```solidity
contract MockCrossContract is IContractModule {
    function onContractCall(
        CrossContext calldata context,
        bytes calldata callInfo
    ) external override returns (bytes memory) {
        // 서명자 검증
        require(context.signers.length == 1, "signers length must be 1");

        // 인증 모드 확인
        require(
            context.signers[0].auth_type.mode ==
            AuthType.AuthMode.AUTH_MODE_CHANNEL,
            "auth mode must be CHANNEL"
        );

        // 계정 ID 확인
        require(
            keccak256(context.signers[0].id) ==
            keccak256(abi.encodePacked("tester")),
            "unexpected account ID"
        );

        // callInfo 검증 및 처리
        require(callInfo.length == 1, "the length of callInfo must be 1");
        if (callInfo[0] == 0x01) {
            return bytes("mock call succeed");
        } else {
            revert("callInfo must be 0x01");
        }
    }
}
```

### 개발 시 주의사항

1. **Revert 처리**
   - 예상치 못한 호출에는 반드시 revert 수행
   - Revert 시 coordinator가 트랜잭션 중단 요청
   - 명확한 에러 메시지 제공

2. **서명자 검증**
   - `context.signers`를 통한 권한 확인
   - 인증 모드 검증 (`AUTH_MODE_CHANNEL`, `AUTH_MODE_LOCAL` 등)
   - 계정 ID 확인

3. **callInfo 디코딩**
   - 애플리케이션별 프로토콜 정의
   - 안전한 디코딩 로직 구현
   - 잘못된 데이터에 대한 방어 코드

4. **상태 변경**
   - Simple Commit은 원자성 보장
   - 실패 시 자동으로 상태 롤백
   - 외부 계약 호출 시 재진입 공격 주의

5. **가스 최적화**
   - 불필요한 저장소 읽기/쓰기 최소화
   - 이벤트 발생은 프레임워크가 처리
   - 효율적인 데이터 구조 사용

6. **반환값 활용**
   - 반환값은 OnContractCall 이벤트로 방출
   - Coordinator가 결과를 수집하여 활용
   - 필요한 정보만 인코딩하여 반환

## 배포 가이드

### 배포 스크립트 예시 (script/DeployAll.s.sol)

```solidity
// 1. 사용자 계약 배포
MockCrossContract mockContract = new MockCrossContract();

// 2. CrossSimpleModule 배포
CrossSimpleModule crossModule = new CrossSimpleModule(
    ibcHandler,      // IBC 핸들러 주소
    mockContract,    // 사용자 계약
    false            // debugMode (프로덕션은 false)
);

// 3. IBC 채널 설정 (별도 과정)
// - 채널 생성
// - 포트 바인딩
// - 핸드셰이크 완료
```

### 배포 순서

1. **의존성 배포**
   - IBC 핸들러 배포 또는 주소 확인
   - 필요한 라이브러리 배포

2. **사용자 계약 배포**
   - IContractModule 구현체 배포
   - 초기화 매개변수 설정

3. **CrossSimpleModule 배포**
   - IBC 핸들러 주소 전달
   - 사용자 계약 주소 전달
   - 디버그 모드 설정 (테스트: true, 프로덕션: false)

4. **IBC 채널 설정**
   - 채널 생성 및 핸드셰이크
   - 포트 바인딩 확인
   - 연결 테스트

5. **권한 설정 확인**
   - IBC_ROLE이 IBC 핸들러에만 부여되었는지 확인
   - 디버그 모드가 비활성화되었는지 확인

## 보안 고려사항

### 1. 접근 제어

**IBC_ROLE 보호**
```solidity
require(hasRole(IBC_ROLE, _msgSender()), "caller must have the IBC role");
```
- 모든 IBC 콜백에서 역할 검증
- IBC 핸들러만 호출 가능
- 권한 없는 패킷 주입 방지

**디버그 모드 주의**
```solidity
if (debugMode) {
    _grantRole(IBC_ROLE, _msgSender());
}
```
- 프로덕션에서는 반드시 `false` 설정
- 디버그 모드 활성화 시 배포자가 IBC 함수 직접 호출 가능
- 보안 위험 증가

### 2. 재진입 공격 방어

**Try-Catch 패턴**
```solidity
try module.onContractCall(...) returns (bytes memory ret) {
    // 성공 처리
    emit OnContractCall(..., true, ret);
} catch (bytes memory) {
    // 실패 처리
    emit OnContractCall(..., false, new bytes(0));
}
```
- 외부 계약 호출 후 상태 변경 최소화
- Checks-Effects-Interactions 패턴 준수
- 이벤트 발생 전 슬리서 비활성화 주석 사용

### 3. 입력 검증

**TypeURL 검증**
```solidity
if (sha256(bytes(anyPayload.type_url)) !=
    sha256(bytes("/cross.core.atomic.simple.PacketDataCall"))) {
    revert UnexpectedTypeURL();
}
```
- 예상된 타입만 처리
- 잘못된 페이로드 거부
- SHA256 해시 비교로 가스 절약

**Payload 디코딩 검증**
```solidity
PacketData.Data memory pd = PacketData.decode(packet.data);
if (pd.payload.length == 0) revert PayloadDecodeFailed();
```
- 빈 페이로드 거부
- 디코딩 실패 시 명확한 에러

### 4. 불변성 활용

**Immutable 변수**
```solidity
IIBCHandler internal immutable IBC_HANDLER;
```
- 배포 후 변경 불가
- 가스 최적화
- 예측 가능한 동작

### 5. 에러 처리

**커스텀 에러**
```solidity
error PayloadDecodeFailed();
error UnexpectedTypeURL();
error NotImplemented();
```
- Gas 효율적인 에러 처리
- 명확한 에러 메시지
- 디버깅 용이

### 6. 사용자 계약 보안

**필수 검증 항목:**
1. 서명자 검증
2. 권한 확인
3. callInfo 파싱 및 검증
4. 비즈니스 로직 검증
5. 재진입 공격 방어
6. 정수 오버플로우/언더플로우 방지 (Solidity 0.8.x 자동 처리)

## 테스트 전략

### 단위 테스트

프로젝트는 Foundry를 사용한 포괄적인 테스트를 포함합니다:

1. **TxAtomicSimple.t.sol**
   - 패킷 처리 테스트
   - Success/Failure 시나리오
   - 이벤트 발생 검증

2. **SimpleContractRegistry.t.sol**
   - 모듈 등록 테스트
   - 중복 등록 방지 테스트
   - 미등록 모듈 조회 테스트

3. **MockCrossContract.t.sol**
   - 사용자 계약 테스트
   - 서명자 검증 테스트
   - callInfo 처리 테스트

4. **IBCKeeper.t.sol**
   - IBC 핸들러 관리 테스트

5. **CrossSimpleModule.t.sol**
   - 통합 테스트
   - 엔드-투-엔드 흐름 테스트

6. **CrossModule.t.sol**
   - IBC 콜백 테스트
   - 접근 제어 테스트

### 테스트 실행

```bash
# 모든 테스트 실행
forge test

# 특정 테스트 실행
forge test --match-test testOnContractCallSuccess

# 가스 리포트
forge test --gas-report

# 커버리지
forge coverage
```

### 정적 분석

```bash
# Slither 실행
make slither

# Solhint 실행
npm run lint:sol
```

## 가스 최적화

### 1. Immutable 변수 사용
```solidity
IIBCHandler internal immutable IBC_HANDLER;
```
- 스토리지 대신 바이트코드에 삽입
- 읽기 연산 가스 절약

### 2. 커스텀 에러 사용
```solidity
error PayloadDecodeFailed();  // 가스 절약
// vs
require(condition, "Payload decode failed");  // 가스 비효율
```

### 3. 단일 모듈 레지스트리
```solidity
IContractModule internal contractModule;  // 단일 슬롯
```
- 복잡한 매핑 대신 단일 변수 사용
- 간단한 유스케이스에 최적화

### 4. Packed 인코딩
- Protocol Buffers 사용으로 효율적인 직렬화
- 불필요한 패딩 제거

### 5. 이벤트 최적화
```solidity
event OnContractCall(
    bytes indexed txId,
    uint8 indexed txIndex,
    bool indexed success,
    bytes ret
);
```
- 중요한 필드만 indexed
- 로그 검색 효율성과 가스 비용 균형

## 프로토콜 버퍼 통합

### 생성된 파일

1. **Auth.sol** (src/proto/cross/core/auth/Auth.sol)
   - `Account`: 계정 정보
   - `AuthType`: 인증 타입 (CHANNEL, LOCAL 등)

2. **AtomicSimple.sol** (src/proto/cross/core/atomic/simple/AtomicSimple.sol)
   - `PacketData`: IBC 패킷 데이터
   - `PacketDataCall`: 계약 호출 데이터
   - `PacketAcknowledgementCall`: 응답 데이터
   - `Header`, `HeaderField`: 메타데이터

### 코드 생성

```bash
# solidity-protobuf 사용
# https://github.com/datachainlab/solidity-protobuf
# 커밋: 3def6706178e5407497f3d01b8f0ceb17b32108d

solidity-protobuf --proto_path=proto \
    --solidity_out=src/proto \
    proto/cross/core/auth/auth.proto
```

### Proto 정의 위치
```
proto/
└── cross/
    └── core/
        ├── auth/
        │   └── auth.proto
        └── atomic/
            └── simple/
                └── atomic_simple.proto
```

## 향후 개발 방향

### 1. Coordinator 기능

현재 Participant 기능만 구현되어 있으며, 향후 Coordinator 기능이 추가될 예정입니다:

```solidity
// 향후 구현 예정
abstract contract TxAtomicSimpleCoordinator {
    function initiateTx(...) external;
    function handleAcknowledgement(...) internal override;
    function handleTimeout(...) internal override;
}
```

### 2. Two-Phase Commit (2PC)

IContractModule에 주석 처리된 함수들:

```solidity
interface IContractModule {
    function onContractPrepare(...) external returns (bytes memory);
    function onCommit(...) external;
    function onAbort(...) external;
}
```

2PC 프로토콜 지원 시:
- Prepare 단계: 트랜잭션 준비 및 검증
- Commit 단계: 최종 커밋
- Abort 단계: 트랜잭션 중단 및 롤백

### 3. Multi-Contract Registry

```solidity
contract MultiContractRegistry is ContractRegistry {
    mapping(bytes => IContractModule) modules;

    function registerModule(bytes calldata key, IContractModule module);
    function getModule(Packet memory packet)
        returns (IContractModule);
}
```

- 여러 모듈 등록 지원
- 패킷 정보 기반 라우팅
- 동적 모듈 관리

### 4. 고급 인증 메커니즘

- Signature 검증 강화
- Multi-sig 지원
- Threshold 서명
- 다양한 인증 모드 확장

### 5. 가스 최적화

- 배치 처리 지원
- 더 효율적인 인코딩
- 스토리지 최적화
- L2 친화적 설계

## 개발 환경 설정

### 요구사항

```json
{
  "solidity": "^0.8.20",
  "foundry": "latest",
  "node": ">=16.0.0",
  "npm": ">=8.0.0"
}
```

### 설치

```bash
# 의존성 설치
npm ci

# Foundry 업데이트
foundryup

# Git hooks 설정
npm run prepare
```

### 개발 도구

1. **Foundry**
   - forge: 컴파일, 테스트, 배포
   - cast: 블록체인 상호작용
   - anvil: 로컬 테스트넷

2. **정적 분석**
   - Slither: 취약점 탐지
   - Solhint: 코드 스타일 검사

3. **IDE 지원**
   - VSCode Solidity 확장
   - Hardhat for VSCode

### 코딩 스타일

프로젝트는 .solhint.json에 정의된 규칙을 따릅니다:

```bash
# 린트 실행
npm run lint:sol

# 자동 수정 (가능한 경우)
npm run lint:sol:fix
```

주요 규칙:
- 4 스페이스 들여쓰기
- 함수 순서: constructor, external, public, internal, private
- NatSpec 주석 권장
- 가스 최적화 주석 (`// solhint-disable-next-line gas-small-strings`)

## 참고 자료

### 공식 문서
- [Cross Framework](https://github.com/datachainlab/cross)
- [yui-ibc-solidity](https://github.com/hyperledger-labs/yui-ibc-solidity)
- [IBC Protocol](https://github.com/cosmos/ibc)

### 개발 도구
- [Foundry Book](https://book.getfoundry.sh/)
- [Solidity Documentation](https://docs.soliditylang.org/)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts/)

### 코드 생성
- [solidity-protobuf](https://github.com/datachainlab/solidity-protobuf)
- [Protocol Buffers](https://developers.google.com/protocol-buffers)

## 라이센스

이 프로젝트는 Apache-2.0 라이센스 하에 배포됩니다.

## 기여 가이드

1. Fork 및 Clone
2. Feature 브랜치 생성
3. 코드 작성 및 테스트
4. 린트 및 정적 분석 통과
5. Pull Request 제출

### 코드 리뷰 체크리스트

- [ ] 모든 테스트 통과
- [ ] 가스 최적화 고려
- [ ] 보안 취약점 검토
- [ ] 명확한 주석 및 문서
- [ ] Solhint 규칙 준수
- [ ] Slither 경고 해결

## 문의 및 지원

- GitHub Issues: 버그 리포트 및 기능 요청
- GitHub Discussions: 질문 및 토론
- Pull Requests: 기여 환영

---

**작성일:** 2025-11-05
**버전:** 1.0.0
**작성자:** Claude Code Analysis
