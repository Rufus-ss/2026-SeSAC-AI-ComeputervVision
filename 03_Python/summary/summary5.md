## 5. Python 반복문
### 5.1 while문 
    > while문의 3요소: 시작값, 조건, 변화
    > print()
    > break, continue 

### 5.2 for문 
    - while문 vs for문
        > while문이 인덱스 하나씩 설정했으면 for문은 목록으로 코딩한다.
        > for문은 무한루프 걱정도 없음. 끝나면 그만 돌아감. 

    > 자주 쓰는 누적 패턴 3가지
        - 1. 합계: 0 에서 시작해서 더해 나가기
            > total = 0   for v in values:   total += v(for안에)

        - 2. 개수: 0 에서 시작해서 조건에 맞으면 1 씩 더하기
            > t = 0   for v in values:  if v > 100 t += v(if 안에)(if문은 for문 안에)

        - 3. 최댓값: 첫 값을 기준으로 시작해서 더 큰 값이 나오면 바꾸기
             > t = values[0]   for v in values:  if v > t    t += v(if 안에)(if문은 for문 안에)
        
        - 4. 빈 리스트에 하나씩 모으기 - .append() 
            > as =[ , , ]  list = []  for a in as:  list.append(a) (for문 안에 있음)

    > 이터러블 객체 - for문에 넣을 수 있어요.
        > for 변수 in ___ - 빈칸에 들어감
        - 숫자: int(), float() - 이터러블 객체 X 
        - 리스트, 튜플, 문자열, 딕셔너리, 집합, range(), enumerate(), zip() 
            > range() - 슬라이싱이랑 비슷함. 예. range(시작, 끝, 간격)
            > enumerate() - 인덱스&값 예. for 
                - enumerate(목록, start=1)
            > zip() - 여러 자료 함께 반복하기 예. 리스트 => for name, temp in zip(names, temps):

    > 딕셔너리 컴프리헨션 .items()
    > 리스트 컴프리헨션(기본, 조건 붙이기)
    > 중첩 for문 
        - 영상의 픽셀 하나씩 꺼내기
        - 구구단 

### 5.3 제어문 종합
    > while문 vs for문
        > 반복횟수나 대상이 정해져 있다? - for문
        > 언제 끝나는지 몰라요. - while문 
        > 환자 명단 전체 확인 - for문 
        > 약물 농도가 떨어질 때까지 - while문 
        > 영상 모든 픽셀 - for문
        > 올바른 값이 입력될 때까지 - while문 
        > 10회 반복 - for문
        > 구구단 - for문