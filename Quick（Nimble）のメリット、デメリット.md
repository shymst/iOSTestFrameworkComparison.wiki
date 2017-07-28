
# Quick（Nimble）のメリット、デメリット

## メリット

- テストメソッド名を分割して書ける（`describe`、`context`、`it`）
- 似ている `describe`、`context` をまとめることで可読性が上がる
- テストコードの書き方が少し短くなる（Nimble）
	- エラーメッセージを自前で書く必要がなくなる


## デメリット

- テストメソッドレベルで成功/失敗マークが付かない
- ライブラリに依存する
- 学習コストが掛かる
	- ドキュメントも丁寧に書かれてるのでハードルは低いです
	- rspecなどで慣れている場合は寧ろ書きやすくなるかも?



## メソッド名を分割して書ける

XCTestで書く場合

```swift
func testDolphin_click_whenTheDolphinIsNearSomethingInteresting_isEmittedThreeTimes() {
  // ...
}
```

Quickで書く場合

```swift
describe("a dolphin") {
  describe("its click") {
    context("when the dolphin is near something interesting") {
      it("is emitted three times") {
        // ...
      }
    }
  }
}
```

- Exapmlesの `it` と Example groups の `describe` と `context`
	- `describe` には「何をするか」を記述する
		-  「〜〜する」という風に書くと書きやすい
	- `context` には「どういった条件のテストをするのか」を記述する
		-  「〜〜の場合」という風に書くと書きやすい
	- `it` には「期待される結果」を記述する
		-  「〜〜していること」という風に書くと書きやすい
- describe, contextに関しては入れ子にして複数回使用できる

### beforeEach と afterEach を使って Setup/Teardown のコードを共有する

下記の例ではits clickの Example group のテストを実行する前に beforeEachを使って新しい Dolphin のインスタンスを生成しています。 各 Example において "新しい" 状態でテストが行えます。

```swift

import Quick
import Nimble

class DolphinSpec: QuickSpec {
  override func spec() {
    describe("a dolphin") {
      var dolphin: Dolphin!
      beforeEach { dolphin = Dolphin() }

      describe("its click") {
        context("when the dolphin is not near anything interesting") {
          it("is only emitted once") {
            expect(dolphin!.click().count).to(equal(1))
          }
        }

        context("when the dolphin is near something interesting") {
          beforeEach {
            let ship = SunkenShip()
            Jamaica.dolphinCove.add(ship)
            Jamaica.dolphinCove.add(dolphin)
          }

          it("is emitted three times") {
            expect(dolphin.click().count).to(equal(3))
          }
        }
      }
    }
  }
}
```



##  テストの書き方が少し短くなる（Nimble）
```swift

// XCTAssert
XCTAssertEqual(1 + 1, 2, "expected one plus one to equal two")

// Nimble
expect(1 + 1).to(equal(2))

```

他にも以下のような書き方ができる。詳しくは [Nimble](https://github.com/Quick/Nimble) ページを参照

```swift
expect(1 + 1).to(equal(2))
expect(1.2).to(beCloseTo(1.1, within: 0.1))
expect(3) > 2
expect("seahorse").to(contain("sea"))
expect(["Atlantic", "Pacific"]).toNot(contain("Mississippi"))
expect(ocean.isClean).toEventually(beTruthy())
```


### エラーメッセージを自前で書く必要がなくなる

Nimbleで用意されているAssertion（テストコード）をうまく使うことでクリティカルなエラーメッセージを吐き出せる。

> Nimble では自分でメッセージを指定しなくても Nimble がとても読みやすいメッセージを返してくれます。  
> Nimble は具体的な失敗メッセージを返してくれる多くの種類の Assertion を提供します。   
> XCTAssert と違って毎回自分でメッセージを指定することはありません。  





## 参考

- [Quick/Documentation/ja at master · Quick/Quick · GitHub](https://github.com/Quick/Quick/blob/master/Documentation/ja)

