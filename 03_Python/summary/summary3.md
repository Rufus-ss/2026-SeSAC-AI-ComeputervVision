# Python 자료형 II
## Day 03. 주제
### 오늘 배운 내용 
#### 불변 객체와 가변 객체
    > 불변 객체
        > 자료형: int, float, str, bool, tuple -> type(): 숫자형과 문자열
        > 만든 뒤 내용 수정 X
        > 값이 바뀌면 새 객체가 만들어짐. 
    > 가변 객체
        > 자료형: list, dict, set 
        > 만든 뒤 내용 수정 O
        > 값이 바뀌어도 같은 객체 안의 내용이 바뀜 

#### Python 자료형
##### 리스트(가변) - 순서 있음 
    > 형태: [] 대괄호. 쉽표(,) 사용.
        - 주요 기능: append(맨 뒤에 추가), insert(a, b) - a번 위치에 b 끼워넣기, remove, pop, sort
            > 주의
            - remove vs pop
                > remove: 그냥 그 값이 빠짐
                > pop: 원본에는 그대로 다 있음
                    - 예. a = [1, 2, 3, 4], b = a.pop() => [1 ,2, 3]. 맨 뒤에 값을 꺼내며 삭제 
            - sort vs sorted 
                > sort: 원본을 정렬
                > sorted: 복사본을 만들어서 복사본을 정렬해줌 
##### 튜플(불변 - 수정불가) - 순서 있음
    > 형태: () 소괄호
        - 주요 기능: index, count, 언패킹 
            - index vs slicing: 각각 값하나, 리스트 - in으로 확인 

##### 딕셔너리(가변)
    - 이름으로 찾기 
    > 형태: {} 중괄호 - {키: 값}/ *문자형은 "" 쌍따옴표 필수.
        - 주요 기능: get, keys, values, items 

##### 집합(가변) - 순서 없음[= 인덱싱 불가]
    - 중복 허용하지 않음
    - 리스트 중복 삭제에 가장 많이 씀. 
    > 형태: {} 중괄호 
        - 주요 기능: add, update, remove, 연산, &(교집합), |(합집합), -(차집합)
            - add -> 1개 추가 
            - update -> 여러 개 추가 
            - 집합 메서드: 예시. fruits = {"apple"} => fruits.add("pineapple"), fruit.update(["", ""]) 