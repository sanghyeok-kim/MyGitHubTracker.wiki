
### 배경 - 클린 아키텍처에서 UseCase(Domain) 계층과 Service(Data) 계층
UseCase 계층과 Service 계층은 서로 다른 책임을 갖습니다.  
UseCase 계층은 비즈니스 로직을 담당하며, 그에 따른 Entity를 관리합니다.  
반면 Service 계층은 실제 데이터를 처리하며, 네트워크 요청, 데이터베이스 연산 등을 수행하기 위한 DTO(데이터 전송 객체)를 관리합니다.

클린 아키텍처에서는 계층 사이의 결합도를 낮추는 것이 중요합니다.  
이는 각 계층이 자신의 책임에만 집중하도록 하고, 한 계층의 변경이 다른 계층에 영향을 미치지 않게 하기 위함입니다.  
이를 위해, UseCase와 Service 계층 사이에는 일반적으로 Interface(Protocol)를 사용하여 추상화 레벨에서 연결합니다.

이렇게 하면 Service 계층의 데이터 형식이 변경되더라도,  
UseCase 계층은 Interface나 Protocol을 통해 데이터를 받아들이므로 직접적인 영향을 받지 않습니다.  
이는 또한 UseCase 계층이 Service 계층에 대해 알아야 하는 정보를 최소화하며, 각 계층의 독립성을 보장합니다.

<br>
<br>

### 문제 상황 - DTO가 Entity 객체를 직접 의존

일반적으로 클린 아키텍처를 사용할 때 DTO를 Entity로 변환하는 로직은 아래와 같습니다.
```swift
// MARK: - Mappings to Domain
extension MoviesResponseDTO {
    func toDomain() -> MoviesPage {
        return .init(
            page: page,          
            totalPages: totalPages,
            movies: movies.map { $0.toDomain() }
        )
    }
}
```
이 경우 '의존성의 방향이 Service 계층에서 UseCase 계층으로 향한다'는 점에서 클린 아키텍처의 원칙에 위배되지는 않으나,  
DTO가 Entity 타입을 직접적으로 의존하므로 계층 사이에 강한 결합이 발생한다는 문제가 있습니다.

또한 '책임'에 대한 고민도 해 볼 수 있습니다. 
 
DTO 타입이 '자신을 Entity 타입으로 변환 시키는 것'에 대한 책임을 가져도 될까? 라는 의문이 들었습니다.  
저는 각 계층의 타입들이 순수하게 자신의 책임에만 집중하게 만들고 싶었습니다.  

<br>
<br>

### 해결 - DataMapper 타입 구현

이러한 문제를 해결하기 위해,  
Service 계층의 DTO를 UseCase 계층에서 사용되는 Entity로 변환할 수 있는 DataMapper 프로토콜 타입을 별도로 구현했습니다.
```swift
protocol DataMapper {
    associatedtype Input
    associatedtype Output

    func transform(_ input: Input) -> Output
}
```
DataMapper는 DTO와 Entity 사이의 변환을 캡슐화하므로, 이 두 타입 사이의 결합도를 느슨하게 만들어줄 수 있습니다.  
또한 변환 작업에 대한 단일 책임을 갖는 별도의 타입으로서의 역할을 수행하게 됩니다.

<br>
<br>

### 문제 상황 - 프로토콜에 연관 타입이 포함되어 컴파일 타임에 타입 추론 불가

하지만 이렇게 프로토콜만으로는 프로젝트에 적용할 수 없었습니다.  
 
DataMapper를 채택한 타입의 연관 타입은 런타임에 결정되지만,  
저의 경우 의존성 주입을 위한 DI Container를 사용하므로  
컴파일 타임(의존성을 register하는 시점)에 이미 타입이 결정되어 있어야 하기 때문입니다. 
 
```swift
struct UserDataMapper: DataMapper {
    func transform(_ userDTO: UserDTO) -> UserEntity {
        return UserEntity(
            loginID: userDTO.login,
            // ... 생략 ...
        )
    }
}
```
```swift
Container.shared.register(service: DataMapper.self) { UserDataMapper() } 
// Error: Protocol 'DataMapper' can only be used as a generic constraint because it has Self or associated type requirements
```

이처럼 연관 타입이 있는 프로토콜은 컴파일 타임에 구체적으로 어떤 타입인지 결정되지 않습니다.  
따라서 컴파일 타임에 할당을 위한 메모리 크기 등을 정할 수 없고,  
변수, 함수의 매개변수 또는 반환 타입 등으로 사용할 수 없습니다.  

즉, 연관 타입은 런타임에 프로토콜을 채택한 타입이 무엇인지 정해지면 결정되는 타입이므로  
'구체적인 타입’으로 동작할 수는 없고, 그저 ‘제약 조건’으로만 작용할 수 있는 것입니다.  

<br>
<br>

### 해결 - Type Eraser Pattern 사용

이 문제를 해결하기 위해, 타입 소거(Type Erasure) 패턴을 사용한 Wrapper 타입을 만들었습니다.  
이 Wrapper 구조체는 인터페이스의 역할을 수행함과 동시에 컴파일 타임에 타입을 추론할 수 있는 역할을 해 줍니다.  
즉, 연관타입이 있는 DataMapper 프로토콜을 Generic을 통해 생성자로 받아 구현체의 타입이 컴파일 타임에 지정되도록 만들 수 있습니다.  

```swift
struct AnyDataMapper<DTO, Entity>: DataMapper {
    private let _transform: (_: DTO) -> Entity
    
    init<T: DataMapper>(_ mapper: T) where T.Input == DTO, T.Output == Entity {
        self._transform = mapper.transform
    }
    
    func transform(_ dto: DTO) -> Entity {
        return _transform(dto)
    }
}
```
AnyDataMapper는 DataMapper 프로토콜을 구현하는 어떠한 타입도 받아들이면서  
동시에 해당 타입의 transform 메소드를 호출할 수 있습니다.  
따라서 데이터 매핑 로직이 변경되더라도 AnyDataMapper를 사용하는 코드는 변경할 필요가 없어집니다.  

<br> 

이제 Repository는 아래와 같이 DTO와 Entity 타입을 지정함으로써 AnyDataMapper를 통해 구체타입의 메소드를 실행할 수 있게 됩니다.  

```swift
final class DefaultAccountRepository: AccountRepository {
    @Inject private var userDataMapper: AnyDataMapper<UserDTO, UserEntity>
}
```

<br>

---

물론 DTO에서 직접 Entity를 변환하는 방식도 클린 아키텍처의 핵심 원칙-의존성 방향이 저수준에서 고수준으로 향할 것-을 위반하지 않습니다.  
이 방식을 사용하면 매우 간편하게 DTO를 Entity로 변환할 수 있습니다.  

제가 선택한 별도의 DataMapper 타입을 도입하는 방식은 그와 반대로 구현의 복잡도가 더 증가하는 방식입니다.  
다만 저는 계층 간의 느슨한 결합에 대해 고민하다가 이러한 방법을 시도해 보았고,  
클린 아키텍처의 세부 구현에 대해 절대적인 정답은 없다고 생각합니다.  