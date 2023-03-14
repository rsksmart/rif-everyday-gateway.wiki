# DeFi Gateway Documentation

```mermaid
classDiagram
    IGatewayAccessControl <|-- GatewayAccessControl
    IOwnable <|-- InitializableOwnable
    OpenZeppelin_ERC1967Proxy <|-- FeeManager
    OpenZeppelin_UUPSUpgradeable <|-- FeeManagerLogicV1
    InitializableOwnable <|-- FeeManagerLogicV1
    IFeeManager <|-- FeeManagerLogicV1
    FeeManagerStorageV1 <|-- FeeManagerLogicV1
    IOwnable <|-- IRIFGateway
    OpenZeppelin_ERC1967Proxy <|-- RIFGateway
    IRIFGateway <|-- RIFGatewayLogicV1
    OpenZeppelin_UUPSUpgradeable <|-- RIFGatewayLogicV1
    InitializableOwnable <|-- RIFGatewayLogicV1
    SubscriptionReporter <|-- RIFGatewayLogicV1
    RIFGatewayStorageV1 <|-- RIFGatewayLogicV1
    ISubscriptionReporter <|-- SubscriptionReporter
    OpenZeppelin_IERC165 <|-- IService
    IService <|-- Service
    OppenZeppelin_Ownable <|-- Service
    Service <|-- LendingService
    ILendingService <|-- LendingService
    Service <|-- BorrowService
    IBorrowService <|-- BorrowService
    OppenZeppelin_Ownable <|-- ServiceTypeManager
    OppenZeppelin_ERC165Storage <|-- ServiceTypeManager
    IForwarder <|-- SmartWallet
    OppenZeppelin_ReentrancyGuard <|-- SmartWallet
    ISmartWalletFactory <|-- SmartWalletFactory
    
    class IOwnable{
      +transferOwnership(address newOwner)
      +owner() address
    }
    class IGatewayAccessControl{
      +changeOwner(address newOwner)
      +isOwner(address owner) bool
      +addLowLevelOperator(address lowOperator)
      +removeLowLevelOperator(address lowOperator)
      +isLowLevelOperator(address lowOperator) bool
      +addHighLevelOperator(address highOperator)
      +removeHighLevelOperator(address highOperator)
      +isHighLevelOperator(address highOperator) bool
      +addFinancialOwner(address financialOwner)
      +removeFinancialOwner(address financialOwner)
      +isFinancialOwner(address financialOwner) bool
      +addFinancialOperator(address financialOperator)
      +removeFinancialOperator(address financialOperator)
      +isFinancialOperator(address financialOperator)
    }
    class InitializableOwnable{
      -bool _initialized
      -address _owner
      -uint256[10] __gap
      +initialize()
      +owner() address
      -_checkOwner()
      +transferOwnership
    }
    class IFeeManager{
      +getBalance(address beneficiary) uint256
      +getDebtBalance(address debtor) uint256
      +getDebtBalanceFor(address debtor, address beneficiary) uint256
      +withdraw(uint256 amount, address 
      +chargeFee(address debtor, address beneficiary)
      +pay()
      +payInBehalfOf(address debtor)beneficiary)+transferOwnership(address newOwner)
      +getGatewayFeesOwner() address
      +setRIFGateway(IRIFGateway rifGateway)
      +getRIFGateway()
    }
    class FeemanagerLogicV1{
      -_authorizeUpgrade(address newImplementation)
      +initialize()
      -_pay(address debtor)
      -_payBeneficiaries(address debtor, uint256 funds) uint256
      -_payOwner(address debtor, uint256 funds) uint256
    }
    class FeeManagerStorageV1 {
      -uint256 _fixedOwnerFee
      -uint256 _fixedBeneficiaryFee
      -address feesOwner
      -IRIFGateway _rifGateway
      -mapping(address => address[]) _creditors
      -mapping(bytes32 => uint256) _amounts
      mapping(address => uint256) _funds
    }
    class IRIFGateway {
      +addService(Service service)
      +getServicesAndProviders() (Service[], Provider[])
      +requestValidation(address provider)
      +validateProvider(address provider)
      +removeService(Service service)
      +getAccessControl() IGatewayAccessControl
    }
    class Subscription {
      +address service
      +uint256 listingId
    }
    class ISubscriptionReporter {
      +subscribe(address subscriber, address service, uint256 listingId, address wallet)
      +getSubscriptions(address subscriber) Subscription[]
      +feeManager() IFeeManager
    }
    class RIFGatewayLogicV1 {
      -_authorizeUpgrade(address newImplementation)
      +initialize(address serviceTypeManagerAddr, address gatewayAccessControlAddr, address feeManagerAddr)
      -_addProviderIfNotExists(address provider)
      -_checkIfProviderIsAlreadyValidated(address provider)
    }
    class RIFGatewayStorageV1 {
      -Provider[] _providers
      -mapping(address => uint256) _providerIndexes
      -ServiceTypeManager _serviceTypeManager
      -IGatewayAccessControl _accessControl
      -Service[] _allServices
      -mapping(address => bool) _uniqueServices
      -bytes4 _INTERFACE_ID_ERC165 = 0x01ffc9a7
    }
    class SubscriptionReporter{
      +mapping(address => Subscription[]) subscriptions
      +IFeeManager feeManager
      -uint256[10] __gap
      +initialize(address feeManagerAddr)
    }
    class IService {
      +addListing(ServiceListing listing) uint256
      +disableListing(uint256 listingId)
      +getListing(uint256 listingId) ServiceListing
      +getListingsCount() uint256
      +updateListing(ServiceListing listing)
      +getBalance(address currency) uint256
      +currentLiquidity(uint256 listingId) uint256
      +addLiquidity(uint256 amount, uint256 listingId)
      +removeLiquidity(uint256 amount, uint256 listingId)
      +serviceProviderName() string
      +serviceType() bytes4
    }
    class Service {
      +bytes4 serviceType
      +string serviceProviderName
      +mapping(uint256 => ServiceListing) listings
      -uint256 _listingCounter
      -address _rifGateway
      -_onlyValidListingArgs(uint256 listingId, uint256 amount)
      -_addLiquidityInternal(uint256 amount, uint256 listingId)
      -_removeLiquidityInternal(uint256 amount, uint256 listingId)
    }
    class ServiceListing {
      +uint256 id
      +uint256 minAmount
      +uint256 maxAmount
      +uint256 minDuration
      +uint256 maxDuration
      +uint256 interestRate
      +address collateralCurrency
      +address currency
      +PayBackOption payBackOption
      +bool enabled
      +string name
      +address owner
    }
    class Provider {
      +address provider
      +bool validated
    }
    class ILendingService {
      +lend(IForwarder.MetaTransaction mtx, uint256 amount, uint256 listingId, address wallet)
      +withdraw(IForwarder.MetaTransaction mtx, uint256 listingId)
    }
    class IBorrowService{
      +borrow(IForwarder.MetaTransaction mtx, uint256 amount, uint256 duration, uint256 listingId, address wallet)
      +pay(IForwarder.MetaTransaction mtx, uint256 amount, uint256 listingId)
      +withdraw(IForwarder.MetaTransaction mtx, uint256 listingId)
      +calculateRequiredCollateral(uint256 listingId, uint256 amountToBorrow) uint256
      +getCollateralBalance(uint256 listingId) uint256
    }
    class ServiceTypeManager {
      +addServiceType(bytes4 newServiceInterfaceId)
    }
    class ForwardRequest {
      +address from
      +uint256 nonce
      +address executor
    }
    class MetaTransaction {
      +ForwardRequest req
      +bytes sig
    }
    class IForwarder {
      +nonce() uint256
      +verify(ForwardRequest forwardRequest, bytes signature)
      +execute(IForwarder.MetaTransaction mtx, bytes data, address to, address currency) (bool, bytes)
    }
    class ISmartWalletFactory {
      +createUserSmartWallet(address owner)
      +getSmartWalletAddress(address owner) address
      +getSmartWallet(address owner) SmartWallet
    }
    class RSKAddrValidator {
      +checkPKNotZero(address addr) bool
      +safeEquals(address addr1, address addr2) bool
    }
    class SmartWallet {
      +uint256 nonce
      +bytes32 DATA_VERSION_HASH
      +bytes32 domainSeparator
      -uint256 _currentBlockForNonce
      -_buildDomainSeparator()
      +getDomainSeparator() bytes32
      -_encodedDomainSeparator() bytes32
      -_setOwner(address owner)
      -_getOwner() bytes32
      -_forwardTokensIfAny(address to, address currency) bool
      -_getChainID() uint256
      -_verifyNonce(ForwardRequest req)
      -_verifySig(ForwardRequest req, bytes sig)
      -_getEncoded(ForwardRequest req)
      +receive()
    }
    class SmartWalletFactory {
      -_getBytecode(address owner) bytes
      -_deploy(address owner, bytes32 salt) address
    }
```

## Glossary: 
- **Wallet Provider:** An application that enables users to interact with web3 applications, i.g. create transactions in the RSK blockchain for transfering RBTC, execute smart contracts functions, send tokens, etc.
- **Service Provider:** Protocols compatible with the RSK Blockchain that allow users to consume DeFi services. i.g. Lending and borrowing protocols.

## Supported Services
- Lending 
- Borrowing

## Smart Wallet
Given the limitation of having a single common interface for all the service providers the RIF DeFi Gateway uses an intermediary smart wallet between users and service providers, that enables to relay and execute transactions on behalf of the EOA account 

## User Identities (Smart Wallets)
Each user 

## Wallet Provider Integration
The role of the wallet provider is to list all the services from the RIF DeFi Gateway and consume them through the single common interface given for the service type.

### Operations

#### Retrieve Services

```mermaid
sequenceDiagram
    actor User as Everyday DeFi User    
    participant WP     as Wallet Provider
    participant RDG    as RIF DeFi Gateway
    participant SP     as Service Provider
    User->>WP: List services
    WP->>RDG: getServicesAndProviders()
    RDG-->>WP: List of services addresses and providers
    WP->>User: List and filter allowed service providers
```


#### Lending Services

```mermaid
sequenceDiagram
    actor User as Everyday DeFi User    
    participant WP     as Wallet Provider
    participant RDG    as RIF DeFi Gateway
    participant SP     as Service Provider
    alt Lending Service Consumption
        User->>WP: Consume lending service
        WP->>SP: Execute "Lend" function on behalf o the user
        SP->>RDG: Notify that a service was consumed
        RDG->>FM: Account for execution fees
        SP->>SP: Emits lending consumption event
    else Lending Service: Check Status
        User->>WP: Check lending service status
        WP->>SP: Execute "getBalance" function on behalf o the user
        SP-->>WP: Returns current user's balance
        WP-->>User: Display current balance
    else Lending Service: Withdraw
        User->>WP: Withdraws tokens from the lending service
        WP->>SP: Execute "withdraw" function on behalf o the user
        SP->>SP: Emits withdraw event 
    end
```

- Borrowing Services

```mermaid
sequenceDiagram
    actor User as Everyday DeFi User    
    participant WP     as Wallet Provider
    participant RDG    as RIF DeFi Gateway
    participant SP     as Service Provider
    alt Lending Service Consumption
        User->>WP: Consume lending service
        WP->>SP: Execute "Borrow" function on behalf o the user
        SP->>RDG: Notify that a service was consumed
        RDG->>FM: Account for execution fees
        SP->>SP: Emits lending consumption event
    else Lending Service: Check Status
        User->>WP: Check lending service status
        WP->>SP: Execute "getBalance" function on behalf o the user
        SP-->>WP: Returns current user's balance
        WP-->>User: Display current balance
    else Lending Service: Pay
        User->>WP: Pays tokens to the lending service
        WP->>SP: Execute "pay" function on behalf of the user
        SP->>SP: Emits pay event 
    else Lending Service: Withdraw
        User->>WP: Withdraws tokens from the lending service
        WP->>SP: Execute "withdraw" function on behalf of the user
        SP->>SP: Emits withdraw event 
    end
```

### Service consumption
The RIF DeFi Gateway uses intermerdiary 

## Service Provider Integration
The Service Provider will be able to list their services into de DeFi RIF Gateway, accessing users from wallet providers.

- Integration lifecycle for a service provider
...*sequenceDiagram*
### Borrow Service:

# Borrow Provider Integration

This Solidity interface contains functions related to the Borrow Service, a service that allows users to borrow tokens from a Service Provider through the RIF DeFi Gateway. The functions include borrowing tokens, paying back borrowed tokens, withdrawing tokens from the borrowing service, calculating the required collateral for a borrow, and checking the balance of a currency.

## Integration Description

The RIF DeFi Gateway allows Service Providers to offer their lending services to Everyday DeFi Users. To be listed on the RIF DeFi Gateway, Service Providers must implement the Borrow Service which consists of the following main functions:

* **Borrow Function:** This function allows users to borrow tokens from the Service Provider. To execute this function, the user must provide a valid MetaTransaction, specify the amount and duration of the loan, the listing ID and the wallet address where the borrowed tokens will be deposited.
* **Pay Function:** This function allows users to pay back the borrowed tokens to the Service Provider. To execute this function, the user must provide a valid MetaTransaction, specify the amount to be paid and the listing ID.
* **Withdraw Function:** This function allows users to withdraw their deposited tokens from the Service Provider. To execute this function, the user must provide a valid MetaTransaction and the listing ID.
* **Calculate Required Collateral Function:** This function allows users to calculate the required collateral for the loan. This function takes the listing ID and the amount to be borrowed as input and returns the required amount of collateral.
* **Get Balance Function:** This function allows users to check their balance with the Service Provider for a given currency.

A MetaTransaction is a data structure that encapsulates a transaction request and the corresponding signature. This is used to facilitate gasless transactions for the user.

Please refer to the Borrow Service implementation of Tropykus as an example of how to implement these functions on your lending service. Once your lending service has been implemented, it will be listed on the RIF DeFi Gateway for Everyday DeFi Users to access.

Service Provider must implement [Borrow Service](https://github.com/rsksmart/rif-everyday-gateway/blob/main/contracts/services/BorrowService.sol) in order to be listed on RIF DeFi Gateway, this are it main functions. ex: [Tropykus borrow service implementation](https://github.com/rsksmart/rif-everyday-gateway/blob/main/contracts/tropykus/TropykusBorrowingService.sol)
```solidity
function borrow(
    IForwarder.MetaTransaction calldata mtx,
    uint256 amount,
    uint256 duration,
    uint256 listingId,
    address wallet
) public payable virtual;

function pay(
    IForwarder.MetaTransaction calldata mtx,
    uint256 amount,
    uint256 listingId
) public payable virtual;

function withdraw(
    IForwarder.MetaTransaction calldata mtx,
    uint256 listingId
) public virtual;

function calculateRequiredCollateral(
    uint256 listingId,
    uint256 amountToBorrow
) external view virtual returns (uint256 amountToLend);

function getBalance(address currency) external view returns (uint256);
```

```solidity
struct MetaTransaction {
    ForwardRequest req;
    bytes sig;
}

struct ForwardRequest {
    address from;
    uint256 nonce;
    address executor;
}
````

## Lending Service:

The [Lending Service](https://github.com/rsksmart/rif-everyday-gateway/blob/main/contracts/services/LendingService.sol) is a smart contract that must be implemented by service providers in order to be listed on RIF DeFi Gateway. It allows users to lend their digital assets and earn interest. The Lending Service has the following main functions:

- **`lend`**: Allows users to lend a specified amount of a digital asset to a listing identified by its listing ID. This function requires a MetaTransaction object that includes the necessary parameters for the transaction to be executed. Additionally, the function requires the amount to be lent, the listing ID, and the user's wallet address.
- **`withdraw`**: Allows users to withdraw their lent assets from a listing identified by its listing ID. This function requires a MetaTransaction object that includes the necessary parameters for the transaction to be executed. Additionally, the function requires the listing ID.
- **`getBalance`**: Allows users to check the balance of a specified digital asset in the Lending Service.

```solidity
function lend(
    IForwarder.MetaTransaction calldata mtx,
    uint256 amount,
    uint256 listingId,
    address wallet
) external payable;

function withdraw(
    IForwarder.MetaTransaction calldata mtx,
    uint256 listingId
) external;

function getBalance(address currency) external view returns (uint256);
```

The Lending Service is designed to work with different service providers, each with their own implementation. For example, Tropykus is a service provider that implements the Lending Service available [here](https://github.com/rsksmart/rif-everyday-gateway/blob/main/contracts/tropykus/TropykusLendingService.sol).

The Lending Service Mermaid diagram shows the relationships between the Lending Service, the Forwarder, and the Tropykus service provider. The Forwarder is a smart contract that relays transactions from users to the Lending Service and vice versa.

To use the Lending Service, users must first connect to a Wallet Provider, and approve the necessary digital assets for use in the Lending Service. Users can then interact with the Lending Service through a client interface, such as a dApp or a web application, that utilizes the Lending Service's functions.

Overall, the Lending Service provides a secure and decentralized way for users to earn interest on their digital assets through lending.




## Final user lifecycle per service (Borrowing / Lending)
 - List all services from a wallet provider
 - Sign transaction and consume service
 - Check status of service consumption
 - Repay / Withdraw savings

