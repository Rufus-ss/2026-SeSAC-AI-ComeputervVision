## Day 6. 함수 
### 6.1 함수 
#### 정의

```bash
def 함수이름(매개변수):
    실행할 코드 
    return 결과
``` 
- 함수이름: 동사로 시작  

#### pass: 일단 나중에 구현하려고 멈춤 
#### 매개변수와 인수
    - 매개변수: 함수 정의할 떄 넣는 변수
    - 인수: 함수 실행할 때 넣는 변수
        > 여러개의 매개변수 
#### print vs return 

| | `print` | `return` |
|---|---|---|
| 하는 일 | 화면에 출력 | 값을 반환 |
| 결과를 변수에 저장 | 안 됨 (`None`이 저장됨) | 됨 |
| 함수 종료 | 안 함, 다음 줄 계속 실행 | 즉시 종료 |
| 사용 위치 | 어디서나 | 함수 안에서만 |

> **return**
- return이 없으면 None으로 받음.
- return 만나면 실행 종료 
- return 값을 쉼표로: return ___, ___ => 튜플로 돌려줌(언패킹)

#### 키워드 인수
> 여러 개의 인수 받기(*)
    - 인수를 받아서 튜플로 모으기
        - 예. (*values)
> 딕셔너리로 받기(**)
    - 이름=값 형태의 인수를 받아서 딕셔너리로 모으기
        - 예. (patient_id, **info)

```bash
        def make_record(patient_id, **info):      
record = {"id": patient_id}
for key, value in info.items():
record[key] = value
return record
```

#### 타입 힌트 & Docstring
- 협업 하는 사람들과 쓰면 도움이 됨.
    > 타입 힌트
        - 그냥 설명 
        - 밑줄로 미리 경고하는 것(읽는 사람이 어떤 자료형 값이 사용되는지 쉽게 파악 가능)

    > Docstring
        - """ 설명 """ 

#### LEGB 규칙 

### 6.2 lambda 함수 
- def 없이 한 줄로 만드는 간단한 함수
    > 매개변수가 여러 개
        return 안 쓴다. 
    > 정렬 기준 정하기 
        sorted(목록, key=함수) 
    > 최댓값 & 최솟값 기준 정하기 
        max(목록, key=함수) ,  min(목록, key=함수)
    > map() & filter() 
     - 모든 값에 함수를 적용: map(함수, 목록)
     - 함수 조건에 맞는 값만 골라내기: filter(함수, 목록)
### 6.3 데코레이터(decorator)
