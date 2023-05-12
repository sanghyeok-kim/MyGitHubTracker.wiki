## 의존성 주입

의존성 주입(Dependency Injection)은 한 클래스가 다른 클래스에 의존할 때 의존성을 직접 생성하는 대신 외부에서 제공받는 방식으로,    
이렇게 함으로써 클래스 간의 결합도를 낮추고 코드 재사용성을 높일 수 있습니다.  

저는 의존성을 주입하는 방법으로 DI Container를 구현하는 것을 선택했습니다.  
애플리케이션의 생명주기 동안 Container에 필요한 의존성을 미리 생성하고, 필요할 때 제공하는 방식입니다.  

DI Container를 사용하면 생성자로 의존성을 주입하지 않아도 되므로,  
아래와 같이 ViewController를 생성하기 위해 ViewModel부터 Service까지 의존성을 모두 주입해야 하는 불편을 피할 수 있습니다.

```swift
let myViewController = MyViewController(
    viewModel: MyViewModel(
        useCase: MyUseCase(
            repository: MyRepository(
                service: MyService()
            )
        )
    )
)
```

<br>

## DI Container

DI Container를 구현하고 사용하면서 발생했던 문제들과 고민에 대해 설명하겠습니다.  
우선 초기에 구현했던 DI Container 코드는 다음과 같습니다.

```swift
final class Container {
    static let shared = Container()
    private var storage: [String: Any] = [:]
    
    private init() { }

    func register<T>(service: T.Type, component: T) {
        let key = String(describing: service)
        storage[key] = component
    }
    
    func resolve<T>() -> T {
        let key = String(describing: T.self)
        guard let component = storage[key] as? T else {
            fatalError("Dependency \(T.self) not resolved.")
        }
        return component
    }
}
```
```swift
extension Container {
    func registerDependencies() {
        Container.shared.register(service: LoginRepository.self, component: DefaultLoginRepository())
        Container.shared.register(service: LoginUseCase.self, component: DefaultLoginUseCase())
        ...
    }
}
```
이 방식은 앱 실행 시점에 registerDependencies 메소드를 호출하면서  
앱에서 사용될 모든 의존성 객체들을 초기화하여 등록하는데,  

이렇게 할 경우 다음과 같은 문제점이 있었습니다.  
- 앱 시작 시 모든 의존성을 초기화 하므로, 초기화 시간이 증가할 수 있습니다.  
- 실제로 사용되지 않을 수 있는 의존성 객체(사용자가 해당 화면으로 진입하지 않는다면 사용되지 않음)까지도 모두 생성하게 됩니다.

<br>

따라서 의존성 객체가 실제로 호출될 때 lazy하게 생성될 수 있도록 변경할 필요를 느꼈고,  
DI Container의 메소드들을 다음과 같이 수정했습니다.
```swift
func register<T>(service: T.Type, _ factory: @escaping () -> T) {
        let key = String(describing: T.self)
        storage[key] = factory
    }
    
func resolve<T>() -> T {
    let key = String(describing: T.self)
    guard let factory = storage[key] as? () -> T else {
        fatalError("Dependency \(T.self) not resolved."
    }
    return factory() //resolve될 때 클로저 실행해서 의존성 구체타입 초기화
}
```
```swift
Container.shared.register(service: LoginRepository.self) { DefaultLoginRepository() }
Container.shared.register(service: LoginUseCase.self) { DefaultLoginUseCase() }
```

register(service:_:) 메소드를 사용하여 의존성을 등록할 때,  
객체를 직접 초기화 해서 넘겨주는 것이 아니라  
'객체를 초기화 할 수 있는 클로저'를 넘기도록 변경했습니다.  

이후 resolve() 메소드를 호출하여 등록되어있는 의존성을 초기화 할 수 있는 클로저를 실행시킵니다.  
이렇게 클로저를 사용하면 의존성 객체를 지연 생성할 수 있게되어 실제로 resolve()가 호출되기 전 까지는 의존성 객체가 생성되지 않습니다.

<br>

## Property Wrapper 활용하기

Property Wrapper를 사용하면, 프로퍼티의 getter, setter 동작을 커스텀할 수 있습니다.  
이를 활용하여 DI Container로 부터 의존성을 보다 편리하게 가져올 수 있습니다.  

Inject라는 Property Wrapper를 만들어 Container에서 의존성을 가져올 수 있는 코드를 아래와 같이 작성했습니다.

```swift
@propertyWrapper
struct Inject<T> {
    var wrappedValue: T {
        return Container.shared.resolve()
    }
}
```
```swift
@Inject private var loginUseCase: LoginUseCase
```

Inject를 통해 프로퍼티에 접근(getter)할 때 제네릭 타입 T에 대한 의존성 객체를 Container에서 찾아 가져올 수 있습니다.

하지만 이 코드 또한 문제가 있었습니다.  

wrappedValue에 접근할 때 마다 resolve 메소드를 실행시켜 새로운 객체를 초기화하기 때문에,  
매번 다른 객체를 사용하게 됩니다.  
실제로 이러한 점 때문에 UseCase 객체가 매번 달라져 이전에 갖고있던 상태가 보존되지 않는 문제를 겪었습니다.  

<br>

따라서 다음과 같이 Inject를 변경했습니다.

```swift
@propertyWrapper
struct Inject<Service> {
    private let component: Service

    init() {
        self.component = Container.shared.resolve()
    }

    var wrappedValue: Service {
        return component
    }
}
```

이전 방식은 프로퍼티가 호출될 때 마다 매번 resolve 메소드를 통해 객체를 초기화해야 했습니다.  
하지만 이 방법은 최초 호출시 객체를 초기화하여 component에 저장한 뒤, 이후에 호출될 때는 저장되어 있는 값을 가져오면 되므로  
접근 속도가 더 빠르고 객체 생성시 발생하는 메모리 낭비를 줄일 수 있습니다.  
또한 초기화 때 저장된 객체만을 사용하므로 초기 의존성 주입 이후 객체가 변경되지 않습니다.  


