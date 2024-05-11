## 상황
회원 가입 API 구현 중, 회원 이름의 최대 길이를 10자로 제한하는 요구 사항을 만족하기 위해

![image](https://github.com/project-porko/porko-service/assets/14158670/a0febee0-8224-4bb5-b9a8-879d1f4b554b)

SignUpRequest 객체의 name 항목에 spring validation의 @Max(10) 어노테이션 적용

## 발생 오류
10자 미만의 요청값을 입력했음에도 400 Bad Request와 함께 MethodArgumentNotValidException 발생하였으며,
![image](https://github.com/project-porko/porko-service/assets/14158670/19c11b23-c8fc-45e7-9ee4-6d6817039836)

응답 항목의 field와 code 항목을 통해 @Max가 제대로 동작하지 않았음을 확인
```json
{
  "object": "signUpRequest",
  "field": "name",
  "code": "Max",
  "RejectValue": "must be less than or equal to 10",
  "rejectMessage": "name"
}
```

## 해결 과정
1. 해당 내용을 검색 후 spring validation을 이용한 유효성 검증은 `RequestResponseBodyMethodProcessor`가 처리한다는 내용을 힌트로 해당 클래스의 resolveArgument() 메서드를 간단히 살펴본 후, 요청 인자가 Null이 아닌 경우 유효성 검증이 진행됨을 유추하여 그 이후 과정 부터 디버깅 시작
![image](https://github.com/project-porko/porko-service/assets/14158670/1a04f64a-66ef-4cf0-86d9-893765913259)


2. 디버깅 과정에서 @Valid와 @RequestBody 어노테이션이 적용된 항목에 대해 validate를 진행하는 `validateIfApplicable()` 메서드를 확인할 수 있었고,
![image](https://github.com/project-porko/porko-service/assets/14158670/1b035986-ba24-4a6b-8350-cabcdeb15606)


3. SpringValidatorAdapter클래스의 violation 항목에서 SignupRequest객체의 name항목에 적용한 @Max의 유효성 검증 결과와, 유효성 검증에 관여한 constraintDescriptor 목록을 확인할 수 있었으며, `@Max에 관여하는 Validator는 AbstractMaxValidator 클래스`를 구현한 숫자 타입에 관련된 클래스명을 가진 10개의 Validator로 구성됨을 matchingConstraintValidatorDescriptors 통해 확인 할 수 있었음
![image](https://github.com/project-porko/porko-service/assets/14158670/11bea164-e290-4949-80a8-4adf627849d7)


4. 각 Validator는 `숫자 타입을 다루는 유효성 검증 메서드로 구현`되어 있었으며, 클래스명과 각 클래스들이 org.hibernate.validator.internal.constraintvalidators.bv.number.bound 패키지에 소속된 것으로 보아 숫자에 관련된 유효성 검증을 진행하는 Validator임을 알 수 있었음
![img_2](https://github.com/project-porko/porko-service/assets/14158670/8e773729-21e2-48bb-bbc5-5136f6e15e20)

---

## 결론
Spring validation 의존성에서 제공하는 @Min, @Max는 숫자에 관련된 유휴성 검증을 제공하므로 String 타입의 name 항목 검증을 위해 @Size를 적용하여 해결

![image](https://github.com/project-porko/porko-service/assets/14158670/da2c883a-0c10-467f-9449-0140b7d824f7)

