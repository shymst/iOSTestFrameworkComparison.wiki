
## Stub

事前に設定した**振る舞い**をする偽物のオブジェクト

```XXXUseCase.swift
class XXXUseCase: UseCase {
		private let repository: XXXRepository

		init(repository: XXXRepository) {
			self.repository = repository
		}

		func multiplication(int: Int) -> Int {
			let base = self.repository.read()
			return base * int
		}
}
```

```XXXRepositoryStub.swift

class XXXRepositoryStub: Repository {

		private let base: Int

		init(base: Int) {
			self.base = base
		}

		func read() -> Int {
			// 「偽物の振る舞い」を行っている箇所
			return self.base
		}
}

```

```XXXUseCaseTests.swift

class XXXUseCaseTests: XCTestCase {

		func testMultiplication() {
			let base = 5
			let int = 2
			let expected = 10
			
			let repositoryStub = XXXRepositoryStub(base: base)
			let useCase = UseCase(repository: repositoryStub)
			
			let actual = useCase.mulitiplication(int: int)
			
			XCTAssertEqual(actual, expected)
		}
}
```

※ コード自体は正常に動作しない


## Spy

偽物の関数やオブジェクトで呼び出しや自身への変更を**記録する**

```
class XXXUseCase: UseCase {
		private let repository: XXXRepository

		init(repository: XXXRepository) {
			self.repository = repository
		}

		func write(int: Int) -> Int {
			self.repository.write(int: int)
		}
}
```


```
class XXXRepositorySpy: Repository {
		private(set) var callArguments: [Int] = []
		
		func write(int: Int) {
			self.record(int)
		}

		private func record(_ args: Int) {
			// 呼び出しを記録する
			self.callArguments += [args]
		}
}
```


```
class XXXUseCaseTests: XCTestCase {

		func testWrite() {
			let int = 2
			
			let repositorySpy = XXXRepositorySpy()
			let useCase = UseCase(repository: repositorySpy)
			
			let actual = useCase.mulitiplication(int: int)
			
			XCTAssertEqual(int, repositorySpy.callArguments.first!)
		}
}
```

※ コード自体は正常に動作しない

## まとめ
- Stubは 取得用のオブジェクトで Spyは  記録用のオブジェクト
- ProtocolでI/Fと実装を分けていれば使いやすい
- テストメソッド内で欲しい値を設定できるように作る
	- 同類のテストで柔軟に使いまわせる
- 部分的に欲しいところだけ実装する


### おまけ

[Kuniwakさんのツイート: “@takasek これもいくつかの定義がありますが、スタブとモックの違いは以下の通りです:- スタブ: 間接的な入力の代替物（検証はしない）- スパイ: 間接的な出力の代替物（検証はしないが記録はする）- モック: 間接的な入出力の代替物（検証つき）#ios_test_night”](https://twitter.com/orga_chem/status/890172256659292160)

> これもいくつかの定義がありますが、スタブとモックの違いは以下の通りです:
> - スタブ: 間接的な入力の代替物（検証はしない）
> - スパイ: 間接的な出力の代替物（検証はしないが記録はする）
> - モック: 間接的な入出力の代替物（検証つき）


## 参考

- [単体テストのハジメ // Speaker Deck](https://speakerdeck.com/player/88cacc25cffd43198a480f4bbc890eac#)

