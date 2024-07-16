### Test Code는 given, when, then 패턴으로 작성한다.

### **Given**

- 테스트에서 구체화하고자 하는 행동을 시작하기 전에 테스트 상태를 설명하는 부분

### **When**

- 구체화하고자 하는 그 행동

### **Then**

- 어떤 특정한 행동 때문에 발생할거라고 예상되는 변화에 대한 설명


### 예시
기능 : 사용자 주식 트레이드

시나리오 : 트레이드가 마감되기 전에 사용자가 판매를 요청

"Given" 나는 MSFT 주식을 100가지고 있다. 
        그리고 나는 APPL 주식을 150가지고 있다. 
        그리고 시간은 트레이드가 종료되기 전이다.

"When"  나는 MSFT 주식 20을 팔도록 요청했다.

"Then"  나는 MSFT 주식 80 가지고 있어야 한다.
        그리고 나는 APPL 주식 150을 가지고 있어야 한다.
        그리고 MSFT 주식 20이 판매 요청이 실행되었어야 한다.
        

### 코드     
```java

========================================================================

    @Test
    void insertMemoTest() {
        // given
        Memo newMemo = new Memo(10, "listen listen I can’t listen");

        // when
        jpaMemoRepository.save(newMemo);

        // then
        List<Memo> memoList = jpaMemoRepository.findAll();
        memoList.forEach(System.out::println);
        assertTrue(memoList.size() > 0);
    }

    @Test
    void findById() {
        // given
        Memo newMemo = new Memo(11, "jpa");

        // when
        Memo memo = jpaMemoRepository.save(newMemo);
        System.out.println(memo.getId());

        // then
        Optional<Memo> result = jpaMemoRepository.findById(memo.getId());
        assertEquals(result.get().getText(), "jpa");
    }
```