## Day7. 클래스
### 7.1 객체란? (복습)
### 7.2 클래스란?
### 7.3 클래스가 필요한 이유
### 7.4 중간 용어 및 개념 정리
### 7.5 클래스 정의하고 객체 생성하기
    > __init__
        - 객체 생성 후 자동실핼
    > self

- 객체와 인스턴스는 거의 똑같은데 부르는 말이 다름. 
비유1 - 붕어빵 장사 
클래스: 붕어빵 틀
객체: 찍어낸 붕어빵
속성(데이터): 속재료, 남은 양
메서드(기능): 한 입 먹기

    - 객체: 슈크림 붕어빵, 팥 붕어빵 등등
    - 인스턴스: 슈크림 붕어빵은 붕어빵의 인스턴스... 

```bash
class Bungeoppang:                  # 붕어빵 틀
    def __init__(self, filling):    # 구울 때 속재료를 넣음
        self.filling = filling
        self.amount = 100           # 처음엔 100% 남아 있음

    def eat(self):                  # 한 입 먹기
        self.amount -= 20

a = Bungeoppang("팥")               # 붕어빵 굽기
b = Bungeoppang("슈크림")

a.eat()
print(a.amount)   # 80
print(b.amount)   # 100
```

**비유2 - 에스파**
클래스: 멤버 기획안
객체: 카리나, 윈터, 닝닝, 지젤
속성: 멤버의 프로필(이름, 팬 수)
매서드: 멤버가 할 줄 아는 것(춤, 노래)
self - 멤버가 말하는 "나"
인스턴스 변수: 이름
클래스 변수: 그룹명(모두가 공유)
인스턴스 매서드: 멤버 한 명이 하는 일(self)
클래스 매서드: 그룹 전체에 대한 일(cls, @classmethod)
정적 매서드: 멤버 정보도 그룹 정보도 필요 없는 일(@staticmethod)

```bash
class Aespa:
    count = 0
    # 1) 클래스 속성 count 를 만드세요. (처음엔 0)

    def __init__(self, name):
        self.name = name 
        Aespa.count += 1 
        # 2) name 을 속성으로 저장하세요.
        # 3) count 를 1 증가시키세요.

    def dance(self, song):
        return f"{self.name}: {song} 추는 중!"
        # 4) "카리나: Supernova 추는 중!" 형식의 문자열을 돌려주세요.

    @classmethod
    def total_count(cls):
        return cls.count

    @staticmethod
    def is_valid(score):
        return 0 <= score <= 100    


# ---- 실행 확인 ----
karina = Aespa("카리나")
winter = Aespa("윈터")
 
print(karina.dance("Supernova")) # 카리나: Supernova 추는 중!
print(winter.dance("Supernova")) # 윈터: Supernova 추는 중!
print("에스파 멤버 수:", Aespa.count) # 에스파 멤버 수: 2
``` 
**매서드 호출하기**
> 1) 카리나가 "Whiplash"를 추게 하자.
print(karina.dance("Whiplash"))

> 2) 윈터가 "Supernova"를 추게 하자.
print(winter.dance("Supernova"))

> 3) 에스파가 총 몇 명인지 출력-클래스 메서드
print(Aespa.total_count()) # 2

> 4) 120점이 올바른 점수인지 확인-정적 메서드 
print(Aespa.is_vaild(120)) # False

보너스: Aespa.dance("Whiplash")라고 부르면 에러가 남.