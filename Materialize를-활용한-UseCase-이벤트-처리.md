### 배경

ViewModel이 Input 이벤트를 처리하기 위해 UseCase의 메소드를 호출해야할 때가 있습니다.  

이 때, UseCase의 메소드가 Traits를 포함한 Observable 타입이라면 flatMap을 사용하여 관찰할 수 있는데,  
이 과정에서 여러가지 문제가 발생합니다.  

<br>

### 문제 1. 에러 발생시 스트림이 종료됨

```swift
input.tableViewDidRefresh
    .withLatestFrom(state.paginationState) { $1.fetchParameters }
    .withUnretained(self)
    .flatMap { `self`, fetchParameters in
        let (perPage, page) = fetchParameters
        return self.repositoryListUseCase.fetchUserRepositories(perPage: perPage, page: page)
    }
    //... flatMap으로 변환된 Observable에 대한 처리 ...
```
여기서 만약 UseCase의 fetchUserRepositories 메소드가 에러를 방출한다면 어떻게 될까요?  

해당 스트림은 종료(dispose)되어 더 이상 사용할 수 없게 됩니다.  
즉, 다음 번에 사용자가 다시 refresh 요청을 해도 아무런 일이 일어나지 않는다는 것입니다.  

이러한 점은 사용자 입력과 같이 앱이 실행되는 동안 종료되지 않고 계속 활성화되어야 하는 스트림에게는 큰 문제가 됩니다.

<br>

https://github.com/sanghyeok-kim/MyGitHubTracker/assets/57667738/fc51bdaa-d5b5-4bb6-a6ab-e29d1a57f5fc

*에러 발생시 스트림이 dispose 되어, 이후에 다시 사용자가 이벤트를 보내도 더 이상 처리되지 않는 모습*


<br>

### 문제 2. UseCase의 반환 타입이 Completable일 경우, onCompleted가 실행되지 않음

```swift
// UseCase
func someCompletable() -> Completable {
    return Completable.create { observer in
        observer(.completed)
        return Disposables.create()
    }
}
```
```swift
// ViewModel
let buttonDidTap = PublishRelay<Void>()

buttonDidTap
    .flatMap { 
        self.myUseCase.someCompletable() // 순환 참조 문제는 잠시 무시하겠습니다.
    }
    .subscribe(onCompleted: {
        print("완료!")
    })
    .disposed(by: disposeBag)
```

사용자가 버튼을 눌러 buttonDidTap에 이벤트가 발생하면 어떻게 될까요?  
someCompletable는 항상 completed 이벤트를 방출하니까, 버튼을 누를 때 마다 "완료!"가 출력될 것으로 예상할 수 있습니다.  

정말 그럴까요?  
실제로 버튼을 눌러보면, 아무런 일도 일어나지 않습니다.

위 코드에서 subscribe의 onCompletable 블록이 실행되기 위해서는 아래 조건들이 모두 만족되어야 합니다.  

1. flatMap으로 관찰중인 sub-observable들이 모두 complete 될 것
2. 관찰중인 source observable이 complete 될 것

1번 조건-flatMap에서 호출한 메소드가 completed 이벤트를 방출-은 충족되었으나,  
2번 조건-buttonDidTap이 completed 이벤트를 방출-이 만족되지 않았기에 onCompleted 블록이 실행되지 않습니다.  

그렇다고 2번 조건을 충족시키자니, source observable인 buttonDidTap은 UI와 관련한 작업이므로  
Relay 타입으로 선언했기 때문에 절대 completed를 방출하지 않습니다.

그렇기에 위 코드는 근본적으로 onCompleted 블록이 실행될 수 없는 것입니다.

<br>

### 문제 2에 대한 해결 → andThen의 활용, 그리고 한계점

그럼 어떻게 해야 Completable을 반환하는 UseCase를 사용할 수 있을까요?  
먼저 andThen 연산자를 사용하여 onNext 블록으로 이벤트를 처리하는 방법을 시도할 수 있습니다.

```swift
buttonDidTap
    .flatMap { 
        self.myUseCase.someCompletable().andThen(Observable.just(())) // andThen을 사용하여 빈 이벤트를 onNext로 방출
    }
    .subscribe(onNext: { // subscribe(onCompleted:)를 -> subscribe(onNext:)로 변경
        print("완료!")
    })
    .disposed(by: disposeBag)
```
이렇게 하면 someCompletable에서 completed 이벤트가 방출될 경우, andThen을 통해 next(())로 변환되고  
이를 subscribe(onNext:) 블록으로 처리할 수 있게 됩니다.

<br>

하지만 이 방식은 여전이 1번 문제-에러 발생시 스트림이 종료됨-를 해결하지 못합니다.  
someCompletable에서 error 이벤트가 전달될 경우 마찬가지로 스트림이 종료되기 때문입니다.

<br>

### 문제 1, 2에 대한 해결 → materialize의 활용

**이를 해결하기 위해, 저는 materialize 연산자를 활용하는 방법을 시도해 봤습니다.**

materialize 연산자는 Observable의 이벤트를 Event 열거형(Next, Error, Completed)으로 감싸서 방출합니다.  
따라서 error가 전달되어도 에러 이벤트를 일반적인 이벤트로 처리할 수 있어 스트림이 종료되지 않습니다.  

또한 materialize을 사용하면 이벤트의 세부적인 결과를 아래와 같이 편리하게 나눌 수 있다는 장점이 있습니다.
1. 성공한 경우(next, completed)
2. 실패한 경우(error)
3. 성공 또는 실패한 경우(next, completed, error)

이 외에도 아래 Event 열거형이 제공하는 프로퍼티를 활용하면 여러가지 경우에 대응할 수 있습니다.

```swift
extension Event {
    /// Is `completed` or `error` event.
    public var isStopEvent: Bool {
        switch self {
        case .next: return false
        case .error, .completed: return true
        }
    }

    /// If `next` event, returns element value.
    public var element: Element? {
        if case .next(let value) = self {
            return value
        }
        return nil
    }

    /// If `error` event, returns error.
    public var error: Swift.Error? {
        if case .error(let error) = self {
            return error
        }
        return nil
    }

    /// If `completed` event, returns `true`.
    public var isCompleted: Bool {
        if case .completed = self {
            return true
        }
        return false
    }
}
```

<br>

저는 UseCase 메소드 호출 결과에 대한 materialize를 보다 편리하게 사용하기 위해 아래와 같은 커스텀 연산자를 만들었습니다.
```swift
extension ObservableType {
    func flatMapMaterialized<T>(_ selector: @escaping (Element) -> Observable<T>) -> Observable<Event<T>> {
        return self.flatMap {
            selector($0).materialize()
        }
    }
}
```
```swift
extension ObservableType {
    func flatMapCompletableMaterialized(_ selector: @escaping (Element) -> Completable) -> Observable<Event<Void>> {
        return self.flatMap {
            selector($0).andThen(Observable.just(())).materialize()
        }
    }
}
```

<br>

이 연산자를 사용하여 다음과 같이 View Input - UseCase - View Output 스트림을 처리하는 예시 코드는 다음과 같습니다.
```swift
// flatMapMaterialized
let avatarImageData = input.fetchUserImageButtonDidTap
    .map { $0.avatarImageURL }
    .withUnretained(self)
    .flatMapMaterialized { `self`, url in
        self.urlDataUseCase.fetch(from: url)
    }
    .share()
        
avatarImageData
    .compactMap { $0.element } // 성공한 경우
    .bind(to: output.avatarImageData)
    .disposed(by: disposeBag)

avatarImageData
    .compactMap { $0.error } // 실패한 경우
    .toastMeessageMap(to: .failToFetchImageData)
    .bind(to: output.showToastMessage)
    .disposed(by: disposeBag)

avatarImageData
    .filter { $0.isStopEvent } // 성공 또는 실패한 경우
    .map { _ in } 
    .bind(to: output.hideLoadingIndicator)
    .disposed(by: disposeBag)
```
```swift
// flatMapCompletableMaterialized
let accessToken = input.userDidAuthorize
    .withUnretained(self)
    .flatMapCompletableMaterialized { `self`, url in
        self.loginUseCase.fetchAndStoreAccessToken(with: url)
    }
    .share()

accessToken
    .filter { $0.isCompleted } // 성공한 경우
    // do something

accessToken
    .compactMap { $0.error } // 실패한 경우
    // do something

accessToken
    .filter { $0.isStopEvent } // 성공 또는 실패한 경우
    // do something
```

<br>

### 소감

materialize 연산자를 사용하면 UseCase에서 발생하는 이벤트들을 Event 타입으로 Wrapping하여 ViewModel에 전달합니다.  
그리고 ViewModel은 이벤트를 분석하여 성공 또는 실패에 대한 처리를 각각 할 수 있게 됩니다.  

스트림이 끊기지 않도록 유지하면서 UseCase 이벤트의 결과를 직관적으로 분류해서 처리할 수 있다는 점이 마음에 들었고,  
특히 에러가 발생해도 스트림이 종료되는 문제를 방지하면서 에러에 대한 사용자 응답을 적절히 처리할 수 있어 편리했습니다.   

<br>

https://github.com/sanghyeok-kim/MyGitHubTracker/assets/57667738/6e3cbccb-06f2-4ddb-ae21-e08f5de04f75

*에러가 발생해도 스트림이 dispose 되지 않고 계속 유지되어, 사용자가 다시 요청할 수 있는 모습*

<br>

---

### 다른 방법에 대한 고민

'에러 처리를 위해 catch를 사용해도 되지 않을까?'라는 생각도 해봤습니다.  

catch도 Observable이 에러를 방출하면 대체할 Observable을 제공하여  
materialize와 마찬가지로 스트림이 종료되지 않게 처리할 수 있습니다.  

그러나 catch와 materialize는 서로 목적이 약간 다르다고 판단했습니다.

- catch
  - 에러를 처리하고 스트림을 복구하는 데 중점을 둡니다.  
  - 즉, 오류를 처리하고 복구하기 위한 전략을 명확히 구현하고 이를 적용하려는 경우에 사용됩니다.

- materialize
  - 에러 이벤트를 일반 이벤트로 변환하여 스트림을 종료시키지 않고 계속 진행할 수 있게 하는 것에 중점을 둡니다.
  - 즉, 에러를 복구하는 대신에 에러를 스트림의 일부로 처리할 때 주로 사용됩니다.

<br>

이번 프로젝트의 경우, 에러 발생시 이를 사용자가 알 수 있도록 화면에 나타내는 것에 초점을 맞췄기에 materialize만을 사용했지만  
에러 복구를 위한 구체적인 전략을 구현해야 할 경우엔 catch, retry 등을 적절히 사용해야할 필요가 있을 것이라 생각했습니다.