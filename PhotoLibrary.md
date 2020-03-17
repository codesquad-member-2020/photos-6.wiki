## 3월 16일 - iOS

#### applicationWillTerminate(_:)

이 메소드는 iOS3.x나 이전버전에서는 사용자가 앱을 종료하면 언제나 호출된다. 백그라운드 실행을 지원하는 앱의 경우, 앱이 단순히 백그라운드로 이동하기 때문에 사용자가 앱을 종료 할 때 이 메소드는 일반적으로 호출되지 않는다. 하지만 이 메소드는 앱이 백그라운드에서 실행 중이고(not suspended) 시스템이 어떠한 이유로 앱을 종료하면 호출된다.

이 메소드를 호출하고 나서, 관심있는 객체에게 전환에 응답할 수 있는 기회를 주기위해 앱은 `willTerminateNotification` notification을 발송한다.



## 페어 프로그래밍

#### 네비게이터(Navigator) / 드라이버(Driver)

두가지 역할을 다 해야한다.



---

## Photo Library 

1. PHFetchResult\<PHAsset>

2. PHFetchResult.object(at:)

3. PHCachingImageManager()

4. PHPhotoLibrary

<br>

#### 1. PHFetchResult\<PHAsset>

먼저 `PHFetchResult<PHAsset>` 타입의 프로퍼티인 `fetchResult`를 선언해준다.

이 변수에는 PHAsset의 fetchAsset 메소드가 반환하는 값이들어간다.

(클래스 세부 설명 생략)

```swift
fetchResult = PHAsset.fetchAssets(with: nil)
```

원래는 `fetchAssets` 메소드 호출을 collectionViewController가 있는 곳에서 보통 구현하는데, 현재는 dataSource 구현을 분리했으므로 dataSource에 `fetchResult`를 만들었다.

<br>

#### 2. PHFetchResult.object(at:)

`PHFetchResult` Generic Class 타입인 `fetchResult`에서 Asset을 하나씩 꺼내와야한다.

#### object(at:)

Returns the object located at the specified index.

이때 collectionView의 index에 맞추어 꺼내올 수 있는 메소드가 있다.

```swift
let cell = collectionView.dequeueReusableCell(withReuseIdentifier: PhotoCell.CELL_IDENTIFIER, for: indexPath) as! PhotoCell
        let asset = fetchResult.object(at: indexPath.item)
```

<br>

#### 3. PHCachingImageManager()

```swift
fileprivate let imageManager = PHCachingImageManager()
```

`imageManager`는 `PHCachingImageManager`의 인스턴스로 썸네일 이미지를 만드는데 사용된다.

#### PHCachingImageManager

An object that facilitates retrieving or generating preview thumbnails, optimized for batch preloading large numbers of assets. 

```swift
imageManager.requestImage(for: asset, targetSize: thumbnailSize, contentMode: .default, options: nil) { (image, _) in
            cell.thumbnailImage = image
        }
```

여기서 didSet을 활용하여 Image를 받으면 디미터 법칙도 지킬 수 있고, 더 깔끔하다.

```swift
var thumbnailImage: UIImage! {
        didSet {
            imageView.image = thumbnailImage
        }
    }
```

<br>

#### 4. PHPhotoLibrary

A shared object that manages access and changes to the user’s shared photo library.

#### Observing Changes in the Photo Library

요구사항은 위의 옵저버를 구현하는 것.

Register an observer to be notified of changes to the photo library



아래 글은 `PHPhotoLibrary`에 대한 변경을 요청할 수 있는데, 옵저버는 이를 관찰한다.

[PhotoKit 간단 사용법 - 변경 요청하기](https://jcsoohwancho.github.io/2019-08-12-PhotoKit-%EA%B0%84%EB%8B%A8-%EC%82%AC%EC%9A%A9%EB%B2%95-%EB%B3%80%EA%B2%BD-%EC%9A%94%EC%B2%AD%ED%95%98%EA%B8%B0/)

프로토콜, `PHPhotoLibraryChangeObserver`이 있는데 이 옵저버가 `PHPhotoLibrary`에 대한 변경 notification을 받기 위해서 이를 처음에 등록해줘야한다.

보통 뷰컨트롤러에서 뷰컨트롤러 자신을 등록한다.

```swift
PHPhotoLibrary.shared().register(self)
```

등록 이후 변경된 사항은 아래 stub에서 구현한다.

```swift
func photoLibraryDidChange(_ changeInstance: PHChange)
```

#### Handling Changes: An Example

The view controller keeps a reference to the [`PHAssetCollection`](https://developer.apple.com/documentation/photokit/phassetcollection) object representing the displayed album and the [`PHFetchResult`](https://developer.apple.com/documentation/photokit/phfetchresult) object (returned by the [`fetchAssets(in:options:)`](https://developer.apple.com/documentation/photokit/phasset/1624757-fetchassets) method) listing the album’s contents. Then, in its [`photoLibraryDidChange(_:)`](https://developer.apple.com/documentation/photokit/phphotolibrarychangeobserver/1620746-photolibrarydidchange) method, the view controller checks for differences between the objects it fetched and the new state of the photo library, and updates its collection view accordingly.

<br>

----

#### UICollectionViewDelegateFlowLayout 사용한 cellSize를 변경하는 법

```swift
class ViewController: UIViewController {

    @IBOutlet weak var collectionView: UICollectionView!
    private let datasource = CollectionViewDataSource(count: 40)
    private var size: CGSize = CGSize(width: 80, height: 80)

    override func viewDidLoad() {
        super.viewDidLoad()
        collectionView.dataSource = datasource
        collectionView.delegate = self
    }
}

extension ViewController: UICollectionViewDelegateFlowLayout {
    public func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAt indexPath: IndexPath) -> CGSize {
        return size
    }
```

`UICollectionViewDelegateFlowLayout`는 `UICollectionViewDelegate`를 상속한다.
{: .notice--warning}

<br>

#### collectionview sizeforitemat not working with iamgeView

A: Set collectionView's Estimated Size to `.None`

You set `collectionview` **Estimate size** to **None** in Xcode 11. The reason for this is that cells in a `UICollectionView` can now self-size with Auto Layout constrained views in the canvas. To opt into the behavior for existing collection views, enable “Automatic” for the collection view’s estimated size, and “Automatic” for cell’s size from the Size inspector.

If deploying before iOS 13, you can activate self sizing collection view cells by calling `performBatchUpdates(_:completion:) during viewDidLoad()`

