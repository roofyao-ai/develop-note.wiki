# 系统功能
## 获取用户当前系统设置语言
```swift
private func currentUserLanguage() -> String {
    guard let languages = UserDefaults.standard.object(forKey: "AppleLanguages") as? NSArray else {
        return ""
    }
    if languages.count == 0 {
        return ""
    }
    let lang = langs[0] as! String
    return lang
}
```
# SwiftUI
## UITextField
### 去掉键盘自动纠错
添加修饰符
```swift
.disableAutocorrection(true)
```
### 去掉智能首字母大写纠正
添加修饰符
```swift
.autocapitalization(.none)
```