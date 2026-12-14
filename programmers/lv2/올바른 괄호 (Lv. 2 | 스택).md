## 문제 요약

주어진 문자열에서 괄호가 바르게 짝지어있으면 true, 그렇지 않으면 false 반환

## 핵심 조건 및 제약 사항

문자열 s 길이 → 1 ~ 100,000
문자열은 '(' 또는 ')' 로만 이루어져 있음

## 시행착오

닫힌 괄호가 왔을 때 열린 괄호가 있는 지 확인.
-> 있다면 pop
-> 없다면 false 반환

다 끝나고 스택에 괄호 남아 있으면 false 반환
스택이 비어있다면 true 반환

## 구현

```java
import java.util.*;

class Solution {
    boolean solution(String s) {

        Deque<Character> stack = new ArrayDeque<>();
        
        for(char c : s.toCharArray()){
            if(c == ')'){
                if(!stack.isEmpty() && stack.peek() == '('){
                    stack.pop();
                }
                else return false;
            }
            
            else{
                stack.push(c);
            }
        }
        
        if(stack.isEmpty()) return true;
        return false;
    }
}
```

## 회고

스택의 최상단을 확인하기 전 빈 상태인지 확인하지 않아 `NullPointerException`이 발생했다. 이번 경험을 통해 이와 같은 실수는 다른 상황에서도 반복될 수 있다고 느꼈다. 사소한 조건 하나를 놓쳐 오류의 원인을 찾는 데 어려움을 겪었던 적이 많았던 만큼, 객체의 상태와 메서드의 반환값을 먼저 확인하는 습관을 들여야겠다.