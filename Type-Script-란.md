## Java Script 
* Introduction
   * 1995년 넷스케이프사의 브렌던 아이크(Brendan Eich)가 자사의 웹브라우저인 Navigator 2에 탑재하기 위해 개발한 스크립트 언어
   * 초기에는  웹페이지의 보조적인 기능을 수행하기 위해 한정적인 용도로 사용됨
     이전까지는 로직은 주로 웹서버에서 실행, 클라이언트(브라우저)는 서버로 부터 전달받은 HTML과 CSS를 렌더링하는 수준
   * 플래시, 실버라이트, 액티브엑스와 같은 플러그인에 의존하여 인터랙티브한 웹페이지를 구축 
   * HTML5가 등장함에 따라 플러그인에 의존하던 방식에서 자바스크립트로 대체됨. 
   * AJAX의 활성화로 데스크탑 애플리케이션과 유사한 사용자 경험을 제공할 수 있는 SPA(Single Page Application)가 대세가 됨. 
   * 과거 서버 측이 담당하던 업무의 많은 부분이 클라이언트 측으로 이동하게 되었으며, 웹의 어셈블리 언어로써 위상이 높아짐. 

* 언어적 특성 
   * [Prototype-based Object Oriented Language](https://poiemaweb.com/js-prototype)
   * [Scope](https://poiemaweb.com/js-scope)와 [this](https://poiemaweb.com/js-this)
   * [동적 타입(dynamic typed) 언어 혹은 느슨한 타입(loosely typed) 언어](https://poiemaweb.com/js-data-type-variable)

* 태생적 한계로 인해 대체 언어 (AltJS, 자바스크립트 대체 언어) 등장 
   *CoffeeScript, Dart, Haxe, Type Script 등

## Type Script 
* Microsoft 에서 2012년 발표한 Open Source
* C# 창시자인 덴마크 출신 소프트웨어 엔지니어 Anders Hejlsberg(아네르스 하일스베르)가 개발을 주도
* Java Script의 대체 언어
* ES5의 Superset(상위확장) 
* 정적 타이핑을 지원 
* ES6(ECMAScript 2015)의 클래스, 모듈등과 ES7의 Decorator 등을 지원

## Type Script 장점 
* 정적 타입
   * 컴파일 단계에서 오류를 포착
   * 개발자의 의도를 명확하게 코드로 기술  코드 가독성 증대 
* 도구의 지원
   * IDE(통합개발환경)를 포함한 다양한 도구의 지원
   * 높은 수준의 인텔리센스(IntelliSense), 코드 어시스트, 타입 체크, 리팩토링 등을 지원
* 강력한 객체지향 프로그래밍 지원
   * 인터페이스, 제네릭 등과 같은 강력한 객체지향 프로그래밍 지원
   * Java, C# 등의 클래스 기반 객체지향 언어에 익숙한 개발자가 자바스크립트 프로젝트를 수행하는 데 진입 장벽을 낮추는 효과
* ES6 / ES Next 지원
   * ES5와 비교할 때, 개발환경 구축 관점에서 다소 복잡해짐. 
   * ES6를 완전히 지원하지 않고 있는 브라우저를 고려하여 Babel 등의 트랜스파일러 등이 필요  수고할만함? 
   * ECMAScript 표준에 포함되지는 않았지만 표준화가 유력한 스펙임. 
* Angular
   * Angular는 TypeScript 뿐만 아니라 자바스크립트(ES5, ES6), Dart로도 작성할 수 있지만 Angular 문서, 커뮤니티 활동에서 가장 많이 사용되고 있는 것이 TypeScript이다. 
   * Angular 관련 문서의 예제 등도 TypeScript로 작성된 것이 대부분이어서 관련 정보를 얻을 때 이점이 있으며 이러한 현상은 앞으로도 

