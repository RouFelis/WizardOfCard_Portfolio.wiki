- ⚠ 현재 진행 중인 프로젝트로 추후 내용이 변동될 수 있습니다. ⚠

# 주요 특징 및 기능

## 데이터 클래스

- Card 클래스는 이름 또는 비용 등, Card의 전반적인 데이터를 관리 및 처리하는 모델 클래스
- 각각의 데이터는 Data<T> 클래스로 선언되어 값이 변경되면 등록된 Observer들에게 전달
- Card 별로 InstanceID를 부여
    - IntanceID를 통하여 Card와 CardObject 간 연결 관리

- ⚠ 현재 각 효과 별 데이터 값을 분리해 관리하여 데이터테이블과 완벽히 일치하지 않습니다. 추후 수정 예정입니다. ⚠

<details>
<summary>Status</summary>

``` CSharp
        // ==================================================================================================== Field

        // =========================================================================== Identifier

        [Header("인스턴스 ID")]
        [SerializeField, JsonProperty("InstanceID")] private string _instanceID;

        [Header("시리얼 ID")]
        [SerializeField, JsonProperty("SerialID")] private int _serialID;

        // =========================================================================== Status

        // ================================================== Base

        [Header("이름")]
        [SerializeField, JsonProperty("Name")] private Data<string> _name = new Data<string>();

        [Header("비용")]
        [SerializeField, JsonProperty("Cost")] private Data<int> _cost = new Data<int>();

        [Header("키워드")]
        [SerializeField, JsonProperty("Name")] private Data<CardKeyword> _keyword = new Data<CardKeyword>();

        [Header("설명")]
        [SerializeField, JsonProperty("Cost")] private Data<string> _description = new Data<string>();

        // ================================================== Upgrade

        [Header("강화 횟수")]
        [SerializeField, JsonProperty("Upgraded")] private Data<int> _upgraded = new Data<int>();

        // ================================================== Asset

        [Header("프레임 스프라이트")]
        [SerializeField, JsonIgnore] private Data<Sprite> _frameSprite = new Data<Sprite>();

        [Header("아이콘 스프라이트")]
        [SerializeField, JsonIgnore] private Data<Sprite> _artworkSprite = new Data<Sprite>();

        // ================================================== Ability

        [Header("데미지")]
        [SerializeField, JsonProperty("Damage")] private List<Data<int>> _damage = new List<Data<int>>();

        [Header("쉴드")]
        [SerializeField, JsonProperty("Shield")] private List<Data<int>> _shield = new List<Data<int>>();
```
</details>

<details>
<summary>Data</summary>

``` CSharp
    [Serializable] public class Data<T> : IData<T>
    {
        // ==================================================================================================== Field

        // =========================================================================== Data

        [Header("데이터 값")]
        [SerializeField, JsonProperty("Value")] private T _value;

        // =========================================================================== Observer

        public event EventObserver OnChange;

        // ==================================================================================================== Property

        // =========================================================================== Data

        [JsonIgnore] public T Value
        {
            get
            {
                return _value;
            }

            set
            {
                _value = value;

                OnChange?.Invoke(this);
            }
        }
    }
```
</details>

## 카드 데이터 갱신
- Card의 데이터 정보 갱신

- ⚠ 추후 CardBuff 시스템 추가 시 변경될 예정입니다. ⚠

<details>
<summary>Refresh</summary>

``` CSharp
        private void RefreshName(IEventParameter parameter)
        {
            _stringBuilder.Clear();
            _stringBuilder.Append($"{Data.Name} I");

            for (int i = 0; i < Upgraded.Value; i++)
            {
                _stringBuilder.Append("I");
            }

            Name.Value = _stringBuilder.ToString();
        }

        private void RefreshCost(IEventParameter parameter)
        {
            int cost = Data.Cost[Upgraded.Value];

            //

            Cost.Value = cost;
        }

        private void RefreshKeyword(IEventParameter parameter)
        {
            CardKeyword keyword = Data.Keyword[Upgraded.Value];

            //

            Keyword.Value = keyword;
        }

        private void RefreshDescription(IEventParameter parameter)
        {
            _stringBuilder.Clear();

            if ((Keyword.Value & CardKeyword.Exile) != 0)
            {
                _stringBuilder.Append("망각\n");
            }

            string description = Data.HandlerData.GetDescription(Data.Description[Upgraded.Value], Upgraded.Value);

            _stringBuilder.Append(description);

            _stringBuilder.Replace("망각", "<color=#ff88ff>망각</color>");

            Description.Value = _stringBuilder.ToString();
        }

        private void RefreshFrameSprite(IEventParameter parameter)
        {
            FrameSprite.Value = Data.FrameSprite[Upgraded.Value];
        }

        private void RefreshArtworkSprite(IEventParameter parameter)
        {
            ArtworkSprite.Value = Data.ArtworkSprite[Upgraded.Value];
        }

        public void Refresh()
        {
            Upgraded.Value = Upgraded.Value;
        }
```
</details>

## 카드 효과 발동

- 대상 정보를 받아 각 대상 캐릭터에게 카드 효과를 발동

<details>
<summary>Use</summary>

``` CSharp
        public IEnumerator Use(CardTarget targets)
        {
            ////////////////////////////////////////////////// BETA
            Data.HandlerData.Execute(this, null);
            ////////////////////////////////////////////////// BETA

            for (int i = 0; i < targets.Targets.Count; i++)
            {
                Data.HandlerData.Execute(this, targets.Targets[i]);
            }

            yield return null;
        }
```
</details>

# 작업 내용
|특징|참여 전|1차 변경 후|2차 변경 후|
|---|---|---|---|
|클래스 구분|MonoBehaviour|MonoBehaviour|C# 일반 클래스|
|카드 효과 구현|BattleManager 클래스 switch 문|Card 클래스를 상속받은 클래스|CardActionNode 클래스 리스트|

- MonoBehaviour를 상속받던 기존 Card 클래스를 일반 C# 클래스로 변환
  - JSON 직렬화 및 역직렬화
  - Card 게임오브젝트 관련 스크립트 문제 해결
    - 카드 오브젝트 메모리 문제
    - 손패 이외의 장소에서 발동 가능한 효과 발동 문제
  - 기존 GameObject 관련 처리는 [CardObject](https://github.com/RouFelis/WikiAndReadMe/wiki/CardObject)로 분리
- CardActionNode 개별 효과 모듈을 조합하여 구현한 카드 효과
  - 공격, 회복, 강화 효과 부여 등 개별 모듈로 분리하여 재사용성 증가
  - 개별 클래스이므로 Card 클래스가 변경되어도 데이터 안정성 보장

  - ⚠ 해당 내용은 추후 '참여 전' 카드 효과 구현 방식으로 복구될 수 있습니다. ⚠