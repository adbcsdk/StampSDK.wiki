# 지원 환경
- 최신 버전의 Xcode (Xcode 15 / Swift 5.8)
- iOS Deployment Target: iOS 14.0 이상

# SDK 설치

SPM(Swift Package Manager) 을 통해 설치

<pre>1. Project > Package Dependencies 탭 이동
2. 버튼 클릭 후 'https://github.com/adbcsdk/stamp-ios-spm.git' 주소 입력</pre>

# info.plist

추적 권한 요청 동의 문구 입력

<pre>&lt;key&gt;NSUserTrackingUsageDescription&lt;/key&gt;
&lt;string&gt;스탬프 적립을 위해 iOS 기기의 광고식별자를 수집합니다.&lt;/string&gt;</pre>

ATS(App Transport Security) 처리

<pre>&lt;key&gt;NSAppTransportSecurity&lt;/key&gt;
&lt;dict&gt;
    &lt;key&gt;NSAllowsArbitraryLoads&lt;/key&gt;
    &lt;true/&gt;
&lt;/dict&gt;</pre>

# StampSDK 사용법

### SDK 초기화

앱 실행 시 아래의 코드를 1회 호출하여 SDK 를 초기화합니다.

<pre>@ Params
- String mKey (발급받은 mKey)
- String mcKey (발급받은 mcKey)
- String userID (매체에서 가입한 사용자의 ID)</pre>

<pre>import StampSDK

private lazy var stampSDK = StampSDK(delegate: self)

stampSDK.initialize(mkey: "mkey", mckey: "mckey", userID: "userID")

extension ViewController: StampSDKDelegate {
    func StampSDKInitializeDidEnd(result: Bool, message: String) {
        // 초기화 결과와 메세지
    }
}
</pre>

### Stamp 실행

필요한 시점에 호출하여 Stamp 페이지를 노출합니다.

<pre>stampSDK.show(on: self)</pre>
