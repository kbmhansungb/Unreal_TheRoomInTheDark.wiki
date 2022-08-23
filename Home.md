만드는 데 있어 어떻게 만들지와, 어느 부분을 고려해야 하는지 결정하는데 먼저 [어떻게 만드는가](https://github.com/kbmhansungb/Unreal_TheRoomInTheDark/wiki/%EC%96%B4%EB%96%BB%EA%B2%8C-%EB%A7%8C%EB%93%A4%EC%96%B4%EC%95%BC-%ED%95%98%EB%8A%94%EA%B0%80)가 필요합니다. 그 다음 보다 세부적인 필요를 결정하기 위해 [스토리](https://github.com/kbmhansungb/Unreal_TheRoomInTheDark/wiki/%EC%8A%A4%ED%86%A0%EB%A6%AC)가 필요합니다. 레벨에 배치된 엑터를 만들기 위해서 [레벨 관리](https://github.com/kbmhansungb/Unreal_TheRoomInTheDark/wiki/%EB%A0%88%EB%B2%A8-%EA%B4%80%EB%A6%AC)가 필요합니다.


## 규칙

<details><summary>1. 기존에 있는 폴더와 이름은 작업하면서 바꾸지 않습니다.</summary>
<div markdown="1">

이름 규칙이 없을 때, 만들어 졌거나, 달라진 경우 이름이 틀린 경우가 있습니다. 이 때 규칙에 맞게 바꾼다면, 래퍼런스를 고치기 굉장히 힘듭니다...

* 처음부터 이름 및 폴더를 바꾸지 않는다는 생각으로 만들어야 합니다.
* 외부에서 가져온 폴더는 가능한 그대로 이용합니다.

</div></details>

<details><summary>2. 1의 이유로, 플러그인의 경우 플러그인의 이름 규칙을 따릅니다.</summary>
<div markdown="1">

* Horror플러그인들의 경우 접두사로 Horror를 이용합니다.
* 접미사 Editor는 테스트와 같이, Editor에서만 존재해야 하는 코드 및 애셋을 위한 플러그인에 사용합니다.

</div></details>

<details><summary>3. 네이티브 클래스의 경우, (책임) + (주요 부모 클래스)의 이름으로 정리합니다.</summary>
<div markdown='1'>

플러그인또는 엔진 컨텐츠 단위로 Responsibility(책임) + Class(주요 부모 클래스)의 이름으로 정리합니다.

예를 들면, `TestActor`, `ConCharacter`등의 이름을 붙일 수 있습니다.

</div></details>

<details><summary>4. 리소스 확장이 아닌 블루프린트 클래스의 경우 접미사로 Blueprint를 붙입니다.</summary>
<div markdown="1">

예를 들어 네이티브 `Cube`클래스를 상속받은 블루프린트 클래스인 경우 이름을 `CubeBlueprint`로 작성합니다.

리소스 확장 클래스는 굉장히 구체적입니다. 예를 들어, `시베리아 지방의 러시아 불곰`처럼 이름이 주어집니다.

네이티브 클래스가 더 많고, 블루프린트 클래스는 필요에 의해서 만들어 지기 때문에, 블루프린트 클래스를 특별대우 합니다.

</div></details>

**블루프린트 폴더**

1. 플러그인또는 프로젝트의 컨텐츠 단위로
2. 1층으로 구성된, 
3. 클래스 타입으로 분류합니다.

* 블루프린트 클래스 상속은 애셋 확장으로 이용합니다.
* Category, ParentClass등 검색옵션으로 찾습니다.
* 목적또는 역활은 무엇이다에 비해 자주 변경됩니다.
* 따라서 상속 받은 하위 폴더별 구성은 이용하지 않습니다.

<details><summary>접미사를 이용하여 핵심적인 부모클래스로 분류합니다.</summary>
<div markdown="1">

애셋이 게임상에서 Actor인지 Component인지 모를 수 있습니다. 따라서, 접미사를 이용해, 핵심적인 부모클래스를 나타냅니다.

</div></details>

<details><summary>캐릭터의 애니메이션과 머티리얼은 접두사를 이용하여 분리합니다.</summary>
<div markdown="1">

예로 `ZombieFace`와 같이, 애니메이션과 머티리얼을 구분할 수 있게 합니다.

</div></details>

<details><summary>서로 강하게 결합되어 있고, 몇개 안되는 경우, 하위 폴더로 분류합니다.</summary>
<div markdown="1">

( U(애셋이 근처에 있어 편함) > U(애셋이 정리되어 있음) )이라고 강하게 생각되는 경우, 연관 애셋들을 관리하기 위해, 하위 폴더에 보관합니다.

</div></details>

<details><summary>폴더는 클래스를 나타내므로 복수표현은 하지 않습니다.</summary>
<div markdown="1">



</div></details>

월드 아웃라이너는, 레벨을 기준으로 보다 세부적으로는 공간을 기준으로 분류합니다.
