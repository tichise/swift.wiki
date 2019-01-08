Swiftのenumで複数の RawValue を扱う
unsafeBitCast を使うと、同一メモリレイアウトのオブジェクト間でキャストができます。raw value style enum に対して使った場合は、 case の位置を対応させて、異なる enum へキャストすることができます。