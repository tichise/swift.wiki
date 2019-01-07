- [Generics — The Swift Programming Language (Swift 4.2)](https://docs.swift.org/swift-book/LanguageGuide/Generics.html)

### Generics 仮型引数にEnumを渡して、複数protocol制約を付与する方法
```
enum TextType: String, CaseIterable {
    case title = "title"
    case subtitle = "title2"
}

func presentPopOverMenu<T: CaseIterable & RawRepresentable & Hashable>(view: UIView, enumType: T.Type, selectedKey: T?, onSelected: @escaping (_ key: T) -> ()) {

        let baseTitles = enumType.allCases.map{$0.rawValue}

        guard let titles = baseTitles as? Array<String> else {
            return
        }

        guard let allCases = enumType.allCases as? Array<T> else {
            return
        }

        let popOverViewController = PopOverViewController.instantiate()
        popOverViewController.setShowsVerticalScrollIndicator(true)
        popOverViewController.setSeparatorStyle(.singleLine)
        popOverViewController.setTitles(titles)
        popOverViewController.popoverPresentationController?.permittedArrowDirections = UIPopoverArrowDirection.any

        if let key = selectedKey {
            guard let index = allCases.index(of: key) else {
                return
            }

            popOverViewController.setSelectRow(index)
        } else {
            // selecedKeyが渡って来てない場合は「すべて」を選択済みにします
            popOverViewController.setSelectRow(0)
        }

        popOverViewController.popoverPresentationController?.sourceView = view
        popOverViewController.popoverPresentationController?.sourceRect = view.frame

        // ポップオーバーメニューの高さを計算
        let menuHeight = getMenuHeight(view: self.view, titles: titles)
        popOverViewController.preferredContentSize = CGSize(width: 300, height: menuHeight)
        popOverViewController.presentationController?.delegate = self
        popOverViewController.completionHandler = {(_ selectRow: Int) -> Void in
            let key = allCases[selectRow]
            onSelected(key)
        }
        present(popOverViewController, animated: true) {() -> Void in }
    }
}
```

### 参考
- [Enum iterations in Swift 4.2 — Swift by Sundell](https://www.swiftbysundell.com/posts/enum-iterations-in-swift-42)