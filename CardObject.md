- ⚠ 현재 진행 중인 프로젝트로 추후 내용이 변동될 수 있습니다. ⚠

# 주요 특징 및 기능

## GameObject 클래스
- Transform 이동, 카드 이미지 표시 등 기존 GameObject 관련 처리를 담당하는 클래스
- CardObject는 Card의 데이터에 대해 알지 못하고 Card 데이터의 OnChange 이벤트 변경값만을 받아 처리
- CardObject 별로 InstanceID를 부여
    - IntanceID를 통하여 CardObject와 Card 간 연결 관리

## 이벤트 시스템
- 포인터, 드래그, 클릭 등 관련 이벤트에 관한 정보를 CardManager에게 전달
- 카드 위에 포인터가 올라오면 해당 카드 선택

<details>
<summary>EventSystems</summary>

``` CSharp
        // =========================================================================== EventSystem

        // ================================================== Pointer

        public void OnPointerEnter(PointerEventData eventData)
        {
            CardManager.Instance.OnPointerEnter(eventData, this);
        }

        public void OnPointerExit(PointerEventData eventData)
        {
            CardManager.Instance.OnPointerExit(eventData, this);
        }

        // ================================================== Drag

        public void OnBeginDrag(PointerEventData eventData)
        {
            CardManager.Instance.OnBeginDrag(eventData, this);
        }

        public void OnDrag(PointerEventData eventData)
        {
            CardManager.Instance.OnDrag(eventData, this);
        }

        public void OnEndDrag(PointerEventData eventData)
        {
            CardManager.Instance.OnEndDrag(eventData, this);
        }
```
</details>

## 카드 크기 강조

- 카드 선택 여부에 따라 Scale 변동

<details>
<summary>Enlarge</summary>

``` CSharp
        public void Enlarge()
        {
            float size = State == CardState.IsPointerOver ? CardManager.Instance.Settings.EnlargedCardSize : CardManager.Instance.Settings.DefaultCardSize;

            transform.localScale = new Vector3(size, size, 1.0f);
        }
```
</details>

## 카드 순서 강조

- 카드 선택 여부에 따라 SiblingIndex 변동

<details>
<summary>Emphasize</summary>

``` CSharp
        public void Emphasize()
        {
            if (State > CardState.None)
            {
                transform.SetParent(GameObject.Find(Card.SELECTED_GROUP_NAME).transform);
            }
            else
            {
                transform.SetParent(GameObject.Find(GroupName).transform);

                transform.SetSiblingIndex(OriginSiblingIndex);
            }
        }
```
</details>

## 카드 데이터 갱신

- 갱신된 Card의 데이터에 맞게 CardObject들의 컴포넌트 정보를 갱신

<details>
<summary>Refresh</summary>

``` CSharp
        // ================================================== Image

        public void RefreshFrameImage(IEventParameter parameter)
        {
            parameter.Casting<IData<Sprite>>((frameSprite) =>
            {
                _components.FrameImage.sprite = frameSprite.Value;
            });
        }

        public void RefreshArtworkImage(IEventParameter parameter)
        {
            parameter.Casting<IData<Sprite>>((artworkSprite) =>
            {
                _components.ArtworkImage.sprite = artworkSprite.Value;
            });
        }

        // ================================================== Text

        public void RefreshNameText(IEventParameter parameter)
        {
            parameter.Casting<IData<string>>((name) =>
            {
                _components.NameTMP.text = name.Value;
            });
        }

        public void RefreshCostText(IEventParameter parameter)
        {
            parameter.Casting<IData<int>>((cost) =>
            {
                _components.CostTMP.text = cost.Value.ToString();
            });
        }

        public void RefreshDescriptionText(IEventParameter parameter)
        {
            parameter.Casting<IData<string>>((description) =>
            {
                _components.DescriptionTMP.text = description.Value;
            });
        }
```
</details>

# 작업 내용
|특징|참여 전|1차 변경 후|2차 변경 후|
|---|---|---|---|
|Card 관련 작업|O|O|X|
|GameObject 유형|GameObject|GameObject|UI|

- 기존 Card 클래스에서 MonoBehaviour 관련 기능 분리
  - Card 클래스의 데이터 및 로직 변경 시 안정성 증가
  - CardObject 게임오브젝트 관련 스크립트 문제 해결
    - 카드 오브젝트 메모리 문제
    - 손패 이외의 장소에서 발동 가능한 효과 발동 문제