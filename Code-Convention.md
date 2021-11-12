# Code Convention
[StyleShare - swift style guide](https://github.com/StyleShare/swift-style-guide) 을 기본으로 따라간다.

> 아래는 StyleShare 에서 변경 혹은 추가해서 적용할 convention 이다.

### **@IBAction**
```swift
- 동사원형 + 목적어 ex) touchBackButton
```

### **뷰 전환**
```swift
- pop, push, present, dismiss
- 동사 + To + 목적지 뷰 (다음에 보일 뷰)
- dismiss는 dismiss + 현재 뷰
```

### **register**
```swift
- register + 목적어 ex) registerXib
```

### **UICollectionViewDelegate, UICollectionViewDatsource 등 시스템 프로토콜**
```swift
- assignDelegate
```

### **커스텀 프로토콜**
```swift
- 뷰 이름 + Delegate
```

### **서버통신**
```swift
- 서비스함수명 + WithAPI ex) getListWithAPI
```

### **애니메이션**
```swift
- 동사원형 + 목적어 + WithAnimation
- showButtonsWithAnimation
```

## **MARK 주석**
```
()
// MARK: - Properties

// MARK: - @IBOutlet Properties

// MARK: - @IBAction Properties

// MARK: - View Life Cycle

// MARK: - Extensions
> setUI, registerXib, assignDelegate 등

// MARK: - Network
> 네트워크 목적을 가진 함수들

// TODO: - 
> 해야하는 것

// FIXME: -
> 고칠 예정
```

### **기타규칙**
```swift
- `self`는 최대한 사용을 지양
- `viewDidLoad()`에서는 함수호출만
    - delegate 지정, UI관련 설정 등등 모두 함수와 역할에 따라서 extension 으로 빼기
```