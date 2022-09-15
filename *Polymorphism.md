## Subtyping
(=overriding)

- supertype(상위)의 요소에서 작동하는 함수는 subtype(하위)의 요소에서도 작동할 수 있다.
- subtyping의 의미는 프로그래밍 언어 또는 type formalism에 어떻게 "safely be used"되고 "any context"가 정해지는지에 의존한다.
- subtyping relation으로 인해 용어는 하나 이상의 type에 속할 수 있다. subtyping은 type polymorphism의 한 형태이다. 
- 객체 지향 프로그래밍에서 polymorphism은 일반적으로 subtype polymorphism으로 사용되고, parametric polymorphism은 일반적인 프로그래밍에서의 polymorphism으로 사용된다. 
- subtyping을 상속과 헷갈리면 안된다. subtyping(객체지향 용어로 interface)은 type들간의 관계이고, 상속은 기존 객체에서 새 객체를 생성할 수 있도록 하는 구현간의 관계
- 객체지향언어에서 subtyping은 인터페이스 상속으로 불린다. 
- subtyping을 통해 추상적으로 코드를 작성할 수 있다   


예시 :
type "bird"는 subtype "duck", "cuckoo", "ostrich"을 가지고 있고, 이 subtype 3개는 bird를 상속하는 bird type의 변형이다. 
<img width="347" alt="스크린샷 2022-09-15 오전 9 10 29" src="https://user-images.githubusercontent.com/77391482/190286698-188f8d51-dbfd-4b2e-a5d3-673d14e0823f.png">

