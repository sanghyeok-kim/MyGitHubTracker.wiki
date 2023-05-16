## 초기 구현 코드

프로젝트 초기 Image Caching을 위해 구현한 타입은 아래와 같습니다.

```swift
protocol ImageCacheService {
    func fetchImage(from url: URL, completion: @escaping (Result<UIImage, ImageNetworkError>) -> ())
}
```
```swift
final class URLSessionImageCacheService: ImageCacheService {
    
    static let shared = URLSessionImageCacheService()
    
    private let memoryCache = NSCache<NSString, UIImage>()
    private let fileManager = FileManager.default
    
    private let diskCacheDirectoryUrl: URL? = {
        return FileManager.default.urls(for: .cachesDirectory, in: .userDomainMask).first
    }()
    
    private init() { }
    
    private func lookUpImageOnMemory(by imageName: String) -> UIImage? {
        let cachedImage = memoryCache.object(forKey: imageName as NSString)
        return cachedImage
    }
    
    private func lookUpImageOnDisk(by imageName: String) -> UIImage? {
        guard let diskCacheDirectoryUrl = self.diskCacheDirectoryUrl else { return nil }
        let filePath = diskCacheDirectoryUrl.appendingPathComponent(imageName)
        
        if fileManager.fileExists(atPath: filePath.path) {
            guard let imageData = try? Data(contentsOf: filePath),
                  let image = UIImage(data: imageData) else { return nil }
            return image
        } else {
            return nil
        }
    }
    
    private func downloadImage(from url: URL, completion: @escaping((Result<UIImage, ImageNetworkError>) -> Void)) {
        URLSession.shared.downloadTask(with: url) { [weak self] location, response, error in
            if let error = error {
                completion(.failure(.errorDetected(error: error)))
                return
            }
            
            guard let tempDirectoryUrl = location else {
                completion(.failure(.invalidFileLocation))
                return
            }
            
            let imageName = url.lastPathComponent
            
            //disk caching
            guard let diskCacheDirectoryUrl = self?.diskCacheDirectoryUrl else { return }
            let destinationUrl = diskCacheDirectoryUrl.appendingPathComponent(imageName)
            try? self?.fileManager.copyItem(at: tempDirectoryUrl, to: destinationUrl)
            
            //memory caching
            guard let imageData = try? Data(contentsOf: destinationUrl),
                  let image = UIImage(data: imageData) else { return }
            let imageSize = imageData.count
            self?.memoryCache.setObject(image, forKey: imageName as NSString, cost: imageSize)
            
            completion(.success(image))
        }.resume()
    }
    
    func fetchImage(from url: URL, completion: @escaping (Result<UIImage, ImageNetworkError>) -> ()) {
        let imageName = url.lastPathComponent
        
        if let image = lookUpImageOnMemory(by: imageName) {
            completion(.success(image))
            return
        }
        
        if let image = lookUpImageOnDisk(by: imageName) {
            memoryCache.setObject(image, forKey: imageName as NSString)
            completion(.success(image))
            return
        }
        
        downloadImage(from: url, completion: completion)
    }
}
```

### 위 코드의 문제점

**1. downloadTask에서 Data(contentsOf:)를 사용해 이미지 파일을 로드합니다.**
  - Data(contentsOf:)는 현재 스레드를 block하며, 동기적으로 동작합니다.
  - 큰 이미지 데이터를 로드할 경우 사용자 인터페이스가 중단될 수 있으며, 이로 인해 앱 반응성이 떨어지고 사용자 경험이 저해될 수 있습니다.
  - 또한 이미지를 동시에 여러 개 로드해야 한다면 각 이미지 로드가 완료될 때 까지 다른 이미지 로드가 대기해야 합니다.

**2. 하나의 클래스가 너무 많은 책임을 갖습니다.**
  - URLSessionImageCacheService는 이미지를 가져오는 과정에서 네트워킹, 캐싱, Image 변환 작업을 모두 수행합니다.
  - 이는 SRP(단일 책임 원칙)를 위반하여 유지보수성과 확장성을 떨어뜨립니다.

<br>
<br>

## 코드 개선 1) `Data(contentsOf:)` 사용 지양하기
```swift
private func downloadImage(from url: URL, completion: @escaping((Result<UIImage, ImageNetworkError>) -> Void)) {
    URLSession.shared.dataTask(with: url) { [weak self] data, response, error in // downloadTask 대신 dataTask 사용
        if let error = error {
            completion(.failure(.errorDetected(error: error)))
            return
        }
        
        // 이미지 파일 경로(URL 타입)를 반환받는 downloadTask와 달리, 이미지 파일 데이터(Data 타입)을 직접 반환받음
        guard let imageData = data, let image = UIImage(data: imageData) else {
            completion(.failure(.invalidImageData))
            return
        }
        
        let imageName = url.lastPathComponent
        
        //disk caching
        if let destinationUrl = self?.diskCacheDirectoryUrl?.appendingPathComponent(imageName) {
            do {
               try imageData.write(to: destinationUrl)
            } catch {
                completion(.failure(.invalidFileLocation))
                return
            }
        }
        
        //memory caching
        self?.memoryCache.setObject(image, forKey: imageName as NSString)
        
        completion(.success(image))
    }.resume()
}
```
이미지 로드를 위해 사용하는 URLSession을 downloadTask 대신 dataTask로 변경했습니다. 
  - downloadTask는 이미지를 내부 임시 디렉토리에 다운로드하고 해당 경로의 URL을 반환하므로  
경로에 저장되어있는 이미지 파일을 읽기 위해 Data(contentsOf:)를 사용해야 합니다.
  - 반면 dataTask의 경우 이미지를 Data 타입으로 직접 반환하므로, Data(contentsOf:)를 사용하지 않아도 됩니다.

<br>

```swift
private func lookUpImageOnDisk(by imageName: String, completion: @escaping (UIImage?) -> Void) {
    guard let filePath = diskCacheDirectoryUrl?.appendingPathComponent(imageName) else {
        completion(nil)
        return
    }
    
    DispatchQueue.global(qos: .userInitiated).async { // 기존 Data(contentsOf: filePath)가 포함된 코드 블록을 비동기 작업으로 처리할 수 있도록 변경
        if self.fileManager.fileExists(atPath: filePath.path),
           let imageData = try? Data(contentsOf: filePath),
           let image = UIImage(data: imageData) {
            completion(image)
        } else {
            completion(nil)
        }
    }
}
```
diskCaching 과정에서는 내부 저장소에 있는 이미지를 읽어와야 하므로, Data(contentsOf:) 사용이 불가피합니다.
  - 대신 이 작업이 글로벌 큐에서 실행되도록 변경했습니다.
  - 이 때, 이미지 로딩에 대한 빠른 사용자 응답성을 위해 QoS를 userInitiated로 설정하였습니다.

<br>
<br>

## 코드 개선 2-1) 책임 분리하기 - 디스크 캐싱 / 메모리 캐싱 / 네트워킹

- 디스크 캐싱
- 메모리 캐싱
- 네트워킹
- 이미지 변환(Data -> UIImage)

현재 URLSessionImageCacheService는 총 4가지의 책임을 갖고 있으며, 이들을 독립적인 클래스로 분리할 필요가 있습니다.

<br>

### 디스크 캐싱 책임만 갖는 별도의 클래스로 분리
```swift
protocol DiskCachable {
    func lookUpImage(by imageName: String, completion: @escaping (UIImage?) -> Void)
    func storeImage(_ image: UIImage, forKey key: String)
}
```
```swift
final class DiskCache {
    
    static let shared = DiskCache()
    
    private let fileManager = FileManager.default
    private let diskCacheDirectoryUrl: URL? = {
        return FileManager.default.urls(for: .cachesDirectory, in: .userDomainMask).first
    }()
    
    private init() { }
    
    func lookUpImage(by imageName: String, completion: @escaping (UIImage?) -> Void) {
        guard let filePath = diskCacheDirectoryUrl?.appendingPathComponent(imageName) else {
            completion(nil)
            return
        }
        
        DispatchQueue.global(qos: .userInitiated).async {
            if self.fileManager.fileExists(atPath: filePath.path),
               let imageData = try? Data(contentsOf: filePath),
               let image = UIImage(data: imageData) {
                completion(image)
            } else {
                completion(nil)
            }
        }
    }
    
    func storeImage(_ image: UIImage, forKey key: String) {
        guard let diskCacheDirectoryUrl = self.diskCacheDirectoryUrl,
              let imageData = image.pngData() else { return }
        let filePath = diskCacheDirectoryUrl.appendingPathComponent(key)
        try? imageData.write(to: filePath)
    }
}
```

<br>

### 메모리 캐싱 책임만 갖는 별도의 클래스로 분리
```swift
protocol MemoryCachable {
    func lookUpImage(by imageName: String) -> UIImage?
    func storeImage(_ image: UIImage, forKey key: String)
}
```
```swift
final class MemoryCache: MemoryCachable {
    
    static let shared = MemoryCache()
    
    private let cache = NSCache<NSString, UIImage>()
    
    private init() { }
    
    func lookUpImage(by imageName: String) -> UIImage? {
        let cachedImage = cache.object(forKey: imageName as NSString)
        return cachedImage
    }
    
    func storeImage(_ image: UIImage, forKey key: String) {
        let imageSize = image.pngData()?.count ?? 0
        cache.setObject(image, forKey: key as NSString, cost: imageSize)
    }
}
```

<br>

### 네트워킹 책임만 갖는 별도의 클래스로 분리

```swift
protocol ImageDownloadService {
    func downloadImage(from url: URL, completion: @escaping (Result<UIImage, ImageNetworkError>) -> Void)
}
```
```swift
final class URLSessionImageDownloadService: ImageDownloadService {
    func downloadImage(from url: URL, completion: @escaping ((Result<UIImage, ImageNetworkError>) -> Void)) {
        URLSession.shared.dataTask(with: url) { data, response, error in
            if let error = error {
                completion(.failure(.errorDetected(error: error)))
                return
            }
            
            guard let imageData = data, let image = UIImage(data: imageData) else {
                completion(.failure(.invalidImageData))
                return
            }
            
            completion(.success(image))
        }.resume()
    }
}
```

<br>

이렇게 캐싱과 네트워킹 책임을 모두 분리하여 별도의 클래스로 분리했고,  
이들을 사용하여 캐싱된 이미지를 로드하는 Repository 클래스를 만들 수 있었습니다.

```swift
protocol ImageDownloadRepository {
    func fetchImage(from url: URL, completion: @escaping (Result<UIImage, ImageNetworkError>) -> ())
}

final class CachedImageDownloadRepository: ImageDownloadRepository {
    
    static let shared = CachedImageDownloadRepository()
    
    @Inject private var memoryCache: MemoryCachable
    @Inject private var diskCache: DiskCachable
    @Inject private var imageDownloadService: ImageDownloadService
    
    private init() { }
    
    func fetchImage(from url: URL, completion: @escaping (Result<UIImage, ImageNetworkError>) -> ()) {
        let imageName = url.lastPathComponent
        
        if let image = memoryCache.lookUpImage(by: imageName) {
            completion(.success(image))
            return
        }
        
        diskCache.lookUpImage(by: imageName) { [weak self] image in
            if let image = image {
                self?.memoryCache.storeImage(image, forKey: imageName)
                completion(.success(image))
            } else {
                self?.imageDownloadService.downloadImage(from: url) { result in
                    switch result {
                    case .success(let image):
                        self?.memoryCache.storeImage(image, forKey: imageName)
                        self?.diskCache.storeImage(image, forKey: imageName)
                        completion(.success(image))
                    case .failure(let error):
                        completion(.failure(error))
                    }
                }
            }
        }
    }
}
```

<br>


## 코드 개선 2-2) 책임 분리하기 - 이미지 변환 책임(= UIKit 의존성) 분리

마지막으로 이미지 변환 책임까지 분리해 보겠습니다. 

Repository는 아키텍처 계층상 Data Layer에 있는 객체이므로, UIKit에 대한 의존성을 가져선 안됩니다.  
따라서 UIImage로 변환하는 책임은 Presentaion Layer가 하도록 전가하고,  
Repository는 캐싱 로직에서 오직 Data 타입만을 다루도록 변경하겠습니다.

<br>

### MemoryCache에서 UIKit 의존성 분리
```swift
protocol MemoryCachable { // UIImage 대신 Data 타입을 반환
    func lookUpData(by key: String) -> Data?
    func storeData(_ data: Data, forKey key: String)
}
```
```swift
final class MemoryCache: MemoryCachable {
    static let shared = MemoryCache()
    
    private let cache = NSCache<NSString, NSData>()
    
    private init() { }
    
    func lookUpData(by key: String) -> Data? {
        let cachedData = cache.object(forKey: key as NSString)
        return cachedData as Data?
    }
    
    func storeData(_ data: Data, forKey key: String) {
        cache.setObject(data as NSData, forKey: key as NSString, cost: data.count)
    }
}
```

<br>

### DiskCache에서 UIKit 의존성 분리

```swift
protocol DiskCachable { // UIImage 대신 Data 타입을 반환
    func lookUpData(by key: String, completion: @escaping (Data?) -> Void)
    func storeData(_ data: Data, forKey key: String)
}
```
```swift
final class DiskCache: DiskCachable {
    
    static let shared = DiskCache()
    
    private let fileManager = FileManager.default
    private let diskCacheDirectoryUrl: URL? = {
        return FileManager.default.urls(for: .cachesDirectory, in: .userDomainMask).first
    }()
    
    private init() { }
    
    func lookUpData(by key: String, completion: @escaping (Data?) -> Void) {
        guard let filePath = diskCacheDirectoryUrl?.appendingPathComponent(key) else {
            completion(nil)
            return
        }
        
        DispatchQueue.global(qos: .userInitiated).async {
            if self.fileManager.fileExists(atPath: filePath.path),
               let data = try? Data(contentsOf: filePath) {
                completion(data)
            } else {
                completion(nil)
            }
        }
    }
    
    func storeData(_ data: Data, forKey key: String) {
        guard let diskCacheDirectoryUrl = self.diskCacheDirectoryUrl else { return }
        let filePath = diskCacheDirectoryUrl.appendingPathComponent(key)
        try? data.write(to: filePath)
    }
}
```

<br>

### ImageDownloadService에서 UIKit 의존성 분리 (+ 클래스명에 포함된 Image를 Data로 변경)
```swift
protocol URLDataService {
    func fetch(from url: URL, completion: @escaping ((Result<Data, NetworkError>) -> Void))
}

final class URLSessionURLDataService: URLDataFetchService {
    func fetchData(from url: URL, completion: @escaping ((Result<Data, NetworkError>) -> Void)) {
        URLSession.shared.dataTask(with: url) { data, response, error in
            if let error = error {
                completion(.failure(.errorDetected(error: error)))
                return
            }

            guard let data = data else {
                completion(.failure(.invalidResponseData))
                return
            }

            completion(.success(data))
        }.resume()
    }
}
```

<br>

### 최종적으로 모든 책임을 분리하여 리팩토링된 CachedImageFetchRepository 코드

```swift
final class CachedImageFetchRepository: ImageFetchRepository {
    
    static let shared = CachedImageFetchRepository()
    
    @Inject private var memoryCache: MemoryCachable
    @Inject private var diskCache: DiskCachable
    @Inject private var urlDataService: URLDataService
    
    private init() { }
    
    func fetchCachedData(from url: URL, completion: @escaping (Result<Data, NetworkError>) -> ()) {
        let imageName = url.lastPathComponent
        
        if let imageData = memoryCache.lookUpData(by: imageName) {
            completion(.success(imageData))
            return
        }
        
        diskCache.lookUpData(by: imageName) { [weak self] data in
            if let data = data {
                self?.memoryCache.storeData(data, forKey: imageName)
                completion(.success(data))
            } else {
                self?.urlDataService.fetchData(from: url) { [weak self] result in
                    switch result {
                    case .success(let data):
                        self?.memoryCache.storeData(data, forKey: imageName)
                        self?.diskCache.storeData(data, forKey: imageName)
                        completion(.success(data))
                    case .failure(let error):
                        completion(.failure(error))
                    }
                }
            }
        }
    }
}
```

이렇게 함으로써 UIImage 뿐만 아니라 Data 타입으로 변환할 수 있는 모든 타입에 대한 캐싱이 가능해지며,  
UIKit에 의존하지 않는 캐싱 객체를 구현할 수 있습니다.


<br>
<br>

## 코드 개선 3) 비동기 처리 코드 개선하기

비동기 작업 처리를 위해 escaping closure를 사용한 방식은  
연속된 비동기 처리 과정에서 발생할 수 있는 여러 문제가 있습니다.  
(가독성 저하, completion 호출을 누락할 수 있는 휴먼 에러 가능성 등)

따라서 실제 프로젝트에서는 escaping closure 방식이 아닌,  
RxSwift를 사용하는 방식과 async/await를 사용하는 방식으로 각각 구현했습니다.

[CachedURLDataFetchRepository.swift](https://github.com/sanghyeok-kim/MyGitHubTracker/blob/main/MyGitHubTracker/MyGitHubTracker/Source/Data/Repository/CachedURLDataFetchRepository.swift)

```swift
import RxSwift

final class CachedURLDataFetchRepository: URLDataFetchRepository {
    
    @Inject private var memoryCache: MemoryCachable
    @Inject private var diskCache: DiskCachable
    @Inject private var urlDataService: URLDataService
    
    func fetchCachedData(from url: URL?) async throws -> Data {
        guard let url = url else {
            throw NetworkError.invalidURL
        }
        
        let dataName = url.lastPathComponent
        
        if let data = memoryCache.lookUpData(by: dataName) {
            return data
        }
        
        if let data = await diskCache.lookUpData(by: dataName) {
            memoryCache.storeData(data, forKey: dataName)
            return data
        }
        
        do {
            let data = try await urlDataService.fetchData(from: url)
            memoryCache.storeData(data, forKey: dataName)
            diskCache.storeData(data, forKey: dataName)
            return data
        } catch {
            throw error
        }
    }
    
    func fetchCachedData(from url: URL?) -> Single<Data> {
        guard let url = url else {
            return Single.error(NetworkError.invalidURL)
        }
        
        let dataName = url.lastPathComponent
        
        return fetchFromMemoryCache(dataName: dataName)
            .catch { [weak self] _ in
                guard let self = self else { return .error(FileSystemError.objectDeallocated) }
                return self.fetchFromDiskCache(dataName: dataName)
            }
            .catch { [weak self] _ in
                guard let self = self else { return .error(FileSystemError.objectDeallocated) }
                return self.fetchFromRemoteAndCache(from: url, dataName: dataName)
            }
    }
}

// MARK: - Supporting Methods

private extension CachedURLDataFetchRepository {
    func fetchFromMemoryCache(dataName: String) -> Single<Data> {
        return Single.create { [weak self] single in
            guard let self = self else {
                single(.failure(FileSystemError.objectDeallocated))
                return Disposables.create()
            }
            
            if let data = self.memoryCache.lookUpData(by: dataName) {
                single(.success(data))
            } else {
                single(.failure(FileSystemError.dataNotFound))
            }
            return Disposables.create()
        }
    }
    
    func fetchFromDiskCache(dataName: String) -> Single<Data> {
        return diskCache
            .lookUpData(by: dataName)
            .do(onSuccess: { [weak self] data in
                self?.memoryCache.storeData(data, forKey: dataName)
            })
    }
    
    func fetchFromRemoteAndCache(from url: URL, dataName: String) -> Single<Data> {
        return urlDataService.fetchData(from: url)
            .do(onSuccess: { [weak self] data in
                self?.memoryCache.storeData(data, forKey: dataName)
                self?.diskCache.storeData(data, forKey: dataName)
            })
    }
}
```
