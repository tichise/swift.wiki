## [列挙型 / Enumerations](https://docs.swift.org/swift-book/LanguageGuide/Enumerations.html)
 - 列挙型の構文 / Enumeration Syntax
 - switch文による列挙型の値のパターンマッチ / Matching Enumeration Values with a Switch Statement
 - 列挙型のイテレート / Iterating over Enumeration Cases
 - 連想値 / Associated Values
 - ローバリュー / Raw Values
   - 暗黙的に代入されるローバリュー / Implicitly Assigned Raw Values
   - ローバリューからの初期化 / Initializing from a Raw Value
 - 再帰的な列挙型 / Recursive Enumerations

### Swift の enum で複数の RawValue を扱う
- [[unsafeBitCast]] を使うと、同一メモリレイアウトのオブジェクト間でキャストができます。raw value style enum に対して使った場合は、 case の位置を対応させて、異なる enum へキャストすることができます。