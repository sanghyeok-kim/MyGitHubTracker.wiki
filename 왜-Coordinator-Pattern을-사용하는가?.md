## 문제 상황

일반적으로 뷰 컨트롤러(A)에서 다른 뷰 컨트롤러(B)를 생성하여 화면을 전환하는 상황이 자주 발생합니다.

![https://i.imgur.com/5SWXaEy.png](https://i.imgur.com/5SWXaEy.png)

그러기 위해선 A 뷰컨트롤러에서 B 뷰컨트롤러를 생성해야합니다.

```swift
//A ViewController의 메소드
func pushBViewController() {
    let BViewController = BViewController() //A VC가 B VC를 생성
    navigationController.pushViewController(petNameChangeViewController, animated true)
}
```

이렇게 되면 뷰 컨트롤러간 강한 결합이 발생하는데, 이로 인해 파생되는 여러 고민 사항들이 생겨납니다.

<br>

### 1. B 뷰컨트롤러에 주입해줘야할 의존성이 매우 많다면?

- MVVM 구조에서 기본적으로 ViewController는 ViewModel을 필요로합니다.
- 이 프로젝트는 클린 아키텍처를 따르기 위해 ViewModel의 비즈니스 로직을 UseCase로 분리하였고,
- UseCase는 경우에 따라 Repository가 필요하며,
- Repository 또한 Service가 필요합니다.

*(클린 아키텍처가 반드시 이러한 Layering 구조를 갖는다는 것은 아닙니다.)*

<br>

따라서 아래와 같이 B 뷰컨트롤러를 만들기 위해 필요한 객체가 매우 많아질 수 있습니다.  

*(아래는 예시를 위한 코드이며,  
해당 프로젝트는 생성자로 주입되는 객체가 많아지는 것을 방지하기 위해 DI Container를 통한 의존성 주입을 사용합니다.)*

```swift
//A VC가 갖는 B VC로의 화면 전환 메소드 
func pushBViewController() {
    let BViewModel = BViewModel(
        useCase: BUseCase(
            repository: BRepository(
                service: BService()
            )
        )
    )
    let BViewController = BViewController(viewModel: BViewModel)
    navigationController.pushViewController(petNameChangeViewController, animated:true)
}
```
이렇게 될 경우, Present Layer(A 뷰컨트롤러)가  
Domain Layer(B 뷰컨트롤러의 UseCase), Data Layer(B 뷰컨트롤러의 Repository, Service)에  
의존성 역전 없이 직접적으로 의존하게 되는 문제가 발생합니다.  
이는 각 계층이 다른 계층에 직접 의존하지 않도록 하는 클린 아키텍처의 원칙-계층간 의존성 역전을 통한 느슨한 결합 유지-에 위배됩니다.

<br>

### 2. B 뷰컨트롤러로 Push해줘야하는 뷰컨트롤러가 여러개라면?
  - A 뷰컨트롤러 뿐 아니라 C, D 뷰컨트롤러도 B 뷰컨트롤러를 Push해줘야한다면
  - 위 1번에서 작성한 ‘수많은 의존성을 필요로하는 B 뷰컨트롤러를 생성하는 코드’가 이곳 저곳에서 매우 많이 작성되어야합니다.
    <img width="1440" alt="asdasd" src="https://github.com/sanghyeok-kim/MyGitHubTracker/assets/57667738/ee70636e-7c1b-47d7-944c-f013464670ef">
    
<br>

### 3. 이런 상황에서 만약 B 뷰컨트롤러에 필요한 의존성이 변경되었다면?
  - B 뷰컨트롤러를 생성하는 코드가 작성된 A, C, D 뷰컨트롤러의 메소드를 모두 변경해줘야합니다.
  - 이는 단순 코드 중복을 넘어 유지보수 측면에서도 매우 비효율적입니다.
  ![asdasd2](https://github.com/sanghyeok-kim/MyGitHubTracker/assets/57667738/017f6f3c-0158-423e-9367-a20e7f894126)


<br>
<br>

## 문제 해결

Coordinator Pattern을 적용하면 이러한 문제들을 해결할 수 있습니다.  
프로젝트에 적용한 Coordinator는 아래와 같습니다.

```swift
protocol Coordinator: AnyObject {
    var childCoordinatorMap: [CoordinatorType: Coordinator] { get set }
    var navigationController: UINavigationController { get set }
    var `type`: CoordinatorType { get }
    
    func start()
}

extension Coordinator {
    func add(childCoordinator: Coordinator) {
        childCoordinatorMap[childCoordinator.type] = childCoordinator
    }
    
    func remove(childCoordinator type: CoordinatorType) {
        childCoordinatorMap.removeValue(forKey: type)
    }
}
```
```swift
enum CoordinatorType: Hashable {
    case app
    case login
    case home
    case repositoryList
    case account
}
```

Coordinator는 자식 Coordinator들을 가질 수 있으며, 이들에 대한 Reference Counting을 add와 remove를 통해 관리합니다.  
이 때, '왜 Coordinator에 대한 RC를 부모 Coordinator가 관리하는가'에 대한 이유는 다음과 같습니다.  

- ViewController와 ViewModel은 순환 참조를 방지하기 위해 자신의 Coordinator에 대한 의존성을 갖지 않습니다.  
(weak를 통한 약한 참조)
- 부모 Coordinator가 자식 Coordinator를 프로퍼티로 선언하여 소유하지 않는 이상  
자식 Coordinator를 생성하고 호출하는 함수 블록이 종료되면, 자식 Coordinator에 대한 RC는 0이 되어 메모리에서 해제됩니다.
- 이를 방지하기 위해 자식 Coordinator Flow가 시작 될 때  
해당 Coordinator에 대한 참조를 딕셔너리 안에 저장했다가, Flow가 종료되면 삭제하는 방식을 사용합니다.


또한 자식 Coordinator도 마찬가지로 부모 Coordinator를 프로퍼티로 가지지 않습니다.  
대신, Coordinator Flow 종료시 필요한 동작이 있다면 flowCompletionDelegate를 선언하고 이를 Parent가 채택해서 구현하도록 했습니다.  

```swift
protocol LoginCoordinator: Coordinator {
    func coordinate(by action: LoginCoordinateAction)
    var flowCompletionDelegate: LoginCoordinatorCompletionDelegate? { get }
}
```

<br>
<br>

---

이렇게 프로젝트에 Coordinator Pattern을 적용하면서 ViewController 사이의 결합도를 낮추고, 화면 전환에 대한 책임을 분리할 수 있었습니다.  
ViewController는 자신의 lifecycle과 사용자 이벤트에만 집중하면 되며, 화면 전환 로직은 Coordinator에서만 관리하면 됩니다.  

만약 새로운 화면을 추가하거나 화면 전환을 수정해야할 때,  
ViewController와 Coordinator는 해당 변경에 대해 서로 격리되어 있으므로 유지보수가 편리하고 확장성을 증가시킬 수 있었습니다.
