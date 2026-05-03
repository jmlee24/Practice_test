# 정보처리기사 실기 - 코드 답안 패턴 (C/Java/Python/SQL)

> 실기 코드 작성 문제의 단골 패턴. 외워두면 약간의 변형으로 대응 가능.

---

## 1. C 언어 패턴 (5종)

### 1-1. 1부터 N까지 합/짝수 합/홀수 합

```c
#include <stdio.h>
int main() {
    int sum = 0;
    for (int i = 1; i <= 100; i++) {
        sum += i;          // 전체 합
        // if (i % 2 == 0) sum += i;   // 짝수만
        // if (i % 2 == 1) sum += i;   // 홀수만
    }
    printf("%d", sum);     // 전체: 5050, 짝수: 2550, 홀수: 2500
    return 0;
}
```

### 1-2. 포인터로 배열 요소 접근

```c
#include <stdio.h>
int main() {
    int arr[] = {10, 20, 30, 40, 50};
    int *p = arr;          // arr는 첫 요소 주소
    int sum = 0;
    for (int i = 0; i < 5; i++) {
        sum += *(p + i);   // arr[i]와 동일
    }
    printf("%d", sum);     // 150
    return 0;
}
```

### 1-3. 구조체 사용

```c
#include <stdio.h>
struct Student {
    char name[20];
    int score;
};
int main() {
    struct Student s = {"홍길동", 90};
    printf("%s %d", s.name, s.score);

    struct Student *p = &s;
    printf("%s %d", p->name, p->score);  // 포인터는 -> 사용
    return 0;
}
```

### 1-4. 재귀 함수 (팩토리얼/피보나치)

```c
#include <stdio.h>
int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}
int fibonacci(int n) {
    if (n <= 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2);
}
int main() {
    printf("%d %d", factorial(5), fibonacci(7));  // 120 13
    return 0;
}
```

### 1-5. 비트 연산

```c
#include <stdio.h>
int main() {
    int a = 0b1100;   // 12
    int b = 0b1010;   // 10
    printf("%d ", a & b);   // 8 (AND)
    printf("%d ", a | b);   // 14 (OR)
    printf("%d ", a ^ b);   // 6 (XOR)
    printf("%d ", a << 1);  // 24 (좌 시프트)
    return 0;
}
```

---

## 2. Java 패턴 (5종)

### 2-1. 클래스·상속·오버라이딩

```java
class Animal {
    void sound() { System.out.println("동물 소리"); }
}
class Dog extends Animal {
    @Override
    void sound() { System.out.println("멍멍"); }
}
public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        a.sound();   // 멍멍 (런타임 다형성)
    }
}
```

### 2-2. 인터페이스

```java
interface Drawable {
    void draw();
    default void print() { System.out.println("Default"); }
}
class Circle implements Drawable {
    public void draw() { System.out.println("원 그리기"); }
}
public class Main {
    public static void main(String[] args) {
        Drawable d = new Circle();
        d.draw();
        d.print();
    }
}
```

### 2-3. 컬렉션 (List/Map)

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>();
        list.add(10); list.add(20); list.add(30);
        for (int x : list) System.out.print(x + " ");

        Map<String, Integer> map = new HashMap<>();
        map.put("A", 1); map.put("B", 2);
        for (Map.Entry<String, Integer> e : map.entrySet())
            System.out.println(e.getKey() + "=" + e.getValue());
    }
}
```

### 2-4. 예외 처리

```java
public class Main {
    public static void main(String[] args) {
        try {
            int x = 10 / 0;
        } catch (ArithmeticException e) {
            System.out.println("0으로 나눔: " + e.getMessage());
        } finally {
            System.out.println("항상 실행");
        }
    }
}
```

### 2-5. 추상 클래스 + 다형성

```java
abstract class Shape {
    abstract double area();
    void info() { System.out.println("도형 면적: " + area()); }
}
class Square extends Shape {
    double side;
    Square(double s) { this.side = s; }
    @Override
    double area() { return side * side; }
}
public class Main {
    public static void main(String[] args) {
        Shape s = new Square(5);
        s.info();   // 도형 면적: 25.0
    }
}
```

---

## 3. Python 패턴 (5종)

### 3-1. 슬라이싱

```python
lst = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
print(lst[2:5])      # [3, 4, 5]
print(lst[::2])      # [1, 3, 5, 7, 9] (짝수 인덱스)
print(lst[::-1])     # [10, 9, ..., 1] (역순)
print(lst[-3:])      # [8, 9, 10] (마지막 3개)
print(lst[1:8:2])    # [2, 4, 6, 8] (1부터 8 미만, 2씩)
```

### 3-2. 딕셔너리·리스트 컴프리헨션

```python
# 딕셔너리
d = {"A": 1, "B": 2, "C": 3}
for k, v in d.items():
    print(k, v)
print(d.get("A", 0))   # 1
print(d.get("Z", 0))   # 0 (기본값)

# 리스트 컴프리헨션
squares = [x*x for x in range(1, 6)]    # [1, 4, 9, 16, 25]
even = [x for x in range(1, 11) if x % 2 == 0]  # [2,4,6,8,10]
```

### 3-3. 람다·map·filter·reduce

```python
from functools import reduce
nums = [1, 2, 3, 4, 5]
doubled = list(map(lambda x: x*2, nums))      # [2,4,6,8,10]
even = list(filter(lambda x: x%2==0, nums))   # [2,4]
total = reduce(lambda a,b: a+b, nums)         # 15
```

### 3-4. 클래스

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    def greet(self):
        return f"안녕, {self.name}!"

p = Person("Alice", 30)
print(p.greet())     # 안녕, Alice!
```

### 3-5. 가변 인자 / 디폴트 인자

```python
def total(*args, **kwargs):
    s = sum(args)
    for k, v in kwargs.items():
        s += v
    return s

print(total(1, 2, 3, x=10, y=20))  # 36
```

---

## 4. SQL 패턴 (7종)

### 4-1. 기본 CRUD

```sql
-- CREATE
CREATE TABLE 학생 (
    학번 INT PRIMARY KEY,
    이름 VARCHAR(20) NOT NULL,
    학과 VARCHAR(20),
    학년 INT
);

-- INSERT
INSERT INTO 학생 (학번, 이름, 학과, 학년)
VALUES (1, '홍길동', '컴공', 3);

-- UPDATE
UPDATE 학생 SET 학년 = 4 WHERE 학번 = 1;

-- DELETE
DELETE FROM 학생 WHERE 학번 = 1;

-- SELECT 기본
SELECT 이름, 학과 FROM 학생 WHERE 학년 >= 3 ORDER BY 학번 DESC;
```

### 4-2. JOIN

```sql
-- INNER JOIN (교집합)
SELECT A.이름, B.수강과목
FROM 학생 A INNER JOIN 수강 B
ON A.학번 = B.학번;

-- LEFT OUTER JOIN (좌측 전부)
SELECT A.이름, B.수강과목
FROM 학생 A LEFT JOIN 수강 B
ON A.학번 = B.학번;
```

### 4-3. GROUP BY / HAVING / 집계함수

```sql
SELECT 학과, COUNT(*) AS 인원수, AVG(학점) AS 평균학점
FROM 학생
GROUP BY 학과
HAVING COUNT(*) >= 3
ORDER BY 평균학점 DESC;
```

### 4-4. 서브쿼리

```sql
-- 평균보다 높은 학생
SELECT 이름, 학점
FROM 학생
WHERE 학점 > (SELECT AVG(학점) FROM 학생);

-- IN 서브쿼리
SELECT 이름 FROM 학생
WHERE 학번 IN (SELECT 학번 FROM 수강 WHERE 과목코드 = 'CS101');
```

### 4-5. WINDOW 함수

```sql
SELECT
    이름, 학과, 학점,
    RANK() OVER (PARTITION BY 학과 ORDER BY 학점 DESC) AS 학과순위,
    ROW_NUMBER() OVER (ORDER BY 학점 DESC) AS 전체순위,
    LAG(학점, 1) OVER (ORDER BY 학번) AS 직전학생학점
FROM 학생;
```

### 4-6. DDL (테이블 변경)

```sql
ALTER TABLE 학생 ADD COLUMN 이메일 VARCHAR(50);
ALTER TABLE 학생 DROP COLUMN 학년;
ALTER TABLE 학생 MODIFY COLUMN 이름 VARCHAR(30);
ALTER TABLE 학생 ADD CONSTRAINT FK_학과 FOREIGN KEY (학과코드) REFERENCES 학과(코드);
```

### 4-7. DCL / TCL

```sql
-- DCL
GRANT SELECT, INSERT ON 학생 TO 사용자A;
REVOKE INSERT ON 학생 FROM 사용자A;

-- TCL
BEGIN;
INSERT INTO 학생 VALUES (10, '김철수', '컴공', 1);
SAVEPOINT sp1;
UPDATE 학생 SET 학년 = 2 WHERE 학번 = 10;
ROLLBACK TO sp1;
COMMIT;
```

---

## 시험에서의 코드 작성 팁

1. **언어 명시 정확히**: `c`, `java`, `python`, `sql` 정확히. 코드펜스로 감싸기 권장.
2. **변수명·출력형식 지정** 따라 쓰기: 문제에 sum, result 같은 변수 지정 시 그대로 사용.
3. **들여쓰기**: 4칸 또는 탭. 일관성 있게.
4. **세미콜론/콜론** 빠뜨리지 말기 (Python은 콜론, C/Java는 세미콜론).
5. **헤더 / import** 누락 시 부분 점수 차감 가능 — 핵심 로직은 맞추기.
6. **출력값 묻는 문제**는 직접 계산해서 답안에 같이 적기 (출력 일치 시 만점 부여).

## Sources

- 본 폴더 자매 자료: `../필기/key-concepts.md` (4과목 프로그래밍 언어 #101-#150)
