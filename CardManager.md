- ⚠ 현재 진행 중인 프로젝트로 추후 내용이 변동될 수 있습니다. ⚠

# 주요 특징 및 기능

## 매니저 클래스

- Card 클래스와 CardObject 클래스의 관리를 담당
- 중요 매니저 클래스이므로 Singleton 패턴으로 관리
- 데이터는 JSON으로 저장할 수 있도록 CardManagerData 클래스를 일반 C# 클래스로 작성 후 사용

- ⚠ 현재 CardPile 클래스를 중간 관리용 클래스로 사용 중이나 삭제 예정 ⚠

<details>
<summary>CardManagerData</summary>

``` CSharp
    [Serializable] public class CardManagerData
    {
        // ==================================================================================================== Field

        // =========================================================================== Pile

        [Header("보유")]
        [SerializeField, JsonProperty("Own")] private CardOwnedPile _owned = new CardOwnedPile();

        [Header("덱")]
        [SerializeField, JsonProperty("Deck")] private CardDeckPile _deck = new CardDeckPile();

        [Header("손패")]
        [SerializeField, JsonProperty("Hand")] private CardHandPile _hand = new CardHandPile();

        [Header("사용")]
        [SerializeField, JsonProperty("Discard")] private CardDiscardPile _discard = new CardDiscardPile();

        [Header("제외")]
        [SerializeField, JsonProperty("Exiled")] private CardExiledPile _exiled = new CardExiledPile();

        // ==================================================================================================== Property

        // =========================================================================== Pile

        [JsonIgnore] public CardOwnedPile Owned
        {
            get
            {
                return _owned;
            }
        }

        [JsonIgnore] public CardDeckPile Deck
        {
            get
            {
                return _deck;
            }
        }

        [JsonIgnore] public CardHandPile Hand
        {
            get
            {
                return _hand;
            }
        }

        [JsonIgnore] public CardDiscardPile Discard
        {
            get
            {
                return _discard;
            }
        }

        [JsonIgnore] public CardExiledPile Exiled
        {
            get
            {
                return _exiled;
            }
        }
    }
```
</details>

## 이벤트 시스템

- CardObject의 포인터, 드래그, 클릭 등 관련 이벤트에 관한 처리

<details>
<summary>EventSystems</summary>

``` CSharp
        // =========================================================================== EventSystem

        // ================================================== Pointer

        public void OnPointerEnter(PointerEventData eventData, CardObject cardObject)
        {
            if (Selected != null || State < CardManagerState.CanPointerOver)
            {
                return;
            }

            Selected = cardObject;

            Selected.State = CardState.IsPointerOver;
        }

        public void OnPointerExit(PointerEventData eventData, CardObject cardObject)
        {
            if (Selected != cardObject || Selected.State != CardState.IsPointerOver)
            {
                return;
            }

            Selected.State = CardState.None;

            Selected = null;
        }

        // ================================================== Drag

        public void OnBeginDrag(PointerEventData eventData, CardObject cardObject)
        {
            if (Selected != cardObject || State < CardManagerState.CanUse || !Selected.IsUsable || Selected.Pile != Hand || !TurnManager.Inst.myTurn)
            {
                return;
            }

            CostModule.Cost = Selected.Card.Cost.Value;
            CostModule.Estimate();

            if (CostModule.IsEnough)
            {
                Selected.State = CardState.IsDrag;
            }
        }

        public void OnDrag(PointerEventData eventData, CardObject cardObject)
        {
            if (Selected != cardObject || State < CardManagerState.CanUse || Selected.Pile != Hand || !TurnManager.Inst.myTurn)
            {
                return;
            }

            Selected.Move(eventData.position);
        }

        public void OnEndDrag(PointerEventData eventData, CardObject cardObject)
        {
            if (Selected != cardObject || Selected.Pile != Hand || !TurnManager.Inst.myTurn)
            {
                return;
            }

            if (State == CardManagerState.CanUse && Selected.transform.position.y > Screen.height / 2)
            {
                //Selected.Move(Vector3.zero);

                Selected.State = CardState.IsUse;

                StartCoroutine(Play());
            }
            else
            {
                Selected.Move(Selected.OriginPosition);

                Selected.State = CardState.None;

                Selected = null;
            }
        }
```
</details>

## 카드 획득

- 카드를 획득하여 덱에 추가
- 해당 카드에 적용할 추가 효과가 있다면 적용

<details>
<summary>Acquire</summary>

``` Csharp
        public IEnumerator Acquire(Card card, Action<Card> callback)
        {
            yield return ProcessManager.Instance.AddTask(Main());

            // ================================================== Main

            IEnumerator Main()
            {
                Deck.Add(card);

                callback?.Invoke(card);

                yield return null;
            }
        }
```
</details>

## 카드 드로우

- 카드를 드로우하여 손패에 추가
- 덱에 드로우할 카드가 없으면 모든 카드 재사용 1회 시도
- 해당 카드에 적용할 추가 효과가 있다면 적용

<details>
<summary>Draw</summary>

``` CSharp
        public IEnumerator Draw(Action<Card> callback)
        {
            if (Deck.Count == 0)
            {
                yield return StartCoroutine(Refill());
            }

            yield return ProcessManager.Instance.AddTask(Main());

            // ================================================== Main

            IEnumerator Main()
            {
                if (Deck.Count == 0 || Hand.Count == Settings.MaxHandCount || false) // false는 추후 드로우 불가 디버프 용...?
                {
                    yield break;
                }

                Card card = Deck.Cards.LastOrDefault();

                Deck.Remove(card);
                Hand.Add(card);

                callback?.Invoke(card);

                yield return new WaitForSeconds(0.1f);
            }
        }
```
</details>

## 카드 재사용

- 카드를 사용 카드 더미에서 덱으로 재사용
- 해당 카드에 적용할 추가 효과가 있다면 적용

<details>
<summary>Recycle</summary>

``` CSharp
        public IEnumerator Recycle(Action<Card> callback)
        {
            yield return ProcessManager.Instance.AddTask(Main());

            // ================================================== Main

            IEnumerator Main()
            {
                Card card = Discard.Cards.LastOrDefault();

                Debug.Log(card.InstanceID);

                Discard.Remove(card);
                Deck.Add(card);

                callback?.Invoke(card);

                yield return null;
            }
        }
```
</details>

## 모든 카드 재사용

- 사용 카드 더미 내 모든 카드를 재사용

<details>
<summary>Refill</summary>

``` CSharp
        public IEnumerator Refill()
        {
            int count = Discard.Count;

            for (int i = 0; i < count; i++)
            {
                yield return StartCoroutine(Recycle(null));
            }
        }
```
</details>

## 카드 직접 사용

- 손패에서 카드를 내면, 카드 대상 설정 및 선택된 카드 초기화 실행

<details>
<summary>Play</summary>

``` CSharp
        public IEnumerator Play()
        {
            yield return StartCoroutine(SetCardTarget(() =>
            {
                CostModule.Execute();
            }, () =>
            {
                Selected.State = CardState.None;

                Selected.Move(Selected.OriginPosition);

                CostModule.Clear();
            }));

            Selected = null;
        }
```
</details>

## 카드 대상 설정

- 카드 효과의 대상을 설정
- 발동이 가능한 경우 success 대리자를 발동하고 카드 효과 발동
- 발동이 불가능한 경우 failed 대리자를 발동

<details>
<summary>SetCardTarget</summary>

``` CSharp
        public IEnumerator SetCardTarget(Action success, Action failed)
        {
            CardTarget targets = new CardTarget();

            ////////////////////////////////////////////////// BETA
            //targets.IsActive = false;
            ////////////////////////////////////////////////// BETA

            FindBattleMgr();

            //if (!Selected.Card.Data.TargetSelf)
            if (Selected.Card.TargetData.IsTargetable)
            {
                IEnumerator select = _battleMgr?.SelectTarget(targets, Selected.Card.TargetData.Radius,
                    Selected.Card.TargetData.Range);

                if (select != null)
                {
                    yield return StartCoroutine(select);
                }
			}
			else
            {
                ////////////////////////////////////////////////// BETA
                targets.IsActive = true;
                ////////////////////////////////////////////////// BETA
            }

            if (targets.IsActive)
            {
                success?.Invoke();

                yield return StartCoroutine(Use(Selected.Card, targets));
            }
            else
            {
                failed?.Invoke();
            }

            yield return null;
        }
```
</details>

## 카드 사용

- 카드 효과 발동
  - 해당 카드가 '망각' 키워드 보유 시 제외 카드 더미로 이동
    - 제외 카드 더미로 이동 시 해당 카드는 다음 전투까지 다시 사용 불가
  - 해당 카드가 '망각' 키워드 미보유 시 사용 카드 더미로 이동

<details>
<summary>Use</summary>

``` CSharp
        public IEnumerator Use(Card card, CardTarget targets)
        {
            yield return ProcessManager.Instance.AddTask(Main());

            // ================================================== Main

            IEnumerator Main()
            {
                Hand.Remove(card);

                yield return StartCoroutine(card.Use(targets));

                if ((card.Keyword.Value & CardKeyword.Exile) != 0)
                {
                    Exiled.Add(card);
                }
                else
                {
                    Discard.Add(card);
                }

                yield return null;
            }
        }
```
</details>

## 카드 정렬

- 모든 CardObject 정렬
  - CardObject의 OriginSiblingIndex 정렬
    - 해당 CardObject가 선택 중이 아니라면, 현재 SiblingIndex도 같이 정렬
  - CardObject의 OriginPosition 정렬
    - 해당 CardObject가 드래그 중이 아니라면, 현재 Position도 같이 정렬
- 카드 정렬 기준은 각 CardPile 별로 개별 지정

<details>
<summary>Arrange</summary>

``` CSharp
        public void Arrange()
        {
            OnCardArrange?.Invoke(null);
        }
```
</details>