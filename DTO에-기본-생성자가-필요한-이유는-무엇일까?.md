테스트 코드를 작성하던 중에 DTO 생성자가 @NoArgsConstructor(access = AccessLevel.PROTECTED)로 선언되어 있어 controller test를 위한 객체를 생성하지 못했다. 
Entity에는 PROTECTED로 기본 생성자가 있어야 JPA의 지연 로딩을 사용할 수 있어서라면
DTO에 기본 생성자가 필요한 이유는 무엇일까?

```java
package efub.ebmt.eeojum.domain.resume.dto.request;

import efub.ebmt.eeojum.domain.resume.domain.Resume;
import lombok.*;

import javax.validation.constraints.NotNull;

@Getter
/*ObjectMapper의 json -> java object 역직렬화 시 기본 생성자 필요
프로퍼티나 생성자가 위임된 경우에는 기본 생성자가 필요 없는데,
스프링 부트는 위임을 자동으로 해주는 라이브러리인 jackson-datatype-jdk8을 포함하고 있어서 기본 생성자가 없어도 다른 생성자로 대체하여 역직렬화 수행
하지만 생성자 인자가 하나인 경우에는 위임이 작동하지 않는다. 
* */
@NoArgsConstructor(access = AccessLevel.PRIVATE)
@AllArgsConstructor
public class ResumeRequest {
    @NotNull
    private Long memberId;

    public Resume of(){
        return Resume.builder()
                .memberId(memberId)
                .build();
    }
}

```