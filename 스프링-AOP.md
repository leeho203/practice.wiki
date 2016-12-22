##### 스프링 AOP란?
- 스프링 AOP는 Aspect Oriented Programming의 약어로 애스팩트 지향 프로그래밍 또는 관점 지향 프로그래밍이라고 함
- 스프링 AOP는 공통관심사와 핵심관심사를 분리해서 유지보수성을 높이고 코드 중복을 제거하는 프로그래밍 기법이라고 할 수 있음
- 스프링 AOP는 기존 핵심관심사에 대한 코드를 변경하지 않고 프록시 객체를 생성하여 공통 관심사를 삽입함

##### 스프링 AOP 용어정리
- ASPECT : 공통 관심사를 포함하는 빈 객체 형태 (공통 관심사 빈 객체)
- ADVICE : ASPECT내 공통 관심사를 가지고 있는 공통 관심사 메서드 (공통 관심사를 가지고 있는 메서드)
- POINTCUT : ADVICE를 언제 실행할 지에 대한 조건 (공통 관심사를 가져야 할 핵심 관심사가 무엇인지를 정하는 조건)
- JOINPOINT : 핵심 관심사에 대한 정보를 공통 관심사에서 활용할 수 있도록 하는 객체
- WEAVING : 공통 관심사에 대한 코드를 핵심 관심사에 대한 코드에 삽입하는 것

##### 스프링 AOP XML 설정방식
```xml
<aop:config>
  <aop:aspect id="traceAspect" ref="profiler">
    <aop:pointcut id="publicMethod" expression="execution(public * com.nhndnt.web..*(..))"/>
    <aop:around pointcut-ref="publicMethod" method="trace"/>
  </aop:aspect>
</aop:config>
```