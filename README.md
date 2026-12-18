# track_muter_for_svstudio_v_pro
Synthesizer_V_pro 와 2 pro 사용자의 작곡을 조금더 수월하게 하기 위하여 개발된 스크립트 입니다.   
<br>
본 프로그램은 V 2 pro 버전 기준으로 개발되었습니다. V pro에서도 호환 및 사용은 가능하나, 문제 발생 시 지원이 어려운 점 양해 바랍니다.

### 주요기능
* 키를 지정 하여서 작업에 사용하지 않는 보이스나 방해되는 음원을 뮤트 할 수 있습니다.
* 기본 내장된 `이전 | 이후 트랙으로 이동 기능`과 함께 사용시 더욱 편리합니다.
</br>

### 목차
1. [스크립트 사용법 및 다운로드](#스크립트-사용법-및-다운로드)
2. [기본키와 사용](#기본키와-사용)
3. [작동 영상](#작동-영상)
4. [만든 이유](#만든-이유)
5. [만들면서 배운 점](#만들면서-배운-점)

- - -

### 스크립트 사용법 및 다운로드
<br>

&nbsp;&nbsp;&nbsp;&nbsp;[releases](https://github.com/peropero1111/track_muter_for_svstudio_v_pro/releases/tag/v1.0.0) 페이지에서 js 파일을 내려받을 수 있습니다.
<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;1) 먼저 ToogleMuteTrack.js 를 <code>\AppData\Roaming\Dreamtonics\Synthesizer V Studio 2\scripts\Utilities</code> 에 넣어 주십시오.
<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/peropero1111/track_muter_for_Synthesizer_V_pro/blob/main/img/2026-08-16%20222036.png?raw=true" width="650" height="650"/>  
<br>
<br>


&nbsp;&nbsp;&nbsp;&nbsp;주의) 트랙의 갯수가 2개 이상인 경우엔 <code>ToogleMuteTrack.js</code>를 복사한 뒤, 첫 줄의 
```javascript
var TARGET_TRACK_NUMBER = 1;
```
&nbsp;&nbsp;의 1을 각 트랙 번호(2, 3...)로 변경한 후 다른 이름으로 저장하십시오.
<br>
<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;2) Synthesizer_V를 켜신후에 상단의 <code>스크립트</code>, <code>다시 스캔</code>을 클릭 해 주십시오.
<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;이때 추가한 이름의 스크립트가 보여야 합니다.
<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/peropero1111/track_muter_for_Synthesizer_V_pro/blob/main/img/2026-08-16%20222117.png?raw=true" width="650" height="650"/>  
<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;3) 우측의 <code>설정</code> 을 클릭후 <code>단축키</code>에서 추가한 이름을 찾으신 후 단축어를 지정해 주십시오.
<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/peropero1111/track_muter_for_Synthesizer_V_pro/blob/main/img/2026-08-16%20222548.png?raw=true" width="650" height="650"/>  

- - -

### 기본키와 사용
<br>
&nbsp;&nbsp;&nbsp;&nbsp;1) <code>단축키</code>에 기본으로 설정되어 있는 <code>이전 | 이후 트랙으로 이동</code> 과 함께 사용하시면 더욱 편리합니다.
<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.com/peropero1111/track_muter_for_Synthesizer_V_pro/blob/main/img/2026-08-16%20203611.png?raw=true" width="650" height="650"/> 

- - -

### 작동 영상
<br>
&nbsp;&nbsp;&nbsp;&nbsp;아래는 기본 단축키와 스크립트를 사용한 작동영상입니다.
<br>
<br>


https://github.com/user-attachments/assets/8938e291-ba78-44de-98fd-5208b92050cd

---

## 만든 이유

Synthesizer V 작업 중 여러 보컬과 음원 트랙을 오가며 마우스로 음소거(Mute) 버튼을 반복 클릭해야 하는 비효율을 줄이려고 제작했습니다. 외부 소프트웨어의 스크립팅 API를 직접 다뤄 실제 작업 도구를 자동화해 보고 싶었습니다.

1. 작업 흐름 단절 최소화: 2개 이상의 트랙을 비교하고 모니터링할 때 사용하지 않는 보이스나 방해되는 음원을 키보드 단축키만으로 즉시 음소거하거나 해제할 수 있는 기능이 필요했습니다. 기본 내장된 `이전 / 이후 트랙으로 이동` 단축키와 함께 활용할 수 있도록 구성해 마우스 이동을 줄이고자 했습니다.
2. 외부 호스트 API를 활용한 실전 자동화: 웹이나 콘솔 예제 대신 실제 상용 소프트웨어(Synthesizer V Studio 2 Pro 및 Pro)의 내장 JavaScript 스크립트 환경을 분석했습니다.

   ---

## 만들면서 배운 점

### 1. 내부 인덱스와 화면 표시 순서(`displayOrder`)의 차이 해결
* 사용자가 편집기에서 트랙 위치를 바꾸면 프로젝트 내부 저장 인덱스(`project.getTrack(i)`)와 화면에 보이는 트랙 순서가 어긋날 수 있음을 알았습니다.
* `track.getDisplayOrder()` 값에서 최솟값(`minDisplayOrder`)을 찾아 `displayOrder - minDisplayOrder + 1`로 보정해 시작 번호 오프셋과 무관하게 실제 화면 순서대로 정확한 트랙을 탐색하도록 구현했습니다.

### 2. 버전 호환성을 위한 기능 탐지(Feature Detection)와 폴백 처리
* 주 타깃인 Synthesizer V Studio 2 Pro 외에 기존 V Pro 환경에서도 스크립트가 중단되지 않도록 `typeof track.getDisplayOrder == "function"` 검사와 `try-catch` 블록으로 API 지원 여부를 먼저 확인했습니다.
* 해당 메서드를 지원하지 않거나 일부 트랙에서 값을 가져오지 못할 때는 `project.getTrack(trackNumber - 1)`로 자연스럽게 전환되는 폴백(fallback) 로직을 만들었습니다.

### 3. 호스트 단축키 구조에 맞춘 확장 방식과 문법 호환성
* 스크립트 파일별로 개별 단축키를 매핑해야 하는 Synthesizer V의 구조에 맞춰 코드 최상단에 `TARGET_TRACK_NUMBER` 상수를 분리하고 `getClientInfo()`의 `name` 필드에 해당 번호를 자동으로 반영(`"Toggle Mute Track " + TARGET_TRACK_NUMBER`)하도록 구성했습니다. 덕분에 사용자는 핵심 로직을 건드리지 않고 파일 복사와 첫 줄 숫자 변경만으로 다중 트랙 단축키를 손쉽게 확장할 수 있습니다.
* 내장 스크립트 실행 환경과 안정적으로 호환되도록 `var`와 일반 `function` 선언 같은 ES5 스타일 문법을 유지하고 `minEditorVersion: 65537` 메타데이터를 명시했습니다.

### 4. 예외 방어와 명시적 종료 처리
* 존재하지 않는 트랙 번호가 지정됐을 때 런타임 오류로 종료되지 않도록 `SV.showMessageBox()`로 안내 메시지를 띄우고 조기 반환(`return`)하게 두었습니다. 작업이 끝나면 `SV.finish()`를 명시적으로 호출해 호스트 프로그램에 제어권을 안전하게 돌려주는 구조를 적용했습니다.
---

## 비공식 프로젝트 및 상표 안내

`track_muter_for_svstudio_v_pro`는 비공식 서드파티 오픈소스 프로젝트입니다.

이 프로젝트는 다음 단체 또는 회사와 제휴 관계에 있지 않으며 공식적인
승인, 후원 또는 보증을 받은 프로젝트가 아닙니다.

* Dreamtonics Co., Ltd.

Synthesizer V, Synthesizer V pro 및 관련 제품군 명칭과 상표는 Dreamtonics 및/또는 각각의
권리자에게 귀속됩니다.

이 프로젝트에서 이러한 명칭을 사용하는 것은 사용되는 외부 서비스에 본 프로그램의 호환성을 설명하기 위한 식별 목적으로만 사용됩니다.

---

## 면책조항

이 소프트웨어는 어떠한 종류의 명시적 또는 묵시적 보증 없이
**"있는 그대로(AS IS)"** 제공됩니다.

프로젝트 작성자는 다음 사항을 보장하지 않습니다.

* Synthesizer V Studio Pro 또는 스크립팅 API의 변경 이후에도 정상적으로 작동하는 것
* 모든 버전의 Synthesizer V 에서 정상적으로 작동하는 것
* 모든 프로젝트 구성이나 트랙 배치에서 사용자가 의도한 트랙이
선택되는 것
* 스크립트 실행 결과가 사용자의 의도와 항상 일치하는 것


중요한 프로젝트에서 사용하기 전에 현재 프로젝트를 저장하고,
스크립트가 올바른 트랙에 적용되는지 확인하는 것을 권장합니다.

이 프로젝트의 사용으로 발생하는 결과에 대한 책임은 저장소의
`LICENSE`에 규정된 범위 내에서 제한됩니다.

