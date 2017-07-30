RailsのRspecやテストフレームワークライブラリのQuickのように状態を分けて書けない。  
１つのメソッド内だとテストの状態がわかりにくい。  

そこでコメントを付けてブロックに分け、それをテンプレート化することで可読性を保つ。  

[ios-mvp-clean-architecture/BooksPresenterTest.swift at master · FortechRomania/ios-mvp-clean-architecture · GitHub](https://github.com/FortechRomania/ios-mvp-clean-architecture/blob/master/LibraryTests/BooksPresenterTest.swift)

上記リポジトリのテストの書き方が参考になったので一部取り上げる。  


```swift
import XCTest
@testable import Library

class BooksPresenterTest: XCTestCase {
	// https://www.martinfowler.com/bliki/TestDouble.html
	let diplayBooksUseCaseStub = DisplayBooksUseCaseStub()
	let deleteBookUseCaseSpy = DeleteBookUseCaseSpy()
	let booksViewRouterSpy = BooksViewRouterSpy()
	let booksViewSpy = BooksViewSpy()
	
	var booksPresenter: BooksPresenterImplementation!
	
	// MARK: - Set up
	
  override func setUp() {
      super.setUp()
		booksPresenter = BooksPresenterImplementation(view: booksViewSpy,
		                                displayBooksUseCase: diplayBooksUseCaseStub,
		                                deleteBookUseCase: deleteBookUseCaseSpy,
		                                router: booksViewRouterSpy)
  }
	
	// MARK: - Tests
	
	func test_viewDidLoad_success_refreshBooksView_called() {
		// Given
		let booksToBeReturned = Book.createBooksArray()
		diplayBooksUseCaseStub.resultToBeReturned = .success(booksToBeReturned)
		
		// When
		booksPresenter.viewDidLoad()
		
		// Then
		XCTAssertTrue(booksViewSpy.refreshBooksViewCalled, "refreshBooksView was not called")
	}	
}
```

- Given: 事前に準備する値
- When: 実行（実行のタイミング）
- Then: 結果

コメントで上記の３つに区切り、しっかりと分けることで可読性を保つ。  
ちなみに、Swift(Objective-C)はメソッド名をキャメルケースで書くのが一般的だが、  
テストメソッドは長文になりやすいため スネークケースで書いたほうが読みやすい。  

### メリット

- ルールを設定せずに書くより可読性や書きやすさが向上する
- ライブラリを導入せずに済む
  - 学習コストは最低限で済む

### デメリット

- 記述漏れの可能性がでる
