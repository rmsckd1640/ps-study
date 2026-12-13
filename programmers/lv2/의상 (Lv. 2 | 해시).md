## 문제 요약

의상 종류별로 최대 1가지씩 입을 수 있는데 서로 다르게 최대 몇개의 조합으로 입을 수 있냐.

단, 최소 1개의 의상 종류는 입어야 함.

## 핵심 조건 및 제약 사항

의상 종류 수 1 ~30
의상 이름 중복 없음

## 시행착오

각 종류 별로 몇 개가 있는 지 해시맵에 저장.

각 종류마다의 개수를 +1을 해서 다 곱한다. 안입는 경우도 있기 때문.

근데 최종 값에서 -1을 해줘야함. 최소 1개의 의상 종류는 입어야 하기 때문.

## 구현

```java
import java.util.*;

class Solution {
    public int solution(String[][] clothes) {
        int answer = 1;
        
        Map<String, Integer> map = new HashMap<>();
        
        for(String[] cloth : clothes){
            String type = cloth[1];
            
            map.put(type, map.getOrDefault(type, 0) + 1);
        }
        
        for(int count : map.values()){
            answer *= (count+1);
        }
        
        return answer-1;
    }
}
```

## 회고

문제 조건 빠뜨린거 없는지, 문제 조건에 따른 엣지케이스 잘 생각해보기!