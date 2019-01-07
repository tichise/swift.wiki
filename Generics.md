### Generics 仮型引数にEnumを渡して、複数protocol制約を付与する方法
```
enum TextType: CaseIterable {
    case title
    case subtitle
    case sectionTitle
    case body
    case comment
}

func testMethod<T: CaseIterable & RawRepresentable>() -> T? where T.RawValue == String {
    for value in T.self.allCases {
        print(value.rawValue)
    }
}
```

### 参考
- [Enum iterations in Swift 4.2 — Swift by Sundell](https://www.swiftbysundell.com/posts/enum-iterations-in-swift-42)