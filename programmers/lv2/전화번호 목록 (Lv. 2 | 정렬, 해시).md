## 문제 요약

전화번호부에 적힌 어떤 전화번호가 다른 번호의 접두어면 false, 아니면 true 반환

## 핵심 조건 및 제약 사항

전화번호부 크기 1 ~ 1,000,000
전화번호 길이 1 ~ 20
중복없음

## 시행착오

`startsWith()` 함수로 완전 탐색하면 시간복잡도가 $O(N^2·L)$ → 시간초과 가능성있음.
오름차순으로 정렬을 한번 하면 서로 인접한 것들 끼리 탐색이 가능함.
그렇게 되면 시간복잡도가 $O(nlogn·L)$이 된다.

`HashSet`으로 푸는 방법도 있다.
모든 전화번호를 `HashSet`에 넣고, 모든 전화번호를 순회하며 해당 전화번호의 맨 앞부터 길이를 늘려가며 접두어를 만들어 `HashSet`에 있는지 확인한다.
전화번호부를 순회하며 각 전화번호의 접두어를 최대 L번 생성하고, 매번 `substring()`과 문자열 해시 계산에 최대 $O(L)$이 소요되므로 전체 시간복잡도는 $O(N·L²)$이다.

## 구현

1. 정렬

```java
import java.util.*;

class Solution {
    public boolean solution(String[] phone_book) {
        Arrays.sort(phone_book);
        
        for(int i=0; i<phone_book.length-1; i++){
            if(phone_book[i+1].startsWith(phone_book[i])) return false;
        }
        
        return true;
    }
}
```

2. 해시

```java
import java.util.*;

class Solution {
    public boolean solution(String[] phone_book) {
        Set<String> set = new HashSet<>(Arrays.asList(phone_book));

        for (String phone : phone_book) {
            for (int i = 1; i < phone.length(); i++) {
                String prefix = phone.substring(0, i);

                if (set.contains(prefix)) {
                    return false;
                }
            }
        }

        return true;
    }
}
```

## 회고

정렬이 단순히 오름차순이나 내림차순으로 순서를 정하는 것뿐 아니라, 비교 대상들을 인접하게 배치해 탐색을 효율적으로 만드는 데도 활용될 수 있다는 점을 배웠다.